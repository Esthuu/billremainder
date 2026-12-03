# Bill Reminder – Smart Bill Management System

A modern, responsive, full-stack financial dashboard designed to help individuals and households manage recurring utility and personal bills, prevent late fees with automated in-app reminders, track payment history, and maintain complete control over monthly budgets.

Built with **React.js (TypeScript + Vite)**, **Lucide React**, **React Router DOM**, and **Supabase (PostgreSQL + Auth + Row Level Security)**.

---

## 🌟 Key Features

1. **Authentication & User Isolation**:
   - Secure registration, login, logout, and password recovery powered by Supabase Auth.
   - Database-level isolation using PostgreSQL **Row Level Security (RLS)**: users can strictly access and modify only their own records.
2. **Dynamic Financial Dashboard**:
   - 5 KPI summary cards: Total Monthly Amount, Total Bills, Paid Bills, Unpaid Bills, and Upcoming Bills.
   - Sectioned view of Upcoming Payments, Overdue Bills alerts, and Recently Paid Bills.
   - Monthly Bill Summary featuring category breakdown, spend percentage, and visual distribution bars.
3. **Comprehensive Bill Management**:
   - Add, view, edit, and delete recurring bills with confirmation safeguards.
   - Categorization: Electricity, Water, Internet, Mobile Recharge, Rent, Insurance, and Other.
   - Billing frequencies: Monthly, Quarterly, Yearly, and One-time.
   - Validation ensuring amounts are greater than zero and due dates are valid.
4. **Payment Tracking & Double-Payment Prevention**:
   - "Mark as Paid" action records external payments with custom payment date and amount.
   - Enforces unique occurrence constraints `(bill_id, due_date)` in PostgreSQL to prevent duplicate payments.
   - Automatically recomputes bill status (`Paid`, `Unpaid`, `Upcoming`, `Overdue`) and updates dashboard metrics.
5. **Smart In-App Reminder System**:
   - Proactive reminder schedule:
     - **5 days before due date**: Upcoming payment reminder.
     - **2 days before due date**: Payment due soon.
     - **On the due date**: Payment due today alert.
     - **After the due date**: Overdue payment alert.
   - Unread badge counter and popover dropdown in navigation bar.
   - Full notifications center with filter by unread/all and "Mark All as Read".
   - Architecture prepared for scheduled execution via Supabase Edge Functions.
6. **Payment History Archive**:
   - Searchable, filterable ledger of all past bill payments.
   - Filter by category, calendar month, or custom date ranges.
   - Live calculation of total amount paid.
7. **Upcoming Bills Module**:
   - Specialized chronological list sorted by nearest due date.
   - Distinct visual highlights for bills due soon (≤ 2 days) and due today.
8. **UI/UX Design**:
   - Clean, professional financial blue and white palette (`#2563eb`, `#0f172a`, `#f8fafc`).
   - Responsive sidebar with drawer navigation on mobile devices.
   - Rounded cards, subtle elevation shadows, and accessible contrast.

---

## 🛠️ Technology Stack

- **Frontend**:
  - React 18
  - TypeScript
  - Vite
  - React Router DOM (v6)
  - Lucide React (Icons)
  - Pure Responsive CSS3 (Modern Flexbox & CSS Grid)
- **Backend**:
  - Supabase PostgreSQL Database
  - Supabase Authentication (JWT)
  - Row Level Security (RLS) policies
  - Supabase JavaScript Client (`@supabase/supabase-js`)
  - Prepared for Supabase Edge Functions (cron/email alerts)

---

## 📁 Project Folder Structure

