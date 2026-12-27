# Finance App
A personal finance management app for vocational high school (SMK) students, with Web and Mobile platforms.

---
## 🛠️ Tech Stack

### Backend
- **Runtime**: Deno / Node.js (pick one)
- **Framework**: Hono
- **Language**: TypeScript
- **Database**: Turso (LibSQL)
- **ORM**: Drizzle ORM
- **Auth**: Better-auth
- **Hosting**: Deno Deploy / Vercel Edge

### Web Platform
- **Framework**: Nuxt 3
- **Language**: TypeScript
- **Hosting**: Vercel
- **State Management**: Pinia (built-in Nuxt)
- **API Client**: useFetch / $fetch (Nuxt composables)

### Mobile Platform
- **Framework**: Expo (React Native)
- **Language**: TypeScript
- **API Client**: Graphql
- **Navigation**: Expo Router
- **State Management**: Zustand / TanStack Query

---

## 🎯 App Ideas & Features

### Option 1: Daily Pocket Money
- [ ] Record income (allowance, pocket money)
- [ ] Record daily expenses (canteen, photocopy, transport)
- [ ] Custom expense categories
- [ ] Expense chart per category
- [ ] Spending limit reminder
- [ ] Export reports (PDF/CSV)

### Option 2: Savings & Goals
- [ ] Set a savings target
- [ ] Target progress bar
- [ ] Time estimation calculator
- [ ] Multiple targets
- [ ] Savings history
- [ ] Milestone notifications

### Option 3: Split Bill
- [ ] Create a shared group
- [ ] Automatic split bill
- [ ] Track who has paid
- [ ] Payment reminders
- [ ] Shared history per group
- [ ] Export summary

### Option 4: Class Cash
- [ ] Manage class dues
- [ ] Income/expense dashboard
- [ ] Automatic monthly reports
- [ ] Dues notifications
- [ ] Roles: Admin & Member
- [ ] Approval system for expenses

---

## 📊 Database Schema (Draft)

### Users Table

```sql
- id (primary key)
- email (unique)
- name
- avatar_url
- created_at
- updated_at
```

### Transactions Table

```sql
- id (primary key)
- user_id (foreign key)
- type (income/expense)
- amount
- category_id (foreign key)
- description
- date
- created_at
- updated_at
```

### Categories Table

```sql
- id (primary key)
- user_id (foreign key, nullable for default)
- name
- icon
- color
- type (income/expense)
- is_default (boolean)
```

### Targets Table (for savings feature)

```sql
- id (primary key)
- user_id (foreign key)
- name
- target_amount
- current_amount
- deadline
- status (active/completed/cancelled)
- created_at
- updated_at
```

---

## 🔌 API Endpoints (Draft)

### Authentication
- `POST /api/auth/register` - Register user
- `POST /api/auth/login` - Login user
- `POST /api/auth/logout` - Logout user
- `GET /api/auth/me` - Get current user

### Transactions
- `GET /api/transactions` - Get all transactions (with filters)
- `GET /api/transactions/:id` - Get single transaction
- `POST /api/transactions` - Create transaction
- `PUT /api/transactions/:id` - Update transaction
- `DELETE /api/transactions/:id` - Delete transaction
- `GET /api/transactions/summary` - Get summary (total income/expense)

### Categories
- `GET /api/categories` - Get all categories
- `POST /api/categories` - Create custom category
- `PUT /api/categories/:id` - Update category
- `DELETE /api/categories/:id` - Delete category

### Targets (if needed)
- `GET /api/targets` - Get all targets
- `POST /api/targets` - Create target
- `PUT /api/targets/:id` - Update target
- `DELETE /api/targets/:id` - Delete target

---

## 📁 Project Structure

### Backend (Hono)
```
backend/
├── src/
│   ├── routes/
│   │   ├── auth.ts
│   │   ├── transactions.ts
│   │   ├── categories.ts
│   │   └── targets.ts
│   ├── db/
│   │   ├── schema.ts
│   │   └── client.ts
│   ├── middleware/
│   │   └── auth.ts
│   ├── utils/
│   │   └── validation.ts
│   └── index.ts
├── drizzle.config.ts
└── package.json
```

### Web (Nuxt)
```
web/
├── pages/
│   ├── index.vue
│   ├── login.vue
│   ├── register.vue
│   ├── dashboard.vue
│   └── transactions/
│       ├── index.vue
│       └── [id].vue
├── components/
│   ├── TransactionForm.vue
│   ├── TransactionList.vue
│   └── CategoryPicker.vue
├── composables/
│   ├── useAuth.ts
│   └── useTransactions.ts
├── stores/
│   └── auth.ts
└── nuxt.config.ts
```

### Mobile (Expo)
```
mobile/
├── app/
│   ├── (auth)/
│   │   ├── login.tsx
│   │   └── register.tsx
│   ├── (tabs)/
│   │   ├── index.tsx
│   │   ├── transactions.tsx
│   │   └── profile.tsx
│   └── _layout.tsx
├── components/
│   ├── TransactionCard.tsx
│   └── CategoryIcon.tsx
├── services/
│   └── api.ts
├── stores/
│   └── authStore.ts
└── package.json
```

---

## ✅ Development Roadmap

### Phase 1: Setup & Foundation
- [ ] Setup backend (Hono + Drizzle + Turso)
- [ ] Setup better-auth
- [ ] Create database schema
- [ ] Setup Nuxt web project
- [ ] Setup Expo mobile project
- [ ] Configure API connections

### Phase 2: Core Features (MVP)
- [ ] Authentication (login/register)
- [ ] Create transaction
- [ ] View transactions list
- [ ] Edit/Delete transaction
- [ ] Categories management
- [ ] Dashboard summary

### Phase 3: Additional Features
- [ ] Charts
- [ ] Report export
- [ ] Notifications
- [ ] Targets/Goals (optional)
- [ ] Dark mode
- [ ] Multi-language (optional)

### Phase 4: Polish & Deploy
- [ ] Testing
- [ ] Bug fixes
- [ ] Performance optimization
- [ ] Deploy backend
- [ ] Deploy web (Vercel)
- [ ] Publish mobile (Expo)

---

## 🔗 Important Links

### Documentation
- [Hono Docs](https://hono.dev/)
- [Drizzle ORM](https://orm.drizzle.team/)
- [Turso Docs](https://docs.turso.tech/)
- [Better Auth](https://www.better-auth.com/)
- [Nuxt 3 Docs](https://nuxt.com/)
- [Expo Docs](https://docs.expo.dev/)

### Resources
- [Turso + Drizzle Guide](https://docs.turso.tech/sdk/ts/orm/drizzle)
- [Hono + Deno Deploy](https://hono.dev/getting-started/deno)
- [Nuxt Best Practices](https://nuxt.com/docs/guide/going-further)

---

## 📝 Notes & Decisions

### Backend Hosting Decision
- **Option A**: Deno Deploy (recommended)
  - Pros: Fast, native TS, edge runtime
  - Cons: Check better-auth compatibility

- **Option B**: Vercel Edge
  - Pros: Better-auth guaranteed support
  - Cons: Slightly slower than Deno

**Decision**: _(to be decided)_

### App Type Decision
- **Chosen App**: _(pick one of the 4 options)_
- **Reasoning**: _(reason for the choice)_

### Additional Notes
- _(important notes during development)_

---

## 🐛 Known Issues
- _(track bugs and issues here)_

---

## 💡 Future Ideas
- _(features that could be added in the future)_

---

## 🔗 Related
- [[Penna]]
- [[Welcome]]
