# Redis를 캐시로 활용하는 성능 최적화 방안

### 목차
> <small> 1. Caching 이란? </small>
>
> <small> 2. Caching Design Patterns </small>
>
> <small> 3. Cache의 조건 : 왜 Redis는 Cache로서 적절한가?</small>
>
> <small> 4. Cache 대상 선정 : 무엇을 Caching 할 것인가? </small>
>
> <small>4. 현 프로젝트 내 Caching 적용 지점 분석</small>
>
> <small>5. 현 프로젝트 Caching 적용 및 응답시간 비교 분석</small>


## 1. Caching이란?

캐시 디자인 패턴, 실제 프로젝트에의 적용과 같은 실용적인 내용을 다루기 전, 캐시의 개념과 작동 방식에 관한 간략한 노트를 남겨두려 합니다.

***캐싱(Caching)*** 은 *미리 계산 혹은 저장한 결과를 반환하여 처리 속도 향상을 기대하는 전략* 을 의미합니다.

그리고 이러한 전략의 수행 주체, 즉 미리 계산한 결과 혹은 데이터를 저장해두는 물리적/논리적 장치를 ***캐시(Cache)*** 라고 합니다.

캐시 역할을 하는 하드웨어로 가장 유명한 것이 바로 L1 Cache 와 L2 Cache 입니다.

하드웨어 캐시는 CPU

CPu

Cache Hit / Cache Miss

LRU(Least Recently Used) / LFU(Least Frequently Used) / FIFO / RRC(Random Replacement )

Cache Coherency Protocol

## 2. Cache Design Pattern
- Cache Aside Pattern

- Read-Through Pattern

- Write-Through Pattern 

- Write-Behind Pattern
