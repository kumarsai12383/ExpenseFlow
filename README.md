# ExpenseFlow

ExpenseFlow is a responsive personal finance dashboard for tracking income, expenses, profile details, and spending trends. It uses Supabase for authentication and data storage and provides protected, real-time views for each signed-in user.

[Live Demo](http://expense-flow-peach-seven.vercel.app) · [Report an Issue](https://github.com/kumarsai12383/ExpenseFlow/issues)

## Features

- Email and password authentication
- Google OAuth sign-in
- Protected dashboard routes
- Income and expense CRUD operations
- Expense categories and notes
- User profile management
- Summary cards for income, expenses, balance, and transactions
- Expense distribution and monthly trend analytics
- Responsive desktop and mobile navigation
- Supabase-backed, user-specific data access

## Tech Stack

| Area | Technology |
| --- | --- |
| Frontend | React 19, React Router, Vite |
| Styling | Tailwind CSS, Bootstrap, Emotion |
| Data and Authentication | Supabase |
| Charts | Chart.js, React Chart.js 2, Recharts, MUI X Charts |
| Deployment | Vercel |

## Application Routes

| Route | Description |
| --- | --- |
| `/` | Landing page |
| `/auth` | Sign up and sign-in page |
| `/app/dashboard` | Financial overview |
| `/app/expenses` | Expense management |
| `/app/income` | Income management |
| `/app/analytics` | Charts and spending analysis |
| `/app/profile` | Profile information |
| `/app/settings` | Account preferences |
| `/app/logout` | Sign-out page |

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm
- A Supabase project

### Installation

```bash
git clone https://github.com/kumarsai12383/ExpenseFlow.git
cd ExpenseFlow
npm install
```

### Supabase Configuration

Create a `.env.local` file in the project root:

```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-supabase-anon-key
```

The application expects the following Supabase tables:

| Table | Primary fields |
| --- | --- |
| `expenses` | `id`, `title`, `amount`, `category`, `note`, `user_id`, `created_at` |
| `Income` | `id`, `title`, `amount`, `user_id`, `created_at` |
| `userDataTable` | `id`, `user_id`, `Full_Name`, `Phone`, `City`, `Gender`, `Dob`, `Occupation` |

Enable email/password authentication in Supabase. For Google OAuth, enable the Google provider and add the deployed application URL as an allowed redirect URL.

Configure Row Level Security so authenticated users can only read and modify rows where `user_id` matches `auth.uid()`. This is required to keep financial data isolated between users.

### Run Locally

```bash
npm run dev
```

Open the local URL displayed by Vite, typically `http://localhost:5173`.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## Project Structure

```text
src/
├── assets/                 Static assets
├── components/
│   ├── DashBoardComponents/ Dashboard pages and UI sections
│   └── landingcomponents/  Landing page components
├── context/                React context providers
├── pages/                  Top-level route layouts
├── supaApi/                Supabase auth and data operations
├── supaClient.js           Supabase client configuration
├── App.jsx                 Route definitions
└── main.jsx                Application entry point
```

## Authentication Flow

1. A user signs up or signs in through `/auth`.
2. Supabase creates or restores the user session.
3. `ProtectedRoute` verifies the authenticated session.
4. Authorized users can access routes under `/app`.
5. Google OAuth returns users to `/app/dashboard`.

## Deployment

The repository includes `vercel.json` to route browser navigation requests to `index.html`.

Add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` to the Vercel project environment variables, then deploy the project. Configure Supabase authentication redirect URLs for the deployed domain.

## Images

<img width="1898" height="905" alt="image" src="https://github.com/user-attachments/assets/2a944c83-28cd-4112-9fae-00428b8f854c" />

<img width="1907" height="910" alt="image" src="https://github.com/user-attachments/assets/1adc05ce-2380-4c98-b627-c7e282cee434" />

<img width="1918" height="915" alt="image" src="https://github.com/user-attachments/assets/47a36353-9127-44eb-a0f6-d9c1cc9493df" />

<img width="1902" height="915" alt="image" src="https://github.com/user-attachments/assets/e1a2827e-10d4-44d1-9c17-1b1ce2434526" />

<img width="1918" height="912" alt="image" src="https://github.com/user-attachments/assets/1b81bb9e-4a7d-4bf9-b4a0-98390d0b5327" />

<img width="1917" height="913" alt="image" src="https://github.com/user-attachments/assets/ed29b46d-b1a9-4976-8bee-dbb0b56ba56c" />

<img width="1902" height="912" alt="image" src="https://github.com/user-attachments/assets/cd655e40-638e-4cea-9dfa-bc9df6e6f97e" />

<img width="1918" height="908" alt="image" src="https://github.com/user-attachments/assets/572265d4-23d4-4c82-a6be-03bfb0520195" />

Built by **Kumarsai Makthala**

- [GitHub](https://github.com/kumarsai12383)
- [LinkedIn](https://linkedin.com/in/kumarsai-makthala)
- [Portfolio](https://kumarsai.me)
