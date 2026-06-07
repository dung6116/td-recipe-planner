## 📋 Recipe & Meal Planner — Project Notes

---

### Tech Stack
| Layer | Công nghệ |
|---|---|
| Mobile | React Native + Expo SDK 56 |
| Routing | Expo Router |
| State | Zustand |
| HTTP | Axios |
| Auth | JWT + Refresh Token |
| Secure Storage | expo-secure-store |
| Backend | Node.js + Express |
| ORM | Prisma |
| Database | PostgreSQL |
| External API | Spoonacular API |
| Deploy BE | Railway |
| Build APK | Expo EAS |

---

### Màn hình & Tính năng

#### Auth
- Đăng ký / Đăng nhập
- JWT + Refresh Token
- Lưu token bằng `expo-secure-store`

#### Tab 1 — Home (Recipe Browser)
- Tìm kiếm công thức
- Filter (chay, keto, ít calo...)
- Recipe card + detail page
- Nguyên liệu + bước nấu + calo
- Lưu yêu thích

#### Tab 2 — Meal Planner
- Lịch 7 ngày x 3 bữa (Sáng/Trưa/Tối)
- Thêm/xoá món vào từng slot
- Tính tổng calo cả ngày / cả tuần
- Copy meal plan sang tuần sau
- Highlight ngày hôm nay

#### Tab 3 — Shopping List
- Auto-generate từ meal plan
- Check/uncheck nguyên liệu
- Tủ lạnh (Pantry): nhập nguyên liệu có sẵn
- Tự động bỏ nguyên liệu có sẵn khỏi list
- **"Nấu gì hôm nay?"** — gợi ý món từ nguyên liệu có sẵn
- Share shopping list (deep link)

#### Tab 4 — Profile
- Thông tin cá nhân
- Lịch sử yêu thích
- Cài đặt reminder nhắc giờ ăn
- Dark mode toggle
- Đăng xuất

---

### Database Schema
```
User
  ├── MealPlan (date, mealType, recipeId, recipeName, calories)
  ├── Favorite (recipeId, recipeName, imageUrl)
  └── PantryItem (name)
```

---

### Spoonacular API Endpoints
| Mục đích | Endpoint |
|---|---|
| Tìm kiếm món | `GET /recipes/complexSearch` |
| Chi tiết + nguyên liệu | `GET /recipes/{id}/information` |
| Nấu từ nguyên liệu có sẵn | `GET /recipes/findByIngredients` |
| Thông tin dinh dưỡng | `GET /recipes/{id}/nutritionWidget.json` |

---

### Điểm nổi bật khi phỏng vấn
- Refresh Token flow
- Optimistic update
- Offline queue (NetInfo)
- SecureStore thay AsyncStorage
- Auto-generate shopping list (merge ingredients)
- Tính calo tự động theo meal plan

---

### Cấu trúc thư mục
```
td-recipe-planner/
├── mobile/ (td-recipe-planner)
│   └── src/
│       ├── features/
│       │   ├── auth/
│       │   ├── recipe/
│       │   ├── mealplan/
│       │   └── shopping/
│       ├── components/
│       ├── hooks/
│       ├── store/
│       ├── api/
│       ├── constants/
│       └── types/
│
└── backend/
    ├── src/
    │   ├── routes/
    │   ├── controllers/
    │   ├── middlewares/
    │   ├── services/
    │   └── index.ts
    └── prisma/
        └── schema.prisma
```

---

### Roadmap
| Tuần | Mục tiêu |
|---|---|
| 1 | Setup + Auth + Recipe Browse |
| 2 | Meal Planner |
| 3 | Shopping List + Pantry + "Nấu gì hôm nay?" |
| 4 | Polish + Deploy Railway + Build APK |
