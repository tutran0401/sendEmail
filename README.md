# 📧 Send Gmail - Spring Boot

Dự án Spring Boot Maven thực hiện tính năng **gửi mật khẩu / OTP qua Gmail**.

## ✨ Tính năng

| Tính năng | Mô tả |
|---|---|
| **Flow 1: OTP Reset** | Gửi mã OTP 6 số → user nhập OTP → đặt mật khẩu mới |
| **Flow 2: Temp Password** | Tự động tạo + gửi mật khẩu tạm qua Gmail |
| **Đăng ký** | Tạo tài khoản + gửi email chào mừng |
| **Email HTML** | Template Thymeleaf đẹp, responsive |
| **Bảo mật** | BCrypt hash, OTP hết hạn sau 5 phút, SecureRandom |
| **Async Email** | Gửi email bất đồng bộ, không block API |

## 🚀 Cài đặt và chạy

### 1. Cấu hình Gmail (BẮT BUỘC)

> ⚠️ Gmail yêu cầu **App Password**, KHÔNG dùng mật khẩu thông thường!

**Bước tạo App Password:**
1. Truy cập: [myaccount.google.com/security](https://myaccount.google.com/security)
2. Bật **2-Step Verification**
3. Vào **App Passwords** → Tạo mật khẩu cho "Mail" + "Windows Computer"
4. Copy mật khẩu 16 ký tự được cấp

**Chỉnh sửa `src/main/resources/application.yml`:**
```yaml
spring:
  mail:
    username: YOUR_EMAIL@gmail.com     # ← Email Gmail của bạn
    password: YOUR_APP_PASSWORD        # ← App Password 16 ký tự

app:
  mail:
    from: YOUR_EMAIL@gmail.com         # ← Giống email trên
```

### 2. Chạy ứng dụng

```bash
# Di chuyển vào thư mục dự án
cd "c:\Users\Tutran\OneDrive\Máy tính\send gmail"

# Chạy với Maven Wrapper (nếu có)
./mvnw spring-boot:run

# Hoặc với Maven đã cài
mvn spring-boot:run
```

Ứng dụng chạy tại: **http://localhost:8080**

### 3. H2 Console (xem database)

Truy cập: http://localhost:8080/h2-console
- JDBC URL: `jdbc:h2:mem:sendgmaildb`
- Username: `sa` | Password: *(để trống)*

## 📡 API Endpoints

### Đăng ký tài khoản
```http
POST /api/auth/register
Content-Type: application/json

{
  "username": "nguyenvan",
  "email": "email_that@gmail.com",
  "password": "MyPass@123"
}
```

### Flow 1 - Bước 1: Yêu cầu OTP reset mật khẩu
```http
POST /api/password/forgot-otp
Content-Type: application/json

{
  "email": "email_that@gmail.com"
}
```
→ Gmail sẽ nhận được OTP 6 số

### Flow 1 - Bước 2: Đặt mật khẩu mới bằng OTP
```http
POST /api/password/reset-otp
Content-Type: application/json

{
  "email": "email_that@gmail.com",
  "otp": "123456",
  "newPassword": "NewPass@456",
  "confirmPassword": "NewPass@456"
}
```

### Flow 2: Gửi mật khẩu tạm thời
```http
POST /api/password/send-temp
Content-Type: application/json

{
  "email": "email_that@gmail.com"
}
```
→ Gmail sẽ nhận được mật khẩu tạm thời ngẫu nhiên

## 🏗️ Cấu trúc dự án

```
src/main/java/com/example/sendgmail/
├── SendGmailApplication.java       # Main class
├── config/
│   ├── SecurityConfig.java         # Spring Security
│   ├── AppProperties.java          # Binding config yaml
│   └── DataInitializer.java        # Dữ liệu mẫu
├── controller/
│   ├── AuthController.java         # /api/auth/**
│   └── PasswordController.java     # /api/password/**
├── dto/
│   ├── request/                    # ForgotPasswordRequest, ResetPasswordRequest, RegisterRequest
│   └── response/                   # ApiResponse<T>
├── entity/
│   ├── User.java                   # Bảng users
│   └── OtpToken.java               # Bảng otp_tokens
├── exception/
│   └── GlobalExceptionHandler.java # Xử lý lỗi toàn cục
├── repository/
│   ├── UserRepository.java
│   └── OtpTokenRepository.java
└── service/
    ├── EmailService.java            # Gửi Gmail (Async)
    ├── OtpService.java              # Tạo/xác thực OTP
    └── PasswordService.java         # Business logic chính

src/main/resources/
├── application.yml                  # Cấu hình ứng dụng
└── templates/email/
    ├── otp-reset-password.html      # Template OTP
    ├── temp-password.html           # Template mật khẩu tạm
    └── welcome.html                 # Template chào mừng
```

## 🔒 Luồng hoạt động

### Flow 1: Quên mật khẩu với OTP
```
User → POST /forgot-otp → [Tạo OTP 6 số] → [Lưu DB với TTL 5p] → [Gửi Gmail]
User → POST /reset-otp  → [Xác thực OTP] → [Hash mật khẩu] → [Lưu DB] → OK
```

### Flow 2: Mật khẩu tạm thời
```
User → POST /send-temp → [Tạo pass ngẫu nhiên] → [Hash & lưu DB] → [Gửi Gmail]
User → Đăng nhập bằng pass tạm → Đổi mật khẩu mới
```

## 📦 Tech Stack

- **Spring Boot** 3.2.3
- **Spring Mail** (JavaMailSender + Gmail SMTP)
- **Spring Security** (BCrypt, endpoint security)
- **Spring Data JPA** + **H2 Database**
- **Thymeleaf** (HTML email templates)
- **Lombok**
- **Java 17**
