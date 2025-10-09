# Demirkan's Bar

<img width="669" height="395" alt="image" src="https://github.com/user-attachments/assets/b041cf35-300d-4ae9-843d-c08834b0f84b" />

# ☕ CafeProject

Modern bir **kafe yönetim sistemi**, kullanıcıların çevrimiçi olarak menüyü görüntüleyip sipariş verebildiği, yöneticilerin ise ürünleri, siparişleri ve kullanıcıları kolayca yönetebildiği bir web uygulamasıdır.  
Frontend **Vue.js**, backend **ASP.NET Core**, veritabanı ise **MySQL** ile geliştirilmiştir.

---

## 🚀 Özellikler

- 🔐 Kullanıcı kayıt & giriş sistemi (JWT tabanlı)
- 📋 Menü görüntüleme ve kategorilere göre filtreleme
- 🛒 Sepete ekleme ve sipariş oluşturma
- 💳 Sipariş yönetimi (müşteri & yönetici tarafı)
- 🌙 Tema desteği (Light / Dark)
- 🧩 Modüler yapı (component & store bazlı)
- 📊 Admin paneliyle ürün, sipariş ve kullanıcı yönetimi

---

## 🧠 Teknoloji Yığını

**Frontend:**
- Vue 3 (Composition API)
- Pinia (state management)
- Bootstrap 5 + Bootstrap Icons
- Vue Router
- Axios (API istekleri)

**Backend:**
- ASP.NET Core Web API
- Entity Framework Core
- MySQL Database

**Diğer:**
- JWT Authentication
- RESTful API mimarisi
- Persisted Pinia Plugin (local storage senkronizasyonu)

---

## 🏗️ Proje Yapısı
vue-project/
├── src/
│ ├── components/
│ │ └── modals/
│ │ └── PlaceOrderModal.vue
│ ├── shared/
│ │ └── Rating.vue
│ ├── composables/
│ ├── constants/
│ ├── router/
│ │ ├── guards.js
│ │ └── router.js
│ ├── Services/
│ │ ├── authService.js
│ │ ├── menuItemService.js
│ │ └── orderService.js
│ ├── stores/
│ │ ├── authStore.js
│ │ ├── cartStore.js
│ │ └── themeStore.js
│ ├── views/
│ │ ├── auth/
│ │ │ ├── SignIn.vue
│ │ │ └── Signup.vue
│ │ ├── cart/
│ │ │ └── Shopping.vue
│ │ ├── menu-item/
│ │ ├── order/
│ │ └── home/
│ └── main.js
└── ...


---

## ⚙️ Kurulum

 1. Frontend (Vue)
```bash
git clone https://github.com/Bdemirbelul/CafeProject.git
cd vue-project
npm install
npm run dev
2. Backend (ASP.NET)
cd api
dotnet restore
dotnet ef database update
dotnet run


örnek kullanıcı hesabı customer@gmail.com - Customer123*


📜 Lisans

Bu proje MIT Lisansı altında sunulmuştur.
© 2025 Balamir Demirkan Belül

👨‍💻 Geliştirici

Balamir Demirkan Belül
📧 LinkedIn
 | 🌐 GitHub
