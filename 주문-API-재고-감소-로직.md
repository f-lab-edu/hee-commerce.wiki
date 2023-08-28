# 주문 API
## 상품과 재고 통합형 vs 상품과 재고 분리형


## 재고 감소 로직 (V1) : 결제 요청 후 재고 감소
![스크린샷 2023-08-28 오후 1 59 20](https://github.com/f-lab-edu/hee-commerce/assets/60481383/7e44e41a-dd8f-4896-8938-44cb7e7b1b49)
- 재고 조회 후 재고 감소 하는 로직은 동시성 이슈가 발생할 것 같아서, 재고 감소 후 재고 검증한 후 검증 실패시 rollback해주는 로직을 생각했습니다.
- 이 버전에서는 크게 2가지 문제가 있었습니다.

### v1의 문제점 1
- 결제 요청 `후`에 재고 검증 후 실제 주문 수량이 결정되어, 결제 했을 때의 수량과 실제 주문 수량이 달라지는 문제가 있었습니다.
### v1의 문제점 1의 해결방법
- 그래서, 결제 요청 `전`에 재고 검증 후 실제 주문 수량을 결정하는 로직으로 변경했습니다.

### v1의 문제점 2
- 재고 감소와 재고 검증 로직을 묶어서 처리해야 했습니다.
```java
// 재고 감소
int inventoryAfterDecrease = inventoryCommandRepository.decreaseByAmount(dealProductUuid, orderQuantity); // 1번째 명령어

int inventoryBeforeDecrease = orderQuantity + inventoryAfterDecrease;

// 재고 검증
if (inventoryBeforeDecrease > 0 && inventoryBeforeDecrease < orderQuantity && outOfStockHandlingOption == OutOfStockHandlingOption.PARTIAL_ORDER) {
    inventoryCommandRepository.set(dealProductUuid, 0); // 2번째 명령어 : 재고 0으로 
}
```
- 왜냐하면, ~ 때문이다.
- 이에 `트랜잭션`을 사용했는데, 트랜잭션을 사용할 경우 제가 의도한 대로 동작하지 않았습니다.
- 왜냐하면, 1번째 명령어 실행 결과에 따라 2번쨰 명령어 실행 여부가 결정되어야 하는데, Redis의 트랜잭션은 1번째 명령어와 2번째 명령어를 queue에 담겨 배치 처리되기 때문에, 제가 의도한 대로 1번째 명령어 실행 결과에 따라 2번째 명령어 실행 여부가 결정을 할 수 없습니다.

### v1의 문제점 2의 해결방법
- 그래서, 여러 명령어를 원자성 있게 처리하는 동시에 명령어들이 배치처리가 아닌 개별 처리 될 수 있는 `분산락`을 사용했습니다.



## 재고 감소 로직 (V2) : 결제 요청 전 재고 감소
![스크린샷 2023-08-28 오후 2 20 04](https://github.com/f-lab-edu/hee-commerce/assets/60481383/347077b5-5b5c-4a4b-96e9-02a19fe70bbd)


<img width="982" alt="스크린샷 2023-08-28 오전 12 28 23" src="https://github.com/f-lab-edu/hee-commerce/assets/60481383/0d52c87a-558c-4693-880a-5dd9c65228ba">


