# Bài tập 2: Container hóa ứng dụng Spring Boot (Payment Service)

## Dockerfile đã điền

File nộp: [payment-service/Dockerfile](payment-service/Dockerfile) (không có đuôi mở rộng).

```dockerfile
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY build/libs/payment-service-1.0.0.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

| Chỗ trống | Keyword | Ý nghĩa |
|---|---|---|
| 1 | `FROM` | Image nền: chỉ có JRE 17 trên Alpine, đủ để chạy jar, nhẹ hơn JDK |
| 2 | `WORKDIR` | Tạo và chuyển vào thư mục `/app`; các lệnh sau dùng đường dẫn tương đối từ đây |
| 3 | `COPY` | Chép file jar Gradle build ra (trên máy build) vào image, đổi tên thành `app.jar` |
| 4 | `EXPOSE` | Ghi chú port 8080 mà ứng dụng lắng nghe; khi chạy vẫn cần `-p` để publish ra host |
| 5 | `ENTRYPOINT` | Lệnh chạy khi container khởi động; dạng mảng JSON để `java` là PID 1 và nhận tín hiệu dừng trực tiếp |

`ENTRYPOINT` được chọn thay vì `CMD` vì container này chỉ có một việc là chạy jar; `CMD` thì dễ bị ghi đè bởi tham số của `docker run`.

## Kiểm chứng trong lab Ubuntu 24.04

Để có đúng file `payment-service-1.0.0.jar`, `build.gradle` đặt `version = '1.0.0'`. `.dockerignore` loại `src/` và `.gradle/` khỏi build context nhưng giữ `build/libs`.

1. `./gradlew build` tạo `build/libs/payment-service-1.0.0.jar`.
2. `docker build -t payment-service:1.0.0 .`: 3 bước FROM, WORKDIR, COPY; image 88.9MB (content size).
3. `docker run -d -p 18082:8080 payment-service:1.0.0`: container `Up`, `GET /api/payment/ping` trả `{"status":"UP","service":"payment-service"}`.

## Bằng chứng

- `docker_build_run.png`: ảnh terminal các bước trên.
- `run-output.txt`: log thật.
