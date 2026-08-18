<div align="center">

# 🛒 Flutter Grocery App

**A complete multi-vendor grocery shopping platform — Flutter mobile app + PHP (CodeIgniter) admin & REST API backend.**

[![Flutter](https://img.shields.io/badge/Flutter-3.0-blue?logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-2.12+-0175C2?logo=dart&logoColor=white)](https://dart.dev)
[![PHP](https://img.shields.io/badge/PHP-7.x-777BB4?logo=php&logoColor=white)](https://php.net)
[![CodeIgniter](https://img.shields.io/badge/CodeIgniter-3.x-EF4223?logo=codeigniter&logoColor=white)](https://codeigniter.com)
[![License](https://img.shields.io/badge/License-Proprietary-red.svg)](#license)

**Version 2.0.0**

</div>

---

## ✨ Features

### 📱 Mobile App (Flutter)
- 🏪 Multi-vendor & multi-branch grocery stores
- 🧺 Cart, checkout & order tracking
- 📅 Scheduled orders & transactions
- ⭐ Product & shop ratings/reviews
- 🎯 Search with filters, sorting & categories
- 💳 Multi-payment gateways (PayPal, Stripe, Braintree, Paystack, Razorpay)
- 🔔 Push notifications
- 🌍 Multi-language & multi-currency support
- 📍 Map-based delivery location (Google Maps / OpenStreetMap)
- 🧾 Coupons, discounts & best-choice products
- 👤 Customer accounts: register, login, phone & social login

### 🖥️ Admin Panel (CodeIgniter)
- 📊 Analytics & dashboard
- 🛍️ Products, categories & subcategories management
- 🏬 Shop & delivery-boy management
- 📦 Order, refund & schedule management
- 💵 Transactions & payment status
- 🏷️ Coupons, attributes & collections
- 🔑 API key & system user management
- 🌐 Language & mobile settings control

---

## 📂 Project Structure

```
Flutter-Grocery/
├── Mobile Source/
│   └── Flutter-Grocery/          # Flutter mobile application
│       ├── lib/                  # App source code
│       ├── packages/             # Local packages
│       ├── pubspec.yaml
│       └── ...
├── Backend(Source and Sample Data)/
│   ├── flutter-grocery-admin/    # PHP admin panel + REST API (CodeIgniter)
│   └── sample data/              # Sample database (SQL) & data files
└── UserGuide/                    # Documentation & user guide
```

---

## 🚀 Getting Started

### Prerequisites

| Tool       | Version      |
|------------|--------------|
| Flutter    | 3.x          |
| Dart       | >= 2.12.0    |
| PHP        | 7.x          |
| MySQL      | 5.7+         |
| Web Server | Apache / Nginx |

### 1️⃣ Backend Setup

1. Copy the `flutter-grocery-admin` folder to your web root (e.g. `htdocs`).
2. Import `sample data/sample_data.sql` into your MySQL database.
3. Configure your database credentials in `application/config/database.php`.
4. Set your API keys & base URL in `application/config/ps_config.php`.
5. Access the admin panel at `http://localhost/flutter-grocery-admin/`.

### 2️⃣ Mobile App Setup

1. Open the Flutter project:
   ```bash
   cd "Mobile Source/Flutter-Grocery"
   flutter pub get
   ```
2. Point the app to your backend URL (search for `AppInfo` / API base URL in the source).
3. Run the app:
   ```bash
   flutter run
   ```
4. Build for production:
   ```bash
   flutter build apk --release   # Android
   flutter build ios --release   # iOS
   ```

---

## 📖 Documentation

Full setup, configuration, and user guide is available in the [`UserGuide/`](UserGuide/) directory.

---

## ⚙️ Technologies

- **Frontend:** Flutter, Dart
- **Backend:** PHP, CodeIgniter 3, REST API
- **Database:** MySQL
- **Payments:** PayPal, Stripe, Braintree, Paystack, Razorpay
- **Maps:** Google Maps, OpenStreetMap (Flutter Map)

---

## ⚠️ License

This is a proprietary/commercial source code. **Redistribution or resale without the original author's permission is strictly prohibited.**

---

<div align="center">
Made with ❤️ for the Flutter community
</div>