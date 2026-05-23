# UBIT Student Hub - Flutter Application

A centralized campus application for updates, student marketplace, and profile management.

---

## 📁 Project Structure

```
ubit_hub/
├── lib/
│   ├── main.dart                    # App entry point
│   ├── theme/
│   │   └── app_theme.dart           # Global theme, colors, styles
│   ├── models/
│   │   └── models.dart              # Product, NewsItem data classes
│   ├── data/
│   │   └── mock_data.dart           # Hardcoded mock lists
│   ├── screens/
│   │   ├── login_screen.dart        # Screen 1: Authentication
│   │   ├── main_shell.dart          # Shell: BottomNav + Drawer + Logout Dialog
│   │   ├── home_screen.dart         # Screen 2: Dashboard
│   │   ├── marketplace_screen.dart  # Screen 3: Marketplace
│   │   └── profile_screen.dart      # Screen 4: Profile Portal
│   └── widgets/
│       ├── featured_news_card.dart  # Reusable featured news widget
│       ├── news_list_item.dart      # Reusable news list tile widget
│       └── product_card.dart        # Reusable product card widget
└── pubspec.yaml
```

---

## 🚀 Getting Started

### Prerequisites
- Flutter SDK ≥ 3.0.0
- Dart SDK ≥ 3.0.0

### Run the App
```bash
cd ubit_hub
flutter pub get
flutter run
```

---

## 📱 Screens & Features

### Screen 1: Login (`login_screen.dart`)
- `Form` with `GlobalKey<FormState>` for validation
- `TextFormField` for email (regex validation) and password (min 6 chars)
- `StatefulWidget` managing `obscureText` toggle for password
- `CheckboxListTile` for "Remember Me" state
- `ElevatedButton` → navigates to MainShell on valid login
- `GestureDetector` on "Create an account" link
- Footer with system status badge

### Screen 2: Dashboard (`home_screen.dart`)
- `AppBar` with hamburger menu (opens `Scaffold.of(ctx).openDrawer()`) and avatar
- GPA + Next Class status cards using `Row` of `Expanded` widgets
- `FeaturedNewsCard` — extracted `StatelessWidget` with `Stack` + `Positioned` FEATURED badge
- `ListView` of `NewsListItem` widgets inside a decorated Container
- `FloatingActionButton` (circle)

### Screen 3: Marketplace (`marketplace_screen.dart`)
- `StatefulWidget` managing `_selectedFilter` string
- Filter chips in a `SingleChildScrollView` (horizontal)
- `GridView.builder` with `SliverGridDelegateWithFixedCrossAxisCount(crossAxisCount: 2)`
- `ProductCard` — extracted `StatelessWidget` using `Stack` + `Positioned` for price badge overlaying image corner
- `FloatingActionButton.extended` "Sell Item" button
- Filtered product list computed from mock data

### Screen 4: Profile (`profile_screen.dart`)
- `TabController` (3 tabs: Personal Info, My Listings, Settings) with `initState`/`dispose`
- `TabBar` + `Expanded(child: TabBarView(...))`
- `Form` wrapping `TextFormField` widgets with validators
- `DropdownButtonFormField` for Department Selection
- `RadioListTile` widgets in a `GridView` for Gender (Male, Female, Non-binary)
- `LinearProgressIndicator` inside dark blue card for Profile Strength
- Cancel (OutlinedButton) + Save Changes (ElevatedButton)

### Screen 5: Drawer + Logout Dialog (`main_shell.dart`)
- `Scaffold(drawer: Drawer(...))` with `DrawerHeader` and `ListTile` items
- Log Out `ListTile` calls `showDialog()`
- `AlertDialog` with custom icon, message, and two styled buttons:
  - "No, stay" → `OutlinedButton` (grey, dismisses dialog)
  - "Yes, sign out" → `ElevatedButton` (dark blue) calls `Navigator.pushAndRemoveUntil` back to LoginScreen

---

## 🏗️ Technical Implementation

| Requirement | Implementation |
|---|---|
| Custom Widget Extraction | `FeaturedNewsCard`, `NewsListItem`, `ProductCard` — all separate Stateless widgets |
| StatefulWidget | Login (obscureText, rememberMe), MarketplaceScreen (filter), ProfileScreen (gender, dept), MainShell (navIndex) |
| Controllers lifecycle | TabController, TextEditingControllers — created in `initState`, disposed in `dispose` |
| Mock Data | `List<Product>` and `List<NewsItem>` in `mock_data.dart` using class instances |
| Form Validation | `GlobalKey<FormState>`, `TextFormField` with validators on email (regex) and password (length) |
| Navigation | `Navigator.pushReplacement` (login→main), `Navigator.pushAndRemoveUntil` (logout) |
| Stack + Positioned | Featured badge on news card, price badge + condition badge on product card |
| GridView.builder | Marketplace grid with `SliverGridDelegateWithFixedCrossAxisCount` |
| TabController | Profile screen with 3 tabs |
| DropdownButtonFormField | Department selection |
| RadioListTile | Gender identification in 2-column GridView |
| LinearProgressIndicator | Profile strength bar |
| showDialog | Logout confirmation AlertDialog |
| Drawer | Side navigation with DrawerHeader |

---

## 🎨 Design System (`app_theme.dart`)

| Token | Value |
|---|---|
| Primary Blue | `#1A2E5A` |
| Accent Blue | `#1E3A8A` |
| Background | `#F3F4F6` |
| Card White | `#FFFFFF` |
| Text Dark | `#111827` |
| Text Medium | `#6B7280` |
| Success Green | `#22C55E` |
| Error Red | `#EF4444` |
