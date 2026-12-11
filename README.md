# Lộ trình 115 bài học Spring Boot & Ôn thi Chứng chỉ (thực hành trên project `demo`)

Mục tiêu: Nắm vững Spring Boot từ nền tảng đến production và bao phủ các chuyên đề trọng tâm của kỳ thi chứng chỉ **VMware / Broadcom Spring Certified Professional**, thực hành trực tiếp trên project `demo`.

Môi trường hiện tại:
- Java 21
- Spring Boot 4.2.0 (`spring-boot-starter-webmvc`, `spring-boot-starter-validation`)
- Build tool: Maven (`mvnw.cmd`)
- Base package: `com.example.demo`

---

## Phần 1: Nền tảng Spring Boot & Khởi tạo Project (Bài 1 – 10)
- [ ] **Bài 1:** Tổng quan Spring Framework vs Spring Boot, cơ chế Auto-Configuration. [Tài liệu bài học](./⏳-bai-01-auto-configuration/README.md)
- [ ] **Bài 2:** Giải phẫu `pom.xml`: Parent POM, Starters, Dependency Management, Java version.
- [ ] **Bài 3:** Maven Wrapper (`mvnw.cmd`): `compile`, `test`, `package`, `spring-boot:run`.
- [ ] **Bài 4:** Cấu trúc thư mục chuẩn (`src/main/java`, `src/main/resources`, `src/test/java`) & quy ước package.
- [ ] **Bài 5:** Phân tích `@SpringBootApplication` (`@Configuration`, `@EnableAutoConfiguration`, `@ComponentScan`).
- [ ] **Bài 6:** Vòng đời khởi động `SpringApplication.run(...)` & `ApplicationContext`.
- [ ] **Bài 7:** `CommandLineRunner` & `ApplicationRunner` — chạy code ngay khi app khởi động.
- [ ] **Bài 8:** Embedded Server (Tomcat): port, context-path, thread pool cơ bản.
- [ ] **Bài 9:** Thêm `spring-boot-devtools` để tự động restart/live-reload khi sửa code.
- [ ] **Bài 10:** Thực hành tổng hợp Phần 1: đọc hiểu log khởi động & tùy chỉnh banner/port.

## Phần 2: Spring Web & REST API cơ bản (Bài 11 – 20)
- [ ] **Bài 11:** Nguyên lý HTTP (Method, Status Code, Header, Body) & kiến trúc RESTful.
- [ ] **Bài 12:** `@RestController` vs `@Controller`, cách Jackson serialize/deserialize JSON.
- [ ] **Bài 13:** `@RequestMapping` ở cấp class & method; các shortcut `@GetMapping`, `@PostMapping`, `@PutMapping`, `@PatchMapping`, `@DeleteMapping`.
- [ ] **Bài 14:** `@PathVariable` — đọc tham số động trên đường dẫn (`/users/{id}`).
- [ ] **Bài 15:** `@RequestParam` — query string, giá trị mặc định, tham số tùy chọn (`required = false`).
- [ ] **Bài 16:** `@RequestHeader` & `@CookieValue` — đọc metadata từ HTTP request.
- [ ] **Bài 17:** `@RequestBody` — nhận dữ liệu JSON từ client.
- [ ] **Bài 18:** `ResponseEntity<T>` — kiểm soát HTTP Status Code (`200`, `201`, `204`, `404`) và custom headers.
- [ ] **Bài 19:** Content Negotiation (`produces`, `consumes`) & trả về `Location` header khi tạo mới resource.
- [ ] **Bài 20:** Thực hành tổng hợp Phần 2: xây dựng CRUD API quản lý `Product` in-memory.

