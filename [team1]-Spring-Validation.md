Spring Framework에서 사용자의 입력 데이터가 올바른지 검증하는 기능
주로 Spring MVC와 함께 사용되며, 폼 데이터나 요청 데이터가 서버에서 처리되기 전에 유효성을 검사하여 잘못된 데이터가 서버로 전달되지 않도록 방지한다.

## 전체적인 흐름
1. 클라이언트 요청 : 데이터 전송
클라이언트는 폼 데이터나 JSON 데이터를 전송하기 위해 HTTP 요청을 보낸다.
- `@RequestBody`: HTTP 요청 본문에 포함된 데이터를 객체로 변환하여 매핑할 때 사용
- `@RequestParam`: URL 쿼리 매개변수를 매핑할 때 사용
- `@PathVariable`: URL 경로에 포함된 변수를 매핑할 때 사용

2. 서버 : 유효성 검증 (`@Valid` or `@Validated`)
서버에서는 클라이언트로부터 받은 데이터를 처리하기 전에 유효성 검증을 진행
Spring 에서는 `@Valid` or `@Validated`를 사용해 DTO나 모델 객체의 필드 유효성을 검사한다.
    1. 검증 통과
        1. 서버) 성공 응답(Response) 데이터 전송 → 클라이언트
    2. 검증 실패
        1. `MethodArgumentNotValidException` 에러 발생
        2. `@ControllerAdvice`  `@ExceptionHandler` 로 구성한 GlobalException에서 해당 에러 캐치
        3. `@ExceptionHandler`(`MethodArgumentNotValidException.class`)로 에러 발생시키는 것 X 에러 응답(Response) 데이터 전송 → 클라이언트

3. 클라이언트-서버 통신 완

## 데이터 유효성 관련 Annotation
<img width="689" alt="스크린샷 2024-10-17 오전 3 27 27" src="https://github.com/user-attachments/assets/f20c77ce-b912-4221-9a86-415a3cbf34c4">

### `@Valid`

- Java에서 유효성 검증으로 제공해주는 어노테이션
- `import javax.validation.Valid;`
    - 유효성 검증 실패 → 에러(`MethodArgumentNotValidException`)를 발생

### `@Validated`

- Spring Framework에서 유효성 검증으로 제공해주는 어노테이션
- `import org.springframework.validation.annotation.Validated;`
- `@RequestBody`와 함께 사용, JSON 형태로 전송받은 데이터에 대해 유효성 검증하기 위해 사용
    - 유효성 검증 실패 → 에러(`MethodArgumentNotValidException`)를 발생
- 의존성 추가: `implementation 'org.springframework.boot:spring-boot-starter-validation'`

<hr />
Spring Validation을 위한 주요 어노테이션

![스크린샷 2024-10-17 181630](https://github.com/user-attachments/assets/496d44d7-345a-4b63-9695-1ba0dee9b01c)

### DTO(Data Transfer Object)와 사용

Spring Validaton은 주로 컨트롤러에서 사용자가 전송한 데이터를 받는 DTO 클래스에서 사용된다.

```
public class UserDTO {
    @NotNull(message = "이름은 필수입니다.")
    @Size(min = 2, max = 30, message = "이름은 2자 이상, 30자 이하여야 합니다.")
    private String name;

    @Email(message = "이메일 형식이 올바르지 않습니다.")
    private String email;

    @NotNull(message = "나이는 필수입니다.")
    @Min(value = 18, message = "최소 나이는 18살이어야 합니다.")
    private Integer age;

    // Getters and Setters
}
```
### Controller에서의 Validation 사용

Spring MVC에서는 @Valid 또는 @Validated 어노테이션을 사용하여 컨트롤러 메서드 파라미터로 전달되는 객체의 유효성을 자동으로 검사할 수 있다.

유효성 검사가 실패하면 BindingResult 객체에 오류가 저장된다.

```
@RestController
public class UserController {

    @PostMapping("/users")
    public ResponseEntity<String> createUser(@Valid @RequestBody UserDTO userDTO, BindingResult result) {
        if (result.hasErrors()) {
            // 유효성 검증 실패 시 처리
            return ResponseEntity.badRequest().body(result.getAllErrors().toString());
        }
        // 성공 시 처리
        return ResponseEntity.ok("User is valid");
    }
}
```


