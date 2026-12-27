# Intel Mac용 Homebrew 버전 및 macOS 호환성 정리

> **기준일:** 2026년 12월 27일  
> **대상:** Intel 기반 Mac (x86_64)  
> **운영체제:** macOS Catalina 10.15 ~ Sequoia 15  
> **목적:** macOS별 Homebrew 버전 선정 및 구형 Intel Mac 환경 관리

---

## 1. 핵심 결론

Intel Mac에서 macOS Catalina부터 Sequoia까지 공통으로 사용할 Homebrew 버전으로 **6.0.22**를 추천한다.

다만 공식 배포 여부와 공식 지원 여부는 구분해야 한다.

- **Homebrew 6.0.22:** Homebrew 프로젝트에서 공식 배포한 버전
- **Catalina 10.15:** 현재 공식 지원 종료
- **Homebrew 7.0 이상:** Catalina 실행 지원 중단
- **Intel Mac:** Homebrew 7.0부터 Tier 3로 분류
- **패키지 설치:** Homebrew 자체 실행과 별개로 호환성 확인 필요

Homebrew 6.0.22는 Catalina에서 비공식적으로 실행할 수 있는 것으로 알려져 있지만, 모든 기능과 패키지의 정상 작동이 보장되는 것은 아니다.

---

## 2. macOS별 Homebrew 추천 버전

구형 운영체제와의 호환성을 우선할 경우 다음 버전을 후보로 사용할 수 있다.

| 번호 | macOS | 버전 | 추천 Homebrew |
|---|---|---|---|
| 1 | Catalina | 10.15 | 4.4.32 |
| 2 | Big Sur | 11 | 4.6.20 |
| 3 | Monterey | 12 | 5.0.16 |
| 4 | Ventura | 13 | 5.1.15 |
| 5 | Sonoma | 14 | 6.0.22 |
| 6 | Sequoia | 15 | 6.0.22 |

**주의:** 위 목록은 구형 OS 호환성을 고려한 추천 후보이며, 각 OS에서 공식적으로 검증된 최적 버전 목록은 아니다.

### 공통 버전 사용

여러 Intel Mac을 동일한 설치 스크립트로 관리하려면 다음 구성을 검토할 수 있다.

| macOS | 공통 Homebrew 버전 | 지원 상태 |
|---|---|---|
| Catalina 10.15 | 6.0.22 | 비공식 |
| Big Sur 11 | 6.0.22 | 비공식 |
| Monterey 12 | 6.0.22 | 비공식 |
| Ventura 13 | 6.0.22 | 비공식 |
| Sonoma 14 | 6.0.22 | 비공식 |
| Sequoia 15 | 6.0.22 | 비공식 |

공통 버전 사용은 관리 편의성을 위한 선택이며, 모든 환경에서 정상 작동한다는 의미는 아니다.

---

## 3. Catalina에서 Homebrew 6.0.22 사용

### 기본 정보

| 항목 | 내용 |
|---|---|
| 운영체제 | macOS Catalina 10.15 |
| CPU | Intel x86_64 |
| Homebrew | 6.0.22 |
| 출시일 | 2026년 9월 5일 |
| 설치 경로 | `/usr/local` |
| 공식 배포 | 해당 |
| 현재 공식 지원 | 종료 |
| 실행 가능성 | 비공식적으로 사용 가능 |

### 공식 배포 버전과 공식 지원의 차이

Homebrew 6.0.22는 Homebrew 프로젝트에서 공식적으로 배포한 버전이다.

그러나 이것이 Catalina에서 현재 공식 지원된다는 의미는 아니다.

**결론:**

- Catalina에서 사용할 구버전으로 Homebrew 6.0.22를 선택할 수 있다.
- Homebrew 7.0 이상은 Catalina에서 실행할 수 없다.
- Homebrew 6.0.22 사용 시에도 패키지별 호환성을 확인해야 한다.

---

## 4. Homebrew 7.0 이후 변경 사항

2026년 9월 13일 Homebrew 7.0.0이 출시되면서 지원 정책이 변경되었다.

| 항목 | 변경 사항 |
|---|---|
| Catalina 10.15 이하 | 실행 지원 중단 |
| Big Sur 11 이상 Intel Mac | Tier 3 |
| Intel Mac 신규 bottle | 정기 제공 중단 |
| Intel Mac 실행 지원 | 2027년 9월 종료 예정 |
| 대체 패키지 관리자 | MacPorts 권장 |

### Tier 3의 의미

Tier 3는 정상적인 사용을 보장하지 않는 환경이다.

다음과 같은 제한이 발생할 수 있다.

1. 일부 패키지 설치 실패
2. 사전 컴파일된 bottle 부족
3. 소스 코드 직접 컴파일 필요
4. 운영체제별 의존성 문제
5. 공식 유지보수 및 문제 해결 지원 제한

---

## 5. Homebrew 설치 및 관리 시 주의사항

### 5.1 개발자 도구

