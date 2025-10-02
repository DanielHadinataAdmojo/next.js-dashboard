# Next.js Dashboard Application

This is a modern dashboard application built with Next.js, designed for managing invoices and customers. It serves as a comprehensive example from the [Next.js Learn Course](https://nextjs.org/learn), demonstrating best practices for building full-stack web applications using the App Router.

## Features

- **Dashboard Overview**: View key metrics including total collected, pending invoices, number of invoices, and customers through interactive cards.
- **Revenue Chart**: Visualize revenue data with a responsive chart component.
- **Invoices Management**:
  - List all invoices with filtering and pagination
  - Create new invoices
  - Edit existing invoices
  - Delete invoices
  - View invoice details
- **Customers Management**:
  - List all customers with search functionality
  - View customer details including total invoices, pending, and paid amounts
- **Authentication**: Secure login/logout functionality using NextAuth.js
- **Responsive Design**: Optimized for both desktop and mobile devices using Tailwind CSS
- **Database Integration**: Uses PostgreSQL for data persistence

## Tech Stack

- **Framework**: Next.js 15 with App Router
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Database**: PostgreSQL
- **Authentication**: NextAuth.js
- **Icons**: Heroicons
- **Forms**: Custom forms with validation
- **Package Manager**: pnpm

## Getting Started

### Prerequisites

- Node.js (version 18 or higher)
- pnpm
- PostgreSQL database

### Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd nextjs-dashboard
   ```

2. Install dependencies:
   ```bash
   pnpm install
   ```

3. Set up environment variables:
   Create a `.env.local` file in the root directory and add the following:
   ```
   POSTGRES_URL=your_postgresql_connection_string
   NEXTAUTH_SECRET=your_nextauth_secret
   NEXTAUTH_URL=http://localhost:3000
   ```

4. Set up the database:
   - Create a PostgreSQL database
   - Run the seed script to populate initial data:
     ```bash
     pnpm run seed
     ```

5. Run the development server:
   ```bash
   pnpm run dev
   ```

6. Open [http://localhost:3000](http://localhost:3000) in your browser.

### Database Schema

The application uses the following main tables:
- `customers`: Customer information
- `invoices`: Invoice data linked to customers
- `revenue`: Revenue data for charts

## Project Structure

```
app/
├── dashboard/          # Dashboard pages
│   ├── customers/      # Customers management
│   ├── invoices/       # Invoices management
│   └── layout.tsx      # Dashboard layout with sidebar
├── lib/                # Utility functions and data fetching
├── ui/                 # Reusable UI components
└── query/              # API routes
public/                 # Static assets
```

## Key Components

- **Cards**: Display summary statistics
- **RevenueChart**: Visualize revenue data
- **LatestInvoices**: Show recent invoice activity
- **Tables**: Display invoices and customers with sorting/filtering
- **Forms**: Create and edit invoices/customers
- **SideNav**: Navigation sidebar with links

## Scripts

- `pnpm run dev`: Start development server
- `pnpm run build`: Build for production
- `pnpm run start`: Start production server
- `pnpm run seed`: Seed the database with sample data

## Learn More

This project is part of the [Next.js Learn Course](https://nextjs.org/learn). For more information about Next.js features and best practices, check out:

- [Next.js Documentation](https://nextjs.org/docs)
- [Next.js App Router Guide](https://nextjs.org/docs/app)
- [Tailwind CSS](https://tailwindcss.com/docs)
- [NextAuth.js](https://next-auth.js.org/)

## Contributing

This is an educational project. Feel free to explore and modify the code to learn more about Next.js development.
