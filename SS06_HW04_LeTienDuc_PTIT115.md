## BÀI 4: Thực hành Tích hợp API Vận chuyển Bất đồng bộ

## 1. Prompt học tập kiến thức kỹ thuật nâng cao

```text
Hãy đóng vai trò là Senior Java Backend Developer kiêm Technical Mentor chuyên về Spring Boot, Spring WebFlux và tích hợp API bên thứ ba.

Bối cảnh:
Trong hệ thống thương mại điện tử SpeedyCart, sau khi khách hàng đặt hàng thành công, hệ thống cần gửi thông tin đơn hàng sang API của đơn vị vận chuyển như Giao Hàng Nhanh hoặc Viettel Post. Để không làm chậm luồng xử lý chính của người dùng, Tech Lead yêu cầu việc gọi API vận chuyển phải được thực hiện theo cơ chế bất đồng bộ và non-blocking bằng WebClient của Spring WebFlux.

Tôi là người mới chưa từng dùng WebClient, vì vậy hãy hướng dẫn theo hướng dễ hiểu nhưng vẫn đủ sâu để áp dụng vào dự án thật.

Yêu cầu đầu ra:

1. Level-based Explanation:
   - Cấp độ 1: Giải thích cơ chế bất đồng bộ và non-blocking của WebClient cho người mới bắt đầu bằng ví dụ đời thường, ví dụ như đặt món ăn tại nhà hàng.
   - Cấp độ 2: Giải thích cho Senior Developer bằng thuật ngữ chuyên sâu như Event Loop, Reactive Streams, Mono, Flux, Backpressure và Netty.

2. Comparative Analysis:
   Lập bảng so sánh chi tiết giữa RestTemplate và WebClient theo các tiêu chí:
   - Cơ chế xử lý Blocking hay Non-blocking.
   - Mức tiêu thụ Thread.
   - Mức tiêu thụ RAM.
   - Khả năng xử lý 10,000 yêu cầu đồng thời.
   - Số lượng kết nối tối đa khi hệ thống tải cao.
   - Mức độ phù hợp với tích hợp API vận chuyển bên thứ ba.

3. Practical Examples:
   Viết class Java Spring Boot `DeliveryIntegrationService` sử dụng `WebClient` để gửi thông tin đơn hàng sang API vận chuyển bằng POST request.

4. Ràng buộc kỹ thuật:
   - Dùng WebClient.
   - Cấu hình Connection Timeout là 5 giây.
   - Có cơ chế Retry tự động 3 lần nếu gặp lỗi mạng hoặc Timeout.
   - Nếu retry thất bại thì ném ra ngoại lệ rõ ràng.
   - Ghi log bằng `@Slf4j`.
   - Code dễ đọc, dễ bảo trì.
   - Có DTO mẫu `DeliveryOrderRequest` và `DeliveryOrderResponse`.
   - Không dùng `RestTemplate`.

5. Kết luận:
   Hãy giải thích khi nào nên dùng WebClient và khi nào không nên dùng WebClient.
```

---

## 2. Minh chứng chạy thực tế — Log phản hồi AI mẫu

````text
AI Response:

1. Level-based Explanation

Cấp độ 1: Giải thích cho người mới bắt đầu

Hãy tưởng tượng bạn đi ăn ở một nhà hàng.

Nếu nhà hàng xử lý theo kiểu blocking giống RestTemplate:
- Bạn gọi món.
- Nhân viên đứng chờ ở bàn của bạn cho đến khi bếp nấu xong.
- Trong lúc chờ, nhân viên đó không phục vụ được bàn khác.
- Nếu có 10,000 khách cùng gọi món, nhà hàng cần rất nhiều nhân viên.

Nếu xử lý theo kiểu non-blocking giống WebClient:
- Bạn gọi món.
- Nhân viên ghi order rồi chuyển cho bếp.
- Nhân viên không đứng chờ món của bạn.
- Trong lúc bếp nấu, nhân viên tiếp tục phục vụ bàn khác.
- Khi món xong, hệ thống báo lại và nhân viên mang món ra.

