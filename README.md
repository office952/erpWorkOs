# erpWorkOs

An open-source ERP (Enterprise Resource Planning) Work OS — a unified platform for managing business operations including HR, inventory, finance, sales, and projects.

## Features

- **Human Resources** – Employee management, attendance, payroll, and leave tracking
- **Inventory Management** – Stock control, warehouses, products, and suppliers
- **Finance & Accounting** – Invoices, expenses, budgets, and financial reports
- **Sales & CRM** – Customer management, leads, opportunities, and sales orders
- **Project Management** – Tasks, milestones, time tracking, and team collaboration
- **Purchasing** – Purchase orders, vendor management, and procurement workflows
- **Reporting & Analytics** – Dashboards and business intelligence reports

## Tech Stack

- **Backend**: Node.js / Python (FastAPI or Django)
- **Frontend**: React / Vue.js
- **Database**: PostgreSQL
- **Cache**: Redis
- **Authentication**: JWT / OAuth2

## Project Structure

```
erpWorkOs/
├── backend/          # API server and business logic
│   ├── src/
│   │   ├── modules/  # ERP modules (hr, finance, inventory, ...)
│   │   ├── config/   # App configuration
│   │   └── utils/    # Shared utilities
│   └── tests/        # Backend tests
├── frontend/         # Web client application
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── store/
│   └── public/
├── docs/             # Documentation
└── docker/           # Docker and deployment configs
```

## Getting Started

### Prerequisites

- Node.js >= 18 or Python >= 3.10
- PostgreSQL >= 14
- Redis >= 6

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/office952/erpWorkOs.git
   cd erpWorkOs
   ```

2. Install dependencies:
   ```bash
   # Backend
   cd backend && npm install

   # Frontend
   cd ../frontend && npm install
   ```

3. Configure environment variables:
   ```bash
   cp .env.example .env
   # Edit .env with your database and secret settings
   ```

4. Run database migrations:
   ```bash
   cd backend && npm run migrate
   ```

5. Start the development servers:
   ```bash
   # Backend
   npm run dev

   # Frontend (in a new terminal)
   cd frontend && npm run dev
   ```

The application will be available at `http://localhost:3000`.

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](docs/CONTRIBUTING.md) before submitting a pull request.

## License

This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.
