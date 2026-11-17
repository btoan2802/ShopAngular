# ShopAngular — Modern E-Commerce Single Page Application (SPA)

[![Angular](https://img.shields.io/badge/Angular-22.x-DD0031?logo=angular&logoColor=white)](https://angular.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![RxJS](https://img.shields.io/badge/RxJS-7.x-B7178C?logo=reactivex&logoColor=white)](https://rxjs.dev/)
[![Backend](https://img.shields.io/badge/Backend-MyFirstAPI-512BD4)](https://github.com/btoan2802/MyFirstAPI)

> A modern, responsive e-commerce storefront Single Page Application built with **Angular (v22)** and **TypeScript**. Seamlessly integrated with the [MyFirstAPI](https://github.com/btoan2802/MyFirstAPI) ASP.NET Core backend for product catalogs, shopping cart persistence, JWT authentication, and checkout workflows.

---

## 1. Features & Architecture

```mermaid
flowchart TD
    subgraph Client["ShopAngular Frontend (localhost:4200)"]
        Router["Angular Router & Route Guards"]
        AuthGuard["AuthGuard & AdminGuard"]
        Interceptor["AuthInterceptor (JWT Bearer Injection)"]
        
        subgraph Views["Component Views"]
            Products["Product Catalog & Detail"]
            Cart["Shopping Cart & Checkout"]
            AuthView["Login & Registration"]
            Orders["My Orders History"]
            Admin["Admin Product Management"]
        end

        subgraph StateServices["Services & Reactive State (RxJS)"]
            AuthSvc["AuthService (BehaviorSubject)"]
            CartSvc["CartService (Signals / RxJS)"]
            ProductSvc["ProductService"]
            OrderSvc["OrderService"]
        end
    end

    subgraph BackendAPI["Backend Tier (MyFirstAPI - localhost:5242)"]
        API["ASP.NET Core REST API"]
        JWT["JWT Auth Endpoint"]
        DB[("SQL Server")]
    end

    Router --> AuthGuard
    AuthGuard --> Views
    Views --> StateServices
    StateServices --> Interceptor
    Interceptor -->|HTTP / Bearer Token| API
    API --> DB
```

---

## 2. Key Modules & Highlights

* **Standalone Architecture & Routing**: Built on modern Angular architecture with route-level lazy loading and typed routes.
* **Security & Route Guards**:
  * `AuthGuard`: Prevents unauthenticated access to checkout and order history.
  * `AdminGuard`: Restricts administrative product management to users with the `Admin` role.
  * `AuthInterceptor`: Automatically attaches JWT tokens (`Authorization: Bearer <token>`) to outgoing HTTP requests and handles 401 Unauthorized responses.
* **Reactive State Management**:
  * Real-time shopping cart badge and persistent local storage synchronization.
  * Reactive `BehaviorSubject` for user session and authentication status.
* **Component Suites**:
  * `ProductList` & `ProductDetail`: Interactive filtering, search, and dynamic routing.
  * `Cart` & `Checkout`: Item quantity adjustments, line-total calculations, and address verification.
  * `MyOrders`: Order summaries with expanded line items and status tracking.
  * `AdminProducts`: CRUD operations with form validation for catalog maintenance.

---

## 3. Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Framework** | Angular 22.x, Angular CLI |
| **Language** | TypeScript 5.x, HTML5, CSS3 |
| **Reactive Programming** | RxJS (Observables, BehaviorSubjects) |
| **HTTP & Routing** | Angular HttpClient, Angular Router |
| **Backend Integration** | [MyFirstAPI (.NET 10 Web API)](https://github.com/btoan2802/MyFirstAPI) |

---

## 4. Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (v20+ recommended)
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)
- [Angular CLI](https://angular.dev/tools/cli) (`npm install -g @angular/cli`)
- [MyFirstAPI Backend](https://github.com/btoan2802/MyFirstAPI) running locally on `http://localhost:5242`

### Installation & Development

```bash
# 1. Install dependencies
npm install

# 2. Run local development server
ng serve
```

Open your browser and navigate to `http://localhost:4200/`. The application will automatically reload if you change any source files.

### Production Build

```bash
ng build --configuration production
```

Build artifacts will be stored in the `dist/` directory ready for deployment.

---

## 5. Author & License

- **Author**: Nguyễn Bảo Toàn ([@btoan2802](https://github.com/btoan2802))
- **License**: MIT License