Trong hệ thống SpeedyCart, WebClient giúp gửi request sang API vận chuyển mà không giữ chặt thread trong lúc chờ phản hồi. Nhờ vậy, hệ thống có thể xử lý nhiều đơn hàng đồng thời hơn.

Cấp độ 2: Giải thích cho Senior Developer

WebClient là HTTP client reactive của Spring WebFlux, hoạt động theo mô hình non-blocking I/O. Thay vì mỗi request chiếm một thread trong suốt thời gian chờ response, WebClient sử dụng event loop, thường dựa trên Reactor Netty.

Khi gọi API, WebClient trả về Mono hoặc Flux:
- Mono đại diện cho 0 hoặc 1 kết quả bất đồng bộ.
- Flux đại diện cho 0 đến nhiều kết quả bất đồng bộ.

Reactive Streams giúp xử lý dữ liệu theo pipeline bất đồng bộ, hỗ trợ backpressure để consumer có thể kiểm soát tốc độ nhận dữ liệu. Điều này rất hữu ích trong hệ thống tải cao, nơi nhiều request HTTP outbound được gửi đến đối tác vận chuyển.

Với WebClient, thread không bị block trong lúc chờ network I/O. Khi response quay về, event loop sẽ kích hoạt callback trong reactive pipeline để xử lý tiếp.

2. Bảng so sánh RestTemplate và WebClient

| Tiêu chí | RestTemplate | WebClient |
|---|---|---|
| Cơ chế xử lý | Blocking I/O | Non-blocking I/O |
| Mô hình xử lý | Một request thường giữ một thread cho đến khi có response | Thread không bị giữ trong lúc chờ I/O |
| Tiêu thụ Thread | Cao khi có nhiều request đồng thời | Thấp hơn nhờ event loop |
| Tiêu thụ RAM | Cao hơn nếu phải tạo nhiều thread | Thấp hơn vì cần ít thread hơn |
| Xử lý 10,000 request đồng thời | Khó mở rộng, dễ cạn thread pool | Phù hợp hơn với tải cao và nhiều I/O |
| Số lượng kết nối tối đa | Bị giới hạn mạnh bởi thread pool và connection pool | Có thể xử lý nhiều kết nối hơn nếu cấu hình connection pool phù hợp |
| Retry/Timeout | Có thể làm được nhưng thường cần cấu hình thêm | Hỗ trợ tốt trong reactive pipeline |
| Phù hợp API vận chuyển | Phù hợp hệ thống nhỏ hoặc tải thấp | Phù hợp hệ thống nhiều đơn hàng, cần gọi API bất đồng bộ |
| Trạng thái hiện đại | Cũ hơn, ít phù hợp hệ thống reactive | Được khuyến nghị cho non-blocking integration |

3. Mã nguồn Java Spring Boot DeliveryIntegrationService

