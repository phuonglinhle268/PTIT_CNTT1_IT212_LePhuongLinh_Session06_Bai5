# Bài 5: Thực hành Thiết kế Hệ thống 

## 1. Ý đồ thiết kế quy trình 3 bước

Hệ thống SpeedyCart sau khi hoàn tất đơn hàng không chỉ lưu dữ liệu mà còn phải thực hiện nhiều tác vụ phụ:

* Gửi Email xác nhận.
* Cộng điểm thành viên.
* Gửi thông báo cho kho hàng.

Nếu thực hiện đồng bộ (Synchronous):

```text
Order Service

↓

Send Email

↓

Update Loyalty

↓

Notify Warehouse

↓

Response User
```

Người dùng sẽ phải chờ rất lâu.

Do đó kiến trúc phù hợp là:

```text
Order Service

↓

Publish OrderCompletedEvent

↓

Kafka/RabbitMQ

↓

Email Service

↓

Loyalty Service

↓

Warehouse Service
```

Các dịch vụ hoạt động độc lập, dễ mở rộng và chịu lỗi tốt hơn.

Quy trình Prompt được thiết kế gồm:

1. So sánh Broker.
2. Phân tích kịch bản lỗi.
3. Sinh mã nguồn Production-ready.

# 2. BƯỚC 1 - Prompt tư vấn Broker

## Prompt

> Hãy đóng vai trò là System Architect.
>
> Tôi đang xây dựng hệ thống Event-Driven cho SpeedyCart.
>
> Sự kiện:
>
> ```text
> OrderCompletedEvent
> ```
>
> Hãy đề xuất:
>
> * Apache Kafka
> * RabbitMQ
>
> Lập bảng so sánh:
>
> * Throughput.
> * Scalability.
> * Durability.
> * Ordering.
> * Retry.
> * Use case phù hợp.
>
> Sau đó đưa ra khuyến nghị cho hệ thống thương mại điện tử quy mô lớn.

# 3. Log Chat Bước 1

## User

So sánh Kafka và RabbitMQ cho OrderCompletedEvent.

## AI

| Tiêu chí           | Kafka          | RabbitMQ    |
| ------------------ | -------------- | ----------- |
| Throughput         | Rất cao        | Cao         |
| Scalability        | Rất tốt        | Tốt         |
| Ordering           | Theo Partition | Theo Queue  |
| Retry              | Tốt            | Tốt         |
| Persistence        | Rất tốt        | Tốt         |
| Hàng triệu message | Phù hợp        | Hạn chế hơn |
| Replay Message     | Có             | Hạn chế     |


### Kafka

Ưu điểm:

```text
Throughput rất lớn.

Horizontal Scaling tốt.

Replay Event được.

Lưu trữ lâu dài.
```

### RabbitMQ

Ưu điểm:

```text
Routing linh hoạt.

Delay Queue.

Priority Queue.

Dễ triển khai.
```

---

### Kết luận

```text
SpeedyCart

↓

Kafka
```

Vì:

* Nhiều consumer.
* Event volume lớn.
* Dễ mở rộng.

# 4. BƯỚC 2 - Prompt What-if Scenario

## Prompt

> Hãy đóng vai trò System Reliability Engineer.
>
> Giả sử:
>
> ```text
> Email Service bị sập 3 tiếng.
> ```
>
> Hãy phân tích:
>
> 1. Tin nhắn Kafka có bị mất không?
>
> 2. Khi Email Service hoạt động lại:
>
> Làm thế nào để:
>
> ```text
> Mỗi Order
> ```

> Chỉ gửi

> Đúng 1 Email
>
> ```
>
> Không gửi trùng.
>
> Hãy đề xuất:
>
> - Idempotency Pattern.
> - Redis làm Key Store.
> - TTL.
> - Quy trình xử lý.
>
> Trả lời bằng sơ đồ text.
> ```

# 5. Log Chat Bước 2

## User

Email Service bị sập 3 tiếng thì sao?

## AI

Nếu:

```text
Kafka Persistence ON
```

Thì:

```text
Message KHÔNG bị mất.
```

Kafka lưu:

```text
Topic

↓

Segment File

↓

Disk
```

Khi Email Service hoạt động lại:

```text
Kafka

↓

Read Offset cũ

↓

Consume tiếp.
```

## Chống gửi email trùng

Sử dụng:

```text
Redis

Key:

email:eventId
```

Ví dụ:

```text
email:

ORD_1001
```

Nếu:

```text
Redis tồn tại key
```

Thì:

```text
Bỏ qua.
```

Nếu:

```text
Không tồn tại
```

Thì:

