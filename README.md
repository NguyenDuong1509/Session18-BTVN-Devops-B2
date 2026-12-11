# Session 18 - Bài tập 2: Theo vết Request với MDC (Mapped Diagnostic Context)

Gắn một `requestId` (TraceId) duy nhất cho mỗi request để mọi dòng log của cùng request đều có chung một UUID, dễ filter trên Kibana.

## 1. Nguyên nhân lỗi
```java
String requestId = UUID.randomUUID().toString();
// Lỗi: sinh UUID nhưng quên bỏ vào MDC context của Logback
filterChain.doFilter(request, response);
```
UUID chỉ là biến cục bộ, Logback không biết đến nó nên log không có thông tin request. Khi nhiều request chạy song song, log bị trộn lẫn và không biết dòng `Transaction Failed` thuộc về user nào.

## 2. Sửa filter: `src/main/java/com/storex/common/filter/RequestIdFilter.java`
```java
@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public class RequestIdFilter extends OncePerRequestFilter {

    public static final String MDC_KEY = "requestId";
    public static final String HEADER_NAME = "X-Request-Id";

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
                                    FilterChain filterChain) throws ServletException, IOException {
        String requestId = request.getHeader(HEADER_NAME);      // dùng lại nếu gateway đã gửi
        if (!StringUtils.hasText(requestId)) {
            requestId = UUID.randomUUID().toString();
        }

        MDC.put(MDC_KEY, requestId);                            // ĐÃ SỬA: đưa vào MDC
        response.setHeader(HEADER_NAME, requestId);             // trả về cho client

        try {
            filterChain.doFilter(request, response);
        } finally {
            MDC.remove(MDC_KEY);                                // bắt buộc xoá
        }
    }
}
```
- `MDC.put(...)`: MDC gắn với **thread hiện tại**, mọi log trong thread xử lý request đều đọc được `requestId`.
- `finally { MDC.remove(...) }`: thread của Tomcat được tái sử dụng; nếu không xoá, request sau sẽ dính `requestId` của request trước.
- `@Order(HIGHEST_PRECEDENCE)`: filter chạy đầu tiên để log của các filter/handler phía sau cũng có `requestId`.
- Header `X-Request-Id`: nhận từ API Gateway (trace xuyên nhiều service) và trả về cho client, để khi user báo lỗi có thể tìm đúng log.

## 3. Cấu hình `src/main/resources/logback-spring.xml`
```xml
<property name="LOG_PATTERN"
          value="[%X{requestId:--}] %d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n"/>

<appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
    <encoder>
        <pattern>${LOG_PATTERN}</pattern>
    </encoder>
</appender>

<!-- File JSON cho ELK: LogstashEncoder đưa key MDC thành field "requestId" -->
<appender name="JSON_FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
    <file>logs/app.json</file>
    ...
    <encoder class="net.logstash.logback.encoder.LogstashEncoder">
        <includeMdcKeyName>requestId</includeMdcKeyName>
    </encoder>
</appender>
```
- `%X{requestId}`: in giá trị `requestId` từ MDC ở đầu mỗi dòng log.
- `:--`: giá trị mặc định là `-` cho log không thuộc request nào (ví dụ log khởi động ứng dụng).

## 4. Chạy thử
```bash
mvn spring-boot:run
```
Gửi 3 request **cùng lúc** (request của `u02` có số tiền > 1.000.000 nên bị `Transaction Failed`; request của `u03` tự gửi kèm `X-Request-Id`):
```bash
curl -i "http://localhost:8080/api/payments/pay?userId=u01&orderId=ORD-001&amount=150000" &
curl -i "http://localhost:8080/api/payments/pay?userId=u02&orderId=ORD-002&amount=5000000" &
curl -i -H "X-Request-Id: gateway-trace-123" "http://localhost:8080/api/payments/pay?userId=u03&orderId=ORD-003&amount=99000" &
```