```
billreminder/
├── .env                      # Local environment configuration
├── .env.example              # Template environment variables
├── index.html                # Vite HTML5 entry point
├── package.json              # NPM dependencies & scripts
├── tsconfig.json             # TypeScript compiler configuration
├── vite.config.ts            # Vite configuration with chunk splitting
├── supabase/
│   └── schema.sql            # Complete PostgreSQL schema, RLS, indexes & triggers
├── src/
│   ├── assets/               # Static assets & icons
│   ├── components/           # Reusable UI components
│   │   ├── CategoryBadge.tsx        # Category tag with custom icon & color
│   │   ├── DeleteConfirmModal.tsx   # Deletion confirmation modal
│   │   ├── MarkAsPaidModal.tsx      # Payment date & amount confirmation modal
│   │   ├── Navbar.tsx               # Top header with notification bell & user pill
│   │   ├── NotificationDropdown.tsx # Quick reminder popover from bell icon
│   │   ├── ProtectedRoute.tsx       # Auth route guard
│   │   ├── Sidebar.tsx              # 8-item navigation sidebar (desktop + mobile)
│   │   ├── StatusBadge.tsx          # Status indicators (Paid, Unpaid, Overdue, Upcoming)
│   │   └── SupabaseStatusBanner.tsx # Setup reminder banner if .env needs keys
│   ├── context/              # React Context Providers
│   │   ├── AuthContext.tsx          # User session, sign in/up/out & profile state
│   │   └── BillContext.tsx          # Bills, payments, notifications & KPI calculations
│   ├── hooks/                # Custom React Hooks
│   │   ├── useAuth.ts               # Access AuthContext
│   │   └── useBills.ts              # Access BillContext
│   ├── layouts/              # Application layouts
│   │   ├── AppLayout.tsx            # Authenticated layout (Sidebar + Navbar + Content)
│   │   └── AuthLayout.tsx           # Split-screen auth layout (Hero + Form card)
│   ├── lib/                  # Third-party client configuration
│   │   └── supabase.ts              # Supabase client initialization & helpers
│   ├── pages/                # Application views
│   │   ├── AddEditBillPage.tsx      # Add new bill or edit existing bill
│   │   ├── BillsPage.tsx            # "My Bills" list with search, filter, and sort
│   │   ├── DashboardPage.tsx        # Financial overview, KPIs, and section grids
│   │   ├── ForgotPasswordPage.tsx   # Request password reset link
│   │   ├── LoginPage.tsx            # User sign in
│   │   ├── NotificationsPage.tsx    # Reminders archive & notification center
│   │   ├── PaymentHistoryPage.tsx   # Searchable payment ledger & metrics
│   │   ├── ProfilePage.tsx          # Account settings & backend status
│   │   ├── RegisterPage.tsx         # User registration with validations
│   │   ├── ResetPasswordPage.tsx    # Password update page
│   │   └── UpcomingBillsPage.tsx    # Chronological upcoming obligations
│   ├── services/             # Supabase database & auth integration services
│   │   ├── authService.ts           # Sign up, sign in, logout, reset, profiles
│   │   ├── billService.ts           # Bills CRUD operations
│   │   ├── notificationService.ts   # In-app reminder evaluation & read updates
│   │   └── paymentService.ts        # Payment recordings & duplicate prevention
│   ├── types/                # TypeScript interfaces & types
│   │   └── index.ts                 # Database entities, categories, statuses, filters
│   ├── utils/                # Helper functions
│   │   ├── categoryUtils.ts         # Categories metadata & icons
│   │   ├── currencyUtils.ts         # Currency formatting (₹0.00)
│   │   ├── dateUtils.ts             # Days remaining, formatting, due comparisons
│   │   └── validationUtils.ts       # Input validations (email, password, bills)
│   ├── App.tsx               # Root component & React Router configuration
│   ├── index.css             # Design system, responsive classes, blue theme
│   ├── main.tsx              # React DOM bootstrap
│   └── vite-env.d.ts         # Vite client types
```

---

## 🚀 Step-by-Step Setup Guide

### Step 1: Clone or Open the Project
Open the project directory in Visual Studio Code:
```bash
code c:\Users\HP\Desktop\billreminder
```

### Step 2: Configure Supabase Database & Auth