## Phần 3: DTO, Validation & Xử lý lỗi (Bài 21 – 30)
- [ ] **Bài 21:** Tại sao dùng DTO thay vì expose Entity/Domain model trực tiếp; dùng Java `record` cho DTO.
- [ ] **Bài 22:** Tách Request DTO (Create/Update) và Response DTO.
- [ ] **Bài 23:** Kích hoạt Bean Validation (`@Valid`) với `spring-boot-starter-validation`.
- [ ] **Bài 24:** Các annotation validation phổ biến: `@NotNull`, `@NotBlank`, `@NotEmpty`, `@Size`, `@Min`, `@Max`, `@Email`, `@Pattern`.
- [ ] **Bài 25:** Validation lồng nhau (nested object & `List<@Valid Item>`).
- [ ] **Bài 26:** Validation Groups (`@Validated`) cho Create vs Update.
- [ ] **Bài 27:** Tạo Custom Validator annotation (ví dụ: kiểm tra số điện thoại hoặc mật khẩu mạnh).
- [ ] **Bài 28:** Xử lý ngoại lệ cục bộ (`@ExceptionHandler`) vs tập trung (`@RestControllerAdvice`).
- [ ] **Bài 29:** Chuẩn hóa format lỗi trả về theo chuẩn RFC 9457 (`ProblemDetail` trong Spring Boot).
- [ ] **Bài 30:** Thực hành tổng hợp Phần 3: bắt `MethodArgumentNotValidException` & custom `ResourceNotFoundException`.

## Phần 4: IoC Container, Dependency Injection & Kiến trúc (Bài 31 – 40)
- [ ] **Bài 31:** IoC (Inversion of Control) & Bean lifecycle (`@PostConstruct`, `@PreDestroy`).
- [ ] **Bài 32:** Stereotype annotations: `@Component`, `@Service`, `@Repository`, `@Controller`.
- [ ] **Bài 33:** 3 kiểu Inject (Constructor, Setter, Field) — vì sao Constructor Injection là chuẩn.
- [ ] **Bài 34:** `@Configuration` & `@Bean` — tự đăng ký Bean cho thư viện bên thứ 3.
- [ ] **Bài 35:** Xử lý xung đột nhiều Bean cùng kiểu: `@Primary` & `@Qualifier`.
- [ ] **Bài 36:** Bean Scope: `singleton`, `prototype`, `request`, `session`.
- [ ] **Bài 37:** `@Conditional` & `@ConditionalOnProperty` — bật/tắt Bean theo cấu hình.
- [ ] **Bài 38:** Kiến trúc 3 tầng chuẩn: `Controller` -> `Service` -> `Repository`.
- [ ] **Bài 39:** Mapping giữa Entity và DTO (viết Mapper thuần hoặc dùng MapStruct).
- [ ] **Bài 40:** Thực hành tổng hợp Phần 4: tái cấu trúc CRUD `Product` theo chuẩn 3 tầng + Mapper.

## Phần 5: Cấu hình, Profiles, Logging & Web nâng cao (Bài 41 – 50)
- [ ] **Bài 41:** `application.properties` vs `application.yml` — cú pháp và thứ tự ưu tiên ghi đè cấu hình.
- [ ] **Bài 42:** Đọc cấu hình bằng `@Value` và SpEL cơ bản.
- [ ] **Bài 43:** `@ConfigurationProperties` — bind nhóm cấu hình vào class/record có type-safe & validation.
- [ ] **Bài 44:** Spring Profiles (`dev`, `test`, `prod`) và `application-{profile}.properties`.
- [ ] **Bài 45:** Logging với SLF4J & Logback: các mức `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`.
- [ ] **Bài 46:** Cấu hình ghi log ra file, xoay vòng file log (`rolling policy`) theo profile.
- [ ] **Bài 47:** Cấu hình CORS (`@CrossOrigin` và `WebMvcConfigurer` toàn cục) cho Frontend gọi API.
- [ ] **Bài 48:** `HandlerInterceptor` — chặn trước/sau request để log thời gian xử lý hoặc kiểm tra header.
- [ ] **Bài 49:** Servlet `Filter` vs `HandlerInterceptor` vs `@ControllerAdvice` — thứ tự thực thi trong request pipeline.
- [ ] **Bài 50:** Thực hành tổng hợp Phần 5: tạo `RequestLoggingInterceptor` + cấu hình đa môi trường `dev`/`prod`.

