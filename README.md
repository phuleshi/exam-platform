# 🎓 Online Examination Platform (Hệ Thống Thi Trực Tuyến)

Hệ thống thi trắc nghiệm trực tuyến full-stack được xây dựng với **Spring Boot 3 (Java 17)**, **React + TypeScript (Vite)**, **PostgreSQL**, **Redis** và quy trình **CI/CD GitOps** trên Kubernetes.

---

## ✨ Tính Năng Chính hello

- **Xác thực & Phân quyền (RBAC):** Đăng ký, đăng nhập bằng JWT (`ADMIN`, `TEACHER`, `STUDENT`).
- **Quản lý Lớp học & Bài thi:** Tạo/chỉnh sửa lớp học, gán sinh viên, tạo đề thi, quản lý ngân hàng câu hỏi và đáp án.
- **Thi trực tuyến & Chấm điểm tự động:** Đếm ngược thời gian làm bài, điều hướng câu hỏi, nộp bài và tự động tính điểm, thống kê kết quả.
- **Giám sát & Tài liệu API:** Tích hợp **Swagger / OpenAPI 3**, **Spring Boot Actuator** (`/actuator/health`, `/actuator/prometheus`), cùng **Access Log & Error Log** xuất chuẩn ra `stdout`.

---

## 🏗️ Cấu Trúc Dự Án

```text
exam-platform/
├── .github/
│   └── workflows/
│       └── ci.yml                         # GitHub Actions CI/CD (Build GHCR & Update GitOps)
├── docker-compose.yml                     # Khởi chạy toàn bộ stack (Postgres, Redis, Backend, Frontend)
├── README.md
│
├── frontend/                              # React 18 + TypeScript + Vite + TailwindCSS
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/                    # UI Components (common, layout, exam, result)
│   │   ├── pages/                         # auth, student, teacher
│   │   ├── services/                      # API Axios Clients
│   │   ├── stores/                        # State Management (Zustand)
│   │   ├── hooks/                         # Custom Hooks
│   │   ├── types/                         # TypeScript Interfaces
│   │   ├── routes/                        # React Router Config
│   │   ├── utils/
│   │   ├── App.tsx
│   │   └── main.tsx
│   ├── Dockerfile
│   ├── nginx.conf
│   └── package.json
│
└── backend/                               # Java 17 + Spring Boot 3.2 + Spring Security + JPA
    ├── Dockerfile
    ├── pom.xml
    └── src/
        ├── main/
        │   ├── java/com/examplatform/
        │   │   ├── ExamPlatformApplication.java
        │   │   ├── auth/                  # Login / Register / Health Ping & Test APIs
        │   │   ├── classroom/             # Quản lý lớp học & phân công
        │   │   ├── common/                # Standard ApiResponse wrapper
        │   │   ├── config/                # SecurityConfig, CorsConfig, RedisConfig, OpenApiConfig, AccessLogFilter, DataInitializer
        │   │   ├── exam/                  # Quản lý đề thi & trạng thái
        │   │   ├── exception/             # GlobalExceptionHandler & Custom Exceptions
        │   │   ├── question/              # Quản lý câu hỏi & đáp án
        │   │   ├── result/                # Thống kê & kết quả thi
        │   │   ├── security/              # JWT Utilities & JwtAuthenticationFilter
        │   │   ├── submission/            # Nộp bài & chấm điểm tự động
        │   │   └── user/                  # Quản lý người dùng & vai trò
        │   └── resources/
        │       ├── application.yml        # Cấu hình Server, DB, Redis, JWT, Swagger, Actuator, Logging
        │       └── db/migration/          # Flyway SQL Migrations (V1..V12)
        └── test/
```

---

## 🛠️ Công Nghệ Sử Dụng (Tech Stack)

| Thành phần | Công nghệ |
| :--- | :--- |
| **Frontend** | React 18, TypeScript, Vite, TailwindCSS, React Router v6, Zustand, Axios, Lucide React |
| **Backend** | Java 17, Spring Boot 3.2.2, Spring Security, Spring Data JPA, JWT (`jjwt`), Flyway, Springdoc OpenAPI 2.3 |
| **Database & Cache** | PostgreSQL 15, Redis 7 |
| **Observability** | Spring Boot Actuator, Micrometer Prometheus, SLF4J Console Access/Error Logging |
| **DevOps & CI/CD** | Docker, Docker Compose, Nginx, GitHub Actions, GitHub Container Registry (`ghcr.io`), Kubernetes (GitOps) |

