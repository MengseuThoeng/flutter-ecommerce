# Guide: Add to Cart Flow & Drawer Behavior

This guide explains the user flow and code logic for the "Add to Cart" feature and the Drawer (sidebar) UI in the ecommerce Flutter app.

---

## 1. Add to Cart Flow

- **Location:** `lib/views/product_detail/product_detail.dart`
- **Logic:**  
  When the user taps the "Add to Cart" button:
  ```dart
  if (!AuthService.isLoggedIn()) {
    Navigator.pushNamed(context, '/login');
    // User is redirected to login if not authenticated
  } else {
    // Add product to cart (API/local logic)
  }
  ```
- **Explanation:**  
  - Checks if the user is logged in using `AuthService.isLoggedIn()`.
  - If not logged in, navigates to the login page.
  - If logged in, proceeds to add the product to the cart.

---

## 2. Drawer (Sidebar) Behavior

- **Location:** `lib/views/mainpage/main_page.dart`
- **Logic:**  
  The drawer UI adapts based on login state:
  ```dart
  bool loggedIn = AuthService.token != null;
  if (loggedIn) {
    // Show user info, settings, logout
  } else {
    // Show guest info, login button
  }
  ```
- **Explanation:**  
  - Uses `AuthService.token` to check authentication.
  - If logged in, shows user options and logout.
  - If not logged in, shows guest message and login option.

---

## 3. Authentication Logic

- **Location:** `lib/services/auth_service.dart`
- **Logic:**  
  ```dart
  class AuthService {
    static String? token;
    bool isLoggedIn() => token != null;
    // login() sets token, logout clears it
  }
  ```
- **Explanation:**  
  - `token` is set after successful login.
  - `isLoggedIn()` returns true if token exists.
  - UI updates based on token presence.

---

## 4. Example Credentials

- Username: `johnd`
- Password: `m38rmF$`

---

If you want a deeper explanation of any specific file or function, let me know!
