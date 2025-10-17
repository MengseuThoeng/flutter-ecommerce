# Fetch API Documentation - E-commerce App

## 📋 Overview
This document explains the complete process of fetching product data from the FakeStore API in this Flutter e-commerce application. The API integration allows the app to display real product data including images, prices, descriptions, and ratings.

---

## 🗂️ File Structure & Flow

### 1. **Configuration File**
**File:** `lib/configs/app_config.dart`

```dart
class AppConfig {
  String baseUrl = 'fakestoreapi.com';
  String productUrl = '/products';
}
```

**Purpose:**
- Stores API endpoints and base URLs
- Centralizes configuration for easy maintenance
- Allows easy switching between development/production APIs

**What it does:**
- `baseUrl`: The domain name of the API server (FakeStore API)
- `productUrl`: The endpoint path to fetch products

---

### 2. **Data Model File**
**File:** `lib/models/product_model.dart`

**Purpose:**
- Defines the structure of product data
- Handles JSON serialization/deserialization
- Provides type-safe access to product information

**Key Components:**

#### ProductModel Class
```dart
class ProductModel {
  final int id;              // Unique product identifier
  final String title;        // Product name
  final double price;        // Product price in USD
  final String description;  // Detailed product description
  final Category category;   // Product category enum
  final String image;        // URL to product image
  final Rating rating;       // Rating object with rate and count
}
```

#### JSON Parsing Functions
```dart
// Converts JSON string to List of ProductModel objects
List<ProductModel> productModelFromJson(String str)

// Converts List of ProductModel objects to JSON string
String productModelToJson(List<ProductModel> data)
```

#### Category Enum
Handles different product categories:
- `ELECTRONICS`
- `JEWELERY`
- `MEN_S_CLOTHING`
- `WOMEN_S_CLOTHING`

#### Rating Class
```dart
class Rating {
  final double rate;  // Average rating (0-5)
  final int count;    // Number of reviews
}
```

**How it works:**
1. Takes raw JSON response from API
2. Parses it into Dart objects
3. Provides easy access to product properties throughout the app

---

### 3. **Service Layer File**
**File:** `lib/services/product_service.dart`

**Purpose:**
- Handles all HTTP requests to the API
- Processes API responses
- Provides clean interface for UI to fetch data

```dart
class ProductService {
  Future<List<ProductModel>> fetchProductData() async {
    // 1. Build the complete API URL
    var url = Uri.https(AppConfig().baseUrl, AppConfig().productUrl);
    
    // 2. Make HTTP GET request to the API
    var response = await http.get(url);
    
    // 3. Check if request was successful
    if (response.statusCode == 200) {
      // Success: Convert JSON to ProductModel list
      List<ProductModel> products = productModelFromJson(response.body);
      return products;
    } else {
      // Error: Return empty list
      return [];
    }
  }
}
```

**Step-by-step breakdown:**

1. **URL Construction**
   - Uses `Uri.https()` to build a secure HTTPS URL
   - Combines `baseUrl` + `productUrl` = `https://fakestoreapi.com/products`

2. **HTTP GET Request**
   - `http.get(url)` sends a request to the API
   - `await` waits for the response before continuing
   - Returns a `Response` object with status code and body

3. **Response Handling**
   - `statusCode == 200` means success
   - `response.body` contains the JSON string
   - Calls `productModelFromJson()` to convert JSON → Dart objects

4. **Error Handling**
   - If status code is not 200 (error), returns empty list
   - Prevents app crashes from failed requests

---

### 4. **UI Implementation File**
**File:** `lib/views/homepage/home_page.dart`

**Purpose:**
- Displays the fetched products to users
- Manages UI state during data loading
- Handles user interactions

**Key Components:**

#### State Variables
```dart
final _productService = ProductService();  // Service instance
List<ProductModel> _products = [];         // Stores fetched products
```

#### Lifecycle Method
```dart
@override
void initState() {
  fetchProduct();  // Fetch data when widget loads
  super.initState();
}
```

#### Fetch Function
```dart
Future<void> fetchProduct() async {
  // Call service to get products from API
  _products = await _productService.fetchProductData();
  
  // Rebuild UI with new data
  setState(() {});
}
```

**Flow:**
1. Widget initializes → `initState()` called
2. `fetchProduct()` executes
3. Calls `ProductService.fetchProductData()`
4. Waits for API response
5. Stores products in `_products`
6. `setState()` triggers UI rebuild
7. Products display on screen

---

## 🔄 Complete Data Flow Diagram

```
┌─────────────────────────────────────────────────────────────┐
│ 1. APP STARTS                                               │
│    └─> main.dart initializes the app                        │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│ 2. HOME PAGE LOADS                                          │
│    └─> home_page.dart initState() called                    │
│        └─> fetchProduct() function executed                 │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│ 3. SERVICE LAYER CALLED                                     │
│    └─> ProductService.fetchProductData() executed           │
│        └─> Reads config from app_config.dart                │
│        └─> Builds URL: https://fakestoreapi.com/products    │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│ 4. HTTP REQUEST SENT                                        │
│    └─> http.get() sends request to FakeStore API            │
│    └─> Waits for response...                                │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│ 5. API RESPONSE RECEIVED                                    │
│    └─> Response status: 200 (Success)                       │
│    └─> Response body: JSON string with product data         │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│ 6. JSON PARSING                                             │
│    └─> productModelFromJson() in product_model.dart         │
│    └─> Converts JSON string → List<ProductModel>            │
│    └─> Each product object contains:                        │
│        • id, title, price, description                      │
│        • category, image URL, rating                        │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│ 7. DATA STORED IN STATE                                     │
│    └─> _products list populated with ProductModel objects   │
│    └─> setState() called to rebuild UI                      │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│ 8. UI DISPLAYS PRODUCTS                                     │
│    └─> ListView.builder creates product cards               │
│    └─> Each card shows: image, title, price, rating         │
│    └─> User can tap to view product details                 │
└─────────────────────────────────────────────────────────────┘
```

