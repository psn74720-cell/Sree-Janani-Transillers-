# Sree Janani Transmillers - RMS Business Portal

A modern web application for managing production and sales operations for a concrete and brick manufacturing business.

## Features

- **Authentication System**: Secure login and signup with role-based access (Owner/Employee)
- **Dashboard**: Overview of business metrics and operations
- **Production Management**: Track production records for:
  - Ready Mix Concrete
  - CLC Brick
  - Platform Block
- **Sales Management**: Manage sales records with customer information, payment tracking, and invoicing

## Tech Stack

- **Frontend**: React 18 + TypeScript
- **Build Tool**: Vite
- **Styling**: Tailwind CSS
- **Backend**: Supabase (Database & Authentication)
- **Icons**: Lucide React

## Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn
- Supabase account and project

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd "Sree Janani Transmillers"
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the root directory:
```env
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

4. Run the development server:
```bash
npm run dev
```

5. Open your browser and navigate to `http://localhost:5173`

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint
- `npm run typecheck` - Run TypeScript type checking

## Project Structure

```
├── src/
│   ├── components/       # React components
│   │   ├── Auth/         # Authentication components
│   │   ├── Dashboard/    # Dashboard components
│   │   ├── Production/   # Production management
│   │   └── Sales/        # Sales management
│   ├── contexts/         # React contexts (Auth)
│   ├── lib/              # Utilities (Supabase client)
│   └── main.tsx          # Entry point
├── supabase/
│   └── migrations/       # Database migrations
└── public/               # Static assets
```

## Database

The application uses Supabase for backend services. Database schema is defined in `supabase/migrations/`.

## License

Private - All rights reserved

