# DB Indexing을 활용한 DB Performance 최적화

> 목차
>
> I. 현행 서비스 내 최적화 필요 Query 특정
>
> II. Table 별 Indexing 적용 대상 및 적용 계획 확정
>
> III. Indexing 적용 전/후 비교를 위한 실험 환경 설정
>
> IV. 비교 실험 결과


## I. DB Indexing 을 통한 최적화가 필요한 테이블 및 컬럼 추리기

1. 현재 서비스에 사용되는 쿼리 중 다중 조건 검색을 수반하는 쿼리 List up
    1. 특정 공연 일정의 예약 가능 좌석 목록 조회

```sql
SELECT s FROM SeatJpaEntity s 
	WHERE s.concertScheduleId = :concertScheduleId 
		AND s.status = 'AVAILABLE'
```

b. *특정 공연 일정의 이미 선점된 좌석 목록 조회*

```sql
SELECT COUNT(s) FROM SeatJpaEntity s 
	WHERE s.concertScheduleId = :concertScheduleId 
		AND s.status = 'UNAVAILABLE'
```

c. *특정 사용자의 특정 공연 일정 예약 조회*

```sql
SELECT r FROM ReservationJpaEntity r 
	WHERE r.concertScheduleId = :concertScheduleId 
		AND r.userId = :userId
```

d. *만료 대상 가예약 목록 조회*

```sql
SELECT r FROM ReservationJpaEntity r 
	WHERE r.status = 'BOOKED' 
		AND r.expiredAt < CURRENT_TIMESTAMP
```

e. *현재 예약 진행 중인 공연 일정 목록 조회*

```sql
select cs from ConcertScheduleJpaEntity cs 
	where cs.reservationStartAt <= :presentDateTime 
		AND cs.reservationEndAt >= :presentDateTime
```

f. *예약 가능 공연 일정 목록 조회.*

```sql
select cs from ConcertScheduleJpaEntity cs 
    where cs.reservationStartAt <= :presentDateTime
			AND cs.reservationEndAt >= :presentDateTime
			AND cs.availability = 'AVAILABLE'
```

## II. Table 별 Indexing 적용 대상 및 계획 수립

1. `concertschedule` 
    1. **쿼리 분석**
    - 현재 서비스에서 발생하는 `concertschedule` 테이블 대상 조회 쿼리에는 
    반드시 “*공연 예매 시작 일자*”, “*공연 예매 종료 일자*” 기준 Filter 가 요구된다.
    - 해당 컬럼들에 대한 인덱스가 존재하지 않을 경우, 다음과 같은 형태의 조회가 실행될 것으로 예상된다.
        - 모든 Row 를 순차적으로 탐색하며 필드 비교를 수행.
    
     **b. 인덱싱 전략 타당성 평가** 
    
    - 만약 인덱스가 존재한다면, 해당 인덱스를 근거로 효율적인 Filter 가 가능해질 것으로 예상
        - ex. `reservation_start_at`, `reservation_end_at` 인덱싱할 경우
            - 각각 별도로 인덱싱
                - 각 인덱스에 맞는 row 들을 추린 후, 조건 두 가지를 모두 만족하는 row를 최종 결과로 반환. ⇒ 교집합 연산 알고리즘과 유사.
                - 위의 방식은 MySQL 의 **`Index Merge Intersection Access Algorithm` 방식일 경우.**
            - 복합 키로 인덱싱
                - `reservation_start_at` 조건에 부합하는 row filter.
                - 해당 row 대상 다시 한 번 `reservation_end_at` 인덱스 통해 효율적인 filter.
        - 별도의 교집합 연산으로 인한 오버헤드(연산 자체의 오버헤드 + 양쪽 row 집합 재탐색 비용) 을 고려했을 때 **복합 키로 인덱싱하는 전략** 이 유효할 것으로 판단.
            - 두 가지 키를 복합 키로 활용하는 것을 생각할 경우 ‘일정’ 이라는 데이터의 특성과 
            비즈니스 유즈케이스(하루에 100만 건의 공연 예매가 동시에 이루어지는 현실 상황을 생각하기 어려움) 을 고려했을 때
             `PK` 다음으로 높은 Cardinality 를 가질 것으로 사료됨.
    - `status` 의 경우 이미 앞의 두 필드의 값을 통해 filter 된 결과에 대해서만 비교가 이루어짐과 동시에 해당 필드의 낮은 Cardinality를 고려 ⇒ 인덱싱 하지 않는 쪽이 경제적일 것이라고 판단
    
    **c. 결론**
    
    - `reservation_start_at` 과 `reservation_end_at` 을 복합 키로 구성한 인덱싱 적용

