# Hangul Deck - Quizlet-style Korean Flashcard App

Ứng dụng học tiếng Hàn kiểu Quizlet, chạy trên trình duyệt.

## Tính năng

- Tạo nhiều bộ từ vựng.
- Thêm từ thủ công: tiếng Hàn, nghĩa tiếng Việt, từ loại, cách đọc, ví dụ, ghi chú.
- Gợi ý nghĩa bằng AI khi nhập từ tiếng Hàn thủ công.
- Import từ vựng bằng Excel `.xlsx`, `.xls` hoặc `.csv`.
- Flashcard tự chạy, chỉnh tốc độ 3 / 5 / 8 / 12 giây.
- Đọc tiếng Hàn và tiếng Việt bằng giọng trình duyệt.
- Tìm kiếm, sửa, xóa, chọn nhiều từ.
- Xuất dữ liệu JSON để sao lưu, xuất CSV cho bộ từ hiện tại.
- Dữ liệu lưu trong LocalStorage của trình duyệt.

## Cài đặt

### 1. Cài Node.js

Cài Node.js bản 18 trở lên.

### 2. Cài thư viện

Mở Terminal/CMD tại thư mục project rồi chạy:

```bash
npm install
```

### 3. Chạy app

```bash
npm start
```

Mở trình duyệt và vào:

```text
http://localhost:3000
```

## Bật gợi ý nghĩa bằng AI

Tạo file `.env` từ file mẫu:

```bash
cp .env.example .env
```

Trên Windows CMD có thể dùng:

```cmd
copy .env.example .env
```

Sau đó mở file `.env` và điền API key:

```env
OPENAI_API_KEY=your_openai_api_key_here
OPENAI_MODEL=gpt-4.1-mini
PORT=3000
```

Chạy lại server:

```bash
npm start
```

Nếu model trong `.env` không dùng được với tài khoản của bạn, chỉ cần đổi `OPENAI_MODEL` sang model khác mà tài khoản hỗ trợ.

## Format Excel khuyên dùng

Dòng đầu tiên nên là tiêu đề cột:

```csv
Korean,Vietnamese,POS,Pronunciation,ExampleKo,ExampleVi,Note
노력하다,nỗ lực,động từ,nô-ryơk-ha-da,목표를 위해 노력해요.,Tôi cố gắng vì mục tiêu.,Ghi chú cách dùng
```

Các tên cột được nhận diện tốt:

- `Korean`, `Hangul`, `Word`, `한국어`, `단어`
- `Vietnamese`, `Meaning`, `Nghĩa`, `뜻`
- `POS`
- `Pronunciation`
- `ExampleKo`
- `ExampleVi`
- `Note`

Nếu Excel không có tiêu đề cột, app sẽ hiểu:

- Cột 1: tiếng Hàn
- Cột 2: nghĩa tiếng Việt

## Lưu ý về giọng đọc

App dùng `SpeechSynthesis` có sẵn trong Chrome/Edge. Nếu máy chưa có giọng Việt hoặc giọng Hàn, trình duyệt có thể đọc không chuẩn. Trên Windows, có thể cài thêm language pack Korean/Vietnamese trong phần Settings.

## Cấu trúc project

```text
korean-quizlet-ai/
├── package.json
├── server.js
├── .env.example
├── README.md
└── public/
    ├── index.html
    ├── styles.css
    └── app.js
```
