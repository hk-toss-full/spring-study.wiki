# 등장배경

## 1. Server-Client Model

하나의 메인 프레임에서 동작하는 Monolothic 구조로 설계 시절 네트워크 통신 중요 X
<br />고가인 메인 프레임워크 → 비교적 저가의 워크스테이션 서버로 대체하고 싶어함
<br />But, 메인 프레임워크의 초고양 사양 그대로 제공하는데 한계
<br />⇒ 메인 프레임워크 기능 → 워크스테이션 서버로 분산 + 네트워크 연결로 서비스하는 방식 채택 = Server-Client Model
<br />⇒ 서버-서버, 서버-개인PC 간 네트워크 연결 및 통신 중요 
<br />→ OSI 7 layer, TCP/IP 등 네트워크 계층 구조 정의, 발전

## 2. IPC

프로세스는 기본적으로 상호독립적
<br />메모리 공유 X → 각자 자신의 일만 하고 서로 간섭 X 
<br />But, 필요에 따라 프로세스 간 정보를 교환해야 하는 경우 
<br />→ 별도의 수단 이용하여 프로세스 통신하는 방법론 = IPC(Inter Process Communication)

### 1) Socket
<br />OSI 7 layer 구조의 Application Layer(L7)에서 Transport Port(L4)의 TCP or UDP를 이용하기 위한 수단
<br />일종의 창구 역할
<br />일련의 통신 과정 직접 구현 → 통신 관련 장애 처리 ⇒ 개발자의 몫
<br />서비스 고도화 → data formatting 하는 것 어려워짐 ⇒ RPC

### 2) RPC(Remote Procedure Call)
네트워크로 연결된 서버 상의 프로시저(함수, 메서드 등) 원격으로 호출할 수 있는 기능
<br />네트워크 통신을 위한 작업 챙기지 X 통신이나 call 방식 신경 X 원격자의 자원을 내 것처럼 사용 가능
<br />IDL(Interface Definication Language) 기반으로 다양한 언어를 가진 환경에서도 쉽게 확장 가능
<br />인터페이스 협업에도 용이
- 지원 언어: C++, Java, Python, Ruby, Node.js, C#, Go, PHP, Objective-C…

서버-클라이언트는 서로 다른 주소 공간 사용 → 함수 호출에 사용된 매개 변수를 꼭 변환해줘야 함
<br />→ 메모리 매개 변수에 대한 포인터가 다른 데이터를 가리키게 될 수 있기 때문
<br />이러한 변환 담당: 스텁(Stub)
- client stub
    - 함수 호출에 사용된 파라미터의 변환(Marshalling, 마샬링) 및 함수 실행 후 서버에서 전달된 결과 반환
- server stub
    - 클라이언트가 전달한 매개 변수의 역변환(Unmarshalling, 언마샬링) 및 함수 실행 결과 변환 담당
![0_KkT_CXgPiSLd1tF-](https://github.com/user-attachments/assets/370611d5-9bab-4146-b5d6-af4e56d6bbb8)


**RPC 통신 과정**

1. IDL(Interface Definition Language) 사용 → 호출 규약 정의
    1. 함수명, 인자, 반환값에 대한 데이터형이 정의된 IDL 파일 → rpcgen으로 컴파일 ⇒ stub code가 자동으로 생성
2. Stub Code에 명시된 함수: 원시코드의 형태, 상세 기능: server에서 구현됨
    1. 만들어진 stub 코드 → 클라이언트/서버와 함께 빌드
3. client에서 stub에 정의된 함수 사용시
4. client stub) RPC runtime ~> 함수 호출
5. server) 수신된 procedure 호출에 대한 처리 후 결과값 반환
6. 최종적으로 client는 server의 결과값 반환받고, 함수를 local에 있는 것처럼 사용 가능

⇒ 원격지의 것을 끌어다 로컬처럼 사용, 
<br />구현체 CORBA, RMI 등 여러가지 
<br />→ 로컬에서 제공하는 빠른 속도, 가용성 등 분산 프로그래밍에서도 제공 
<br />But, 구현의 어려움/지원 한계 등 → 제대로 활용 X
<br />⇒ 데이터 통신을 익숙한 Web을 활용해보려는 시도 → REST

### 3) REST(REpresentational State Transfer)
HTTP/1.1 기반으로 URI ~> 자원(resource) 명시 + HTTP Method ~> 처리하는 아키텍처
<br />자원 그 자체를 표현 ⇒ 직관적, HTTP 그대로 계승 → 별도 작업 X 쉽게 사용할 수 있음
<br />But, 일종의 스타일이지 표준 X → parameter와 응답값 명시적 X, 
<br />HTTP 메소드 형태 제한적 → 세부 기능 구현에는 제약

**+XML, JSON**
<br />html과 같이 tag 기반이지만 미리 정의된 태그 X(no pre-defined tags) → 높은 확장성 인정
<br />But, 복잡, 비효율적인 데이터 구조 → 속도 느림
<br />⇒ JSON이 간결한 key-value 구조 기반으로 해결하는 듯 했지만 
<br />제공되는 자료형의 한계로 파싱 후 추가 형변환이 필요한 경우 많아짐
<br />두 타입 모두 string 기반이라 사람이 읽기 편하지만, 데이터 전송 및 처리 → 별도의 serialization 필요