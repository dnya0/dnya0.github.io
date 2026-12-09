---
title: Kotlin 개발자가 Go와 Rust를 공부하며 정리한 동시성과 소유권
author: dnya0
date: 2026-12-09 09:00:00 +0900
categories: [Backend, CS]
tag: [Study, Kotlin, Go, Rust, Coroutine, Goroutine, Concurrency, Ownership]
math: false
mermaid: false
---

## 🥑 들어가며

Kotlin에서 `launch`로 작업을 시작하듯이 Go에서는 함수 앞에 `go`를 붙인다. 그러면 요청을 처리하던 함수가 먼저 끝났을 때 `go`로 띄운 작업은 누가 기다려줄까? Kotlin에서 익숙했던 `coroutineScope`를 떠올리니 이 부분이 먼저 궁금했다.

<br>

## 1. 코루틴을 알면 고루틴을 이해하는 데 도움이 될까?

```kotlin
suspend fun loadUser() = coroutineScope {
    val user = async { api.getUser() }
    val preferences = async { api.getPreferences() }
    UserView(user.await(), preferences.await())
}
```

`coroutineScope`는 자식 작업이 끝날 때까지 기다린다. 호출한 코루틴이 취소되면 자식도 취소된다. 이 스코프에서 자식 하나가 일반 예외로 실패하면 형제 작업도 취소된다. 실제 취소는 협력적이다. 취소를 감지할 수 있는 중단 함수를 호출하거나, CPU 작업이라면 직접 취소 여부를 확인해야 한다. [Kotlin 코루틴 기초](https://kotlinlang.org/docs/coroutines-basics.html) · [Kotlin 취소와 타임아웃](https://kotlinlang.org/docs/cancellation-and-timeouts.html)

Go에서는 함수 호출 앞에 `go`를 붙이는 곳에서 새 고루틴이 생긴다. 아래 예제에서 `start`가 반환되어도 `doSomething`은 계속 실행될 수 있다. [Go 명세의 go 문](https://go.dev/ref/spec#Go_statements)

```go
func start() {
    go doSomething()
}
```

| 질문 | Kotlin 코루틴 | Go 고루틴 |
| --- | --- | --- |
| 함수 선언에서 중단 가능성을 알 수 있나? | `suspend`로 표현 | 일반 함수 시그니처에는 표시되지 않음 |
| 만든 작업의 완료를 누가 기다리나? | `coroutineScope`나 `join`, `await` | 호출부에서 채널, `WaitGroup`, `errgroup` 등으로 조율 |
| 취소를 어떻게 전하나? | `Job`의 부모·자식 관계 | `context.Context`를 전달하고 작업이 취소를 확인 |
| 실패를 어떻게 받나? | 스코프와 빌더의 규칙에 따라 전파 | 에러를 채널로 보내거나 `errgroup`으로 수집 |

Kotlin에서 `suspend` 함수를 호출하는 계층에는 중단 가능한 문맥이 필요하다. 예를 들어 저장소 함수가 `suspend`라면 서비스와 컨트롤러도 `suspend`를 붙여 호출 관계를 표현할 수 있다. 이런 구분이 호출 그래프를 따라 퍼지는 현상을 *function coloring*이라고 한다. `suspend`는 중단 가능성을 나타낸다. 블로킹 API를 호출하거나 무거운 연산을 하는 중이면 그 스레드는 계속 점유된다. [Kotlin 코루틴 기초](https://kotlinlang.org/docs/coroutines-basics.html)

Go에서는 평범한 함수가 DB나 HTTP 응답을 기다릴 수 있다. 그 함수의 결과가 돌아올 때까지 **호출한 고루틴은 기다린다**. 네트워크 폴러가 처리하는 I/O라면 Go 런타임은 대기 중인 고루틴을 재워 두고 다른 고루틴을 실행할 수 있다. 블로킹 시스템 호출은 OS 스레드를 점유할 수 있고, 런타임은 다른 스레드에서 실행 가능한 고루틴을 계속 처리할 수 있다. 함수 선언만 보고 I/O 대기 여부나 응답 시간을 알기는 어렵다. [Go 런타임 스케줄러 설명](https://go.dev/src/runtime/HACKING.md)

### 채널은 비슷하고, 작업을 닫는 방법에서 차이가 난다

Kotlin의 `Channel`은 코루틴 사이에서 값을 주고받는 통로다. `send`와 `receive`는 대기할 때 코루틴을 중단할 수 있다. 생산자가 채널을 닫으면 소비자는 남은 값을 받은 뒤 반복을 끝낼 수 있다. [Kotlin Channels](https://kotlinlang.org/docs/channels.html)

```kotlin
fun main() = runBlocking {
    val channel = Channel<Int>()

    launch {
        for (value in 1..3) channel.send(value)
        channel.close()
    }

    for (value in channel) println(value)
}
```

Go에서도 수신 루프를 비슷하게 쓸 수 있다. 여기서는 생산자가 하나라서, 그 고루틴이 전송을 끝낸 뒤 채널을 닫는다.

```go
package main

import "fmt"

func main() {
    values := make(chan int)

    go func() {
        defer close(values)
        for value := 1; value <= 3; value++ {
            values <- value
        }
    }()

    for value := range values {
        fmt.Println(value)
    }
}
```

채널은 데이터와 함께 작업의 종료 시점을 전달하는 데도 쓸 수 있다. 생산자가 여럿이면 모두 전송을 마친 시점을 아는 쪽에서 한 번만 닫아야 한다. 일찍 반환한 소비자가 더 이상 값을 읽지 않으면 생산자가 전송에서 계속 기다릴 수 있다. 요청 수명이 걸린 코드라면 `context.Context`를 서비스와 저장소까지 전달하고, DB에는 `QueryContext` 같은 API를 사용한다. 채널 수신도 `select`로 취소와 함께 기다릴 수 있다. [Go 파이프라인과 취소](https://go.dev/blog/pipelines) · [DB 작업 취소](https://go.dev/doc/database/cancel-operations)

```go
select {
case value, ok := <-values:
    if !ok {
        return
    }
    handle(value)
case <-ctx.Done():
    return
}
```

`context.Context`는 취소 신호, 마감 시간, 요청 범위의 값을 전달한다. 자식 작업의 **완료를 기다리거나 에러를 모으는 일**에는 별도의 조율이 필요하다. 여러 요청을 병렬로 처리하고 첫 실패에서 나머지에 취소를 전하고 싶다면 `errgroup.WithContext`로 취소를 공유하고, `Wait`로 종료와 에러를 확인할 수 있다. [Go context 패키지](https://pkg.go.dev/context) · [errgroup 문서](https://pkg.go.dev/golang.org/x/sync/errgroup)

<br>

## 2. Go에 GC가 있으면 어떤 자원까지 정리해 줄까?

Go와 JVM에는 추적형 가비지 컬렉터가 있다. 참조를 따라 더 이상 도달할 수 없는 힙 메모리를 찾아 회수한다. 파일 디스크립터나 소켓은 사용이 끝나는 시점에 `Close`를 호출하는 것이 기본이다. Go에서 `defer`로 이 호출을 예약하면, 파일을 연 함수의 여러 반환 경로에서 같은 정리 코드를 반복할 필요가 없다. Java의 `try-with-resources`나 Kotlin의 `use`를 떠올리면 이해하기 쉽다. [Go GC 가이드](https://go.dev/doc/gc-guide) · [Effective Go의 defer](https://go.dev/doc/effective_go#defer)

```go
file, err := os.Open(path)
if err != nil {
    return err
}
defer file.Close()
```

Go의 GC는 애플리케이션과 동시에 많은 작업을 수행하고, 일부 단계에서 실행을 잠시 멈춘다. 정지 시간이 짧아도 높은 할당률에서는 GC에 쓰는 CPU와 처리량이 문제가 될 수 있다. JVM에서는 G1, ZGC 등 워크로드에 따라 선택할 수 있는 수집기가 있다. 어느 쪽이 빠른지는 요청 패턴과 힙 크기에 따라 달라지므로, 지연 시간이 중요하다면 할당률과 CPU 사용량, p99를 같이 보는 편이 낫다. [Go GC 가이드](https://go.dev/doc/gc-guide) · [Oracle JVM GC 가이드](https://docs.oracle.com/en/java/javase/25/gctuning/available-collectors.html)

Go에서 파일을 열면 그 자리에서 `defer file.Close()`를 적는다. Rust에서 파일을 열면 파일을 소유한 값이 드롭될 때 닫힌다. [Go의 File.Close](https://pkg.go.dev/os#File.Close) · [Rust의 File](https://doc.rust-lang.org/std/fs/struct.File.html)

<br>

## 3. Rust의 소유권은 메모리 할당에 대한 개념일까?

`String::from("hello")`를 호출하면 `String`은 힙의 문자열 버퍼를 관리한다. 이 값을 변수에서 다른 변수로 옮기거나 함수에 넘기면 정리할 책임도 따라간다.

```rust
let a = String::from("hello");
let b = a;

println!("{b}");
// println!("{a}"); // 소유권이 b로 이동해 컴파일 에러
```

`let b = a`에서 문자열 버퍼를 새로 복사하지 않는다. 이후 `b`가 값을 보유하고 있다가 스코프를 벗어나면 그 값이 정리된다. `i32`처럼 `Copy`를 구현한 타입은 값으로 넘겨도 복사가 일어나므로 원본 변수를 다시 쓸 수 있다. 파일이나 락 가드도 같은 수명 관리 방식에 참여한다. 예를 들어 락 가드가 드롭되면 락이 풀린다. [Rust 소유권](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html) · [MutexGuard 문서](https://doc.rust-lang.org/std/sync/struct.MutexGuard.html)

### 소유권을 넘기지 않고 함수에서 쓰려면?

함수에서 읽기만 한다면 `&T`를, 수정 권한도 필요하면 `&mut T`를 받는다. 문자열을 읽기만 하는 함수에는 `&String` 대신 문자열 슬라이스인 `&str`을 받으면 문자열 리터럴도 전달할 수 있다.

```rust
fn print_name(name: &str) {
    println!("{name}");
}

fn change_name(name: &mut String) {
    name.push('!');
}

let mut name = String::from("hello");
print_name(&name);
change_name(&mut name);
println!("{name}"); // hello!
```

선언부의 `&str`과 `&mut String`은 **어떤 참조를 받는지** 나타낸다. 호출부의 `&name`과 `&mut name`은 **참조를 만드는 표현식**이다. `name.push('!')`처럼 메서드의 수신자에 대해서는 컴파일러가 필요에 따라 자동으로 빌려준다. `let mut name`이어도 읽기만 빌려줄 수 있다. 같은 데이터에 대해 여러 공유 빌림은 함께 사용할 수 있지만, 배타적으로 빌려 쓰는 동안 겹치는 다른 빌림은 사용할 수 없다. [Rust의 참조와 빌림](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html) · [메서드 호출 표현식](https://doc.rust-lang.org/reference/expressions/method-call-expr.html)

### Go에서 `return &a`는 왜 될까?

C처럼 포인터를 쓰는 Go를 보다가 `return &a`에서 헷갈렸다. C에서 함수의 지역 변수 주소를 반환하면 함수가 끝나는 순간 그 변수가 사라진다. 반환된 포인터로 그 값을 읽는 건 미정의 동작이다.

```c
int *number(void) {
    int a = 10;
    return &a;
}
```

Go에서는 같은 모양의 코드가 동작한다. 컴파일러가 `a`가 함수 밖에서도 쓰인다는 사실을 고려해서 저장 위치를 결정한다. 호출자는 반환받은 포인터를 역참조해 `10`을 읽을 수 있다. [Go FAQ의 스택과 힙](https://go.dev/doc/faq#stack_or_heap)

```go
func number() *int {
    a := 10
    return &a
}
```

Rust에서는 함수 안에서 만든 값을 반환해서 호출자에게 소유권을 넘길 수 있다. 예를 들어 `String`을 반환하면 호출자가 그 문자열을 소유한다. 지역 변수의 `&String`을 반환하려고 하면 빌린 대상이 함수가 끝날 때 정리되므로 컴파일러가 거부한다. [Rust의 댕글링 참조 설명](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html#dangling-references)

```rust
fn greeting() -> String {
    let message = String::from("hello");
    message
}
```

문법만 보면 `&a`, `*p`를 쓰는 Go가 C처럼 보였다. 그런데 함수 밖에서 이 값을 계속 쓰려면 누가 수명을 책임지는지 따져 보니, Rust에서 하는 질문이 오히려 C를 공부할 때 했던 질문과 비슷했다. Rust에도 C FFI 등에서 쓰는 `*const T`, `*mut T`가 있다. raw pointer를 만들 수 있고, 그 주소의 값에 접근하는 역참조에는 `unsafe`가 필요하다. [Unsafe Rust](https://doc.rust-lang.org/book/ch20-01-unsafe-rust.html)

<br>

## 4. `Option<&T>`에서 왜 `&`가 붙을까?

슬라이스의 `get`은 인덱스가 유효하면 `Some`, 범위를 벗어나면 `None`을 반환한다. 꺾쇠 안의 `&T`는 `Some`에 담길 내용이 **원소에 대한 참조**임을 나타낸다. `Option`은 값이 있는지를 표현하고, `&T`는 그 값에 대한 빌림을 표현한다. [Option 문서](https://doc.rust-lang.org/std/option/) · [슬라이스의 get](https://doc.rust-lang.org/std/primitive.slice.html#method.get)

```rust
let items = vec![String::from("hello")];
let borrowed: Option<&String> = items.get(0);
let owned: Option<String> = items.get(0).cloned();

match borrowed {
    Some(value) => println!("{value}"),
    None => println!("해당 인덱스에 값이 없다"),
}

drop(items);
assert_eq!(owned.as_deref(), Some("hello"));
```

`borrowed`에서 꺼낸 참조를 쓰는 동안 원래 문자열은 살아 있어야 한다. 문자열의 소유자는 여전히 `items`다. `.cloned()`는 독립적인 `String`을 만들기 때문에 `items`가 정리된 뒤에도 쓸 수 있다. `i32`처럼 `Copy`인 값이면 `.copied()`로 `Option<&i32>`를 `Option<i32>`로 바꿀 수 있다.

<br>

## 5. `unsafe`를 붙이면 누가 안전 조건을 책임질까?

사용자가 만든 함수에도 `unsafe`를 붙일 수 있다. `unsafe fn`은 **호출자가 지켜야 할 안전 조건**이 있음을 표시한다. `unsafe { ... }`는 그 안의 연산에 필요한 안전 조건을 코드 작성자가 보장하는 위치다. Rust 2024에서는 `unsafe fn` 본문에서도 해당 연산을 명시적인 블록으로 감싸지 않으면 기본적으로 경고가 난다. 블록 안에서도 타입 검사와 빌림 검사는 계속 적용된다. [Unsafe Rust](https://doc.rust-lang.org/book/ch20-01-unsafe-rust.html) · [Rust 2024 에디션 가이드](https://doc.rust-lang.org/edition-guide/rust-2024/unsafe-op-in-unsafe-fn.html)

```rust
/// # Safety
/// index는 items.len()보다 작아야 한다.
unsafe fn get_at_unchecked<T>(items: &[T], index: usize) -> &T {
    // SAFETY: 호출자가 index가 범위 안에 있음을 보장한다.
    unsafe { items.get_unchecked(index) }
}

fn get_at<T>(items: &[T], index: usize) -> Option<&T> {
    if index < items.len() {
        // SAFETY: 위에서 index가 범위 안에 있음을 확인했다.
        Some(unsafe { get_at_unchecked(items, index) })
    } else {
        None
    }
}
```

`get_at`은 `items.get(index)`처럼 범위를 벗어나면 `None`을 돌려준다. `get_unchecked`를 직접 호출할 때는 호출자가 범위를 보장해야 한다. 인덱스가 범위를 벗어나면 반환값을 쓰기 전부터 미정의 동작이다. [슬라이스의 get_unchecked](https://doc.rust-lang.org/std/primitive.slice.html#method.get_unchecked)

### Chrome Canvas에서도 메모리 수명 문제가 있었다

Chrome은 자바로 만든 거 아닌가? 그런데 왜 메모리 해제 문제가 생겼을까?

Android용 Chrome은 Java와 네이티브 코드를 함께 쓴다. 웹페이지에서 JavaScript로 Canvas API를 호출하면 실제 그리기 요청은 Blink의 C++ 구현이 처리한다. `use-after-free`는 이미 해제된 메모리에 다시 접근하는 버그다. [Chromium의 Android JNI 문서](https://chromium.googlesource.com/playground/chromium-org-site/+/refs/heads/main/developers/design-documents/android-jni.md) · [Blink Canvas 소스](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/third_party/blink/renderer/core/html/canvas)

Google은 이 버그를 `CVE-2026-141683`으로 공개했다. 조작된 웹페이지를 열면 Chrome 샌드박스 안에서 임의 코드가 실행될 수 있었고, 데스크톱 Chrome `158.0.8127.107`부터 수정 사항이 반영됐다. [CVE 상세](https://cve.now/CVE-2026-141683) · [Chrome 보안 공지](https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop.html)

그런데 객체를 해제했는데 어떻게 그 포인터를 계속 쓸 수 있을까? 가령 나중에 실행할 그리기 작업이 객체의 주소를 복사해 뒀다고 하자. 작업이 실행되기 전에 화면이 닫혀 객체가 해제돼도, 예약된 작업이 저장해 둔 주소는 그대로다. 소유자 쪽 포인터를 `nullptr`로 바꿔도 바뀌는 건 그 변수 하나뿐이다. 이렇게 가리키던 객체가 사라진 포인터를 *댕글링 포인터*라고 한다. 뒤늦게 실행된 작업이 그 주소로 객체를 읽으면 `use-after-free`다. Chrome 공개 공지에는 어떤 객체가 먼저 해제됐는지 나오지 않는다.

안전한 Rust에서는 빌린 값이 정리된 뒤에 그 참조를 쓰는 코드를 컴파일러가 거부한다. 앞의 `get_unchecked`에서 인덱스가 범위 안에 있음을 확인했듯이, raw pointer를 `unsafe`로 역참조할 때는 대상 메모리가 여전히 유효한지 코드 작성자가 확인해야 한다. [Rust의 참조와 빌림](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html#dangling-references) · [Unsafe Rust](https://doc.rust-lang.org/book/ch20-01-unsafe-rust.html)

<br>

## 6. Anneal은 이 안전 조건을 어떻게 확인할까?

Anneal README의 예제는 `unchecked_div_exact`다. 두 인자가 모두 `usize`여도 안전하게 호출하려면 **분모가 0이 아니고 나누어떨어져야 한다**. `// SAFETY: 분모는 0이 아니고 나누어떨어진다`라고 적으면, 코드를 읽는 사람이 앞의 연산이 그 조건을 보장하는지 확인한다. Anneal에서는 같은 조건을 명세에 적는다. Rust 컴파일러의 중간 표현인 MIR을 바탕으로, 모델과 명세의 가정 아래 이 호출에 도달하는 모든 경우에 조건이 성립한다는 증명을 Lean 4 커널이 검사한다. [Anneal README의 나눗셈 예제](https://github.com/google/anneal#why-safe-rust-is-not-enough-for-unsafe-code)

RustBelt는 Rust의 일부를 모델링한 언어의 안전성 규칙을 증명했고, CompCert는 지원하는 C 프로그램의 동작이 컴파일 후에도 보존되는지 증명한다. 위의 Anneal 예제에서 증명하는 대상은 특정 Rust 코드가 나눗셈의 안전 조건을 지키는지다. [RustBelt](https://plv.mpi-sws.org/rustbelt/) · [CompCert의 의미 보존 정리](https://compcert.org/man/manual001.html)

Anneal의 알파 기본 프로필은 x86-64 Linux의 포인터 없는 스칼라 코드를 다룬다. 실험 프로필에서는 빌린 슬라이스와 raw pointer도 일부 다루지만 포인터 별칭 모델이 없다. README는 알파 검증 결과를 운영 환경의 안전성 보장으로 사용하지 말라고 안내한다. [Anneal 알파 안내](https://github.com/google/anneal#readme)

> 덧붙임. Claude Opus로만 만들었다는 얘기도 있어서 찾아봤다. README에는 대부분을 AI 에이전트가 생성했다고 적혀 있고, CI 스크립트와 테스트를 수정한 커밋에는 `Agent-authored-by: Gemini` 표기가 있다. Claude Opus가 핵심 검증기를 얼마나 작성했는지는 공개 자료에서 확인하기 어려웠다. [Anneal README](https://github.com/google/anneal#how-anneal-earns-your-trust) · [Gemini 작성 표기가 있는 커밋](https://github.com/google/anneal/commit/ef794b772e19b0d0d8a0efd2d7295345f6a8a524)