패키지를 소스에서 컴파일해야 하는 경우 Xcode Command Line Tools가 필요할 수 있다.

설치 명령어:

```sh
xcode-select --install
```

### 5.2 설치 경로

Intel Mac의 기본 Homebrew 설치 경로는 다음과 같다.

```sh
/usr/local
```

Homebrew 저장소의 일반적인 위치는 다음과 같다.

```sh
/usr/local/Homebrew
```

실행 파일 경로:

```sh/usr/local/bin/brew```

### 5.3 버전 확인

설치 후 다음 명령어로 버전을 확인한다.

`brew --version`

### 5.4 자동 업데이트 주의

Homebrew 6.0.22를 유지해야 한다면 자동 업데이트에 주의해야 한다.

자동 업데이트를 비활성화하는 환경 변수:

`HOMEBREW_NO_AUTO_UPDATE=1`

현재 터미널 세션에 적용하는 명령어:

`export HOMEBREW_NO_AUTO_UPDATE=1`

이 설정은 자동 업데이트를 억제하지만, 수동 `brew update` 실행이나 모든 저장소 변경을 차단하는 것은 아니다.

### 5.5 패키지 호환성

Homebrew 6.0.22를 설치했더라도 최신 패키지가 Catalina에서 실행되는 것은 아니다.

특히 다음 항목을 확인해야 한다.

- 패키지의 최소 macOS 버전
- Intel x86_64 지원 여부
- 의존성 라이브러리
- bottle 제공 여부
- 소스 컴파일 가능 여부

안정적인 구형 시스템 운영을 위해서는 Homebrew 버전뿐 아니라 패키지 정의와 의존성 버전도 함께 관리하는 것이 좋다.

---

## 6. 권장 운영 방식

### 방식 A: 모든 macOS에서 동일 버전 사용

**Homebrew 6.0.22**

장점:
- 설치 스크립트 통일
- 버전 관리 단순화
- Catalina부터 Sequoia까지 동일 버전 사용 시도 가능

단점:
- 공식 지원되지 않는 환경 존재
- 패키지별 호환성 문제
- 최신 패키지 설치 제한 가능성

### 방식 B: macOS별 개별 버전 사용

각 macOS에 맞는 구버전 Homebrew를 선정한다.

장점:
- 운영체제별 특성을 고려한 구성 가능
- 구형 패키지 환경 유지에 유리할 수 있음

단점:
- 관리해야 할 버전 증가
- 설치 스크립트 복잡화
- 개별 환경 검증 필요

### 최종 권장 사항

**여러 Intel Mac을 통합 관리하는 목적이라면 Homebrew 6.0.22를 공통 후보로 선정하는 것이 편리하다.**

단, 실제 배포 전 다음 항목을 검증해야 한다.

1. Homebrew 실행 여부
2. `brew doctor` 결과
3. 필수 패키지 설치 성공 여부
4. 의존성 충돌 여부
5. 업데이트 방지 설정
6. 재설치 및 복구 가능 여부

---

## 7. 공식 자료 및 참고 링크

### Homebrew 공식 사이트

https://brew.sh/

### Homebrew 공식 GitHub

https://github.com/Homebrew/brew

### Homebrew 6.0.22 소스 코드

https://github.com/Homebrew/brew/tree/6.0.22

### Homebrew 6.0.22 ZIP 다운로드

https://github.com/Homebrew/brew/archive/refs/tags/6.0.22.zip

### Homebrew 공식 릴리스 목록

https://github.com/Homebrew/brew/releases

### Homebrew 7.0.0 공식 발표

https://brew.sh/2026/09/13/homebrew-7.0.0/

### Homebrew 공식 지원 등급

https://docs.brew.sh/Support-Tiers

### Intel Mac용 Homebrew 6.0.22 설치 참고

https://gist.github.com/ijagjeet/72b6c0c3174af38500cd4baf28c2c02c

---

## 8. 최종 요약

| 구분 | 결론 |
|---|---|
| 대상 CPU | Intel x86_64 |
| 대상 macOS | Catalina 10.15 ~ Sequoia 15 |
| 공통 추천 Homebrew | **6.0.22** |
| Catalina에서 6.0.22 실행 | 비공식적으로 가능 |
| Catalina에서 Homebrew 7.x | 실행 불가 |
| Catalina 공식 지원 | 종료 |
| Intel Mac 최신 Homebrew | Tier 3 환경 |
| 권장 설치 경로 | `/usr/local` |
| 업데이트 관리 | 자동 업데이트 방지 권장 |
| 배포 전 검증 | 필수 |

**최종 결론:** Intel Mac에서 Catalina부터 Sequoia까지 Homebrew 환경을 통합 관리하려면 6.0.22를 공통 버전 후보로 사용할 수 있다. 다만 공식 지원과 패키지 호환성이 보장되지 않으므로 각 운영체제에서 실제 설치 테스트를 거쳐야 한다.

