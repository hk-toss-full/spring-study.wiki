Netflix DGS는 기존 GraphQL 프레임워크보다 다양한 기능과 개선된 프로그래밍 모델을 제공하여 개발자 경험을 향상.

### Netflix DGS의 주요 기능

1. **Annotation 기반 프로그래밍 모델**
    - **기존의 어려움**: Query, Mutation, Subscription 인터페이스의 복잡성 및 다양한 어노테이션 부족.
    - **DGS의 이점**:
        - `@DgsComponent`, `@DgsQuery`, `@DgsMutation`, `@DgsData`, `@DgsDataLoader`, `@InputArgument` 등의 어노테이션 제공.
        - 코드가 간결해지고 가독성이 향상됨
2. **GraphQL Test 관련 프레임워크**
    - **기존의 어려움**: HTTP 요청 클라이언트 생성, 테스트용 GraphQL 쿼리 작성, 응답 처리, GraphQL mocking의 복잡성.
    - **DGS의 이점**:
        - GraphQL 테스트 편의 클래스 지원.
        - GraphQL mocking 기능 제공.
3. **Java/Kotlin 코드 생성하는 플러그인**
    - **기존의 어려움**: 모든 코드를 직접 작성해야 하는 번거로움.
    - **DGS의 이점**:
        - 스키마를 기반으로 한 코드 자동 생성.
        - Type, Input, Constants 등 다양한 코드 자동 생성.
        - 생산성을 높이며 개발 과정이 간소화됨.

### 개선된 코드 예시

- **Before**: Query와 Mutation을 위한 인터페이스 사용.

```graphql
interface Mutation
interface Query
```

- **After**: DGS 어노테이션을 사용하여 간결한 코드 작성.
    
    ```
    @DgsQuery
    fun adStore(@InputArgument storeId: Long): AdStore? {}
    
    @DgsMutation
    fun createCampaign(@InputArgument input: CreateCampaignInput) {}
    
    ```
    

![스크린샷 2024-10-17 오후 8.32.37.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/c69e7812-67ba-4a32-9858-f1c4d56bc2a1/53000bed-0720-4bfc-a9c2-97ad662039b0/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-10-17_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_8.32.37.png)

### 

### 1. 장점

- **확장성**: 대량의 데이터를 처리할 수 있어 규모가 큰 서비스에 적합.
- **성능**: 그래프 데이터 모델을 사용하여 관계를 빠르게 조회.
- **유연성**: 다양한 쿼리 언어와 API를 지원해 개발자들이 사용하기 쉬움.
- **고가용성**: 분산 시스템으로 설계되어 장애 발생 시에도 지속적인 서비스 제공이 가능.

### 2. 단점

- **복잡성**: 설정과 운영이 복잡할 수 있으며, 초기 학습 곡선이 필요.
- **비용**: 클라우드 기반 서비스 사용 시 비용이 증가할 수 있음.
- **데이터 일관성**: 분산 환경에서 데이터 일관성을 유지하기 어려울 수 있음.

### 3. 사용 이유

- **비즈니스 인사이트**: 복잡한 데이터 관계를 시각화하고 분석하여 더 나은 의사결정을 내릴 수 있음.
- **추천 시스템**: 사용자 행동 분석 및 개인화된 추천을 통해 사용자 경험을 개선할 수 있음.
- **소셜 네트워크 분석**: 사용자 간의 관계를 효과적으로 관리하고 분석할 수 있음.

### 4. 사용 기업

- **Netflix**: 콘텐츠 추천 및 사용자 행동 분석에 활용.
- **LinkedIn**: 네트워크 관계 및 추천 시스템 구축.
- **Airbnb**: 사용자 간의 관계 및 거래 데이터를 관리.

### 5. 적용할 수 있는 곳

- **소셜 미디어**: 사용자 간의 상호작용 분석 및 추천 시스템.
- **전자상거래**: 고객 행동 분석 및 맞춤형 마케팅 전략.
- **헬스케어**: 환자 데이터와 치료 관계 분석.
- **금융 서비스**: 거래 및 관계 분석으로 사기 방지.

**[세가지 정리]**

1. **GraphQL**:
- Facebook에서 개발한 쿼리 언어로, 클라이언트가 원하는 데이터의 구조를 요청할 수 있게 해줌.
- REST API보다 더 유연하게 데이터를 가져올 수 있으며, 단일 엔드포인트를 통해 여러 자원에 접근할 수 있음.
1. **HATEOAS (Hypermedia as the Engine of Application State)**:
- RESTful API의 원칙 중 하나로, 클라이언트가 서버의 응답에서 가능한 다음 행동을 포함한 링크를 통해 애플리케이션 상태를 탐색할 수 있도록 함.
- API 사용자가 어떤 작업을 수행할 수 있는지 명확히 알 수 있도록 도움.
1. **Netflix DGS (Domain Graph Service)**:
- Netflix에서 개발한 GraphQL 서버 프레임워크로, 스프링 프레임워크와 통합되어 쉽게 GraphQL API를 구축할 수 있게 해줌.
- 특히 Netflix의 마이크로서비스 아키텍처에 최적화되어 있으며, 효율적인 데이터 페칭과 성능을 지원.

### 요약

- **GraphQL**은 데이터 쿼리 언어,
- **HATEOAS**는 RESTful API의 하이퍼미디어 원칙,
- **Netflix DGS**는 GraphQL 서버 프레임워크.