# BÀI 4: THỰC HÀNH TÍCH HỢP API VẬN CHUYỂN BẤT ĐỒNG BỘ (TECHNICAL LEARNING PROMPTS)

# 1. Phân tích bối cảnh

Trong hệ thống SpeedyCart, sau khi khách hàng đặt hàng thành công, hệ thống cần gửi thông tin đơn hàng sang hệ thống vận chuyển của đối tác (GHN, Viettel Post,...).

Nếu sử dụng cách gọi API đồng bộ (Blocking):

```text
Đặt hàng
    ↓
Chờ API vận chuyển phản hồi
    ↓
Trả kết quả cho khách hàng
```

Người dùng phải chờ hệ thống vận chuyển phản hồi mới hoàn tất đơn hàng.

Điều này gây ra:

- Tăng thời gian phản hồi.
- Giảm trải nghiệm người dùng.
- Lãng phí tài nguyên Thread.
- Khó mở rộng khi số lượng đơn hàng tăng cao.

Vì vậy cần sử dụng WebClient của Spring WebFlux để thực hiện giao tiếp bất đồng bộ (Asynchronous) và Non-blocking.

---

# 2. Prompt học tập kiến thức kỹ thuật nâng cao

## Vai trò (Role)

Bạn là Senior Java Architect và Spring WebFlux Expert có kinh nghiệm xây dựng hệ thống Microservices xử lý hàng triệu request mỗi ngày.

## Nhiệm vụ (Task)

Hướng dẫn tôi học WebClient trong Spring WebFlux từ cơ bản đến nâng cao và cung cấp mã nguồn thực tế để tích hợp API vận chuyển bất đồng bộ.

## Bối cảnh (Context)

Tôi đang xây dựng hệ thống thương mại điện tử SpeedyCart.

Sau khi đơn hàng được tạo thành công, hệ thống cần gửi thông tin sang API vận chuyển của đối tác.

Yêu cầu:

- Không làm chậm luồng xử lý chính.
- Gọi API bất đồng bộ.
- Có khả năng chịu lỗi.
- Có Retry khi mạng gặp sự cố.

---

## Phần 1 - Level-based Explanation

Hãy giải thích cơ chế hoạt động của WebClient ở 2 cấp độ:

### Level 1 - Beginner

Sử dụng ví dụ đời thực như:

- Nhà hàng
- Đặt món ăn
- Gọi điện
- Shipper

Không dùng thuật ngữ kỹ thuật phức tạp.

### Level 2 - Senior Developer

Giải thích bằng các khái niệm:

- Event Loop
- Non-blocking IO
- Reactive Streams
- Backpressure
- Mono
- Flux
- Netty

Mô tả luồng xử lý từ lúc gửi request đến khi nhận response.

---

## Phần 2 - Comparative Analysis

Lập bảng so sánh:

### RestTemplate

- Blocking
- Mỗi request giữ một thread

### WebClient

- Non-blocking
- Event Loop

So sánh theo:

- Số lượng Thread
- RAM tiêu thụ
- CPU Utilization
- Throughput
- Độ trễ
- Khả năng xử lý 10.000 request đồng thời
- Khả năng mở rộng

---

## Phần 3 - Practical Example

Viết class:

```java
DeliveryIntegrationService
```

Yêu cầu:

### Sử dụng

```java
WebClient
```

### Thực hiện

POST request gửi thông tin đơn hàng.

### Cấu hình

Connection Timeout:

```java
5 giây
```

### Retry

Tự động retry:

```text
3 lần
```

Nếu gặp:

- Timeout
- Connection Reset
- Network Error

### Logging

Sử dụng:

```java
@Slf4j
```

Ghi log:

- Request gửi đi
- Retry
- Thành công
- Thất bại

### Kết quả

Trả về:

```java
Mono<DeliveryResponse>
```

### Code yêu cầu

- WebClientConfig
- DeliveryIntegrationService
- DTO Request
- DTO Response

---

## Định dạng đầu ra

1. Giải thích Beginner.
2. Giải thích Senior.
3. Bảng so sánh RestTemplate và WebClient.
4. Source code hoàn chỉnh.
5. Best Practices.
6. Kết luận.

---

# 3. Minh chứng chạy thực tế

## Level 1 - Beginner

Hãy tưởng tượng bạn đi ăn tại một nhà hàng.

### RestTemplate (Blocking)

Bạn gọi món.

```text
Khách → Gọi món
        ↓
Đứng chờ
        ↓
Nhận món
        ↓
Làm việc tiếp
```

Trong thời gian chờ món ăn:

- Bạn không làm gì khác.
- Bàn ăn bị chiếm.

Tương tự:

```text
Thread bị giữ lại
```

cho đến khi API phản hồi.

---

### WebClient (Non-blocking)

Bạn gọi món.

```text
Khách → Gọi món
        ↓
Nhận số thứ tự
        ↓
Đi làm việc khác
        ↓
Nhà hàng gọi khi món hoàn thành
```

Trong lúc chờ:

- Bạn vẫn làm việc khác.
- Không bị giữ lại.

Đây chính là:

```text
Non-blocking
```

---

## Level 2 - Senior Developer

### RestTemplate

Luồng xử lý:

```text
Request
    ↓
Thread A
    ↓
Socket Wait
    ↓
Response
    ↓
Release Thread
```

Một request giữ một thread.

Nếu:

```text
10.000 request
```

thì có thể cần hàng nghìn thread.

