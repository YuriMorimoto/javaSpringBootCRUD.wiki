# How to create spring boot project

## 1.Select "Spring starter project"
![無題](https://user-images.githubusercontent.com/57121751/68183143-d6053980-ffde-11e9-82b7-a3b985cfe66b.png)


## 2.Choose a build tool
<p>Maven or Gradle.choose your choice.</p>

![無題](https://user-images.githubusercontent.com/57121751/68183246-2da3a500-ffdf-11e9-8e7b-7455cc33bf3f.png)


## 3.Select dependency
<p>Dependency selection depends on the deliverable.</p>

![無題](https://user-images.githubusercontent.com/57121751/68183484-f08be280-ffdf-11e9-82ce-6b19f434f1ac.png)

## 4.DB connect
<p>application.properties</p>

```xml
spring.datasource.url=jdbc:mysql://localhost:3306/springwebdbsample?serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=
spring.jpa.database=MYSQL
spring.jpa.hibernate.ddl-auto=update
```

## 5.Entity class

```Java
@Entity
@Table(name="member")
@Getter
@Setter
public class Member {
	@Id
	@Column(name="id")
	@GeneratedValue(strategy=GenerationType.IDENTITY)
	private Integer id;

	@Column(name="name")
	private String name;

	@Column(name="age")
	private Integer age;

	@Column(name="address")
	private String address;
}
```

## 6.Repository interface

```Java
@Repository
public interface MemberRepository extends JpaRepository<Member,Integer> {
}
```

## 7.Service class

```Java
@Service
@Transactional(rollbackOn = Exception.class)
public class MemberService {

	@Autowired
	MemberRepository memberRepository;

	public List<Member> findAll(){
		return memberRepository.findAll();
	}

	public Member findOne(Integer id) {
		Optional<Member> member = memberRepository.findById(id);
		if(member.isPresent()) {
			return member.get();
		}else {
			return null;
		}
	}

	public Member save(Member member) {
		return memberRepository.save(member);
	}

	public void delete(Integer id) {
		memberRepository.deleteById(id);
	}
}
```