---

## 📊 API Response Example

**Request:**
```
GET https://fakestoreapi.com/products
```

**Response:**
```json
[
  {
    "id": 1,
    "title": "Fjallraven - Foldsack No. 1 Backpack",
    "price": 109.95,
    "description": "Your perfect pack for everyday use...",
    "category": "men's clothing",
    "image": "https://fakestoreapi.com/img/81fPKd-2AYL._AC_SL1500_.jpg",
    "rating": {
      "rate": 3.9,
      "count": 120
    }
  },
  {
    "id": 2,
    "title": "Mens Casual Premium Slim Fit T-Shirts",
    "price": 22.3,
    "description": "Slim-fitting style, contrast raglan...",
    "category": "men's clothing",
    "image": "https://fakestoreapi.com/img/71-3HjGNDUL._AC_SY879._SX._UX._SY._UY_.jpg",
    "rating": {
      "rate": 4.1,
      "count": 259
    }
  }
  // ... more products
]
```

---

## 🔍 How Product Detail Page Uses the Data

**File:** `lib/views/product_detail/product_detail.dart`

**Data Flow to Detail Page:**

1. **User Action**
   - User taps on a product card in home page
   
2. **Navigation**
   ```dart
   Navigator.pushNamed(
     context,
     '/product_detail',
     arguments: {
       'product': product,              // Single product object
       'relatedProducts': products      // All products for "related" section
     }
   );
   ```

3. **Data Reception**
   ```dart
   // Receive passed data
   final args = ModalRoute.of(context)!.settings.arguments as Map<String, dynamic>;
   final ProductModel product = args['product'];
   final List<ProductModel> relatedProducts = args['relatedProducts'];
   ```

4. **Display Components**
   - **Product Image**: `Image.network(product.image)`
   - **Title**: `Text(product.title)`
   - **Price**: `Text('\$${product.price}')`
   - **Rating**: Star icons based on `product.rating.rate`
   - **Description**: `Text(product.description)`
   - **Category**: `product.category`
   - **Related Products**: Filtered list of same category items

---

## 🛠️ Dependencies Required

**File:** `pubspec.yaml`

```yaml
dependencies:
  flutter:
    sdk: flutter
  http: ^1.1.0  # For making HTTP requests
```

**Installation:**
```bash
flutter pub get
```

---

## ⚠️ Error Handling

### Current Implementation
- Returns empty list `[]` if API call fails
- Prevents app crashes

### Recommended Improvements
```dart
Future<List<ProductModel>> fetchProductData() async {
  try {
    var url = Uri.https(AppConfig().baseUrl, AppConfig().productUrl);
    var response = await http.get(url);
    
    if (response.statusCode == 200) {
      return productModelFromJson(response.body);
    } else {
      throw Exception('Failed to load products: ${response.statusCode}');
    }
  } catch (e) {
    print('Error fetching products: $e');
    return [];
  }
}
```

---

## 🎯 Key Concepts Explained

### 1. **Asynchronous Programming**
- `async`/`await` keywords handle operations that take time
- Prevents UI freezing while waiting for API response
- `Future<T>` represents value that will be available later

### 2. **HTTP Status Codes**
- `200`: Success - Request completed successfully
- `404`: Not Found - Resource doesn't exist
- `500`: Server Error - API server issue

### 3. **State Management**
- `setState()` tells Flutter to rebuild the widget
- Updates UI with new data from API
- Required after async operations complete

### 4. **Model Pattern**
- Separates data structure from business logic
- Type-safe access to properties
- Easier to maintain and test

### 5. **Service Layer Pattern**
- Abstracts API calls from UI code
- Single responsibility principle
- Easy to mock for testing

---

## 📱 File Locations Summary

| File | Location | Purpose |
|------|----------|---------|
| App Config | `lib/configs/app_config.dart` | API endpoints configuration |
| Product Model | `lib/models/product_model.dart` | Data structure & JSON parsing |
| Product Service | `lib/services/product_service.dart` | HTTP requests & API calls |
| Home Page | `lib/views/homepage/home_page.dart` | Display product list |
| Product Detail | `lib/views/product_detail/product_detail.dart` | Display single product |
| Main App | `lib/main.dart` | App entry point |

---

## 🚀 Quick Start Guide

1. **Ensure dependencies are installed:**
   ```bash
   flutter pub get
   ```

2. **Run the app:**
   ```bash
   flutter run
   ```

3. **Data fetch happens automatically:**
   - App starts → Home page loads
   - `initState()` triggers `fetchProduct()`
   - API call fetches data
   - Products display on screen

---

## 💡 Tips & Best Practices

1. **Always handle errors** - Network requests can fail
2. **Use loading indicators** - Show user data is being fetched
3. **Cache data** - Avoid unnecessary API calls
4. **Type safety** - Use models instead of raw JSON
5. **Separation of concerns** - Keep UI, logic, and data separate

---

## 📚 Additional Resources

- **FakeStore API Docs:** https://fakestoreapi.com/docs
- **Flutter HTTP Package:** https://pub.dev/packages/http
- **Dart JSON:** https://dart.dev/guides/json
- **Flutter Async:** https://dart.dev/codelabs/async-await

---

**Last Updated:** October 17, 2025
**Version:** 1.0
**Author:** E-commerce App Development Team
