# SOF304 - Lab 01: Kiểm thử đơn vị với JUnit

Họ và tên: Phạm Long Khoa
MSSV: 1250080083
Lớp: CNPM2


## Nội dung nộp


tên: `Lab01_JUnit/ `Lab01_ThucHanh`/ `SOF304_Lab01_BaoCao.docx`

mô tả: Bài 1 - 3 và bài tập thêm MathUtils, Thực hành TH1 - TH3, Bảng test case và ảnh kết quả

## Môi trường

- Apache NetBeans IDE 32
- JDK 25 (`maven.compiler.release` = 24)
- Maven, JUnit Jupiter 6.1.1

## Cấu trúc mã nguồn

 Dự án/  Lớp cần kiểm thử (`src/main/java/fpoly`) Lớp test (`src/test/java/fpoly`) 

 Lab01_JUnit  `App`, `MathUtils` / `TestJUnit`, `AppTest`, `MathUtilsTest` 
 Lab01_ThucHanh  `MayTinh`, `ChuoiTienIch` / `MayTinhTest`, `MayTinhCsvTest`, `ChuoiTienIchTest` 

## Cách chạy

1. Mở dự án trong NetBeans: **File > Open Project** (Ctrl+Shift+O).
2. Chờ Maven tải thư viện (lần đầu cần có mạng).
3. Chạy tất cả test: chọn dự án, bấm **Alt+F6**.
4. Chạy một lớp test: mở lớp đó, bấm **Ctrl+F6**.

## Kết quả mong đợi

| Dự án | Lớp test | Số test |
|---|---|---|
| Lab01_JUnit | `TestJUnit` | 1 |
| Lab01_JUnit | `AppTest` (dữ liệu 2, 4, 0, -6) | 4 |
| Lab01_JUnit | `MathUtilsTest` | 15 |
| **Lab01_JUnit (tổng)** | | **20** |
| Lab01_ThucHanh | `MayTinhTest` | 4 |
| Lab01_ThucHanh | `MayTinhCsvTest` | 5 |
| Lab01_ThucHanh | `ChuoiTienIchTest` | 9 |
| **Lab01_ThucHanh (tổng)** | | **18** |

Tất cả test đều PASS (BUILD SUCCESS). Các lần cố ý làm test FAIL được ghi lại trong file báo cáo.