## Phần 6: Database, Spring Data JPA & Transactions (Bài 51 – 65)
- [ ] **Bài 51:** Tích hợp `spring-boot-starter-data-jpa` & H2 in-memory DB để học nhanh.
- [ ] **Bài 52:** Cấu hình `DataSource`, HikariCP connection pool & H2 Console.
- [ ] **Bài 53:** Kết nối PostgreSQL hoặc MySQL bằng Docker/local DB.
- [ ] **Bài 54:** `@Entity`, `@Table`, `@Id`, `@GeneratedValue` (IDENTITY, SEQUENCE, UUID).
- [ ] **Bài 55:** Mapping cột (`@Column`), kiểu dữ liệu, `@Enumerated`, `@Lob`, `@Transient`.
- [ ] **Bài 56:** `JpaRepository<T, ID>` vs `CrudRepository` vs `ListCrudRepository`.
- [ ] **Bài 57:** Derived Query Methods (`findByNameContainingIgnoreCase`, `existsByEmail`, ...).
- [ ] **Bài 58:** `@Query` với JPQL và Native SQL; `@Modifying` cho UPDATE/DELETE.
- [ ] **Bài 59:** Phân trang & Sắp xếp (`Pageable`, `Page<T>`, `Slice<T>`, `Sort`).
- [ ] **Bài 60:** Quan hệ `@OneToOne` và `@ManyToOne` / `@OneToMany` (Lazy vs Eager loading).
- [ ] **Bài 61:** Quan hệ `@ManyToMany` và thiết kế bảng trung gian có thuộc tính riêng.
- [ ] **Bài 62:** Bài toán N+1 Query và cách giải quyết (`JOIN FETCH`, `@EntityGraph`).
- [ ] **Bài 63:** `@Transactional`: propagation, isolation, rollback rules (`rollbackFor`), `readOnly = true`.
- [ ] **Bài 64:** JPA Auditing (`@CreatedDate`, `@LastModifiedDate`, `@EntityListeners`) & Soft Delete.
- [ ] **Bài 65:** Database Migration với Flyway (`V1__init.sql`, `V2__...sql`) thay cho `ddl-auto=update`.

## Phần 7: Kiểm thử (Testing) chuyên sâu (Bài 66 – 75)
- [ ] **Bài 66:** Chiến lược test trong Spring Boot (Unit Test vs Slice Test vs Integration Test).
- [ ] **Bài 67:** JUnit 5 cơ bản: `@Test`, `@BeforeEach`, `@ParameterizedTest`, AssertJ.
- [ ] **Bài 68:** Unit Test tầng Service với Mockito (`@Mock`, `@InjectMocks`, `when`, `verify`).
- [ ] **Bài 69:** Slice Test tầng Web với `@WebMvcTest` và `MockMvc` (mock Service).
- [ ] **Bài 70:** Test Validation & Global Exception Handler qua `MockMvc`.
- [ ] **Bài 71:** Slice Test tầng Data với `@DataJpaTest`.
- [ ] **Bài 72:** Integration Test toàn luồng với `@SpringBootTest` + `TestRestTemplate` / `RestClient`.
- [ ] **Bài 73:** Dùng Testcontainers chạy PostgreSQL/MySQL thật trong Integration Test.
- [ ] **Bài 74:** `@ActiveProfiles("test")` & dữ liệu test cô lập (`@Sql`, `@Transactional` rollback).
- [ ] **Bài 75:** Thực hành tổng hợp Phần 7: viết bộ test đầy đủ cho module `Product` (Unit + WebMvc + DataJpa).

## Phần 8: Bảo mật với Spring Security (Bài 76 – 85)
- [ ] **Bài 76:** Tích hợp `spring-boot-starter-security` & hiểu `SecurityFilterChain`.
- [ ] **Bài 77:** Cấu hình HTTP Basic, tắt/bật CSRF cho REST API stateless.
- [ ] **Bài 78:** Mã hóa mật khẩu với `PasswordEncoder` (`BCryptPasswordEncoder`).
- [ ] **Bài 79:** `UserDetails` & `UserDetailsService` — tải user từ Database.
- [ ] **Bài 80:** Cơ chế JWT (JSON Web Token): Header, Payload, Signature, Access Token vs Refresh Token.
- [ ] **Bài 81:** Xây dựng endpoint `/auth/register` & `/auth/login` sinh JWT.
- [ ] **Bài 82:** Viết `OncePerRequestFilter` xác thực JWT và gắn vào `SecurityContextHolder`.
- [ ] **Bài 83:** Phân quyền theo Role & Permission (`hasRole`, `hasAuthority`, `@EnableMethodSecurity`, `@PreAuthorize`).
- [ ] **Bài 84:** Xử lý lỗi `401 Unauthorized` (`AuthenticationEntryPoint`) & `403 Forbidden` (`AccessDeniedHandler`).
- [ ] **Bài 85:** Test các API có bảo mật với `@WithMockUser` và JWT token trong `MockMvc`.

