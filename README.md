# Avocet 튜토리얼

Avocet의 `.avo` 프로그램을 실행하면서 기본 문법, 가변 값 의미론(MVS), 표준 라이브러리, `avocet` CLI를 익히는 실습 저장소입니다.

## 목차

- [시작하기](#시작하기) — 설치, 패키지 실행, 인라인 테스트
- [기본 문법](#기본-문법)
  - [기본 문법 예제 모음](#기본-문법-예제-모음) — 변수와 함수, 제어 흐름, 자료형, 오류 처리, 문자열
  - [모듈과 출력 예제](#모듈과-출력-예제)
- [패키지 모듈 공개 범위](#패키지-모듈-공개-범위) — 로컬 의존성, `exports`, `pub`
- [Avocet의 언어 특성](#avocet의-언어-특성)
  - [가변 값 의미론과 CoW](#가변-값-의미론과-cow)
  - [풀과 세대가 있는 핸들](#풀과-세대가-있는-핸들)
  - [언어 특성 심화 예제](#언어-특성-심화-예제) — 배타적 접근, 클로저, 계약, 정리 순서, 구조적 동시성, 풀 식별자
- [표준 라이브러리](#표준-라이브러리)
  - [표준 라이브러리 첫 예제](#표준-라이브러리-첫-예제)
  - [표준 라이브러리 예제 모음](#표준-라이브러리-예제-모음) — 컬렉션, 파일, JSON, 터미널, 서브프로세스, 시간, 병렬 처리
- [Avocet CLI 고급 사용법](#avocet-cli-고급-사용법)
  - [검사와 문서 생성](#검사와-문서-생성)
  - [CLI 실습 계획](#cli-실습-계획) — 워크스페이스, 빌드 타깃, 컴파일러 IR, LSP와 MCP
- [참고 자료](#참고-자료)

## 시작하기

Avocet을 설치한 뒤 저장소 루트에서 아래 명령을 실행합니다. 이 문서의 실행 예제는 Windows에서 `avocet 0.1.0`으로 확인했습니다. [Avocet 설치 가이드](https://github.com/doosik71/avocet/blob/main/docs/installation-guide.md)

```sh
avocet --version
avocet check
avocet run
avocet test
```

`avocet run`은 패키지 진입점인 `src/main.avo`를 실행해 `Hello, world!`를 출력합니다. 개별 예제는 `avocet run src/syntax/bindings_and_functions.avo`처럼 파일 경로를 넘겨 실행할 수 있습니다.

## 기본 문법

`pub fn main()`에서 실행을 시작합니다. `let`은 기본적으로 불변이며, 값을 갱신할 바인딩은 `let mut`로 선언합니다. 지역 변수의 타입은 추론되며, 함수를 선언할 때 매개변수 타입과 값을 반환하는 함수의 반환 타입을 명시합니다. [Avocet 문법과 타입 요약](docs/spec.md#2-syntax--type-cheatsheet)

### 기본 문법 예제 모음

저장소 루트에서 `avocet run src/syntax/<파일명>.avo` 형식으로 실행합니다.

| 예제 | 실습 내용 |
| --- | --- |
| [bindings_and_functions.avo](src/syntax/bindings_and_functions.avo) | `let`, `let mut`, `const`로 값을 선언합니다. 정수를 `f64`로 변환한 뒤 나눠 소수 부분이 있는 평균을 구합니다. |
| [control_flow.avo](src/syntax/control_flow.avo) | `for`와 `if`로 조건을 충족한 값을 세고, `if` 표현식으로 메시지를 선택한 뒤 `while`로 카운트다운을 실행합니다. |
| [collections.avo](src/syntax/collections.avo) | 튜플을 구조 분해하고, 리스트에 항목을 추가하고, 맵의 값을 수정합니다. |
| [records_and_enums.avo](src/syntax/records_and_enums.avo) | 제네릭 구조체에 측정값을 저장하고, 값이 포함된 열거형의 모든 변형을 `match`로 처리합니다. |
| [option_and_result.avo](src/syntax/option_and_result.avo) | `T?`의 값이 없으면 `??`로 기본 포트를 선택합니다. 잘못된 입력은 `Result<T, E>`로 표현하고 `?`로 호출자에게 전달합니다. |
| [string_literals.avo](src/syntax/string_literals.avo) | 문자열 연결, 숫자 보간과 소수 자릿수 지정, 중괄호 출력, 여러 줄 문자열을 실습합니다. |

### 모듈과 출력 예제

| 예제 | 실습 내용 |
| --- | --- |
| [src/main.avo](src/main.avo) | 간단한 Hello World 예제. |

## 패키지 모듈 공개 범위

[checkout의 Avocet.toml](src/packages/checkout/Avocet.toml)은 `pricing`을 로컬 경로 의존성으로 선언합니다. [pricing의 Avocet.toml](src/packages/pricing/Avocet.toml)에 있는 `exports = ["cart.totals"]`는 다른 패키지에서 가져올 수 있는 하위 모듈 경로를 지정합니다. [패키지 모듈과 공개 범위 명세](docs/spec.md#package-modules-and-exports)

| 모듈 | 공개 범위 |
| --- | --- |
| [pricing](src/packages/pricing/src/lib.avo) | 패키지 진입 모듈입니다. `use pricing`으로 가져와 공개 함수 `currency()`를 호출합니다. |
| [pricing.cart.totals](src/packages/pricing/src/cart/totals.avo) | `exports`에 등록된 모듈입니다. `pub`이 붙은 `total_with_tax()`를 외부에서 호출할 수 있습니다. |
| [pricing.internal](src/packages/pricing/src/internal.avo) | `pricing` 내부에서 사용하는 모듈입니다. `tax_percent()`에 `pub`이 붙어 있어도 이 모듈은 패키지 외부에 공개되지 않습니다. |

저장소 루트에서 소비자 패키지의 매니페스트를 지정해 실행합니다.

```sh
avocet run --manifest-path src/packages/checkout/Avocet.toml
```

`Total: 2750 cents (USD)`가 출력됩니다.

공개 범위를 확인하려면 [checkout의 main.avo](src/packages/checkout/src/main.avo)에서 `use pricing.internal`과 `println(totals.tax(2500))` 중 한 줄씩 주석을 해제하고 아래 명령을 실행합니다. 첫 줄은 모듈이 `exports`에 없으므로 오류가 나고, 둘째 줄은 공개 모듈 안의 `tax()`에 `pub`이 없으므로 오류가 납니다. 각 검사 뒤에 주석을 되돌리면 실행 예제를 다시 사용할 수 있습니다.

```sh
avocet check --manifest-path src/packages/checkout/Avocet.toml
```

## Avocet의 언어 특성

### 가변 값 의미론과 CoW

대입 직후 두 바인딩은 내부 데이터를 공유할 수 있습니다. 하나를 갱신할 때 공유 중인 컨테이너를 복사하므로 각 바인딩의 값은 독립적으로 유지됩니다. 이 동작을 쓰기 시 복사(copy-on-write, CoW)라고 합니다. [메모리 모델과 별칭 규칙](docs/spec.md#3-memory-model--aliasing-rules-mvs--perceus)

| 예제 | 관찰할 동작 |
| --- | --- |
| [src/cow_list.avo](src/cow_list.avo) | 복사한 리스트에 `40`을 추가합니다. 원본의 길이는 3, 마지막 값은 30이고 수정본의 길이는 4, 마지막 값은 40입니다. |
| [src/cow_nested.avo](src/cow_nested.avo) | 복사한 구조체의 리스트 필드에 값을 추가합니다. 원본과 수정본의 리스트 길이는 각각 2와 3입니다. |
| [src/cow_tuple.avo](src/cow_tuple.avo) | 복사한 튜플의 리스트와 문자열을 갱신합니다. 원본의 길이와 라벨은 `2`, `before`로 유지됩니다. |

### 풀과 세대가 있는 핸들

`std.arena`의 `Pool<T>`는 값을 재사용 가능한 슬롯에 저장합니다. 삽입할 때 받은 `Id<T>`로 값을 조회하고, 슬롯을 재사용할 때는 세대 번호로 이전 핸들을 구분합니다. [표준 라이브러리 명세의 `Pool<T>`와 `Id<T>`](docs/spec.md#core-library-stdcore-stdcollections-stdarena-stdfs-stdpath-stdtime-stdenv-stdio-stdprocess)

| 예제 | 관찰할 동작 |
| --- | --- |
| [src/pool_basics.avo](src/pool_basics.avo) | 값을 삽입하고 삭제합니다. 삭제한 핸들에 대해 `contains`가 `false`를 반환합니다. |
| [src/pool_generations.avo](src/pool_generations.avo) | 같은 슬롯에 새 값을 넣으면 세대 번호가 바뀝니다. 이전 핸들로 조회하면 `none`이 반환됩니다. |
| [src/pool_cow.avo](src/pool_cow.avo) | 복사하기 전에 받은 핸들로 양쪽 풀을 조회합니다. 복사본만 갱신한 뒤 각 풀에서 서로 다른 값이 나옵니다. |
| [src/pool_graph.avo](src/pool_graph.avo) | 노드가 서로의 `Id<Node>`를 보관하는 구조로 순환 그래프를 표현합니다. |

### 언어 특성 심화 예제

심화 예제는 `src/features`에 있습니다. 저장소 루트에서 `avocet run src/features/closure_snapshot.avo`처럼 실행합니다.

| 예제 | 관찰할 동작 |
| --- | --- |
| [mutable_access.avo](src/features/mutable_access.avo) | 두 리스트의 첫 항목을 `mut` 매개변수로 교환합니다. 복사 전 리스트의 첫 값은 10으로 유지되고 수정한 두 리스트의 첫 값은 각각 30과 10이 됩니다. |
| [closure_snapshot.avo](src/features/closure_snapshot.avo) | 함수가 반환한 클로저는 생성 시점의 리스트를 캡처합니다. 리스트를 수정한 뒤 새로 만든 클로저와 비교하면 첫 값과 항목 수가 각각 `10, 2`와 `99, 3`으로 출력됩니다. |
| [contracts.avo](src/features/contracts.avo) | `requires`로 예약 수량을 제한하고, `ensures`에서 `old`와 `result`로 재고 변화를 검사합니다. `invariant`는 재고를 0 이상으로 유지하며, 인라인 테스트는 전량 예약으로 재고가 0이 되는 경계를 검증합니다. |
| [defer_paths.avo](src/features/defer_paths.avo) | 성공 경로와 `?`로 오류를 반환하는 경로에서 정리 순서를 비교합니다. 양쪽 모두 마지막에 등록한 `close reader`가 `release buffer`보다 먼저 실행됩니다. |
| [structured_tasks.avo](src/features/structured_tasks.avo) | `task.scope` 안에서 두 작업의 결과를 `await`로 받고 감시 작업에 취소를 요청합니다. 감시 작업의 정리 메시지 뒤에 합계 `42`가 출력됩니다. |
| [pool_identity.avo](src/features/pool_identity.avo) | 독립 풀은 다른 풀의 ID를 거부합니다. 풀을 복사한 뒤 양쪽에서 같은 슬롯과 세대의 ID를 발급하면 두 ID가 같아도 각 풀에서 다른 값을 가리킬 수 있습니다. |

배타적 접근 오류를 재현하려면 `mutable_access.avo`의 `swap_first(draft, draft)` 호출에서 주석을 해제하고 `avocet check src/features/mutable_access.avo`를 실행합니다. 컴파일러가 같은 바인딩을 두 `mut` 매개변수에 넘기는 호출을 `E2041`로 거부합니다. 검사 뒤 주석을 되돌립니다.

계약 예제의 경계값 테스트는 `avocet test src/features/contracts.avo`로 실행합니다. C·Python FFI의 값 수명과 자원 정리 실습은 추가할 예정입니다.

## 표준 라이브러리

### 표준 라이브러리 첫 예제

아래 코드를 `path_demo.avo`로 저장하고 `avocet run path_demo.avo`로 실행하면 `data/scores.json`이 출력됩니다. `path.join`은 경로 문자열을 조합합니다.

```avocet
use std.path

pub fn main() {
    let file = path.join("data", "scores.json")
    println(file)
}
```

풀을 사용하는 실습은 [풀과 세대가 있는 핸들](#풀과-세대가-있는-핸들)에서 시작할 수 있습니다. 설치된 CLI의 표준 라이브러리 API 문서는 `avocet doc --stdlib`로 생성합니다.

### 표준 라이브러리 예제 모음

저장소 루트에서 `avocet run src/stdlib/collections.avo`처럼 각 예제의 파일 경로를 지정해 실행합니다.

| 예제 | 실습 내용 |
| --- | --- |
| [collections.avo](src/stdlib/collections.avo) | 쉼표로 구분된 점수에서 숫자만 골라내고 `map`, `filter`, `fold`로 합격 점수를 집계합니다. |
| [files_and_paths.avo](src/stdlib/files_and_paths.avo) | `std.path`로 임시 파일 경로를 만들고 `std.fs`로 텍스트와 바이트를 읽고 씁니다. `write_new`의 덮어쓰기 방지 동작을 확인한 뒤 파일을 삭제합니다. |
| [json_config.avo](src/stdlib/json_config.avo) | `std.json`으로 설정을 구조체로 변환하고 JSON으로 다시 인코딩합니다. 필드 타입이 틀리면 오류의 줄과 열을 출력합니다. |
| [terminal_io.avo](src/stdlib/terminal_io.avo) | `std.io`로 표준 입력의 한 줄을 읽습니다. 출력에 붙일 이름은 명령행 인자, `AVOCET_TUTORIAL_LABEL` 환경 변수, 기본값 순으로 선택합니다. |
| [subprocess.avo](src/stdlib/subprocess.avo) | `std.process`로 PATH에 있는 `avocet --version`을 실행하고 종료 상태와 캡처한 바이트 수를 출력합니다. 실행 시간과 스트림별 출력 크기에 제한을 둡니다. |
| [url_and_mime.avo](src/stdlib/url_and_mime.avo) | `std.url`로 URL을 파싱하고 확장자에 해당하는 MIME 타입을 `std.mime`으로 조회합니다. `std.time`으로 걸린 시간을 측정합니다. |
| [data_parallel.avo](src/stdlib/data_parallel.avo) | `std.par.zip_map`에 순수 클로저를 전달해 단가와 수량을 곱하고, 항목별 금액을 합산합니다. |

터미널 예제는 파이프로 입력과 출력 이름을 함께 전달할 수 있습니다.

```sh
echo hello | avocet run src/stdlib/terminal_io.avo -- Greeting
```

표준 라이브러리 고급 실습으로는 `std.par`의 CPU SIMD와 GPU 실행 조건 비교를 추가할 예정입니다.

## Avocet CLI 고급 사용법

### 검사와 문서 생성

| 실행 명령 | 용도 |
| --- | --- |
| `avocet check --dump-mir src/cow_list.avo` | 타입과 MVS 검사를 통과한 예제의 중간 표현(MIR)을 출력합니다. |
| `avocet check --error-format ai-json src/cow_list.avo` | 도구에서 처리할 수 있는 JSON 형식으로 검사 결과를 받습니다. |
| `avocet test src/features/contracts.avo --filter reservation` | 계약 예제에서 이름에 `reservation`이 포함된 테스트를 실행합니다. |
| `avocet fmt --check src/syntax` | 기본 문법 예제의 표준 서식 준수 여부를 검사합니다. |
| `avocet pkg tree` | 현재 패키지의 의존성 트리를 출력합니다. |
| `avocet pkg lock --check` | `Avocet.lock`이 현재 패키지 상태와 일치하는지 검사합니다. |
| `avocet doc --stdlib -o target/doc/stdlib` | 표준 라이브러리의 HTML 문서와 `llms.txt` 색인을 생성합니다. |

`avocet pkg lock --check`에서 락 파일이 오래되었다고 나오면 `avocet pkg lock`으로 갱신한 뒤 다시 검사합니다.

### CLI 실습 계획

추가 예정

| 주제 | 실습 내용 |
| --- | --- |
| 의존성과 워크스페이스 | `pkg init`과 `pkg add`로 로컬·Git·레지스트리 의존성을 구성하고, `--manifest-path`와 `-p`로 매니페스트와 대상 패키지를 지정합니다. |
| 네이티브 빌드와 실행 | 기본 빌드와 `build --release`를 비교하고, `-o`와 `--emit-obj`로 산출물을 지정합니다. 실행 인자는 `run --` 뒤에 전달합니다. |
| WebAssembly와 WASI | `build --target wasm32-wasip2`로 컴포넌트를 빌드하고, `--emit-wit`로 인터페이스를 내보낸 뒤 호스트에서 실행합니다. |
| 컴파일러 IR과 GPU | `build --emit-llvm-ir`와 MLIR 기능을 켜서 빌드한 CLI의 `emit-mlir`로 중간 표현을 확인합니다. `--fat`과 `--strict-gpu`로 GPU 실행 실패 시의 동작을 비교합니다. |
| C 라이브러리 링크 | `-I`, `-L`, `-l`로 C 헤더와 라이브러리의 검색 경로 및 링크 대상을 지정합니다. |
| CI, 에디터, 에이전트 연동 | 서식·락 파일·테스트 검사를 CI에 넣고, `avocet lsp`와 `avocet mcp`를 연결해 진단을 확인합니다. |

## 참고 자료

- 이 저장소에서 사용하는 문법과 기능은 [Avocet 압축 명세](docs/spec.md)에서 확인할 수 있습니다.
- 설치된 버전의 명세와 명령별 옵션은 `avocet spec`, `avocet --help`, `avocet build --help`에서 확인할 수 있습니다.
- 컴파일러 소스와 타깃별 지원 범위는 [Avocet 프로젝트](https://github.com/doosik71/avocet)에서 확인할 수 있습니다.
