# Redis를 캐시로 활용하는 성능 최적화 방안

### 목차
> <small> 1. Caching & Cache : 소개 </small>
>
> <small> 2. Caching Design Patterns </small>
>
> <small> 3. Server-side 에서의 Caching : 필요성과 발생 가능 문제 </small>
>
> <small> 4. Cache의 조건 : 왜 Redis는 Cache로서 적절한가?</small>
>
> <small> 5. Cache 대상 선정 : 무엇을 Caching 할 것인가? </small>
>
> <small> 6. 현 프로젝트 내 Caching 적용 지점 분석</small>
>
> <small> 7. 현 프로젝트 Caching 적용 및 응답시간 비교 분석</small>

<br></br>
<br></br>
<br></br>

## 1. Caching & Cache : 소개

캐시 디자인 패턴, 실제 프로젝트에의 적용과 같은 실용적인 내용을 다루기 전, 캐시의 개념과 작동 방식에 관해 간단히 짚고 넘어가보겠습니다.

<br></br>
### Caching 과 Cache
***캐싱(Caching)*** 은 어떤 요청에 대해 *미리 계산 혹은 저장한 결과를 반환하여 해당 요청에 대한 응답 속도 향상 혹은 연산 속도 향상을 기대하는 성능 최적화 기술 혹은 전략* 을 의미합니다.

즉, 캐싱은 크게 다음의 두 가지 방안을 통해 처리 효율 혹은 응답 효율을 증대시킨다고 할 수 있겠습니다.
> 1. 연산 생략으로부터 발생하는 효율 : 명령어 혹은 연산 결과를 미리 저장하고, 같은 명령어/연산 호출 시 이를 반환함으로써 연산 횟수 자체를 줄일 수 있습니다.
>
> 2. 읽기/쓰기의 시간 비용 절감으로부터 발생하는 효율 : 물리 저장 장치에서 불러와야하는 정보를 메모리에 저장해두고 이를 응답에 활용한다면 빠르게 작업 수행 가능.

그리고 이러한 전략의 수행 주체, 즉 미리 계산한 결과 혹은 데이터를 저장해두는 물리적/논리적 장치를 ***캐시(Cache)*** 라고 합니다.

캐시 역할을 수행하는 물리적 장치의 대표적인 예로는 많은 분들이 잘 알고 계시는 L1, L2 Cache 가 있습니다.

캐시로 활용되는 논리적 장치로 유명한 것들로는 _Redis_, _memcached_ 가 있습니다.

<br></br>
### Caching 과 Cache 의 효율성 평가
캐싱과 캐시의 정의만 두고 생각해보았을 때는 무조건 적용하는 쪽이 유리할 것만 같습니다.

하지만 엉뚱하게 사용해버린다면 여러가지 문제가 발생할 수 있습니다.

이 문제에 관한 고민은 나중에 다루어볼 것이므로, 우선 '캐싱/캐시를 잘 쓴다는 것이 무엇인가'에 대한 고민을 먼저 해보도록 하겠습니다.

캐싱 업계(?)에는 두 가지 유명한 용어가 있습니다. 바로 **_Cache Hit_** 과 _**Cache Miss**_ 가 있습니다.

_Cache Hit_ 은 요청에 대해 반환해줘야하는 데이터가 캐시에 존재하는 경우, _Cache Miss_ 는 없는 경우를 지칭합니다.

만약 Cache Miss 가 난 경우엔 어떻게 해야할까요? 당연히 DB에서 해당 데이터를 가져와 반환해줘야합니다.

그러므로 Cache Miss 가 발생하는 상황을 최소화해야 합니다.

이를 *Cache Hit Ratio가 높다* 고 표현합니다.

Cache Hit Ratio 는 다음과 같이 산출되기 때문입니다.

$$ Cache Hit Ratio = \frac{Number Of Cache Hit}{Number Of Cache Hit + Number Of Cache Miss} $$

바로 이 Cache Hit Ratio 가 대표적인 캐싱의 효율성 평가 척도 입니다.

쉽게 말해 '자주 쓸만한 데이터를 잘 예측하여 미리 저장해두는 것'이 효율적인 캐싱이라는 것입니다.

그렇다면 이 '자주 쓸만한 데이터'라는 것을 우리는 어떻게 알 수 있을까요?




<br></br>
### Cache Replacement Policies & Cache Locality : 캐시에 담을 정보를 정해보자!


LRU(Least Recently Used) / LFU(Least Frequently Used) / FIFO / RRC(Random Replacement )

### Cache Coherency Protocol : 캐시 일관성을 지키는 방법
Cache Coherency Protocol

<br></br>
<br></br>

## 2. Cache Design Pattern
- Cache Aside Pattern

- Read-Through Pattern

- Write-Through Pattern 

- Write-Behind Pattern