```text
Send Email

↓

Redis SET

↓

TTL = 7 ngày
```

Sơ đồ:

```text
Kafka Event

↓

Check Redis

↓

Đã tồn tại?

YES

↓

Skip

NO

↓

Send Email

↓

Save Redis Key
```

Đảm bảo:

```text
Exactly Once Business Logic
```

# 6. BƯỚC 3 - Prompt CoT sinh mã nguồn

## Prompt

> Hãy đóng vai trò Senior Java Developer.
>
> Hãy suy nghĩ từng bước (CoT):
>
> Bước 1:
>
> Nhận:
>
> ```text
> OrderCompletedEvent
> ```
>
> từ Kafka.
>
> Bước 2:
>
> Kiểm tra Redis:
>
> ```text
> email:eventId
> ```
>
> Nếu tồn tại:
>
> Skip.
>
> Nếu chưa:
>
> Gửi Email.
>
> Bước 3:
>
> Sau khi gửi thành công:
>
> ```text
> Save Redis Key
> ```
>
> TTL:
>
> ```text
> 7 ngày
> ```
>
> Bước 4:
>
> Nếu Mail Server lỗi:
>
> Retry:
>
> ```text
> 3 lần
> ```
>
> Nếu vẫn thất bại:
>
> ```text
> Dead Letter Queue
> ```
>
> Yêu cầu:
>
> * @KafkaListener
> * RedisTemplate
> * @Slf4j
> * DeadLetterPublishingRecoverer
> * Production Ready.

# 7. Log Chat Bước 3

## User

Viết Kafka Consumer theo yêu cầu trên.

## AI

### CoT

Bước 1:

```text
Receive Event
```

↓

Bước 2:

```text
Check Redis
```

↓

Bước 3:

```text
Already processed?

YES → Skip

NO → Send Email
```

↓

Bước 4:

```text
Save Redis Key
```

↓

Bước 5:

```text
Retry 3 times

↓

DLQ
```

## OrderEventListener

```java
import lombok.RequiredArgsConstructor;

import lombok.extern.slf4j.Slf4j;

import org.springframework.data.redis.core.RedisTemplate;

import org.springframework.kafka.annotation.KafkaListener;

import org.springframework.stereotype.Component;

import java.util.concurrent.TimeUnit;

@Slf4j
@Component
@RequiredArgsConstructor
public class OrderEventListener {

    private final RedisTemplate<String, String> redisTemplate;

    private final EmailService emailService;

    @KafkaListener(
            topics = "order-completed",
            groupId = "email-group"
    )

    public void consume(OrderCompletedEvent event) {

        String key = "email:" + event.getEventId();

        Boolean exists = redisTemplate.hasKey(key);

        if (Boolean.TRUE.equals(exists)) {

            log.info("Event {} already processed", event.getEventId());
            return;

        }
        emailService.sendEmail(event.getCustomerEmail(), event);
        redisTemplate.opsForValue().set(key, "DONE", 7, TimeUnit.DAYS);

        log.info("Email sent {}", event.getEventId());
    }
}
```

## Kafka Retry + DLQ

```java
@Bean

public DefaultErrorHandler errorHandler(KafkaTemplate<Object,Object> kafkaTemplate) {

    DeadLetterPublishingRecoverer recoverer = new DeadLetterPublishingRecoverer(kafkaTemplate);

    return new DefaultErrorHandler(recoverer, new FixedBackOff(1000L, 3));
}
```

## Luồng hoạt động cuối cùng

```text
Order Service

↓

Publish OrderCompletedEvent

↓

Kafka Topic

↓

OrderEventListener

↓

Check Redis

↓

Already Processed?

YES

↓

Skip

NO

↓

Send Email

↓

Success

↓

Save Redis Key


Nếu lỗi:

↓

Retry

↓

Retry

↓

Retry

↓

Dead Letter Queue
```

# 8. Kết luận

Quy trình 3 bước:

### Bước 1

So sánh Broker:

```text
Kafka

vs

RabbitMQ
```

Lựa chọn:

```text
Kafka
```

### Bước 2

Thiết kế:

```text
Idempotency

+

Redis Key Store
```

để chống gửi email trùng.


### Bước 3

Sinh Kafka Consumer:

* @KafkaListener.
* RedisTemplate.
* Retry 3 lần.
* Dead Letter Queue.
* Logging đầy đủ.

Đây là kiến trúc phổ biến trong các hệ thống thương mại điện tử và FinTech hiện đại nhằm đảm bảo:

* Hiệu năng cao.
* Chịu lỗi tốt.
* Không mất message.
* Không xử lý trùng lặp.
* Dễ mở rộng theo mô hình Event-Driven Architecture.
