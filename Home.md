# JPA
* java persistent API
* ORM(Object Relational Mapping) 을 위한 표준 기술 
* ORM 이란? RDB 테이블을 객체지향적으로 사용하기 위한 기술. 테이블 -> 객체로 매핑된다. 

## 장점
* RDB를 객체지향적으로 개발 가능 
* 테이블 생성/변경/관리/쿼리 작성이 쉬워 빠른 개발이 가능하다. 
* JPA 에서 사용하는 JPQL(쿼리 언어)은 특정 DB 에 종속적이지 않아 서비스중 다른 DB 로 변경해야 하는경우 별다른 비용없이 전환가능하다. 
## 단점
* **아주 높은 러닝커브** RDBMS 를 잘 이해하고 있어도 이해해야 하는 부분이 많다. 
* RDBMS 에서 가능한 몇몇 기능들이 사용불가 
** ex) select/from 절에서 subquery 불가능
**      left join에서 ON 절 불가능(fetch join 일 경우)
** 해결방법 => native query 를 사용한다. mybatis 와 병행사용도 가능 




