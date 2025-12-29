# Home Expense Tracker

A mobile-optimized web application for tracking and splitting household expenses among family members.

## Project Overview

The Home Expense Tracker helps families manage shared expenses with features including:
- 📝 Record and categorize expenses
- 📊 Visualize spending with charts
- 💰 Calculate even expense splits
- 👥 Manage family members
- 🏷️ Customize expense categories

## Technology Stack

- **Frontend:** React 18 + TypeScript
- **Build Tool:** Vite
- **Charts:** Chart.js + react-chartjs-2
- **Date Handling:** date-fns
- **Storage:** Browser localStorage
- **Styling:** CSS (custom)
- **Testing:** Jest + React Testing Library

## Project Structure

```
home-expense-tracker/
├── src/
│   ├── components/      # Reusable UI components
│   ├── pages/          # Main page components (Expense, Setup)
│   ├── services/       # Business logic & data access
│   ├── models/         # TypeScript interfaces & types
│   ├── utils/          # Helper functions
│   └── styles/         # Global styles
├── public/             # Static assets
└── docs/               # Documentation (PRD, task list)
```

## Getting Started

### Prerequisites

- Node.js 18+ and npm (or yarn/pnpm)
- Modern web browser (Chrome, Safari, Firefox)
- Git

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd "Home Expense"
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser to `http://localhost:3000`

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build locally
- `npm test` - Run tests
- `npm run lint` - Run ESLint
- `npm run format` - Format code with Prettier

## Development Workflow

1. Create feature branch from `main`
2. Make changes and commit regularly
3. Run tests and linting before committing
4. Create pull request for review
5. Merge to `main` after approval

## Features

### Phase 1 - MVP (Current)
- ✅ Environment setup
- 🔄 Expense CRUD operations
- 🔄 View expenses by month
- 🔄 Split even calculator
- 🔄 Setup family members & categories
- 🔄 Data visualization (pie chart)

### Future Enhancements
- Multi-currency support
- Budget alerts
- Recurring expenses
- Data export (CSV/Excel)
- Search and filter
- Receipt attachments
- Multiple households

## Documentation

- [Product Requirements Document (PRD)](PRD%20-%20Home%20Expense%20Tracker.md)
- [Implementation Task List](Implementation%20Task%20List.md)
- [User Stories](HMEX-01%20New%20record.md) - [HMEX-07](HMEX-07%20Setup%20category.md)
- [UI Design Spec](UI%20Design.md)

## Data Storage

All data is stored locally in the browser's localStorage. No server or database required.

**Data Models:**
- **Expense Record:** price, category, payee, date, item
- **Family Member:** name, color
- **Category:** name, icon

## Browser Support

- Chrome 90+
- Safari 14+
- Firefox 88+
- Edge 90+

Optimized for mobile viewports (320px - 768px).

## Contributing

1. Follow TypeScript strict mode guidelines
2. Write tests for new features
3. Follow existing code style (Prettier config)
4. Update documentation as needed

## License

MIT

## Contact

For questions or support, please contact [your-email]

---

**Status:** 🔨 In Development  
**Version:** 1.0.0  
**Last Updated:** December 29, 2025
