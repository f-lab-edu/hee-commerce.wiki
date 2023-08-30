# 🧨 문제
- 재고를 Redis에서 관리하고 있지만, Redis에 장애가 날 경우 등을 대비하여 백업용으로 MySQL에도 저장해야 한다. 어떻게 저장할까?

# 🎯 결론
- MySQL에 time_deal_product_inventory_event_history을 따로 만들어서 재고 이력 관리하기로 했습니다.

# 🤔 결론을 내리기까지 스스로에게 던진 질문
## (1) deal_product 테이블에 inventory 필드가 있는데,  time_deal_product_inventory_event_history 따로 테이블로 만든 이유는 무엇인가요?
![스크린샷 2023-08-30 오후 2 35 00](https://github.com/f-lab-edu/hee-commerce/assets/60481383/ff98912a-b457-40dc-a781-55da82ca7fbf)

- 주문 처리가 될 때마다 deal_product 테이블의 inventory를 업데이트 시키면, DB 병목이 발생할 것이라고 예상합니다.
- 또한, 다중 서버 환경에 의해 동시성 이슈 문제도 발생하기 때문에, 이를 해결하기 하기 위해 Lock 방식을 사용하게 될 경우, 로직이 복잡해지고, 처리량도 낮아질 것이라고 예상합니다.
- 이에 동시성 문제를 생각할 필요 없게 Insert만 이루어지는 테이블을 만든 방법을 생각했습니다.
- 또한, 재고량은 이미 Redis에서 strongly consistency가 보장되고,  MySQL에서는 백업용으로 저장되므로,  재고량은 Redis가 장애가 날 경우 또는 특정 시점에 재고량을 집계하여 deal_product 테이블 inventory를 반영하는 방식으로 eventually consistency 수준으로 맞추면 된다고 생각했기 때문입니다.


## (2) order 테이블에서 재고 히스토리를 관리할 필드를 추가하는 방법도 있는데, time_deal_product_inventory_event_history 따로 테이블로 만든 이유는 무엇인가요?
- order 테이블에 있는 필드들과 deal_product_inventory_event_history의 필드들이 다른 성격을 가지기 때문입니다.
- deal_product_inventory_event_history에 있는 데이터은 집계용 데이터로, 데이터가 계속 추가만 되고 수정이 이루어지지 않습니다.
- 반면, order 테이블에 있는 데이터들은 주문 취소, 부분 주문 등으로 다양한 경우에 데이터 수정이 발생할 수 있습니다.
- 데이터 추가만 생각하면, 같이 관리해도 될 것 같지만, 주문 취소, 부분 주문 등으로 주문 수량을 수정해야 할 경우, 이전 상태가 보관되지 않기 때문에 어떻게 수정이 이루어졌는지에 대한 히스토리를 파악할 수 없다고 생각합니다.
- 따라서, order 테이블에 재고 히스토리를 관리하면, 재고 히스토리를 추적하기가 어려울 것이라고 생각하기 때문에, 따로 테이블을 만들었습니다.