```java
package com.speedycart.delivery;

import io.netty.channel.ChannelOption;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.MediaType;
import org.springframework.http.client.reactive.ReactorClientHttpConnector;
import org.springframework.stereotype.Service;
import org.springframework.web.reactive.function.client.WebClient;
import reactor.core.Exceptions;
import reactor.core.publisher.Mono;
import reactor.netty.http.client.HttpClient;
import reactor.util.retry.Retry;

import java.math.BigDecimal;
import java.time.Duration;

@Slf4j
@Service
public class DeliveryIntegrationService {

    private final WebClient webClient;

    public DeliveryIntegrationService(WebClient.Builder webClientBuilder) {
        HttpClient httpClient = HttpClient.create()
                .option(ChannelOption.CONNECT_TIMEOUT_MILLIS, 5000)
                .responseTimeout(Duration.ofSeconds(5));

        this.webClient = webClientBuilder
                .baseUrl("https://api.delivery-partner.example.com")
                .clientConnector(new ReactorClientHttpConnector(httpClient))
                .build();
    }

    public Mono<DeliveryOrderResponse> sendOrderToDeliveryPartner(DeliveryOrderRequest request) {
        log.info("Sending order to delivery partner. orderId={}", request.getOrderId());

        return webClient.post()
                .uri("/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .bodyValue(request)
                .retrieve()
                .bodyToMono(DeliveryOrderResponse.class)
                .timeout(Duration.ofSeconds(5))
                .retryWhen(
                        Retry.backoff(3, Duration.ofSeconds(1))
                                .filter(this::isRetryableException)
                                .doBeforeRetry(retrySignal ->
                                        log.warn(
                                                "Retry sending order. orderId={}, attempt={}, reason={}",
                                                request.getOrderId(),
                                                retrySignal.totalRetries() + 1,
                                                retrySignal.failure().getMessage()
                                        )
                                )
                )
                .doOnSuccess(response ->
                        log.info(
                                "Send order success. orderId={}, trackingCode={}",
                                request.getOrderId(),
                                response.getTrackingCode()
                        )
                )
                .doOnError(error ->
                        log.error(
                                "Send order failed after retries. orderId={}, reason={}",
                                request.getOrderId(),
                                error.getMessage()
                        )
                )
                .onErrorMap(error ->
                        new DeliveryIntegrationException(
                                "Cannot send order to delivery partner after retries",
                                error
                        )
                );
    }

    private boolean isRetryableException(Throwable throwable) {
        Throwable actual = Exceptions.unwrap(throwable);

        return actual instanceof java.util.concurrent.TimeoutException
                || actual instanceof java.io.IOException
                || actual instanceof reactor.netty.http.client.PrematureCloseException;
    }
}

@Data
@NoArgsConstructor
@AllArgsConstructor
class DeliveryOrderRequest {
    private String orderId;
    private String customerName;
    private String customerPhone;
    private String address;
    private BigDecimal totalAmount;
    private BigDecimal weight;
}

@Data
@NoArgsConstructor
@AllArgsConstructor
class DeliveryOrderResponse {
    private String partnerOrderId;
    private String trackingCode;
    private String status;
    private String message;
}

class DeliveryIntegrationException extends RuntimeException {
    public DeliveryIntegrationException(String message, Throwable cause) {
        super(message, cause);
    }
}
````

4. Cách gọi service trong luồng đặt hàng

```java
public Mono<Void> placeOrder(Order order) {
    // 1. Lưu đơn hàng vào database nội bộ
    // 2. Trả phản hồi thành công cho người dùng
    // 3. Gửi thông tin vận chuyển bất đồng bộ

    DeliveryOrderRequest request = new DeliveryOrderRequest(
            order.getId(),
            order.getCustomerName(),
            order.getCustomerPhone(),
            order.getAddress(),
            order.getTotalAmount(),
            order.getWeight()
    );

    return deliveryIntegrationService
            .sendOrderToDeliveryPartner(request)
            .then();
}
```

Lưu ý:
Nếu dự án đang dùng Spring MVC truyền thống, có thể gọi bất đồng bộ bằng cách subscribe sau khi đơn hàng đã được lưu:

```java
deliveryIntegrationService.sendOrderToDeliveryPartner(request)
        .subscribe(
                response -> log.info("Delivery synced successfully"),
                error -> log.error("Delivery sync failed", error)
        );
```

Tuy nhiên, trong hệ thống production, nên ưu tiên kết hợp Message Queue như RabbitMQ hoặc Kafka để tránh mất event khi service bị crash.

5. Kết luận

Nên dùng WebClient khi:

* Hệ thống cần gọi API bên ngoài nhiều.
* Request chủ yếu là network I/O.
* Cần xử lý số lượng lớn request đồng thời.
* Muốn tận dụng non-blocking I/O và reactive pipeline.

Không nên dùng WebClient nếu:

* Dự án nhỏ, tải thấp.
* Team chưa quen reactive programming.
* Luồng xử lý chủ yếu là blocking JDBC hoặc xử lý CPU-heavy.
* Không có nhu cầu xử lý đồng thời lớn.

Đối với SpeedyCart, WebClient là lựa chọn phù hợp để tích hợp API vận chuyển bất đồng bộ. Tuy nhiên, để hệ thống bền vững hơn, nên kết hợp WebClient với hàng đợi message queue nhằm đảm bảo đơn hàng không bị mất khi API vận chuyển tạm thời bị lỗi.

```
```
