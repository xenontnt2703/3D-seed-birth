# Birthday Seed 3D – V29 (khôi phục nhận diện V23)

## Chạy project
1. Giải nén `Birthday-Seed-3D-V29.zip`.
2. Mở thư mục bằng VS Code và chạy `index.html` bằng Live Server (localhost) hoặc HTTPS.
3. Cho phép webcam, chọn đúng 10 ảnh hoặc bấm BỎ QUA.
4. Đưa lòng bàn tay hướng về camera, giữ cử chỉ ổn định khoảng 0,26 giây.

## Nhận diện cử chỉ
V29 khôi phục nguyên tắc đếm ngón từ Christmas Seed 3D V23:
- Ngón trỏ/giữa/áp út/út được tính khi đầu ngón (landmark 8/12/16/20) cao hơn khớp PIP (6/10/14/18) ít nhất 0,012 trong tọa độ chuẩn hóa.
- Ngón cái dùng tỷ lệ khoảng cách từ đầu ngón và khớp IP tới lòng bàn tay (landmark 17), như V23.
- Chuyển trạng thái chỉ khi số ngón giữ ổn định 260 ms, tránh nhảy khi landmark nhiễu một vài frame.
- MediaPipe trở về modelComplexity 1, minDetectionConfidence 0.65, minTrackingConfidence 0.62 như V23.
- Photobooth nhận hai bàn tay xòe khi mỗi tay đạt ít nhất 4 ngón, theo V23.

## Những phần vẫn giữ từ V28/V27
- Camera native video preview mượt, không vẽ lại canvas liên tục.
- Nhận diện frame đã giảm tải; camera vẫn độc lập với MediaPipe.
- Birthday cake 3 tầng, 10 ảnh seed, bốn câu chúc, Birthday Photobooth và MP3 nền được giữ nguyên.

## Cử chỉ
- 0 ngón: hạt mặc định.
- 1 ngón: AHOLA.
- 2 ngón: Vũ Thảo Mi.
- 3 ngón: 27/12/2026.
- 4 ngón: Happy Birthday.
- 5 ngón: bung 10 ảnh và hội tụ thành bánh sinh nhật (nếu đã tải 10 ảnh).
- Hai tay xòe: Birthday Photobooth.

Lưu ý: Cách V23 hoạt động tốt nhất khi lòng bàn tay hướng tương đối thẳng vào camera, các đầu ngón không bị che và tay nằm trọn trong khung hình.
