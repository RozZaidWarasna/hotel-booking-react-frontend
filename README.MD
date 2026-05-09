# 🏨 Hotel Booking Frontend

A modern, responsive React frontend for the Hotel Booking System. Built with a **calm luxury design** — clean, premium, and hotel-like — and fully integrated with the Spring Boot backend REST API.

---

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
    - [Prerequisites](#prerequisites)
    - [Installation](#installation)
    - [Environment Configuration](#environment-configuration)
    - [Running the App](#running-the-app)
- [Pages & Routes](#pages--routes)
- [Design System](#design-system)
- [Connecting to the Backend](#connecting-to-the-backend)
- [Deploying to GitHub](#deploying-to-github)

---

## ✨ Features

| Area | Description |
|---|---|
| **Authentication** | JWT login, registration, logout, and profile management |
| **Hotel Search** | Search by city, dates, guests, price, amenities, and more |
| **Hotel Details** | Gallery, overview, amenities, rooms, policies, nearby places, reviews |
| **Booking Flow** | Room selection → checkout → mock payment → confirmation |
| **My Bookings** | View, cancel, and track booking status |
| **Saved Hotels** | Save and manage favorite hotels |
| **Reviews** | Leave reviews on completed bookings |
| **Customer Dashboard** | Bookings, saved hotels, account settings |
| **Manager Dashboard** | Manage hotels, rooms, availability, pricing, bookings |
| **Admin Dashboard** | Approve/reject hotels, manage users, view stats |
| **Role-based Routing** | Protected routes per role: CUSTOMER, HOTEL_MANAGER, ADMIN |
| **Responsive UI** | Mobile-first, works on all screen sizes |
| **Feedback States** | Loading, error, and empty states on every data page |

---

## 🛠 Tech Stack

- **React 19**
- **Vite 6** — fast dev server and build tool
- **React Router v7** — client-side routing
- **TanStack React Query v5** — server state, caching, and data fetching
- **Axios** — HTTP client with JWT interceptor
- **React Hook Form + Zod** — form handling and validation
- **Sonner** — toast notifications
- **Tailwind CSS** — utility-first styling
- **Lucide React** — icon library

---

## 📁 Project Structure

```
src/
├── api/
│   ├── axiosClient.js          # Axios instance with JWT interceptor
│   └── queryClient.js          # TanStack Query client config
├── app/
│   ├── App.jsx                 # App root
│   ├── providers.jsx           # QueryClient + Auth providers
│   └── router.jsx              # All route definitions
├── components/
│   ├── booking/                # BookingSummary, GuestDetailsForm, SpecialRequestsBox
│   ├── dashboard/              # BookingDetailsModal, StatusBadge
│   ├── feedback/               # LoadingState, ErrorState, EmptyState
│   ├── hotels/                 # HotelCard, FilterSidebar, HotelSearchBar, Gallery, etc.
│   ├── layout/                 # Navbar, Footer, DashboardLayout, ProtectedRoute, RoleRoute
│   ├── reviews/                # ReviewsSection
│   ├── rooms/                  # RoomCard, RoomInfoModal, ChooseRoomSection
│   └── saved/                  # SaveButton
├── features/
│   ├── auth/                   # AuthContext, auth.api.js, auth.store.js
│   ├── admin/                  # admin.api.js
│   ├── bookings/               # bookings.api.js, bookingHooks.js
│   ├── hotels/                 # hotels.api.js, hotelHooks.js
│   ├── manager/                # manager.api.js
│   ├── payments/               # payments.api.js, paymentsHooks.js
│   ├── reviews/                # reviews.api.js
│   ├── rooms/                  # rooms.api.js
│   ├── saved/                  # saved.api.js, savedHooks.js
│   └── search/                 # search.api.js
└── pages/
    ├── public/                 # HomePage, SearchResultsPage, HotelDetailsPage, Login, Register
    ├── booking/                # PaymentPage, ConfirmationPage
    ├── customer/               # MyBookingsPage, BookingDetailsPage, SavedHotelsPage, etc.
    ├── manager/                # ManagerDashboardPage, ManagerHotelPage, ManagerRoomsPage, etc.
    ├── admin/                  # AdminDashboardPage, AdminHotelsPage, AdminUsersPage, etc.
    └── profile/                # ProfilePage
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- npm or yarn
- The [Hotel Booking Backend](../hotel-booking-backend) running on `http://localhost:8080`

---

### Installation

**1. Clone the repository**
```bash
git clone https://github.com/YOUR_USERNAME/hotel-booking-frontend.git
cd hotel-booking-frontend
```

**2. Install dependencies**
```bash
npm install
```

---

### Environment Configuration

The backend URL is configured in `src/api/axiosClient.js`:

```js
baseURL: "http://localhost:8080"
```

If your backend runs on a different host or port, update this value. For production, you can use an `.env` file:

```env
VITE_API_BASE_URL=http://localhost:8080
```

Then update `axiosClient.js` to use:
```js
baseURL: import.meta.env.VITE_API_BASE_URL
```

> Add `.env` to your `.gitignore` if it contains sensitive values.

---

### Running the App

**Development server:**
```bash
npm run dev
```
The app will be available at `http://localhost:5173`.

**Production build:**
```bash
npm run build
```

**Preview production build:**
```bash
npm run preview
```

---

## 🗺 Pages & Routes

### Public (no login required)

| Route | Page |
|---|---|
| `/` | Home — hero, search, featured hotels |
| `/about` | About page |
| `/help` | Help / FAQ page |
| `/search` | Search results with filters |
| `/hotels/:hotelId` | Hotel details (gallery, rooms, reviews) |
| `/login` | Login |
| `/register` | Register (CUSTOMER or HOTEL_MANAGER) |

### Customer (requires CUSTOMER role)

| Route | Page |
|---|---|
| `/booking/:hotelId/:roomId` | Booking checkout |
| `/booking/:bookingId/payment` | Payment |
| `/booking/:bookingId/confirmation` | Booking confirmation |
| `/customer/bookings` | My bookings list |
| `/customer/bookings/:bookingId` | Booking details |
| `/customer/saved` | Saved hotels |
| `/customer/account` | Account settings |

### Hotel Manager (requires HOTEL_MANAGER role)

| Route | Page |
|---|---|
| `/manager` | Manager dashboard |
| `/manager/hotels` | My hotels list |
| `/manager/hotels/new` | Create hotel |
| `/manager/hotels/:hotelId` | Edit hotel details |
| `/manager/hotels/:hotelId/rooms` | Manage rooms |
| `/manager/hotels/:hotelId/bookings` | Hotel bookings |
| `/manager/rooms/:roomId/availability` | Room availability calendar |

### Admin (requires ADMIN role)

| Route | Page |
|---|---|
| `/admin` | Admin dashboard & stats |
| `/admin/hotels` | Approve / reject hotels |
| `/admin/users` | Manage & suspend users |
| `/admin/bookings` | All bookings |
| `/admin/reports` | Reports |

### Shared

| Route | Page |
|---|---|
| `/profile` | Profile (any authenticated user) |
| `*` | 404 Not Found |

---

## 🎨 Design System

The UI uses a **calm luxury hotel** style.

| Token | Value | Usage |
|---|---|---|
| Primary | `#1F2937` charcoal | Navbar, buttons, headings, sidebar |
| Secondary | `#C9A227` gold | Hover states, stars, active nav, highlights |
| Background | `#F8F6F1` warm off-white | App background |
| Card | `#FFFFFF` | Hotel cards, forms, dashboard cards |
| Text | `#111827` | Main readable text |
| Accent | `#8B7355` | Secondary labels, icons, soft details |

**Buttons:**
- Primary: charcoal background → gold on hover
- Secondary: transparent with charcoal border
- Danger: red, only for delete/cancel actions

**Cards:** rounded corners, soft shadow, good padding.

**Every data page includes:** loading state, error state, empty state, and toast feedback.

---

## 🔌 Connecting to the Backend

The frontend connects to the Spring Boot backend at `http://localhost:8080`.

All API calls go through `src/api/axiosClient.js`, which automatically attaches the `Authorization: Bearer <token>` header on every request after login.

**Roles supported:**

| Role | Access |
|---|---|
| `CUSTOMER` | Booking, saved hotels, reviews, account |
| `HOTEL_MANAGER` | Hotel & room management, bookings |
| `ADMIN` | Full platform management |

Self-registration as `ADMIN` is not allowed from the frontend.


## 📄 License

This project is for educational purposes.