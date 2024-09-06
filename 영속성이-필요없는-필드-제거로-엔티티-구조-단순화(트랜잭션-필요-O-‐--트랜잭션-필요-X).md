# 배경
- 기존에는 클라이언트에 보내줘야 하는 데이터를 모두 Redis에 저장했습니다.
- 따라서, 재고 수량과 상품의 상태(예 : 품절)등을 모두 저장했습니다.
- 그래서, 주문 성공으로 재고 차감 상황에서 데이터 일관성 때문에 다음과 같이 트랜잭션이 필요했습니다. (draw.io : Redis 저장 구조 및 트랜잭션 필요한 상황 로직도)
```java
1. 트랜잭션 시작
2. Redis 에서 재고 차감
3. 재고 유효성 검사
4. 재고 상태에 따라 Redis의 상품 상태 값 변경
5. 트랜잭션 종료
````
- 그런데, 이런 트랜잭션의 경우, ~ 문제점이 있어서, 개선시키고 싶었습니다.

# 개선 과정
## 1. 도메인 분석
```bash
특징 1. 품절 등을 표시해 줘야하는 상황이라, 상품의 상태는 클라이언트에서 보여져야 하는 값입니다.
특징 2. 상품의 상태값은 상품의 재고값에 따라 결정됩니다. 
특징 3. 상품의 상태값은 영속성이 필수가 아니다.
```

## 2. 개선 방안
- 클라이언트에서 상품의 상태값을 표시할 수 있게 하되, DB에 저장하지 말자.

## 3. 다양한 해결 방법 모색 : 방법1. 클라이언트에서 재고 수에 따른 상품의 상태 값 표시 vs 방법2. 서버에서 DB에 저장하지 않지만, 상품의 상태 값까지 계산해서 던져주기



## 4. 최종 해결책 선택
### (1) 방법 2를 선택한 이유
- 지금 상태를 판단하는 로직이 프론트로 노출되어도 되는 정보들이지만, 추후에 확장되어서 프론트에서 노출되어서 안되는 로직(예 : 영업비밀 로직)이 있을 수 있다고 생각했습니다.
- 따라서, 서버에서 상품의 상태 값을 계산하여 클라이언트에게 주기로 했습니다.
- 다만, 상품 조회 API의 

##  (2) 추가 보완점 개선 : DealProductSummaryForUI 클래스 추가
- 프론트에서 필요한 정보이니, 클라이언트에서 내려줄 때만 필요하다고 생각해서, `DealProductStatus` 가진 `DealProductSummaryForUI` 추가했습니다.

- DealProductStatus 필드를 DealProductSummaryResponse에서만 관리하도록 수정하기 위해 다음 작업을 했습니다.
1. `TimeDealProductEntity`와 `DealProductSummary`의 `DealProductStatus` 필드 삭제
2. `DealProductStatus` 가진 `DealProductSummaryForUI` 추가 

1. 프론트에서 보여줘야하는 정보지만, DB에 저장할 필요가 없는 필드라고 판단해서, `TimeDealProductEntity`와 `DealProductSummary`의 `DealProductStatus` 필드 삭제했습니다.  
2. 프론트에서 필요한 정보이니, 클라이언트에서 내려줄 때만 필요하다고 생각해서, `DealProductStatus` 가진 `DealProductSummaryForUI` 추가했습니다.



# 최종 결과물 (draw.io로 그린 최종 로직)


1. 프론트에서 보여줘야하는 정보지만, DB에 저장할 필요가 없는 필드라고 판단해서, `TimeDealProductEntity`와 `DealProductSummary`의 `DealProductStatus` 필드 삭제했습니다.  



# 성과
1. 불필요한 DB 필드(DealProductStatus)를 제거함으로써 시스템을 간소화했습니다.
2. Redis에서 상품 상태를 갱신할 필요가 없어져 트랜잭션 복잡성이 감소했습니다.
3. 서버에서 로직을 관리하여 추후 변경 가능성을 고려하면서도 민감한 정보 노출을 방지했습니다.