start_at, end_at, status

start_at : 2025-01-10 - 30개의 unique한 데이터가 있다.

```sql
select cs from ConcertScheduleJpaEntity cs 
	where cs.reservationStartAt in( 2025-01-10, 11, 12, 13...)
		AND cs.reservationEndAt >= :presentDateTime
```

1. `seat`
    1. **쿼리 분석**
        - 현재 서비스에서 사용하는 `seat` 테이블 대상 조회 쿼리는 `user_id`, `concert_schedule_id`, `status` 세 가지 컬럼 대상 조건문 검색을 수반한다.
        - 이 중 비즈니스 정책을 고려한다면, `concert_schedule_id` 를 기준으로 filter 할 경우 row의 수는 비즈니스 정책 상 설정한 “공연 일정 당 할당 최대 좌석 수”가 된다. (현행 50개)
        - 이에 더해 한 공연에 대해 하나의 유저 당 하나의 좌석만 예매가 가능함을 고려한다면, `concert_schedule_id` 와 `user_id` 를 복합 키로 구성할 경우 PK 인 `seat_id` 와 동일한 카디널리티를 갖게 됨.
        - 하지만 이 경우 고려할 사항이 존재!
            - `user_id` 는 UUID version 4 로 생성된 16바이트 길이의 문자열
            - 따라서 이를 인덱싱 하는 비용 보다 `concert_schedule_id` 인덱싱을 통해 filter 한 50개의 row 에 대해 SCAN 을 수행하는 비용이 더 저렴할 것으로 생각.
            - 또한 50 row 에 대한 조회 쿼리 수행 속도는 아주 빠르므로 추가적인 최적화 조치가 불필요할 것으로 예상.
    2. **결론**
        - `concert_schedule_id` 컬럼 기준 DB Indexing 수행.
2. `reservation`
    - `status` 기준 검색 case 와 `concert_schedule_id` & `user_id` 기준 검색 case 가 명확하게 분리.
    - 무엇을 인덱싱을 하면 좋을지 판단이 잘 서지 않는다…

status, expiredAt

userId, concerScheduleId

## III. Indexing 적용 전/후 성능 비교를 위한 실험 계획(?) 세우기

1. *실험 환경 설정*
    - 조회 쿼리 성능 조회를 위해 Mock Data 생성 후 일괄 삽입하기.
2. *실험 시행*
    - 생성된 Mock data 에 대해,
3. *성능 비교 지표 선정*
- 'EXPLAIN' 키워드를 통해 쿼리 실행의 논리적 시간 복잡도 계산 및 평가
- 실제 쿼리 실행 속도를 바탕으로 한 정량 지표 평가

### IV. 비교 실험 결과 : `concertschedule` 대상 실험

1. 수행 쿼리

```sql
SELECT * FROM mydatabase.concertschedule 
	WHERE current_timestamp() >= mydatabase.concertschedule.reservation_start_at
	 AND current_timestamp() < concertschedule.reservation_end_at;
```

1. 첫 번째 실험 : 데이터 10,000 개
    1. 10회 실행 결과 without Index : 14ms ~ 11ms
    2. 10회 실행 결과 /w Index : 10ms ~ 68ms => 유의미한 차이가 없어보임.
    3. `BETWEEN DATE AND DATE` 보단 빨랐지만 소수점 아래 세번 째 자리 단위에서의 차이이므로 유의미해 보이지 않는다.