---

### WebClient

Sử dụng:

```text
Spring WebFlux
    ↓
Project Reactor
    ↓
Netty
```

Kiến trúc:

```text
Request
    ↓
Event Loop
    ↓
Non-blocking IO
    ↓
Callback
    ↓
Response
```

Không giữ thread khi chờ IO.

---

### Mono

Đại diện:

```text
0 hoặc 1 kết quả
```

Ví dụ:

```java
Mono<DeliveryResponse>
```

---

### Flux

Đại diện:

```text
0 đến N kết quả
```

Ví dụ:

```java
Flux<Order>
```

---

### Reactive Streams

Dữ liệu được đẩy theo dòng (stream).

Có cơ chế:

```text
Backpressure
```

để tránh consumer bị quá tải.

---

### Event Loop

Một số ít thread xử lý rất nhiều kết nối:

```text
Event Loop Thread
    ↓
Connection 1
Connection 2
Connection 3
...
Connection 10000
```

---

# Bảng so sánh

| Tiêu chí                  | RestTemplate | WebClient    |
| ------------------------- | ------------ | ------------ |
| Mô hình                   | Blocking     | Non-blocking |
| Thread mỗi request        | 1            | Không        |
| Thread cho 10.000 request | ~10.000      | ~10-50       |
| RAM tiêu thụ              | Rất cao      | Thấp         |
| CPU Utilization           | Trung bình   | Tối ưu       |
| Throughput                | Trung bình   | Cao          |
| Độ trễ                    | Cao          | Thấp         |
| Khả năng mở rộng          | Hạn chế      | Rất cao      |
| Phù hợp Microservice      | Trung bình   | Rất tốt      |

---

# WebClientConfig

```java
import io.netty.channel.ChannelOption;
import io.netty.handler.timeout.ReadTimeoutHandler;

import java.time.Duration;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import org.springframework.http.client.reactive.ReactorClientHttpConnector;

import org.springframework.web.reactive.function.client.WebClient;

import reactor.netty.http.client.HttpClient;

@Configuration
public class WebClientConfig {

    @Bean
    public WebClient deliveryWebClient() {

        HttpClient httpClient =
                HttpClient.create()
                        .option(
                                ChannelOption.CONNECT_TIMEOUT_MILLIS,
                                5000
                        )
                        .responseTimeout(
                                Duration.ofSeconds(5)
                        )
                        .doOnConnected(conn ->
                                conn.addHandlerLast(
                                        new ReadTimeoutHandler(5)
                                )
                        );

        return WebClient.builder()
                .clientConnector(
                        new ReactorClientHttpConnector(
                                httpClient
                        )
                )
                .baseUrl(
                        "https://api-delivery.example.com"
                )
                .build();
    }
}
```

---

# DeliveryRequest

```java
import lombok.Data;

@Data
public class DeliveryRequest {

    private Long orderId;
    private Long customerId;
    private String receiverName;
    private String address;
}
```

---

# DeliveryResponse

```java
import lombok.Data;

@Data
public class DeliveryResponse {

    private String trackingCode;
    private String status;
}
```

---

# DeliveryIntegrationService

```java
import java.time.Duration;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

import org.springframework.stereotype.Service;

import org.springframework.web.reactive.function.client.WebClient;

import reactor.core.publisher.Mono;
import reactor.util.retry.Retry;

@Service
@Slf4j
@RequiredArgsConstructor
public class DeliveryIntegrationService {

    private final WebClient deliveryWebClient;

    public Mono<DeliveryResponse> createShipment(
            DeliveryRequest request) {

        log.info(
                "Sending shipment request. orderId={}",
                request.getOrderId()
        );

        return deliveryWebClient
                .post()
                .uri("/shipments")
                .bodyValue(request)
                .retrieve()
                .bodyToMono(
                        DeliveryResponse.class
                )
                .retryWhen(
                        Retry.fixedDelay(
                                3,
                                Duration.ofSeconds(2)
                        )
                        .doBeforeRetry(
                                retrySignal ->
                                        log.warn(
                                                "Retry attempt {} for orderId={}",
                                                retrySignal.totalRetries() + 1,
                                                request.getOrderId()
                                        )
                        )
                )
                .doOnSuccess(
                        response ->
                                log.info(
                                        "Shipment created successfully. trackingCode={}",
                                        response.getTrackingCode()
                                )
                )
                .doOnError(
                        ex ->
                                log.error(
                                        "Failed to create shipment. orderId={}",
                                        request.getOrderId(),
                                        ex
                                )
                );
    }
}
```

---

# Best Practices

### Nên sử dụng WebClient khi

- Microservices.
- API Gateway.
- High Concurrency.
- Event-driven System.

### Luôn cấu hình

- Timeout.
- Retry.
- Logging.
- Circuit Breaker.

### Kết hợp

```text
WebClient
+
Resilience4j
+
Reactive Programming
```

để đạt hiệu năng tối ưu.

---

# Kết luận

WebClient là giải pháp hiện đại thay thế RestTemplate trong Spring.

Ưu điểm lớn nhất:

```text
Non-blocking
↓
Ít Thread
↓
Ít RAM
↓
Xử lý hàng chục nghìn request đồng thời
```

Đối với SpeedyCart, việc tích hợp API vận chuyển bằng WebClient giúp giảm độ trễ của luồng đặt hàng và tăng khả năng mở rộng của hệ thống khi số lượng đơn hàng tăng cao.
