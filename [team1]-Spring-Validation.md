## 전체적인 흐름

1. 클라이언트) 데이터 담아서 `@RequestBody`, `@RequestParam`, `@PathVariable` Annotation 이용 → API 호출
2. 서버) `@Valid` or `@Validation Annotation` → 데이터 유효성 검증
    1. 검증 통과
        1. 서버) 성공 응답(Response) 데이터 전송 → 클라이언트
    2. 검증 실패
        1. `MethodArgumentNotValidException` 에러 발생
        2. `@ControllerAdvice`  `@ExceptionHandler` 로 구성한 GlobalException에서 해당 에러 캐치
        3. `@ExceptionHandler`(`MethodArgumentNotValidException.class`)로 에러 발생시키는 것 X 에러 응답(Response) 데이터 전송 → 클라이언트
    3. 클라이언트-서버 통신 완료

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