## Phần 9: Tính năng mở rộng & Tích hợp (Bài 86 – 92)
- [ ] **Bài 86:** Gọi API bên ngoài bằng `RestClient` (chuẩn mới của Spring Boot) & xử lý timeout/error.
- [ ] **Bài 87:** Xử lý bất đồng bộ với `@EnableAsync` & `@Async` + tùy chỉnh `ThreadPoolTaskExecutor`.
- [ ] **Bài 88:** Tác vụ định kỳ với `@EnableScheduling` & `@Scheduled` (`fixedRate`, `cron`).
- [ ] **Bài 89:** Giao tiếp nội bộ lỏng lẻo với `ApplicationEventPublisher` & `@EventListener` / `@TransactionalEventListener`.
- [ ] **Bài 90:** Caching với `@EnableCaching`, `@Cacheable`, `@CacheEvict` (Caffeine / Redis).
- [ ] **Bài 91:** Upload & Download file (`MultipartFile`, giới hạn dung lượng, lưu trữ an toàn).
- [ ] **Bài 92:** Giới thiệu Spring AOP (`@Aspect`, `@Around`) cho cross-cutting concerns.

## Phần 10: Tài liệu API, Giám sát, Đóng gói & Production (Bài 93 – 100)
- [ ] **Bài 93:** Tích hợp `springdoc-openapi` tạo tài liệu Swagger UI tự động.
- [ ] **Bài 94:** Tùy biến OpenAPI schema (`@Operation`, `@ApiResponse`, cấu hình nút Authorize JWT).
- [ ] **Bài 95:** Spring Boot Actuator: `/actuator/health`, `/actuator/info`, `/actuator/metrics`.
- [ ] **Bài 96:** Viết Custom HealthIndicator & bảo vệ endpoint Actuator.
- [ ] **Bài 97:** Graceful Shutdown, quản lý biến môi trường & bí mật (không commit secret vào Git).
- [ ] **Bài 98:** Đóng gói ứng dụng với Dockerfile multi-stage build (JRE 21 slim/alpine) hoặc Cloud Native Buildpacks (`spring-boot:build-image`).
- [ ] **Bài 99:** Chạy thử Docker Compose gồm App Spring Boot + PostgreSQL + Redis.
- [ ] **Bài 100:** Tổng kết & Checklist chuẩn Production (Security, Logging, Migration, Healthcheck, Test).

## Phần 11: Chuyên đề ôn thi chứng chỉ VMware / Broadcom Spring Certified Professional (Bài 101 – 115)
- [ ] **Bài 101:** Container Internals: `BeanFactory` vs `ApplicationContext`, `BeanFactoryPostProcessor` vs `BeanPostProcessor`.
- [ ] **Bài 102:** Spring Proxy Internals: JDK Dynamic Proxy vs CGLIB, `@Configuration(proxyBeanMethods = true/false)`.
- [ ] **Bài 103:** Bẫy Self-Invocation trong `@Transactional`, `@Async`, `@Cacheable` và cách khắc phục.
- [ ] **Bài 104:** SpEL (Spring Expression Language) chuyên sâu: truy cập bean, thuộc tính, method, collection projection/selection.
- [ ] **Bài 105:** Spring AOP chuyên sâu: Advice types (`@Before`, `@After`, `@AfterReturning`, `@AfterThrowing`, `@Around`), `JoinPoint` vs `ProceedingJoinPoint`.
- [ ] **Bài 106:** Cú pháp Pointcut Designators: `execution()`, `within()`, `@annotation()`, `@target()`, `@args()`, kết hợp `&&`, `||`, `!`.
- [ ] **Bài 107:** `JdbcTemplate` & `NamedParameterJdbcTemplate`: `RowMapper`, `ResultSetExtractor`, `RowCallbackHandler`.
- [ ] **Bài 108:** Cây ngoại lệ `DataAccessException` (unchecked) và cách Spring dịch lỗi SQL vendor sang exception chuẩn.
- [ ] **Bài 109:** `@Transactional` chuyên sâu cho bài thi: 7 mức `Propagation` (`REQUIRED`, `REQUIRES_NEW`, `NESTED`, ...), `Isolation`, `timeout`, `noRollbackFor`.
- [ ] **Bài 110:** Auto-Configuration Internals: `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` & tự viết 1 Custom Starter.
- [ ] **Bài 111:** Các `@Conditional*` nâng cao (`@ConditionalOnClass`, `@ConditionalOnMissingBean`, `@ConditionalOnBean`, `@ConditionalOnWebApplication`).
- [ ] **Bài 112:** PropertySource & Relaxed Binding: 15+ tầng ưu tiên nguồn cấu hình trong Spring Boot.
- [ ] **Bài 113:** Spring Security Filter Chain Internals: `DelegatingFilterProxy`, `FilterChainProxy`, thứ tự filter, `SecurityContextPersistence`/`SecurityContextHolderFilter`.
- [ ] **Bài 114:** Actuator chuyên sâu cho bài thi: `HealthIndicator`, custom `/actuator` `@Endpoint`, `MeterRegistry` (Micrometer).
- [ ] **Bài 115:** Tổng ôn & Thi thử: 50 câu hỏi trắc nghiệm bẫy thường gặp chuẩn kỳ thi Spring Certified Professional.

