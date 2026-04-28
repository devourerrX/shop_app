# 👟 ShopApp — Flutter E-Commerce UI

![Home Screen](assets/images/home_screen.png)

A clean, responsive e-commerce app built with Flutter and Provider. Browse sneakers, filter by brand, pick your size, and manage your cart — all wrapped in a polished Material 3 interface with custom typography.

---

## 🛠️ Engineering Stack

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Provider](https://img.shields.io/badge/Provider-6.0.5-4CAF50?style=for-the-badge)

**State Management**: [Provider](https://pub.dev/packages/provider) — `ChangeNotifier` pattern with `CartProvider` handling all cart mutations via `notifyListeners()`. Consumer widgets rebuild reactively on state changes.

---

## ⚡ Core Functionality

| Feature | Implementation Details |
|---------|----------------------|
| **Product Catalog** | Static product dataset with image assets, pricing, and available sizes |
| **Brand Filtering** | Horizontal `ListView` of `Chip` widgets — filter by All, Nike, Adidas, Bata |
| **Responsive Layout** | `LayoutBuilder` switches between `ListView` (mobile) and `GridView` (desktop >1080px) |
| **Size Selection** | `Chip`-based selector on product detail with visual active state |
| **Cart Operations** | Add with validation (size required), remove with `AlertDialog` confirmation |
| **Navigation** | `IndexedStack` + `BottomNavigationBar` for instant tab switching without rebuilds |
| **Theming** | Custom `ThemeData` with Lato font family, seeded color scheme, and Material 3 |

---

## 📱 App Flow

| Home & Filter | Product Detail | Cart | Delete Confirmation |
|--------------|----------------|------|---------------------|
| ![Home](assets/images/home_screen.png) | ![Cart](assets/images/cart_page.png) | ![Added to Cart](assets/images/added_to_cart.png) |  ![Delete](assets/images/delete.png) |

---

## 🧱 Project Structure

```
lib/
├── main.dart                 # Entry point, MultiProvider setup, ThemeData
├── global_variable.dart      # Static product dataset
├── providers/
│   └── cart_provider.dart    # ChangeNotifier — cart add/remove logic
├── pages/
│   ├── home_page.dart        # IndexedStack + BottomNavigationBar shell
│   ├── cart_page.dart        # Cart list with dismiss confirmation
│   └── product_details_page.dart  # Size picker + Add to Cart CTA
└── widgets/
    ├── product_list.dart     # Search bar, filter chips, responsive product grid
    └── product_card.dart     # Reusable product card component
```

---

## 🚀 Quick Start

```bash
# 1. Clone the repo
git clone <your-repo-url>

# 2. Install dependencies
flutter pub get

# 3. Run the app
flutter run
```

---

## 🎯 Technical Highlights

- **Reactive State**: `context.watch<CartProvider>()` triggers rebuilds on cart changes; `context.read<CartProvider>()` for one-off actions
- **Validation UX**: Size-mandatory check before add — surfaces `SnackBar` feedback for both success and error states
- **Adaptive UI**: `SliverGridDelegateWithFixedCrossAxisCount` with `childAspectRatio` tuning for large screens
- **Component Reusability**: `ProductCard` accepts dynamic background colors and works across both list and grid contexts

---

## 🤝 Contributing

Fork it, file issues, or open PRs. Want to wire up a real backend, add persistent cart storage with Hive, or implement a proper search filter? Jump in.

---

## 📄 License

MIT — build on it, ship it, iterate.

---

*Built with Flutter & Provider — because managing state shouldn't be harder than picking your shoe size.*

