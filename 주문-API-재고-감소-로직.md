# 주문 API
## 상품과 재고 통합형 vs 상품과 재고 분리형


## 재고 감소 로직 (V1) : 결제 요청 `후` 재고 감소 + 트랜잭션
![스크린샷 2023-08-28 오후 6 27 28](https://github.com/f-lab-edu/hee-commerce/assets/60481383/f3be4a53-a927-4097-b649-ec47f09c4bb8)
- 재고 조회 후 재고 감소 하는 로직은 동시성 이슈가 발생할 것 같아서, 재고 감소 후 재고 검증한 후 검증 실패시 rollback해주는 로직을 생각했습니다.
- 이 버전에서는 크게 2가지 문제가 있었습니다.

### v1의 문제점 1
- 재고 상태에 따라 부분 주문할 경우, 결제 했을 때의 수량과 실제 주문 수량이 달라질 수 있는 문제가 발생할 수도 있었습니다.

### v1의 문제점 1의 원인
- 왜냐하면, 결제 요청 `후`에 재고 검증 후 실제 주문 수량이 결정되는 상황이었기 때문입니다.

### v1의 문제점 1의 해결방법
- 그래서, 결제 요청 `전`에 재고 검증 후 실제 주문 수량을 결정하는 로직으로 변경했습니다.

### v1의 문제점 2
- 재고 감소가 이루어진 후의 재고 상태를 기반으로 재고 검증을 하려고 했으나, 재고 감소가 이루진 후의 재고 상태가 계속 Null이 발생하여 제가 의도한 대로 로직이 동작하지 않았습니다.
```java

        redisTemplate.execute(new SessionCallback<List<Object>>() {
            @Override
            public List<Object> execute(RedisOperations operations) throws DataAccessException {
                try {
                    operations.multi();

                    // 재고 감소 : 1번째 명령어
                    inventoryAfterDecrease[0] = inventoryCommandRepository.decreaseByAmount(dealProductUuid, orderQuantity); // Null

                    int inventoryBeforeDecrease = orderQuantity + inventoryAfterDecrease[0];

                    // 재고 검증 : 2번째 명령어
                    if (inventoryBeforeDecrease < orderQuantity && outOfStockHandlingOption == OutOfStockHandlingOption.PARTIAL_ORDER) {
                        inventoryCommandRepository.set(dealProductUuid, 0); // 데이터 ??성을 맞춰주기 위해
                    }

                    return operations.exec();
                } catch (Exception e) {
                    operations.discard();
                    throw e;
                }
            }
        });
```

### v1의 문제점 2의 원인
- Redis의 트랜잭션은 1번째 명령어와 2번째 명령어를 queue에 담겨 배치 처리되기 때문에, 제가 의도한 대로 1번째 명령어 실행 결과에 따라 2번째 명령어 실행 여부가 결정을 할 수 없습니다.

### v1의 문제점 2의 해결방법
- 그래서, 여러 명령어를 `원자성` 있게 처리하는 동시에 명령어들이 배치처리가 아닌 `개별 처리` 될 수 있는 `분산락`을 사용했습니다.

## 재고 감소 로직 (V2) : 결제 요청 `전` 재고 감소 + 분산락
![스크린샷 2023-08-28 오후 6 28 16](https://github.com/f-lab-edu/hee-commerce/assets/60481383/2c0ad701-251e-48f6-bde2-10e46b0bf136)


### v2의 문제점
- 문제점 1 : 분산락으로 인해 로직이 복잡해
- 문제점 2 : rollback 상황 경우의 복잡해지는 문제


1. 분산락이 꼭 필요한가? 

2. 수량만 결제 요청 전에 결정하고, 감소를 결제 요청 후에 하면 안되나?

## 변경 정
(1) 재고 감소
(2) 재고 검증
(3) 주문 수량 결정

## 변경 후
(1) 주문 수량 결정
(2) 재고 사전 검증
(2) 재고 감소
(3) 재고 사후 검증






<img width="982" alt="스크린샷 2023-08-28 오전 12 28 23" src="https://github.com/f-lab-edu/hee-commerce/assets/60481383/0d52c87a-558c-4693-880a-5dd9c65228ba">