---

## Quy chuẩn học, tạo bài và theo dõi tiến độ

Phần này là hướng dẫn chính cho mọi phiên làm việc tiếp theo. Khi tiếp tục trong một cửa sổ hoặc phiên mới, hãy đọc `SPRING_BOOT_ROADMAP.md` này, kiểm tra trạng thái roadmap và đọc `README.md`/code của bài đang học trước khi sửa file hoặc giao bước tiếp theo. Không dựa riêng vào lịch sử chat.

### Cách tổ chức file cho mỗi bài

- Mỗi bài chính có đúng một folder ở thư mục gốc của project, tên theo dạng `TRANG-THAI-bai-NN-ten-chu-de` (dùng 2 chữ số cho bài 01–99, 3 chữ số cho bài 100–115, ví dụ `⏳-bai-01-auto-configuration` hoặc `⏳-bai-101-container-internals`). Dùng tiền tố `⏳-` khi bài chưa hoàn thành; khi người học hoàn thành bài, đổi tiền tố thành `✅-` (ví dụ `✅-bai-01-auto-configuration`) và cập nhật tất cả liên kết tới folder. Bài bổ sung không thuộc 115 bài dùng dạng `TRANG-THAI-bo-sung-ten-chu-de`.
- Mỗi folder bài có `README.md` (và có thể kèm tài liệu/ví dụ phụ không biên dịch cùng Maven như file `.http`, SQL mẫu hoặc ghi chú).
- `README.md` của bài gồm: mục tiêu; giải thích từ cơ bản đến nâng cao; ví dụ nhỏ có thể chạy; bẫy/ghi chú thi chứng chỉ khi liên quan; bài tập thực hành theo từng bước; lệnh build/test/chạy API; kết quả hoặc tiêu chí tự kiểm tra; checklist hoàn thành.
- Mã nguồn Spring Boot có thể chạy và kiểm thử đặt theo cấu trúc Maven chuẩn trong `src\main\java\com\example\demo\...`, `src\main\resources\...` và `src\test\java\com\example\demo\...` (tổ chức theo package/module phù hợp từng bài để tránh xung đột bean hoặc endpoint giữa các bài). Đặt ví dụ minh họa riêng biệt với file bài tập của người học; không trộn lời giải mẫu vào file bài tập.
- File bài tập của người học (ví dụ `*Practice.java`, controller/service khung hoặc `*Tests.java`) ban đầu chỉ là khung ngắn với các mốc bước/`TODO` comment để người học tự viết code. Không điền sẵn toàn bộ lời giải trước khi người học thử.
- Thêm link từ mục bài tương ứng trong roadmap tới `./TRANG-THAI-bai-NN-ten-chu-de/README.md`. Không tạo hàng loạt folder/bài chưa được yêu cầu.
- Giữ nguyên code và thay đổi của người học. Trước khi sửa file đã có, đọc nội dung hiện tại; không ghi đè bài làm để thay bằng lời giải nếu chưa được đồng ý.

### Cách soạn và dạy một bài

