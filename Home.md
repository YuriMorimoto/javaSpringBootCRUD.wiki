# How to create spring boot project

## 1.Select "Spring starter project"
![無題](https://user-images.githubusercontent.com/57121751/68183143-d6053980-ffde-11e9-82b7-a3b985cfe66b.png)


## 2.Choose a build tool
<p>Maven or Gradle.choose your choice.</p>

![無題](https://user-images.githubusercontent.com/57121751/68183246-2da3a500-ffdf-11e9-8e7b-7455cc33bf3f.png)


## 3.Select dependency
<p>Dependency selection depends on the deliverable.</p>

![無題](https://user-images.githubusercontent.com/57121751/68183484-f08be280-ffdf-11e9-82ce-6b19f434f1ac.png)

### directory

![無題](https://user-images.githubusercontent.com/57121751/68184227-d3f0aa00-ffe1-11e9-9117-85dabf15f28e.png)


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

## 8.Controller class

```Java
@Controller
@RequestMapping("/member")
public class MemberController {

	@Autowired
	private MemberService memberService;

	@GetMapping
	public String index(Model model) {
		List<Member> members = memberService.findAll();
		model.addAttribute("members", members);
		return "index";
	}

	@GetMapping("new")
	public String newMember(Model model) {
		return "new";
	}

	@GetMapping("{id}/edit")
	public String edit(@PathVariable Integer id, Model model) {
		Member member = memberService.findOne(id);
		model.addAttribute("member", member);
		return "edit";
	}

	@PostMapping
	public String create(@ModelAttribute Member member) {
		memberService.save(member);
		return "redirect:/member";
	}

	@PostMapping("{id}/edit")
	public String update(@PathVariable Integer id, @ModelAttribute Member member) {
		member.setId(id);
		memberService.save(member);
		return "redirect:/member";
	}

	@PostMapping("{id}")
	public String destroy(@PathVariable Integer id) {
		memberService.delete(id);
		return "redirect:/member";
	}
}
```

## 9.HTML
<p>index.hml</p>

```HTML
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>
	<h1>Member List</h1>

	<table>
		<thead>
			<tr>
				<th>ID</th>
				<th>名前</th>
				<th>年齢</th>
				<th>住所</th>
				<th></th>
				<th></th>
			</tr>
		</thead>
		<tbody>
			<tr th:each="member : ${members}" th:object="${member}">
				<td th:text="*{id}"></td>
				<td th:text="*{name}"></td>
				<td th:text="*{age}"></td>
				<td th:text="*{address}"></td>
				<td><a th:href="@{/member/{id}/edit(id=*{id})}">編集</a></td>
				<td>
					<form th:action="@{/member/{id}(id=*{id})}" th:method="post">
						<input type="submit" value="削除" />
					</form>
				</td>
			</tr>
		</tbody>
	</table>

	<a href="/member/new">新規作成</a>

</body>
</html>
```

<p>new.html</p>

```HTML
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>
	<h1>New Member</h1>
	<form th:action="@{/member}" th:method="post">
		<p>
			名前<input type="text" name="name" />
		</p>
		<p>
			年齢<input type="text" name="age" />
		</p>
		<p>
			住所<input type="text" name="address" />
		</p>
		<input type="submit" value="作成" />
	</form>

	<a href="/member">一覧画面へ</a>

</body>
</html>
```

<p>edit.html</p>

```HTML
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>

	<h1>Editing Member</h1>
	<form th:action="@{/member/{id}/edit(id=*{id})}" th:method="post"
		th:object="${member}">
		<p>
			名前<input type="text" th:field="*{name}" />
		</p>
		<p>
			年齢<input type="text" th:field="*{age}" />
		</p>
		<p>
			住所<input type="text" th:field="*{address}" />
		</p>
		<p>
		<button type="submit">更新</button>
		</p>
	</form>

	<a href="/member">一覧画面へ</a>

</body>
</html>
```

## 10.Execution

![無題](https://user-images.githubusercontent.com/57121751/68184007-47de8280-ffe1-11e9-8965-b0d908d6763b.png)


## 11.Access
<p>Launch browser and access this URL.<br/>
http://localhost:8080</p>