## 5. Kết quả
Log 3 request đan xen nhau nhưng mỗi dòng đều có `requestId` ở đầu:
```
[821ff558-03c9-4504-8566-cf40275037b3] 11:22:25.461 [http-nio-8080-exec-2] INFO  PaymentController - Nhan request thanh toan tu user u01
[821ff558-03c9-4504-8566-cf40275037b3] 11:22:25.468 [http-nio-8080-exec-2] INFO  PaymentService    - User u01 bat dau thanh toan don hang ORD-001, so tien 150000
[821ff558-03c9-4504-8566-cf40275037b3] 11:22:25.468 [http-nio-8080-exec-2] INFO  PaymentService    - Kiem tra so du tai khoan cua user u01
[e622dbe3-71ca-48c6-8af0-b26758a9642b] 11:22:25.476 [http-nio-8080-exec-3] INFO  PaymentController - Nhan request thanh toan tu user u02
[e622dbe3-71ca-48c6-8af0-b26758a9642b] 11:22:25.477 [http-nio-8080-exec-3] INFO  PaymentService    - User u02 bat dau thanh toan don hang ORD-002, so tien 5000000
[e622dbe3-71ca-48c6-8af0-b26758a9642b] 11:22:25.477 [http-nio-8080-exec-3] INFO  PaymentService    - Kiem tra so du tai khoan cua user u02
[gateway-trace-123]                    11:22:25.502 [http-nio-8080-exec-4] INFO  PaymentController - Nhan request thanh toan tu user u03
[gateway-trace-123]                    11:22:25.503 [http-nio-8080-exec-4] INFO  PaymentService    - User u03 bat dau thanh toan don hang ORD-003, so tien 99000
[gateway-trace-123]                    11:22:25.504 [http-nio-8080-exec-4] INFO  PaymentService    - Kiem tra so du tai khoan cua user u03
[821ff558-03c9-4504-8566-cf40275037b3] 11:22:25.527 [http-nio-8080-exec-2] INFO  PaymentService    - Gui request toi cong thanh toan, transactionId=a2c998e8-...
[e622dbe3-71ca-48c6-8af0-b26758a9642b] 11:22:25.542 [http-nio-8080-exec-3] ERROR PaymentService    - Transaction Failed: so du khong du cho don hang ORD-002
[e622dbe3-71ca-48c6-8af0-b26758a9642b] 11:22:25.543 [http-nio-8080-exec-3] WARN  PaymentController - Tra ve loi cho user u02: Transaction Failed
[gateway-trace-123]                    11:22:25.558 [http-nio-8080-exec-4] INFO  PaymentService    - Gui request toi cong thanh toan, transactionId=040fef56-...
[821ff558-03c9-4504-8566-cf40275037b3] 11:22:25.589 [http-nio-8080-exec-2] INFO  PaymentService    - Thanh toan thanh cong don hang ORD-001
[gateway-trace-123]                    11:22:25.620 [http-nio-8080-exec-4] INFO  PaymentService    - Thanh toan thanh cong don hang ORD-003
```
→ Dòng `Transaction Failed` có `requestId = e622dbe3-...`; lọc theo ID này sẽ thấy ngay đó là request của **user u02**, đơn `ORD-002`.

Response header cũng trả về đúng ID tương ứng:
```
X-Request-Id: 821ff558-03c9-4504-8566-cf40275037b3
X-Request-Id: e622dbe3-71ca-48c6-8af0-b26758a9642b
X-Request-Id: gateway-trace-123
```

File JSON `logs/app.json` có field `requestId` riêng:
```json
{"@timestamp":"2026-12-11T11:22:25.5422103+07:00","message":"Transaction Failed: so du khong du cho don hang ORD-002","logger_name":"com.storex.payment.PaymentService","thread_name":"http-nio-8080-exec-3","level":"ERROR","requestId":"e622dbe3-71ca-48c6-8af0-b26758a9642b","app_name":"storex-backend"}
```
Trên Kibana chỉ cần filter KQL: `requestId : "e622dbe3-71ca-48c6-8af0-b26758a9642b"` để xem toàn bộ log của giao dịch lỗi.

## Lưu ý
MDC lưu theo thread. Nếu xử lý tiếp bằng `@Async`, `CompletableFuture` hoặc thread pool riêng, cần copy MDC sang thread mới
(`MDC.getCopyOfContextMap()` / `MDC.setContextMap(...)`, hoặc dùng `TaskDecorator`), nếu không log ở thread đó sẽ mất `requestId`.
