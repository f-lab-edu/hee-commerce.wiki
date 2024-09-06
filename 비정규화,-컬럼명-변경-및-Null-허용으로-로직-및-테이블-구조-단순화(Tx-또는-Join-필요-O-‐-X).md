# 배경
- 기존 테이블의 경우, 다음과 같이 order 테이블과 partial_order 테이블로 분리된 구조였습니다.
<img width="266" alt="스크린샷 2024-09-06 오후 9 54 00" src="https://github.com/user-attachments/assets/dc1a7d36-3cc3-42a1-953f-fc3e285956ca">

- 이런 구조의 경우, 부분 주문 처리를 위해 항상 order와 partial_order의 데이터 관리를 원자성 있게 개발자가 관리해줘야 하는 불편함이 있습니다.
- 예를 들어, 테이터 추가시, 트랜잭션 처리가 필요하기도 하고, 데이터 조회를 위해 Join 등의 복잡한 쿼리를 작성해 줘야합니다.
- 만약, Join을 안쓰더라도, 쿼리를 두번 날려 DB에 부하를 발생시킬 것이라고 생각합니다.

# 개선 과정
## 1. 개선책
- 비정규화를 하여 DB를 단순화 시키면, 쿼리 하나로 데이터를 관리할 수 있어, 로직이 단순해질거라고 생각했습니다.
<img width="661" alt="스크린샷 2024-09-06 오후 9 56 06" src="https://github.com/user-attachments/assets/9a536530-c38b-40cd-87c6-44d0604e58ef">

- 그런데, 부분 주문이 아닌 전체 주문의 경우에는 user_order_qauntity와 real_order_quantity의 값이 중복되어 불필요한 데이터가 저장되는 문제가 있었습니다.

## 2. 추가 보완점 개선 
- 필드명을 original_order_quantity_for_parita_order로 수정하고, Null 값을 허용하여, 불필요하게 데이터가 중복되어 저장되지 않게 하였습니다.
<img width="857" alt="스크린샷 2024-09-06 오후 9 56 18" src="https://github.com/user-attachments/assets/40d97fd7-f046-4bc2-9c37-351886dc6d78">

# 최종 결과물
![hee-commerce-비정규화와 컬럼명 변경으로 로직 및 테이블 구조 단순화 drawio](https://github.com/user-attachments/assets/7469877e-9498-40b9-a5c1-e531bc2a21b7)

# 성과
1. 애플리케이션 코드 및 쿼리 작성을 단순화시킬 수 있게 되었습니다.
2. 불필요하게 데이터가 중복되어 저장되지 않게 할 수 있다는 점

