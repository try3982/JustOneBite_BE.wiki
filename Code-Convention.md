## 코드 컨벤션
# 생성자

1. @RequiredArgsConstructor 사용
2. DTO 생성시 lombok의 **`Builder`를 사용한다.** 
    1. Builder 패턴의 경우 Competition.builder() 까지만 작성하고 모든 체이닝 메서드는 개행으로 구분한다.
    - 예시
        
        ```java
        @Builder
        public record GuidelineResponse(
           
            String title,
            String contents,
            String imgUrl
        ) {
        
            public static GuidelineResponse create(Guideline guideline) {
                return GuidelineResponse.builder()
                    .title(guideline.getTitle())
                    .contents(guideline.getContents())
                    .imgUrl(guideline.getImageUrl())
                    .build();
            }
        }
        
        ```
        

# DTO

`DTO` (엔티티 DTO, 응답/요청 DTO)

- Request, Response의 경우 파일명에 DTO를 포함시키지 않는다.
- 엔티티 DTO의 경우, 파일명 끝에 DTO를 포함시킨다.
- Request, Response는 `record` 형식으로 사용하되, 엔티티의 컬럼 등이 확장될 가능성이 있거나 변환해서 줘야하는 경우, DTO를 클래스 형태로 만들어서 사용한다 (불변객체를 기본으로 한다)
- Entity, DTO의 변환을 할 때, `toEntity, toDto`로 메서드를 통일하여 사용한다.
- 새롭게 객체를 생성하는 경우, `create`로 메서드명을 통일한다.

- 예시
    
    ```java
    public record AccountRecord(
    
            Long userId,
            String accountNumber,
            Long balance,
            AccountType accountType,
            AccountStatus accountStatus,
            LocalDateTime unregisteredAt
    
    ) {
    
        public static AccountRecord from(Account account) {
            return new AccountRecord(
                    account.getUser().getId(),
                    account.getAccountNumber(),
                    account.getBalance(),
                    account.getAccountType(),
                    account.getAccountStatus(),
                    account.getUnregisteredAt()
            );
        }
    }
    ```
    

# Entity

1. USER 엔티티만 Long 타입의 자동 증가 ID를 사용하고, 나머지 모든 엔티티는 UUID 사용
    - 예시
        
        ```java
        // UUID V4 사용 (Hibernate만 사용)
        @Id
        @UuidGenerator(style = UuidGenerator.Style.AUTO)
        private UUID id; 
        
        // JPA 표준 (UUID v4 자동 생성) => 권장
        @Id
        @GeneratedValue(strategy = GenerationType.UUID)
        private UUID id;
        
        ```
        
2. Lombok의 @Getter만을 추가시키고, Setter의 경우, 필요한 것들에 대해서만 별도의 메서드로 구성한다.
    - 예시
        
        ```java
        @Entity
        @Getter
        @NoArgsConstructor(access = AccessLevel.PROTECTED) 
        public class User {
            @Id @GeneratedValue
            private Long id;
            
            private String name;
            private int age;
        
            private User(String name, int age) {
                this.name = name;
                this.age = age;
            }
        
            public static User create(String name, int age) {
                return new User(name, age);
            }
        }
        ```
        

# Controller

1. 컨트롤러에 비즈니스 로직 작성 금지
2. 요청 데이터 : [[RequestBody로 받는 데이터는 별도의 DTO를 사용해야 한다. (엔티티를 직접 받지 X)](https://www.notion.so/RequestBody-DTO-X-27d2dc3ef51480aa89f6fb35ddb9e131?pvs=21)](https://www.notion.so/RequestBody-DTO-X-27d2dc3ef51480aa89f6fb35ddb9e131?pvs=21) 
    1. 예시 : SignUpRequest
3. 응답 데이터 : 응답 시에 별도의 DTO를 사용해야 한다. (엔티티 직접 반환 X)
    1. 예시 : SignUpResponse
4. 공통 경로를 @RequestMapping 을 사용해 지정해준다.
    
    
5. 응답의 일관성을 위해 ResponseEntity<T>로 반환을 통일한다.
    1. HTTP 상태 코드와 응답 본문(Body)를 분리하여 반환한다.
    - 예시
        
        ```java
        @GetMapping("/cities")
            public ResponseEntity<List<CityDto>> getAllCities() {
                List<CityDto> response = seashoreService.getAllCities();
                // 200
                return ResponseEntity.status(HttpStatus.OK).body(response);
            }
            
        @PostMapping
            public ResponseEntity<Void> createGathering(
        		    @AuthenticationPrincipal CustomUserDetails userDetails,
                @RequestBody CreateGatheringRequest request
            ) {
                gatheringService.createGathering(userDetails.getId(), request);
                
                // 201
                return ResponseEntity.status(HttpStatus.CREATED).build();
            }
        ```
        
6. 파라미터가 여러개일 경우 가독성을 위해 한 줄 개행한다.

# service

1. `@transaction` 어노테이션 필요한 메서드에만 사용
2. 중복되는 로직은 따로 뺴서 private 메서드로 최하단에 배치
3. 메서드 명 : 동사 + 목적어
    1. ex) createUser(), updateProductCount() …

# 공통 규칙

- 접근 권한 관리 어노테이션 `@Secured` 사용
- 확장성 고려 시 `@PreAuthorize` 사용
    - SpEL 표현식 지원 → 유연한 조건 지정 가능
    - @Secured 예시
        
        ```java
        @Secured("ROLE_CUSTOMER")
        public void getUser(Long id) { ... }
        
        // 복수의 권한 설정 가능
        @Secured("ROLE_CUSTOMER", "ROLE_OWNER")
        public void getUser(Long id) { ... }
        ```
        
    - @PreAuthorize 예시
        
        ```java
        @PreAuthorize("hasRole('ADMIN')")
        public void deleteUser(Long id) { ... }
        
        @PreAuthorize("#id == principal.id or hasRole('ADMIN')")
        public void getUser(Long id) { ... }
        
        // 복수의 권한 설정 가능
        @PreAuthorize("hasAnyRole('ADMIN', 'MANAGER')")
        public void getUser(Long id) { ... }
        ```
        
- 클래스 명에는 pascal case, 메서드 명에는 camel case 사용
- 메서드 간에는 가독성을 위해 한 줄 개행한다.
    - 예시
        
        ```java
        public void createUser() {
            ...
        }
        
        public void updateUser() {
            ...
        }
        
        public void deleteUser() {
            ...
        }
        
        ```
        
- 주석의 경우, java doc 방식으로의 사용을 지양한다.
    
    ```java
    // TODO: 아직 완료되지 않았거나 나중에 구현해야하는 부분
    // FIXME: 잘못되었거나 수정이 필요한 부분
    // HACK: 임시방편으로 해결한 부분
    // XXX: 위험하거나 잠재적으로 문제를 가지고 있는 부분
    ```
    
- 모든 비즈니스 로직에서 발생하는 예외는 RuntimeException을 상속한 CustomException을 사용한다.
    - 예시
        
        ```java
         if (!encoder.matches(rawPassword, member.getPassword())) {
                    throw new CustomException(INVALID_LOGIN);
                }
                
             
        ```
        
        ```java
        public class ClientErrorException extends RuntimeException {
        
            private final HttpStatus status;
        
            public ClientErrorException(HttpStatus status, String message) {
                super(message);
                this.status = status;
            }
        
            public HttpStatus getStatus() { return this.status; }
        }
        
        ```