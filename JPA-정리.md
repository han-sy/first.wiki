# JPA
* java persistent API
* ORM(Object Relational Mapping) 을 위한 표준 기술 
* ORM 이란? RDB 테이블을 객체지향적으로 사용하기 위한 기술. 테이블 -> 객체로 매핑된다. 

**장점**
* RDB를 객체지향적으로 개발 가능 
* 테이블 생성/변경/관리/쿼리 작성이 쉬워 빠른 개발이 가능하다. 
* JPA 에서 사용하는 JPQL(쿼리 언어)은 특정 DB 에 종속적이지 않아 서비스중 다른 DB 로 변경해야 하는경우 별다른 비용없이 전환가능하다. 

**단점**
* **아주 높은 러닝커브** RDBMS 를 잘 이해하고 있어도 이해해야 하는 부분이 많다. 
* RDBMS 에서 가능한 몇몇 기능들이 사용불가 
    - ex) select/from 절에서 subquery 불가능
    - left join에서 ON 절 불가능(fetch join 일 경우)
    - 해결방법 => native query 를 사용한다. mybatis 와 병행사용도 가능 

**mybatis 와 비교** 

Member CRUD 를 만든다고 가정 
* mybatis
1. Model 객체 생성 

```
public class Member {
	private long memberUsid;

	private String memberName;

	private String profileImageUrl;

	private Date registerDate = new Date();
}
```
2. DAO 작성(생략)
3. MemberMapper.xml 작성 
```
<resultMap id="memberMap" ...>
		<result property="memberUsid" .... />
		<result property="memberName" .... />
		<result property="profileImageUrl" .... />
		<result property="registerDate" .... />
	</resultMap>

<insert id="insertMember ...>
INSERT INTO `community`.`member`
            (`member_usid`,
             `member_name`,
             `profile_image_url`,
             `register_date`,
            )
VALUES ('member_usid',
        'member_name',
        'profile_image_url',
        'register_date',
        );
</insert>
<select id="selectMember" resultMap="memberMap" ...>
        SELECT
  `member_usid`,
  `member_name`,
  `profile_image_url`,
  `register_date`,
   
FROM `community`.`member`
LIMIT 0, 1000;
</select>
<update id="updateMember" ...>
...
...
...
...
</update>
<delete id="deleteMember" ...>
...
...
...
...
...
</delete>
```

* JPA + Spring Data
1. Model 생성 
```
@Entity
@Table(name="member")
public class Member {
	@Id
	private long memberUsid;

	private String memberName;

	private String profileImageUrl;

	@Temporal(TemporalType.TIMESTAMP)
	private Date registerDate = new Date();
}
```
2. JpaRepository interface 생성 
```
public interface MemberRepository extends JpaRepository<Member, Long>{

}
```
3. 사용법 
```
//조회
List<Member> members = repository.findAll(); 

//추가 
Member member = new Member(...); 
repository.save(member); 

//삭제 
Member member = repository.findById("아이디"); 
repository.delete(member); 

//수정 
Member member = repository.findById("아이디"); 
member.setName("새이름"); 
repository.save(member); 
```

* Member 에 이메일 주소가 추가 된다면? 
    - mybatis : Member Class 를 수정 후 Mapper 를 모두 수정 
    - JPA : Member class 에 이메일 주소만 추가하면 끝 
* mybatis 의 단점 
    - type safe 하지 않고, 
    - 실수하는 확률이 높고,
    - 수정해야 하는 코드가 많고,
    - 단순 CRUD 코드가 반복된다. 
* JPA 를 사용하면 생산성을 높일수 있다. 