2. 두 번째 실험 : 데이터 100,000개
    1. 10회 실행 결과 without Index : 11ms sec
        - `EXPLAIN ANALYZE` 실행 결과
            
            ```sql
            -> Filter: 
             ((<cache>(now()) >= mydatabase.concertschedule.reservation_start_at)
               and (<cache>(now()) < mydatabase.concertschedule.reservation_end_at))
               (cost=1342 rows=10610) (actual time=0.0488..32.2 rows=7357 loops=1)
               
            -> Table scan on concertschedule  
            (cost=1342 rows=95512) (actual time=0.0415..27.1 rows=100000 loops=1)
            ```
            
    2. 10회 실행 결과 /w Index : 14ms
        - `EXPLAIN ANALYZE` 실행 결과
            
            ```sql
            -> Index range scan
            	  on concertschedule using reservation_period 
            		over (NULL < reservation_start_at <= '2025-02-10 13:19:23.000000')
            		, with index condition: ((<cache>(now()) >= mydatabase.concertschedule.reservation_start_at) 
            														and (<cache>(now()) < mydatabase.concertschedule.reservation_end_at))
              (cost=7381 rows=19254) (actual time=0.277..17.2 rows=7357 loops=1)
            
            ```
            

## IV. 멘토링 질문 사항

1. 인덱스 적용 전/후 실행 속도의 차이가 비일관적입니다. 다음의 지표를 통해 비교하였습니다.
    - 단순 쿼리 실행 속도
    - `EXPLAIN ANALYZE` 이용 측정
    
    위의 문제에 대한 다음과 같은 나름의 가설을 세워보았습니다.
    
    <aside>
    💡
    
    ```
    - 설정 : 100,000 개의 mock data
    - 가설 : 인덱스가 없다면 String 형태로 표현되는 datatime 필드 값을 두 번 비교 및 Filter 하기 때문에 느릴 것이다.
    - 결과 : 0.0067 sec... 가설 기각. => 6.7ms
    - 가설 기각 원인에 대한 추론
     - 실험 환경 원인 : MySQL 서버가 결국 내 컴퓨터의 로컬 자원에 근거하여 동작하고 있기 때문에 실제로는 SSD I/O 발생 -> 아주 빠를 것. (HDD 기반의 I/O => 1/100)
     - 모수 데이터 크기 원인 : MySQL Optimizer 및 설계자들이 바라보고 자신들의 프로덕트가 활용되길 기대하는 환경에 비해 턱없이 모자란 100,000 개의 데이터.
    - 생각해보아야 할 것.
      - 정말로 이 쿼리는 논리적으로 느린가?
      - 다른 변인이 있는 걸까? : 인덱스 시행 컬럼의 값 분포의 무작위성이 적어 실제 카디널리티가 낮다 등,,,
      
    
    ```
    
    </aside>
    
2. `reservation` 테이블의 Indexing 적용 방안에 대한 고민
- 서비스에서 해당 테이블 대상 시행 쿼리
    - *특정 사용자의 특정 공연 일정 예약 조회*
    
    ```sql
    SELECT r FROM ReservationJpaEntity r 
    	WHERE r.concertScheduleId = :concertScheduleId 
    		AND r.userId = :userId
    ```
    
    - *만료 대상 가예약 목록 조회*
    
    ```sql
    SELECT r FROM ReservationJpaEntity r 
    	WHERE r.status = 'BOOKED' 
    		AND r.expiredAt < CURRENT_TIMESTAMP
    ```
    
- 위와 같이 `status` 기준 검색 case 와 `concert_schedule_id` & `user_id` 기준 검색 case 가 명확하게 분리되어 있습니다.
- 이 경우 코치님이라면 어떤 기준으로 인덱싱을 하실지 궁금합니다.