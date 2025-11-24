
# 📘 **Advanced Calculator — Flutter**

Một ứng dụng **máy tính nâng cao** được xây dựng bằng Flutter, hỗ trợ Basic Mode, Scientific Mode, và Programmer Mode với UI hiện đại, state management dùng Provider và biểu thức toán học mạnh mẽ.

---

# 📌 **1. Project Description**

Advanced Calculator là ứng dụng máy tính đa chức năng gồm:

* Bộ xử lý biểu thức mạnh (PEMDAS, ngoặc, implicit multiplication)
* Chế độ: Basic / Scientific / Programmer
* Lưu lịch sử tính toán (50 mục)
* Theme: Light / Dark / System
* Các thao tác gesture: swiping, long-press, pinch-to-zoom
* Giao diện đẹp, animation mượt

Ứng dụng được thiết kế để mô phỏng các calculator chuyên nghiệp trên Android/iOS.

---

# ⭐ **2. Features**

## 🧮 **Basic Mode**

* Phép tính cơ bản: + − × ÷
* C, CE (Backspace), %, ±
* Multi-line display
* Lịch sử 3 phép tính gần nhất

## 📐 **Scientific Mode**

* sin, cos, tan, asin, acos, atan
* log, ln, log₂
* x², x³, xʸ
* √, ∛
* π, e
* Parentheses ()
* n! (Factorial)
* Angle mode: DEG / RAD
* Memory: M+, M−, MR, MC

## 💻 **Programmer Mode**

* Binary / Octal / Decimal / Hex
* AND, OR, XOR, NOT
* Shift left << và right >>
* Chuyển đổi hệ theo thời gian thực

## 📚 **History**

* Lưu 25–100 phép tính (tùy chỉnh)
* Nhấn vào lịch sử để dùng lại
* Swipe để xóa
* Long press “C” để clear history

## 🎨 **UI / UX**

* Multi-line display
* Animation nút nhấn
* Animation chuyển mode
* Error shake
* Pinch để tăng/giảm font
* Swipe để xóa ký tự cuối

## ⚙ **Settings**

* Theme: Light / Dark / System
* Decimal precision: 2–10
* Angle mode: DEG/RAD
* Haptic feedback
* Sound effects
* History size
* Clear all history

---

# 🖼 **3. Screenshots / GIFs**

![Basic Mode](images/basic_mode.png)
![Scientific Mode](images/scientific_mode.png)
![Programmer Mode](images/programmer_mode.png)
![Settings](images/settings.png)
![History](images/History.png)
```

---

# 🏗 **4. Architecture Diagram**

## **Thư mục chính**

```txt
lib/
│
├── main.dart
│
├── models/
│   ├── calculation_history.dart
│   ├── calculator_mode.dart
│   └── calculator_settings.dart
│
├── providers/
│   ├── calculator_provider.dart
│   ├── theme_provider.dart
│   └── history_provider.dart
│
├── screens/
│   ├── calculator_screen.dart
│   ├── history_screen.dart
│   └── settings_screen.dart
│
├── widgets/
│   ├── display_area.dart
│   ├── button_grid.dart
│   └── calculator_button.dart
│
├── utils/
│   ├── calculator_logic.dart
│   ├── expression_parser.dart
│   └── constants.dart
│
└── services/
    └── storage_service.dart
```

## **Mô hình hoạt động**

```txt
UI (Screens + Widgets)
        ↓
Provider (State Management)
        ↓
Logic + Parser + Storage
        ↓
Models (Data)
```

---

# 🛠 **5. Setup Instructions**

## **Clone project**

```bash
git clone https://github.com/lonely-ntc/flutter_advanced_calculator_NguyenTheChuong.git
cd flutter_advanced_calculator_NguyenTheChuong
```

## **Install packages**

```bash
flutter pub get
```

## **Run app**

```bash
flutter run
```

---

# 🧪 **6. Testing Instructions**

## Chạy toàn bộ test:

```bash
flutter test
```

## Các test quan trọng:

* Expression parsing
* Trigonometric functions
* Programmer bitwise operations
* Memory functions
* Dark/Light theme persistence
* History load/save
* Button interactions & gestures

Integration test:

```bash
flutter test integration_test
```

---

# ⚠ **7. Known Limitations**

* Implicit multiplication chưa hỗ trợ tất cả pattern phức tạp
* Factorial hạn chế với large number
* Programmer mode chưa hỗ trợ signed 2’s complement conversions
* UI chưa tối ưu hoàn toàn cho tablet

---

# 🚀 **8. Future Improvements**

* Plotting graph f(x)
* Voice input tính toán
* History export CSV / PDF
* Theme tùy chỉnh nhiều màu
* Hỗ trợ nhập bằng bàn phím vật lý
* Cải thiện expression parser để xử lý implicit multiplication nâng cao

---

