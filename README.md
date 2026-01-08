# async-executor

Modern C++20 비동기 태스크 실행기

> Lock-free 자료구조, Future/Promise, 코루틴을 밑바닥부터 구현하며 동시성을 깊이 이해하는 프로젝트

## 🎯 목표

- **Lock-free Queue**: `std::atomic`과 memory ordering을 활용한 무잠금 큐
- **Future/Promise**: 비동기 결과 전달 메커니즘 직접 구현
- **Coroutine Integration**: C++20 코루틴으로 `co_await` 가능한 태스크 시스템
- **Thread Pool**: 효율적인 스레드 관리와 작업 분배

## 🗺️ 로드맵

### Phase 1: Lock-free 기반
- [ ] Lock-free MPMC Queue (Multi-Producer Multi-Consumer)
- [ ] Memory ordering 이해 (`acquire`, `release`, `seq_cst`)
- [ ] ABA 문제와 해결책

### Phase 2: Future/Promise
- [ ] 기본 Promise/Future 쌍
- [ ] 타입 소거를 통한 any-type 지원
- [ ] 예외 전파
- [ ] `then()` 체이닝

### Phase 3: Thread Pool
- [ ] Worker 스레드 관리
- [ ] Task 제출 및 실행
- [ ] Graceful shutdown

### Phase 4: Coroutine
- [ ] `promise_type` 설계
- [ ] `awaiter` 구현
- [ ] `Task<T>` 코루틴 타입
- [ ] `co_await`, `co_return` 지원

### Phase 5: 고급 기능
- [ ] `when_all`, `when_any`
- [ ] Work stealing (선택)
- [ ] 타이머/딜레이

## 📁 구조

```
async-executor/
├── include/
│   └── async/
│       ├── lockfree_queue.hpp
│       ├── future.hpp
│       ├── promise.hpp
│       ├── thread_pool.hpp
│       ├── task.hpp
│       └── executor.hpp
├── tests/
│   ├── test_queue.cpp
│   ├── test_future.cpp
│   └── test_coroutine.cpp
├── examples/
│   └── basic_usage.cpp
├── CMakeLists.txt
└── README.md
```

## 🔧 요구사항

- C++20 지원 컴파일러 (MSVC 19.29+, GCC 11+, Clang 14+)
- CMake 3.20+

## 📚 학습 포인트

| 주제 | 핵심 개념 |
|------|-----------|
| **Lock-free** | CAS, memory ordering, ABA problem |
| **Future/Promise** | Type erasure, shared state, exception propagation |
| **Coroutine** | promise_type, awaiter, symmetric transfer |
| **Concurrency** | Thread safety, cache coherence, false sharing |

## 🏗️ 빌드

```bash
cmake -B build -S .
cmake --build build
```

## 📖 참고 자료

- [C++ Concurrency in Action](https://www.manning.com/books/c-plus-plus-concurrency-in-action-second-edition)
- [cppreference - Coroutines](https://en.cppreference.com/w/cpp/language/coroutines)
- [Lewis Baker's Coroutine Theory](https://lewissbaker.github.io/)

## 라이선스

MIT License
