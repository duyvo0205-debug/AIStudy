<div align="center">

# AIStudy – Hệ thống AI hỗ trợ cá nhân hóa người học

**Website hỗ trợ người học quản lý quá trình học tập, đánh giá kết quả và nhận đề xuất học tập có cá nhân hóa bằng trí tuệ nhân tạo.**

![Laravel](https://img.shields.io/badge/Laravel-12-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.2%2B-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3.3-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![Groq API](https://img.shields.io/badge/AI-Groq%20API-F55036?style=for-the-badge)

</div>

---

## Mục lục

1. [Giới thiệu dự án](#1-giới-thiệu-dự-án)
2. [Chức năng chính](#2-chức-năng-chính)
3. [Kiến trúc hệ thống](#3-kiến-trúc-hệ-thống)
4. [Thuật toán cá nhân hóa người học](#4-thuật-toán-cá-nhân-hóa-người-học)
5. [Công nghệ sử dụng](#5-công-nghệ-sử-dụng)
6. [Cấu trúc thư mục](#6-cấu-trúc-thư-mục)
7. [Yêu cầu môi trường](#7-yêu-cầu-môi-trường)
8. [Cài đặt và chạy dự án](#8-cài-đặt-và-chạy-dự-án)
9. [Cấu hình môi trường](#9-cấu-hình-môi-trường)
10. [Các nhóm route chính](#10-các-nhóm-route-chính)
11. [Bảo mật và lưu ý vận hành](#11-bảo-mật-và-lưu-ý-vận-hành)
12. [Kiểm thử và xử lý lỗi thường gặp](#12-kiểm-thử-và-xử-lý-lỗi-thường-gặp)
13. [Hướng phát triển](#13-hướng-phát-triển)
14. [Thông tin dự án](#14-thông-tin-dự-án)

---

## 1. Giới thiệu dự án

**AIStudy** là hệ thống web được xây dựng nhằm hỗ trợ người học quản lý hoạt động học tập và cải thiện kết quả thông qua việc kết hợp dữ liệu cá nhân, mục tiêu học tập, lịch học, nội dung học tập và kết quả làm bài tập.

Hệ thống sử dụng AI thông qua **Groq API** để hỗ trợ hội thoại, tạo nội dung học tập và sinh bài tập. Bên cạnh đó, hệ thống tích hợp một bộ xử lý cá nhân hóa dựa trên quy tắc và điểm số để phân tích dữ liệu học tập, xếp hạng nội dung cần ưu tiên và xây dựng đề xuất phù hợp.

### Mục tiêu
- Tập trung thông tin học tập của người dùng tại một hệ thống.
- Hỗ trợ thiết lập hồ sơ, trình độ và mục tiêu học tập.
- Theo dõi lịch học, nội dung học và kết quả làm bài.
- Phân tích kết quả để xác định nội dung cần cải thiện hoặc củng cố.
- Đề xuất nội dung và thời gian học phù hợp.
- Hỗ trợ người học bằng trợ lý AI, nội dung học tập và bài tập được tạo theo ngữ cảnh.

### Đối tượng sử dụng
Hệ thống hướng đến người học/sinh viên tự quản lý kế hoạch và tiến độ học tập. Phiên bản hiện tại tập trung vào chức năng dành cho người học, không xây dựng phân hệ giảng viên.

---

## 2. Chức năng chính

### 2.1. Tài khoản và hồ sơ cá nhân
- Đăng ký tài khoản, đăng nhập và đăng xuất.
- Quản lý thông tin hồ sơ cá nhân.
- Thiết lập trình độ học tập, mục tiêu thời gian học mỗi ngày và khung giờ học ưu tiên.

### 2.2. Quản lý mục tiêu học tập
- Tạo và quản lý mục tiêu học tập.
- Theo dõi trạng thái mục tiêu.
- Lưu môn học, nội dung và thời hạn mục tiêu để làm dữ liệu đầu vào cho quá trình cá nhân hóa.

### 2.3. Quản lý lịch học
- Tạo, cập nhật và xóa lịch tự học.
- Quản lý thời khóa biểu ở trường.
- Hỗ trợ lịch học cố định và lịch học lặp theo ngày trong tuần.
- Sử dụng thời khóa biểu làm căn cứ tạo đề xuất ôn tập.

### 2.4. Quản lý nội dung học tập
- Tạo và quản lý nội dung học tập.
- Theo dõi trạng thái: **chưa bắt đầu**, **đang học** và **hoàn thành**.
- Tạo nội dung học tập bằng AI từ lịch học đã được chấp nhận.
- Điều chỉnh nội dung theo trình độ, mục tiêu và dữ liệu học tập hiện có.

### 2.5. Bài tập và đánh giá kết quả
- Tạo bài tập thủ công hoặc sinh bài tập bằng AI dựa trên nội dung học tập.
- Hỗ trợ các dạng câu hỏi: trắc nghiệm một lựa chọn, nhiều lựa chọn, đúng/sai và tự luận.
- Lưu lịch sử làm bài và kết quả trả lời để đánh giá mức độ nắm kiến thức.

### 2.6. Trợ lý học tập AI
- Tạo và quản lý các cuộc hội thoại.
- Gửi câu hỏi để nhận giải thích và hỗ trợ học tập.
- Lưu nội dung trao đổi theo cuộc hội thoại.
- Sử dụng Groq API để xử lý yêu cầu của người học.

### 2.7. Lộ trình cá nhân và đề xuất từ AIStudy
- Phân tích hồ sơ, mục tiêu, nội dung học và kết quả bài tập.
- Xếp hạng nội dung theo điểm ưu tiên.
- Phân loại nội dung cần cải thiện, cần củng cố hoặc có thể tiếp tục.
- Đề xuất hoạt động ôn tập dựa trên thời khóa biểu.
- Cho phép người học chấp nhận hoặc từ chối đề xuất và gửi thông báo khi có đề xuất mới.

### 2.8. Theo dõi tiến độ
- Tổng hợp dữ liệu học tập và kết quả bài tập.
- Theo dõi trạng thái hoàn thành nội dung.
- Hiển thị tiến độ học tập để người dùng quan sát quá trình cải thiện.

---

## 3. Kiến trúc hệ thống

AIStudy được xây dựng theo mô hình ứng dụng web **Laravel MVC**, kết hợp các lớp **Service** để tách riêng nghiệp vụ AI và thuật toán cá nhân hóa.

```mermaid
flowchart TD
    User["👤 Người học"] --> Blade["🖥️ Giao diện Laravel Blade<br/>HTML / CSS / Bootstrap / JS"]
    Blade --> Routes["🔀 Routes (web.php)"]
    Routes --> Controllers["⚙️ Controllers<br/>Auth / Dashboard / Learning / Exercise / AI Assistant / Recommendation"]
    Controllers --> Services["🧠 Services<br/>PersonalizationService • GroqService<br/>AIExerciseService • AILearningContentService<br/>AIStudyRecommendationService"]
    Controllers --> Models["📦 Models (Eloquent ORM)<br/>User • Goal • Schedule<br/>Content • Exercise • Attempt"]
    Services --> Groq["🤖 Groq API<br/>(AI Generation & Chat)"]
    Models --> MySQL[("🗄️ MySQL Database<br/>(Lưu dữ liệu học tập)")]
```

### Vai trò từng thành phần

| Thành phần | Trách nhiệm |
| :--- | :--- |
| **Blade Views** | Hiển thị giao diện và dữ liệu cho người học |
| **Routes** | Định tuyến URL đến controller tương ứng |
| **Controllers** | Tiếp nhận yêu cầu, kiểm tra dữ liệu và điều phối nghiệp vụ |
| **Models** | Đại diện dữ liệu và quan hệ giữa các bảng thông qua Eloquent ORM |
| **Services** | Xử lý nghiệp vụ AI, cá nhân hóa, tạo nội dung và bài tập |
| **Groq API** | Sinh phản hồi AI dựa trên prompt và dữ liệu ngữ cảnh |
| **MySQL** | Lưu tài khoản, hồ sơ, mục tiêu, lịch học, nội dung, bài tập và kết quả |

### Luồng xử lý một yêu cầu học tập có AI
1. Người học thao tác trên giao diện Blade (ví dụ: yêu cầu tạo nội dung hoặc bài tập).
2. Request được gửi đến route tương ứng.
3. Controller tiếp nhận request, kiểm tra quyền sở hữu dữ liệu và gọi Service phù hợp.
4. Service lấy thông tin hồ sơ, mục tiêu, nội dung hoặc kết quả học tập cần thiết.
5. Khi cần AI tạo sinh, `GroqService` gửi prompt đến Groq API.
6. Service nhận kết quả, kiểm tra và xử lý dữ liệu trả về.
7. Dữ liệu hợp lệ được lưu thông qua Model vào MySQL.
8. Controller trả kết quả về giao diện để người học xem và tiếp tục thao tác.

> [!NOTE]
> Không phải mọi thao tác đều gọi AI. Các bước tính điểm cá nhân hóa và xếp hạng nội dung được xử lý bằng logic trong ứng dụng; Groq API chỉ được gọi ở những chức năng tạo sinh hoặc hội thoại.

---

## 4. Thuật toán cá nhân hóa người học

### 4.1. Dữ liệu đầu vào
`PersonalizationService` tổng hợp 4 nhóm dữ liệu:
- **Hồ sơ người học:** trình độ học tập và thông tin thiết lập cá nhân.
- **Mục tiêu học tập:** các mục tiêu đang hoạt động, môn học, mô tả, thời hạn và trình độ mục tiêu.
- **Nội dung học tập:** tiêu đề, môn học, độ khó và trạng thái học.
- **Kết quả bài tập:** tối đa 100 lượt làm bài gần nhất được truy vấn trong quá trình phân tích, nhóm theo nội dung học tập.

### 4.2. Tính độ chính xác
Với mỗi nội dung học tập, hệ thống đếm số câu trả lời đúng và tổng số lượt làm bài tương ứng:

$$\text{Accuracy} = \frac{\text{Số câu đúng}}{\text{Tổng số câu trả lời}} \times 100\%$$

| Độ chính xác | Nhãn đánh giá |
| :--- | :--- |
| Dưới 60% | Cần cải thiện |
| Từ 60% đến dưới 80% | Cần củng cố |
| Từ 80% trở lên | Tốt |

### 4.3. Tính điểm ưu tiên nội dung
Hệ thống cộng dồn điểm cho từng nội dung học tập dựa trên trạng thái, kết quả bài tập, mức độ liên quan đến mục tiêu và độ khó phù hợp, sau đó sắp xếp từ cao xuống thấp:

| Tiêu chí | Điều kiện | Điểm cộng / trừ |
| :--- | :--- | :---: |
| **Trạng thái** | Đang học (`in_progress`) | `+40` |
| **Trạng thái** | Chưa bắt đầu (`pending`) | `+20` |
| **Trạng thái** | Đã hoàn thành (`completed`) | `-30` |
| **Kết quả** | Độ chính xác dưới 60% | `+70` |
| **Kết quả** | Độ chính xác từ 60% đến dưới 80% | `+45` |
| **Mục tiêu** | Nội dung khớp từ khóa mục tiêu | `+30` |
| **Độ khó** | Độ khó nội dung trùng một trình độ mục tiêu | `+10` |

*Việc đối chiếu mục tiêu hiện tại tách từ khóa từ tiêu đề, môn học và mô tả mục tiêu, sau đó kiểm tra sự xuất hiện của từ khóa trong thông tin nội dung học tập.*

### 4.4. Xác định mức ưu tiên
Ngoài điểm số, hệ thống gán nhãn ưu tiên:
- **Cao:** nội dung có kết quả dưới 80% khi đã có dữ liệu đánh giá.
- **Trung bình:** nội dung đang học hoặc có liên quan đến mục tiêu trong trường hợp chưa có kết quả.
- **Thấp:** nội dung chưa có dấu hiệu cần ưu tiên rõ ràng hoặc đã có kết quả tốt và không thuộc trường hợp được nâng mức ưu tiên.

### 4.5. Xây dựng lộ trình
Từ danh sách nội dung đã phân tích, hệ thống phân thành 5 nhóm:
- `not_started`: nội dung chưa bắt đầu.
- `in_progress`: nội dung đang học.
- `needs_improvement`: nội dung đang học có kết quả dưới 60%.
- `needs_review`: nội dung đang học có kết quả từ 60% đến dưới 80%.
- `completed`: nội dung đã hoàn thành.

Nếu người học đã có kết quả bài tập, hệ thống ưu tiên nội dung có kết quả để đánh giá năng lực. Nếu chưa có kết quả, hệ thống sử dụng nội dung có điểm ưu tiên cao nhất.

### 4.6. Thuật toán tạo đề xuất từ thời khóa biểu
`AIStudyRecommendationService` kết hợp kết quả cá nhân hóa với thời khóa biểu theo quy trình:
1. Lấy kết quả phân tích từ `PersonalizationService`.
2. Đọc thời khóa biểu của người dùng.
3. Xác định ngày học tiếp theo đối với lịch cố định hoặc lịch lặp.
4. Kiểm tra đề xuất đã tồn tại cho cùng lịch và ngày hay chưa.
5. Xác định giờ bắt đầu theo khung giờ ưu tiên trong hồ sơ (mặc định `19:00` nếu chưa thiết lập).
6. Xác định thời lượng theo mục tiêu học mỗi ngày (mặc định `60 phút` nếu chưa có giá trị hợp lệ, tối đa `120 phút`).
7. Xây dựng mục tiêu và lý do đề xuất dựa trên môn học, nội dung ưu tiên và dữ liệu cá nhân hóa.
8. Lưu đề xuất ở trạng thái chờ (`pending`) và gửi thông báo cho người dùng.

### 4.7. AI tạo nội dung và bài tập
- **Tạo nội dung học tập:** Service lấy dữ liệu lịch học, mục tiêu và thông tin cá nhân hóa để xây dựng prompt gửi Groq API. Kết quả được xử lý và lưu thành nội dung học tập.
- **Tạo bài tập:** `AIExerciseService` gửi nội dung bài học, trình độ, mục tiêu và kết quả học tập trước đó cho Groq API. Theo prompt trong source code, mỗi bộ bài tập gồm đúng **8 câu**:
  - **3 câu** trắc nghiệm một lựa chọn (`multiple_choice`).
  - **2 câu** trắc nghiệm nhiều lựa chọn (`multiple_select`).
  - **2 câu** đúng/sai (`true_false`).
  - **1 câu** tự luận (`essay`).
- Service kiểm tra cấu trúc JSON, số lượng câu và cơ cấu loại câu trước khi lưu. Nếu dữ liệu không hợp lệ, hệ thống phát sinh lỗi thay vì lưu bộ câu hỏi sai cấu trúc.

> [!IMPORTANT]
> **Phân biệt hai cơ chế:** Thuật toán cá nhân hóa trong `PersonalizationService` là logic tính điểm theo quy tắc được lập trình; **Groq API** là mô hình AI tạo sinh dùng để hội thoại và tạo nội dung/bài tập. Không mô tả toàn bộ phép tính điểm ưu tiên là do Groq tự thực hiện.

---

## 5. Công nghệ sử dụng

| Tầng | Công nghệ |
| :--- | :--- |
| **Backend** | PHP 8.2, Laravel 12 |
| **Giao diện** | Laravel Blade, HTML, CSS, JavaScript |
| **UI Framework** | Bootstrap 5.3.3 |
| **Font chữ** | Inter |
| **Cơ sở dữ liệu** | MySQL |
| **ORM** | Laravel Eloquent |
| **Dịch vụ AI** | Groq API |
| **Model cấu hình trong source** | `openai/gpt-oss-120b` |
| **Quản lý thư viện PHP** | Composer |
| **Môi trường phát triển đề xuất** | XAMPP |

---

## 6. Cấu trúc thư mục

```text
AIStudy/
├── app/
│   ├── Http/
│   │   └── Controllers/               # Điều khiển request và nghiệp vụ
│   ├── Models/                        # Eloquent Models
│   ├── Notifications/                 # Thông báo trong hệ thống
│   ├── Providers/
│   └── Services/
│       ├── GroqService.php
│       ├── PersonalizationService.php
│       ├── AIStudyRecommendationService.php
│       ├── AILearningContentService.php
│       └── AIExerciseService.php
├── bootstrap/                         # Khởi tạo ứng dụng Laravel
├── config/                            # Cấu hình ứng dụng
├── database/
│   ├── migrations/                    # Cấu trúc cơ sở dữ liệu
│   ├── seeders/                       # Dữ liệu khởi tạo
│   └── factories/
├── public/                            # Điểm truy cập web và tài nguyên công khai
├── resources/
│   └── views/                         # Giao diện Blade
├── routes/
│   └── web.php                        # Các tuyến đường website
├── storage/                           # Log, cache và dữ liệu lưu trữ
├── tests/                             # Kiểm thử
├── .env.example                       # Mẫu cấu hình môi trường
├── artisan                            # Laravel CLI
├── composer.json
└── README.md
```

---

## 7. Yêu cầu môi trường

Để chạy dự án trên máy local, cần chuẩn bị:
- Windows 10/11 hoặc hệ điều hành tương thích.
- **XAMPP** (bao gồm Apache, PHP và MySQL).
- **PHP 8.2** trở lên.
- **Composer 2.x**.
- Trình duyệt web hiện đại.
- **Groq API Key** để sử dụng các chức năng AI.

**Các PHP extension cần thiết cho Laravel:**  
`ctype`, `curl`, `dom`, `fileinfo`, `filter`, `hash`, `mbstring`, `openssl`, `pcre`, `pdo`, `pdo_mysql`, `session`, `tokenizer`, `xml`.

---

## 8. Cài đặt và chạy dự án

### Bước 1. Đưa source code vào XAMPP
Giải nén source code vào thư mục `C:\xampp\htdocs\AIStudy`, sau đó mở terminal tại thư mục dự án:

```bash
cd C:\xampp\htdocs\AIStudy
```

### Bước 2. Cài đặt thư viện và tạo file `.env`

```bash
composer install
```

Nếu dự án chưa có file `.env`, tạo từ file mẫu bằng PowerShell:

```powershell
Copy-Item .env.example .env
```

### Bước 3. Tạo cơ sở dữ liệu MySQL
1. Mở **XAMPP Control Panel** và khởi động **Apache**, **MySQL**.
2. Truy cập phpMyAdmin tại `http://localhost/phpmyadmin`.
3. Tạo database mới tên `aistudy` (chọn bộ mã hóa `utf8mb4` nếu cần thiết).

### Bước 4. Cấu hình file `.env`
Mở `.env` và cập nhật các giá trị phù hợp với máy local:

```env
APP_NAME=AIStudy
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=aistudy
DB_USERNAME=root
DB_PASSWORD=

GROQ_API_KEY=your_groq_api_key
```

- `DB_DATABASE`: trùng tên database đã tạo (`aistudy`).
- `DB_USERNAME`, `DB_PASSWORD`: tài khoản MySQL của máy đang chạy.
- `GROQ_API_KEY`: API key lấy từ tài khoản Groq của người triển khai.

> [!WARNING]
> Không chia sẻ API key và tuyệt đối không commit file `.env` lên GitHub.

### Bước 5. Tạo application key

```bash
php artisan key:generate
```

### Bước 6. Chạy migration

```bash
php artisan migrate
```

> [!CAUTION]
> Nếu dự án đã có dữ liệu người dùng hiện tại, không chạy các lệnh xóa và tạo lại toàn bộ database như `php artisan migrate:fresh` khi chưa sao lưu.

### Bước 7. Khởi động website

```bash
php artisan serve
```

Mở trình duyệt và truy cập `[http://127.0.0.1:8000](http://127.0.0.1:8000)`, sau đó đăng ký tài khoản mới để bắt đầu sử dụng AIStudy.

---

## 9. Cấu hình môi trường

| Biến | Ý nghĩa |
| :--- | :--- |
| `APP_NAME` | Tên ứng dụng |
| `APP_ENV` | Môi trường chạy (ví dụ: `local` hoặc `production`) |
| `APP_KEY` | Khóa mã hóa của Laravel |
| `APP_DEBUG` | Bật/tắt thông tin debug |
| `APP_URL` | Địa chỉ ứng dụng |
| `DB_CONNECTION` | Driver cơ sở dữ liệu (`mysql`) |
| `DB_HOST` | Máy chủ MySQL |
| `DB_PORT` | Cổng MySQL (mặc định `3306`) |
| `DB_DATABASE` | Tên database |
| `DB_USERNAME` | Tài khoản MySQL |
| `DB_PASSWORD` | Mật khẩu MySQL |
| `GROQ_API_KEY` | Khóa xác thực Groq API |
| `SESSION_DRIVER` | Cơ chế lưu session |
| `CACHE_STORE` | Cơ chế lưu cache |
| `QUEUE_CONNECTION` | Cơ chế xử lý queue |

*Các giá trị thực tế phụ thuộc cấu hình máy chủ. Không sử dụng nguyên cấu hình local cho môi trường production.*

---

## 10. Các nhóm route chính

Các route được khai báo trong `routes/web.php`. Những trang nghiệp vụ của người dùng được đặt trong middleware `auth` (yêu cầu đăng nhập trước khi truy cập).

| Nhóm chức năng | Route tiêu biểu |
| :--- | :--- |
| Trang tổng quan | `GET /dashboard` |
| Đăng nhập | `GET /login`, `POST /login` |
| Đăng ký | `GET /register`, `POST /register` |
| Đăng xuất | `POST /logout` |
| Hồ sơ cá nhân | `GET /profile`, `PUT /profile` |
| Mục tiêu học tập | `/goals` |
| Lịch tự học | `/study-schedules` |
| Thời khóa biểu | `/school-schedules` |
| Nội dung học tập | `/learning` |
| Bài tập | `/exercises` |
| Tiến độ | `GET /progress` |
| Trợ lý AI | `/ai-assistant` |
| Lộ trình cá nhân | `GET /learning-path` |
| Đề xuất AI | `/recommendations` |
| Tìm kiếm | `/search` |
| Thông báo | `/notifications` |

Xem danh sách đầy đủ toàn bộ route bằng lệnh:

```bash
php artisan route:list
```

---

## 11. Bảo mật và lưu ý vận hành

- Các trang nghiệp vụ người dùng được bảo vệ bằng middleware xác thực `auth`.
- Laravel áp dụng cơ chế CSRF protection cho các request biểu mẫu web theo cấu hình mặc định.
- Dữ liệu được thao tác thông qua Eloquent Model và các controller/service tương ứng.
- API key Groq phải được lưu trong biến môi trường `GROQ_API_KEY`, không ghi trực tiếp vào source code.
- Không đưa file `.env`, thông tin tài khoản, mật khẩu hoặc API key lên kho mã nguồn công khai.
- Khi triển khai production, cần tắt debug (`APP_DEBUG=false`), cấu hình HTTPS và giới hạn quyền truy cập máy chủ.
- Nên sao lưu database trước khi cập nhật migration hoặc thay đổi dữ liệu.

---

## 12. Kiểm thử và xử lý lỗi thường gặp

### Các lệnh kiểm tra nhanh

```bash
# Kiểm tra cấu hình Laravel
php artisan about

# Xóa cache cấu hình (chạy sau khi sửa .env)
php artisan optimize:clear

# Kiểm tra danh sách route
php artisan route:list
```

### Khắc phục các lỗi phổ biến

- **Lỗi kết nối MySQL:** Kiểm tra MySQL đã khởi động trong XAMPP chưa, xác nhận tên database, username/password trong `.env` và đảm bảo cổng `3306` không bị ứng dụng khác chiếm dụng.
- **Lỗi thiếu application key:** Chạy `php artisan key:generate`.
- **Lỗi thiếu thư viện:** Chạy lại `composer install`.
- **Lỗi gọi Groq API:**
  - Kiểm tra `GROQ_API_KEY` đã khai báo đúng trong `.env` và còn hiệu lực.
  - Kiểm tra kết nối Internet của máy.
  - Xác nhận model cấu hình trong `GroqService.php` còn được nhà cung cấp hỗ trợ.
  - Kiểm tra chi tiết lỗi tại `storage/logs/laravel.log`, sau đó chạy `php artisan optimize:clear` nếu có thay đổi `.env`.

---

## 13. Hướng phát triển

- Bổ sung đánh giá năng lực chi tiết theo từng môn học và chủ đề.
- Hoàn thiện cơ chế điều chỉnh lộ trình theo chuỗi kết quả học tập qua nhiều lần đánh giá.
- Bổ sung thống kê thời gian học và hiệu quả học tập theo tuần/tháng.
- Tăng cường kiểm thử cho các service cá nhân hóa và xử lý dữ liệu AI.
- Bổ sung cơ chế kiểm soát lỗi, giới hạn tần suất và theo dõi chi phí gọi AI.
- Hoàn thiện khả năng sao lưu, phục hồi dữ liệu và triển khai production.

---

## 14. Thông tin dự án

| Thông tin | Chi tiết |
| :--- | :--- |
| **Tên dự án** | AIStudy |
| **Tên đề tài** | Xây dựng hệ thống AI hỗ trợ cá nhân hóa người học |
| **Framework** | Laravel 12 |
| **Ngôn ngữ Backend** | PHP 8.2+ |
| **Cơ sở dữ liệu** | MySQL |
| **Dịch vụ AI** | Groq API |

*Dự án được xây dựng phục vụ mục đích học tập và nghiên cứu trong khuôn khổ đồ án.*