1. Navigate to [Supabase](https://supabase.com) and sign in or create a free account.
2. Click **New project**, choose your organization, name your project (e.g. `bill-reminder`), set a database password, and click **Create new project**.
3. Once the database is ready, navigate to the **SQL Editor** tab in the left sidebar.
4. Click **New query**, open the file `supabase/schema.sql` from this repository, copy its entire contents, paste them into the SQL editor, and click **Run**.
   - This creates the 4 tables (`profiles`, `bills`, `payments`, `notifications`), performance indexes, triggers, and all Row Level Security (RLS) policies.
5. In Supabase, go to **Project Settings** (gear icon) -> **API**.
6. Copy:
   - **Project URL** (e.g., `https://xyzcompany.supabase.co`)
   - **anon / public** API key

### Step 3: Configure Environment Variables

Open `.env` in the root of the project and set your keys:
```env
VITE_SUPABASE_URL=https://your-project-id.supabase.co
VITE_SUPABASE_ANON_KEY=your-actual-anon-key-here
```

*(Note: Never commit your service role key to frontend code! The public `anon` key is safe for client applications when RLS is enabled.)*

### Step 4: Install Dependencies & Run Locally

In your VS Code terminal (or PowerShell):
```powershell
# Install dependencies
npm install

# Start Vite development server
npm run dev
```

Open your browser to:
```
http://localhost:5173
```

---

## 🗄️ Database Design & Schema Details

### 1. `profiles` Table
Stores user public profile information synced automatically on sign-up:
- `id` (UUID, primary key, references `auth.users(id)` ON DELETE CASCADE)
- `full_name` (TEXT, NOT NULL)
- `email` (TEXT, NOT NULL)
- `created_at` (TIMESTAMPTZ, DEFAULT timezone('utc', now()))

### 2. `bills` Table
Stores user recurring bill configurations:
- `id` (UUID, primary key, DEFAULT `gen_random_uuid()`)
- `user_id` (UUID, references `auth.users(id)` ON DELETE CASCADE)
- `bill_name` (TEXT, NOT NULL)
- `category` (TEXT, CHECK IN ('Electricity', 'Water', 'Internet', 'Mobile Recharge', 'Rent', 'Insurance', 'Other'))
- `amount` (NUMERIC(12,2), CHECK amount > 0)
- `due_date` (DATE, NOT NULL)
- `billing_frequency` (TEXT, CHECK IN ('Monthly', 'Quarterly', 'Yearly', 'One-time'))
- `description` (TEXT DEFAULT '')
- `created_at` (TIMESTAMPTZ)
- `updated_at` (TIMESTAMPTZ, auto-updated via trigger)

### 3. `payments` Table
Maintains payment settlement history:
- `id` (UUID, primary key, DEFAULT `gen_random_uuid()`)
- `user_id` (UUID, references `auth.users(id)` ON DELETE CASCADE)
- `bill_id` (UUID, references `bills(id)` ON DELETE CASCADE)
- `amount_paid` (NUMERIC(12,2), CHECK amount_paid > 0)
- `payment_date` (DATE, DEFAULT CURRENT_DATE)
- `due_date` (DATE, NOT NULL)
- `created_at` (TIMESTAMPTZ)
- **Constraint**: `UNIQUE(bill_id, due_date)` ensures a user cannot record duplicate payments for the same bill cycle.

### 4. `notifications` Table
Stores scheduled reminders and settlement notices:
- `id` (UUID, primary key, DEFAULT `gen_random_uuid()`)
- `user_id` (UUID, references `auth.users(id)` ON DELETE CASCADE)
- `bill_id` (UUID, references `bills(id)` ON DELETE CASCADE)
- `title` (TEXT, NOT NULL)
- `message` (TEXT, NOT NULL)
- `notification_type` (TEXT, CHECK IN ('upcoming_5_days', 'due_soon_2_days', 'due_today', 'overdue', 'payment_success', 'system'))
- `is_read` (BOOLEAN DEFAULT FALSE)
- `created_at` (TIMESTAMPTZ)

---

## 🧪 Functional Verification & Testing Scenarios

| Scenario | Expected Behavior |
| :--- | :--- |
| **User Registration** | Creates user in `auth.users` and creates row in `public.profiles`. |
| **Invalid Login** | Shows error notification; prevents unauthorized access. |
| **Login / Logout** | Preserves session in localStorage; clears state cleanly on logout. |
| **Mandatory Validation** | Disallows blank bill name, zero/negative amounts, or invalid dates. |
| **Amount Validation** | Enforces `amount > 0`. |
| **Due Date Handling** | Correctly parses local dates without timezone offsets. |
| **Status Calculations** | Dynamically marks bills: Paid (if payment exists), Overdue (`due_date < today`), Upcoming (`due_date <= today + 5d`), or Unpaid. |
| **Duplicate Prevention** | Prevents duplicate payments for the same bill cycle via database unique constraint and frontend validation. |
| **Mark as Paid Action** | Inserts record into `payments`, recomputes KPI stats, updates status to `Paid`, and records success notice. |
| **Payment History** | Displays settled payments with searchable and filterable columns. |
| **Reminder Generation** | Generates in-app reminders at 5 days, 2 days, on due date, and overdue, skipping paid bills. |
| **Row Level Security (RLS)** | Queries executed by user A cannot read or write records belonging to user B. |

---

## ⚡ Future Edge Function Email Reminders

The in-app reminder architecture is designed to integrate seamlessly with **Supabase Edge Functions** and `pg_cron`. A scheduled cron function can run daily:
1. Query `bills` where `due_date - CURRENT_DATE IN (5, 2, 0)` or `due_date < CURRENT_DATE`.
2. Filter out bills present in `payments` for that due date.
3. Send transactional emails via Resend or SendGrid using user email addresses from `profiles`.

---

## 📄 License
This project is open-source and available under the MIT License.