---

## 🚀 Hướng Dẫn Khởi Chạy (Quick Start)

### 1. Sử dụng Docker Compose (Khuyên dùng)

Khởi chạy toàn bộ hệ thống (`postgres`, `redis`, `backend`, `frontend`):

```bash
docker compose up -d --build
```

Sau khi khởi chạy thành công:
- **Frontend:** http://localhost:3000
- **Backend API:** http://localhost:8080/api/v1
- **Swagger UI:** http://localhost:8080/api/v1/swagger-ui/index.html
- **Actuator Health:** http://localhost:8080/api/v1/actuator/health
- **PostgreSQL:** `localhost:5432` (DB: `examdb`, User: `postgres`, Pass: `postgrespassword`)
- **Redis:** `localhost:6379`

---

### 2. Khởi chạy thủ công (Development Mode)

#### Bước 1: Khởi chạy PostgreSQL và Redis
```bash
docker run --name exam-postgres -e POSTGRES_DB=examdb -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgrespassword -p 5432:5432 -d postgres:15-alpine
docker run --name exam-redis -p 6379:6379 -d redis:7-alpine
```

#### Bước 2: Chạy Backend (Spring Boot)
```bash
cd backend
mvn spring-boot:run
```
> Backend sẽ chạy tại http://localhost:8080/api/v1 (tự động chạy Flyway migrations `V1..V12` và khởi tạo dữ liệu mẫu).

#### Bước 3: Chạy Frontend (React + Vite)
```bash
cd frontend
npm install
npm run dev
```
> Truy cập giao diện phát triển tại http://localhost:5173

---

## 🔑 Tài Khoản Mẫu (Default Credentials)

Khi khởi động, `DataInitializer` tự động tạo/đồng bộ các tài khoản mặc định sau:

| Vai trò | Email | Mã SV | Mật khẩu |
| :--- | :--- | :--- | :--- |
| **Quản trị viên (Admin)** | `admin@exam.com` | - | `123456` |
| **Giáo viên (Teacher)** | `teacher@exam.com` | - | `123456` |
| **Sinh viên (Student)** | `11210001@st.neu.edu.vn` | `11210001` | `123456` |

---

## ⚙️ Biến Môi Trường (Environment Variables)

| Biến | Mô tả | Giá trị mặc định (`application.yml`) |
| :--- | :--- | :--- |
| `SPRING_DATASOURCE_URL` | JDBC URL kết nối PostgreSQL | `jdbc:postgresql://localhost:5432/examdb` |
| `SPRING_DATASOURCE_USERNAME` | Tên đăng nhập PostgreSQL | `postgres` |
| `SPRING_DATASOURCE_PASSWORD` | Mật khẩu PostgreSQL | `postgrespassword` |
| `SPRING_REDIS_HOST` | Hostname Redis | `localhost` |
| `SPRING_REDIS_PORT` | Port Redis | `6379` |
| `JWT_SECRET` | Secret key ký JWT token | *(Configured in application.yml)* |
| `JWT_EXPIRATION` | Thời gian hết hạn JWT (ms) | `86400000` (24 giờ) |

---

## 🔄 CI/CD Pipeline (GitHub Actions & GitOps)

Quy trình tự động hóa được định nghĩa trong [`.github/workflows/ci.yml`](.github/workflows/ci.yml), kích hoạt khi push code lên nhánh `main`:

1. **Build & Push (`build_dev`):** Build song song Docker image cho `backend` và `frontend` (có GHA build cache) và push lên **GitHub Container Registry (`ghcr.io`)** với tag `<short_sha>` và `latest`.
2. **Update GitOps (`update_config_dev`):** Tự động cập nhật tag image mới trong repository GitOps (`exam-platform-gitops` — `backend.yaml` & `frontend.yaml`) và commit/push để Kubernetes tự động đồng bộ triển khai.