1. Đi đúng thứ tự trong roadmap, trừ khi người học chọn bài ôn. Khi bắt đầu bài mới, kiểm tra folder/file bài và code liên quan trong `src\` đã tồn tại để tiếp tục đúng trạng thái, không tạo trùng.
2. Giải thích khái niệm bằng lời dễ hiểu và ví dụ ngắn trước. Giới thiệu mục đích sử dụng thực tế trong ứng dụng Spring Boot trước các chi tiết nâng cao/bẫy thi; nêu rõ chỗ nào là hành vi chuẩn của Spring Framework / Spring Boot (kèm lưu ý phiên bản Spring Boot 4.x nếu có) và chỗ nào là quy ước thiết kế.
3. Chia bài code thành các bước nhỏ, mỗi bước thêm một ý (cấu hình, bean, endpoint, validation hoặc test) và có kết quả mong đợi. Dùng một module/bài tập xuyên suốt trong phần khi phù hợp.
4. Trong hội thoại, chỉ giao bước hiện tại; đợi người học viết/chạy và gửi code hoặc kết quả rồi mới giao bước kế. Không đưa toàn bộ lời giải ngay, trừ khi người học yêu cầu.
5. Nếu người học thấy khó hiểu, dừng phần mới; giải thích lại bằng ví dụ cụ thể hoặc tình huống thực tế, rồi cho một bước nhỏ để thử. Không chỉ lặp lại định nghĩa.
6. Khi người học gửi file hoặc báo đã làm xong để kiểm tra: đọc đúng file trong `src\` hoặc folder bài, đối chiếu yêu cầu từng bước, chạy test/build hoặc kiểm thử endpoint nếu khả thi, chỉ ra phần đúng và lỗi cụ thể. Không tự sửa bài làm trừ khi được yêu cầu; nếu sửa, nói rõ điều gì đã thay đổi.
7. Với lỗi biên dịch, lỗi khởi động `ApplicationContext` hoặc test thất bại, giải thích nguyên nhân từ log/stack trace và yêu cầu người học thử sửa trước. Không đánh dấu hoàn thành chỉ vì file tồn tại hoặc code minh họa chạy được.

### Biên dịch, chạy ứng dụng và kiểm tra

- Dùng Java 21, Spring Boot 4.2.0 và Maven Wrapper (`.\mvnw.cmd`) cho roadmap này; trình bày lệnh PowerShell với dấu `\`:

  ```powershell
  .\mvnw.cmd test-compile
  .\mvnw.cmd test
  .\mvnw.cmd spring-boot:run
  ```

- Khi cần chạy một class test cụ thể để phản hồi nhanh:

  ```powershell
  .\mvnw.cmd test -Dtest=DemoApplicationTests
  ```

- Khi kiểm tra API HTTP đang chạy (ví dụ qua `curl.exe` hoặc `MockMvc`), kiểm tra status code, header và body thực tế; không khẳng định đã chạy nếu chưa chạy.
- Thư mục `target\` là output biên dịch/đóng gói của Maven, không phải mã nguồn bài học và không sửa trực tiếp file trong `target\`.
- Bài tập có thể nêu kết quả kỳ vọng (HTTP response, log khởi động, kết quả test) để người học đối chiếu, nhưng không tiết lộ lời giải đầy đủ trong phần hướng dẫn trước khi người học thử.

### Tiến độ và dấu hoàn thành

- Checkbox trong roadmap là trạng thái tiến độ chính thức. Mỗi bài chưa hoàn thành để `[ ]`; chỉ chuyển thành `[x]` sau khi người học hiểu phần chính, tự hoàn thành bài code/test và vượt qua câu hỏi kiểm tra. Nếu người học muốn đánh dấu khác, làm theo yêu cầu rõ ràng của họ.
- Khi hoàn thành bài, đổi tiền tố folder bài từ `⏳-` sang `✅-`, cập nhật liên kết tương ứng trong roadmap và cập nhật checkbox trong `README.md` của bài (nếu có checklist). Không đánh dấu trước khi kiểm tra; nếu bài tập thực hành được thêm sau đó, trạng thái phải phản ánh việc người học đã làm bài thực hành đó chưa.
- Sau khi hoàn tất, phản hồi ngắn gọn điều đã kiểm tra, file đã cập nhật và tên bài tiếp theo. Luôn dùng link Markdown tới file hiện có khi nhắc đường dẫn.

### Bắt đầu hoặc tiếp tục học

Người học có thể nhắn *"Bài 1"*, *"Học Spring Boot Bài 1"* hoặc gửi file để kiểm tra. Trước khi hành động, xác định bài hiện tại từ `SPRING_BOOT_ROADMAP.md` và file trong folder bài / `src\`. Nếu đang có bài tập dở, tiếp tục đúng bước đó thay vì khởi tạo lại bài.
