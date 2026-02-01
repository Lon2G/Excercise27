# Exercise 27 - Fake Store API with Bootstrap Card Layout

## Mô tả
Bài tập này tạo ứng dụng Angular hiển thị danh sách sản phẩm từ Fake Store API với giao diện Bootstrap Card layout đẹp mắt.

## Các thành phần

### 1. Ex27 Component (ex27.ts)
- Component chính để hiển thị danh sách sản phẩm
- Subscribe vào FakeProductService để lấy dữ liệu từ API
- Xử lý lỗi nếu có
- Sử dụng CommonModule để có thể dùng *ngFor

### 2. FakeProductService (fake-product.service.ts)
- Service để gọi API https://fakestoreapi.com/products
- Sử dụng HttpClient để thực hiện HTTP GET request
- Implement retry logic (retry 3 lần nếu thất bại)
- Xử lý lỗi với catchError

### 3. Interface

#### IFakeProduct (iproduct.ts)
- Định nghĩa cấu trúc dữ liệu sản phẩm:
  - id: number
  - title: string
  - price: number
  - description: string
  - category: string
  - image: string
  - rating: IFakeProductRating

#### IFakeProductRating (irating.ts)
- Định nghĩa cấu trúc rating:
  - rate: number
  - count: number

### 4. Template (ex27.html)
- Hiển thị sản phẩm dạng card layout với Bootstrap
- Sử dụng *ngFor để lặp qua danh sách sản phẩm
- Responsive grid với col-md-4 (3 sản phẩm/hàng)
- Hiển thị: image, title, price, rating, count
- Có discount badge và wishlist icon
- Button "Buy Now" cho mỗi sản phẩm

### 5. Styling (ex27.css)
- CSS cho card với hover effects
- Discount badge styling
- Wishlist heart icon
- Image scaling và positioning
- Rating stars với Bootstrap Icons
- Professional product card design

## Proxy Configuration

File `proxy.conf.json` được cấu hình để proxy request từ `/products` đến `https://fakestoreapi.com`:

```json
{
  "/products": {
    "target": "https://fakestoreapi.com",
    "secure": true,
    "changeOrigin": true,
    "logLevel": "debug"
  }
}
```

## Cài đặt và Chạy

### 1. Copy các file vào project Angular

```bash
# Tạo component ex27
ng generate component ex27

# Copy các file
cp ex27.ts src/app/ex27/ex27.component.ts
cp ex27.html src/app/ex27/ex27.component.html
cp ex27.css src/app/ex27/ex27.component.css
cp ex27.spec.ts src/app/ex27/ex27.component.spec.ts

# Copy service
cp fake-product.service.ts src/app/services/

# Copy interfaces
cp iproduct.ts src/app/interfaces/
cp irating.ts src/app/interfaces/

# Copy proxy configuration
cp proxy.conf.json src/
```

### 2. Cài đặt Bootstrap và Bootstrap Icons

```bash
npm install bootstrap bootstrap-icons
```

### 3. Thêm Bootstrap vào angular.json

```json
"styles": [
  "node_modules/bootstrap/dist/css/bootstrap.min.css",
  "node_modules/bootstrap-icons/font/bootstrap-icons.css",
  "src/styles.css"
],
"scripts": [
  "node_modules/bootstrap/dist/js/bootstrap.bundle.min.js"
]
```

### 4. Cấu hình trong app.module.ts

```typescript
import { Ex27 } from './ex27/ex27';
import { HttpClientModule } from '@angular/common/http';

@NgModule({
  declarations: [
    // ... other components
    // Ex27 is standalone, no need to declare
  ],
  imports: [
    BrowserModule,
    AppRoutingModule,
    HttpClientModule,  // Important!
    Ex27  // Import standalone component
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

### 5. Cấu hình routing trong app-routing.module.ts

```typescript
import { Ex27 } from './ex27/ex27';

const routes: Routes = [
  // ... other routes
  { path: 'ex27', component: Ex27 },
  // ... other routes
];
```

### 6. Cập nhật angular.json

Thêm proxyConfig vào serve options:

```json
"serve": {
  "builder": "@angular-devkit/build-angular:dev-server",
  "options": {
    "buildTarget": "my-app:build",
    "proxyConfig": "src/proxy.conf.json"
  }
}
```

### 7. Chạy ứng dụng

```bash
ng serve -o
```

### 8. Truy cập

Mở trình duyệt và truy cập: `http://localhost:4200/ex27`

## Công nghệ sử dụng

- **Angular**: Framework frontend
- **HttpClient**: Gọi REST API
- **RxJS**: Reactive programming với Observable
- **TypeScript**: Ngôn ngữ lập trình
- **Bootstrap 5**: CSS framework cho layout
- **Bootstrap Icons**: Icon library
- **Fake Store API**: API miễn phí để test

## Tính năng

✅ Lấy dữ liệu từ external API
✅ Hiển thị sản phẩm dạng Bootstrap card
✅ Responsive grid layout
✅ Discount badge (-25%)
✅ Wishlist heart icon
✅ Product image với hover effects
✅ Rating stars display
✅ Buy Now button
✅ Error handling
✅ Retry logic
✅ Proxy configuration để tránh CORS

## Cấu trúc thư mục

```
Ex27/
├── ex27.ts                    # Component logic
├── ex27.html                  # Template với Bootstrap
├── ex27.css                   # Custom styling
├── ex27.spec.ts              # Unit tests
├── fake-product.service.ts    # HTTP Service
├── iproduct.ts               # Product interface
├── irating.ts                # Rating interface
├── proxy.conf.json           # Proxy configuration
└── README.md                 # Documentation
```

## API Endpoint

- **URL**: https://fakestoreapi.com/products
- **Method**: GET
- **Response**: Array of products
- **Format**: JSON

## Bootstrap Classes được sử dụng

- **Container**: `.container` - Main content wrapper
- **Grid**: `.row`, `.col-md-4` - Responsive grid
- **Card**: `.card` - Product card container
- **Flexbox**: `.d-flex`, `.justify-content-between`, `.align-items-center`
- **Spacing**: `.p-2`, `.p-3`, `.mt-2`, `.mt-3`, `.mb-0`
- **Typography**: `.text-center`, `.text-truncate`, `.text-danger`, `.fw-bold`
- **Button**: `.btn`, `.btn-warning`, `.d-block`, `.w-100`

## Bootstrap Icons được sử dụng

- `.bi-heart-fill` - Wishlist icon
- `.bi-star-fill` - Rating star icon

## Troubleshooting

### Lỗi CORS
- Đảm bảo `proxy.conf.json` được cấu hình đúng
- Restart Angular dev server sau khi thay đổi proxy config

### Không hiển thị dữ liệu
- Kiểm tra Console trong DevTools
- Kiểm tra Network tab để xem request có thành công không
- Đảm bảo HttpClientModule được import

### Bootstrap không hoạt động
- Kiểm tra `angular.json` đã thêm Bootstrap styles và scripts
- Restart dev server sau khi thay đổi angular.json

### Icons không hiển thị
- Đảm bảo Bootstrap Icons được cài đặt
- Kiểm tra path trong angular.json
