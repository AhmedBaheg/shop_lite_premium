# SHOP LITE PREMIUM 🛒

### Flutter storefront with Firebase auth, a Firestore cart and AR/EN localization

SHOP LITE PREMIUM is the full version of the [shop_lite](https://github.com/AhmedBaheg/shop_lite) idea. It keeps the catalog and cart flow and adds the parts a real storefront needs: email and Google sign-in through Firebase Auth, a cart stored per user in Cloud Firestore, a wishlist kept on the device, English and Arabic localization, and a profile area with language and appearance settings.

The catalog still comes from the public [dummyjson.com](https://dummyjson.com/products) API over Dio. The code follows a feature-first Clean Architecture layout with a sealed `Result` type, use cases, and Cubits.

---

## Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Technology stack](#technology-stack)
- [Firebase](#firebase)
- [Product API](#product-api)
- [Local storage](#local-storage)
- [Localization](#localization)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Implementation status](#implementation-status)
- [Tests](#tests)

---

## Overview

| Item | Details |
|---|---|
| App name | Shop Lite Premium |
| App type | Product catalog, cart, wishlist and profile |
| Framework | Flutter, Dart SDK `^3.13.1` |
| State management | flutter_bloc (Cubit) |
| Navigation | `Navigator` with `MaterialPageRoute` |
| Authentication | Firebase Auth: email/password and Google Sign-In |
| Cart | Cloud Firestore, one subcollection per user |
| Wishlist | Hive box on the device |
| Product catalog | `https://dummyjson.com/products` over Dio |
| Localization | English and Arabic (ARB, generated l10n) |
| Tests | One widget test file (Flutter template test) |

App start is auth-aware: `main.dart` reads the saved user id from a Hive box and opens either the home screen or the auth flow.

---

## Features

### Authentication

- Create account with full name, email and password; the account is created with Firebase Auth and a `users/{uid}` Firestore document is written with the profile.
- Sign in with email and password; the uid is stored in a Hive box and used by the cart data source.
- Google Sign-In through `google_sign_in` with a Firebase credential.
- Forgot password sends a Firebase password reset email.
- Logout clears the stored uid and signs out of Firebase.
- A Facebook button is present in the auth actions row; there is no handler behind it yet.

### Catalog

- Products loaded from dummyjson with `ProductCubit`, which keeps both the full list and a filtered list.
- Search filters products by title on the client; the result count is shown above the grid.
- Product cards with image, title, price and colour options, in explore and grid layouts.
- Product details screen with image, meta information, colour selector and an add-to-cart button showing the price.

### Cart

- Cart stored per user in Firestore at `users/{uid}/cart/{productId}`, with `createdAt` server timestamps so items come back in the order they were added.
- Add, update quantity and delete operations through use cases over a Firestore data source.
- Cart screen with item cards, quantity selector, order summary rows and a checkout button that is not wired to a flow yet.

### Wishlist

- Favorites toggled from product cards and stored in a Hive box keyed by product id, with `IsFavoriteUseCase` and `ToggleFavoriteUseCase`.
- Wishlist screen with its own header and empty state.

### Profile, language and appearance

- Profile screen with user information from the profile flow, plus menu rows for orders, saved addresses, payment methods, language, appearance, notifications, help and support, and logout.
- Language screen switches between Arabic and English; the choice is stored in Hive and applied by `LanguageCubit`.
- Appearance screen offers light and dark options.

---

## Architecture

```text
features/<feature>/
├── data/
│   ├── data_sources/  remote (Firebase, Dio) or locale (Hive)
│   ├── models/
│   └── repo/
├── domain/
│   ├── entities/
│   ├── repo/
│   └── use_cases/
└── presentation/
    ├── cubits/
    ├── views/
    └── widgets/
```

- **Result type.** `core/network/result.dart` defines `Success<T>` and `Failure<T>`; repositories return them instead of throwing, and Cubits switch on the type to emit success or failure states.
- **Use cases.** Each user action has one: `GetProductUseCase`, `AddToCartUseCase`, `ChangeCartQuantityUseCase`, `DeleteCartItemUseCase`, `GetCartItemsUseCase`, `LoginUseCase`, `CreateAccountUseCase`, `SignInWithGoogleUseCase`, `ForgotPasswordUseCase`, `LogoutUseCase`, `GetUserDataUseCase`, `ToggleFavoriteUseCase`, `IsFavoriteUseCase`, `GetFavoriteUseCase`, `ChangeLanguageUseCase`, `GetLanguageUseCase`.
- **Dependency injection.** Manual construction in the view that owns the flow (`ProductParentView` builds `ProductCubit` with its use case and repository, and the favourite Cubit next to it). There is no service locator, so the wiring stays readable.
- **Cubits.** `AuthCubit`, `ProductCubit`, `CartCubit`, `FavoriteCubit`, `LanguageCubit`.
- **Shared layer.** `core/shared_widgets` holds the app bar, bottom navigation, text field, buttons, dividers, loading indicator and empty state; `core/theme` holds colours, text styles and theme; `core/utils` holds spacing, asset strings, constants and validation.
- **Navigation.** Plain `Navigator` pushes; there is no router package.

---

## Technology stack

| Package | Responsibility |
|---|---|
| flutter_bloc, bloc | Cubit state management |
| cloud_firestore | User documents and per-user cart |
| firebase_auth | Email/password accounts and sessions |
| google_sign_in | Google identity for Firebase sign-in |
| flutter_facebook_auth | Declared for Facebook sign-in; button not wired yet |
| hive, hive_flutter, hive_generator | Local storage: language, uid, favourites |
| dio | Product catalog HTTP client |
| intl | Formatting support |
| flutter_svg | SVG icons |
| google_fonts | Typography |
| flutter_localizations | Localization delegates |
| flutter_launcher_icons | Android launcher icon generation |

---

## Firebase

- `lib/firebase_options.dart` is committed for the project the app was built against, and `main.dart` initialises Firebase inside `Constant.setUp()` before `runApp`.
- Firestore layout:

```text
users/{uid}
  ├── name, email, ... (from UserModel)
  └── cart/{productId}
        ├── product fields (via CartModel)
        └── createdAt (server timestamp)
```

- Authentication: email/password and Google. The uid is cached in Hive (`uid_box`) so the cart data source can address the right document without an extra auth lookup.
- To run against your own Firebase project, run `flutterfire configure` and regenerate `lib/firebase_options.dart`, then enable Email/Password and Google providers in the Firebase console.

---

## Product API

```dart
final response = await _dio.get('https://dummyjson.com/products');
```

One unauthenticated endpoint returning a `products` array; `ProductModel` maps it and the generated Hive adapter (`product_model.g.dart`) lets product objects be stored in the favourites box. If you change the model, regenerate with:

```bash
dart run build_runner build --delete-conflicting-outputs
```

---

## Local storage

| Hive box | Contents |
|---|---|
| `lang_box` | Selected language code |
| `uid_box` | Firebase uid, used for Firestore paths and the start-up route |
| `fav_box` | Favourite `ProductModel` objects, keyed by product id |
| `theme_box` | Opened for the appearance setting; nothing is written to it yet |

---

## Localization

- ARB sources: `lib/l10n/app_en.arb` and `app_ar.arb`, with generated `app_localizations*.dart` committed.
- Keys cover auth, home and explore, product, cart, wishlist, profile and settings.
- The selected locale is applied at `MaterialApp` level from `LanguageCubit`; `flutter gen-l10n` regenerates after ARB edits.

---

## Project structure

```text
lib/
├── core/
│   ├── network/          Result type
│   ├── shared_widgets/   app bar, nav bar, fields, buttons, states
│   ├── theme/            colors, text styles, theme
│   └── utils/            constants, spacing, strings, validation
├── features/
│   ├── appearance/  auth/  cart/  language/  product/  profile/  wishlist/
│   └── home_view.dart
├── l10n/                 ARB sources and generated localizations
├── firebase_options.dart
└── main.dart
assets/
├── icons/
└── images/
```

---

## Getting started

### Prerequisites

- Flutter SDK with Dart `^3.13.1`.
- A Firebase project with Email/Password and Google sign-in enabled, if you want auth and cart persistence.
- Network access for the dummyjson catalog.

### Run it

```bash
git clone https://github.com/AhmedBaheg/shop_lite_premium.git
cd shop_lite_premium
flutter pub get
flutter run
```

If you are using your own Firebase project:

```bash
flutterfire configure
dart run build_runner build --delete-conflicting-outputs   # only if models changed
```

---

## Configuration

| What | Where |
|---|---|
| Firebase project options | `lib/firebase_options.dart` |
| Firestore paths | `features/cart/data/data_sources/remote/cart_firestore_remote_data_source_impl.dart`, `features/auth/data/data_sources/remote/auth_remote_data_source_impl.dart` |
| Product endpoint | `features/product/data/data_sources/remote/product_api_remote_data_source_impl.dart` |
| Hive box names and keys | `core/utils/constant.dart` |
| App icon | `flutter_launcher_icons` block in `pubspec.yaml` |

---

## Implementation status

| Area | Current implementation |
|---|---|
| Email/password auth, Google sign-in, password reset, logout | Wired to Firebase Auth |
| User profile document | Written to Firestore on create account; read through `GetUserDataUseCase` |
| Product catalog and search | Live dummyjson call, client-side title filter |
| Cart | Firestore per user: add, update quantity, delete, list |
| Wishlist | Hive, persisted |
| Language | Wired and persisted |
| Appearance (light/dark) | Selection UI only; the choice is not persisted and the app theme does not switch yet |
| Sort control on the explore screen | Placeholder tap target |
| Checkout button | No checkout flow behind it |
| Profile rows for orders, addresses and payment methods | Display rows without destination screens |
| Facebook sign-in | Button only |
| Tests | Template widget test only |

---

## Tests

`test/widget_test.dart` is still the Flutter template counter test, so it does not cover this app. The next useful tests are `ProductCubit` search filtering, `CartCubit` quantity rules against a fake cart repository, and `AuthCubit` failure handling.

---

## Notes

- The cart and wishlist are separate on purpose: the cart is account data in Firestore, the wishlist is device data in Hive. Moving the wishlist to Firestore would make it follow the user across devices.
- Product and cart models are Hive-adapted, so regenerating the adapter is required whenever their fields change.
