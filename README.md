# 🏠 KAP Rent Dashboard

A comprehensive property management system built with React, featuring multi-user access, tenant management, payment tracking, and expense management.

## 🌟 Live Demo
**🔗 [View Live Application](https://cesvkoqf.manus.space)**

## 🔐 Demo Credentials

| Role | Username | Password | Access Level |
|------|----------|----------|--------------|
| **Super Admin** | `superadmin` | `admin123` | Full access including system settings |
| **Admin** | `admin1` | `admin456` | Tenant & payment management only |

## ✨ Key Features

### 🏢 Multi-User Access System
- **Super Admin:** Complete system control with user management
- **Admin:** Tenant and payment management with restricted settings access
- Secure role-based authentication and authorization

### 📊 Dashboard Overview
- Real-time revenue tracking and financial metrics
- Property occupancy rates and unit utilization
- Unit type breakdown with revenue analysis
- Monthly profit/loss trends and analytics

### 👥 Tenant Management
- Complete tenant profiles with contact information
- Unit assignment and lease management
- Emergency contact information
- Search and filter capabilities
- Add, edit, and delete tenant records

### 💰 Payment Tracking
- Record and monitor all tenant payments
- Multiple payment types (rent, deposits, utilities, etc.)
- Payment method tracking (cash, bank transfer, cheque, etc.)
- Receipt generation and printing
- Payment status management (paid, pending, overdue)

### 📋 Expense Management
- Track property-related expenses by category:
  - 💧 Water bills
  - ⚡ Electricity bills
  - 🔥 Gas bills
  - 🧹 Cleaning services
  - 🔧 Maintenance and repairs
- Vendor management and expense approval workflow
- Property-wise expense allocation

### 📈 Reports & Analytics
- Interactive charts and visualizations using Recharts
- Revenue vs. expenses trend analysis
- Unit type distribution and performance
- Property occupancy analytics
- Monthly profit trends and financial health metrics

## 🏗️ Unit Types & Pricing

| Unit Type | Base Price (AED) | Description |
|-----------|------------------|-------------|
| **Bedspace** | 400/month | Shared bedroom space |
| **Partition** | 600/month | Partitioned room |
| **Full Room** | 800/month | Private full room |
| **Decker Bunk Small** | 350/month | Small bunk bed |
| **Decker Bunk Big** | 450/month | Large bunk bed |

## 🛠️ Technology Stack

- **Frontend Framework:** React 18 with Vite
- **Styling:** Tailwind CSS + shadcn/ui components
- **Charts & Analytics:** Recharts
- **Icons:** Lucide React
- **State Management:** React Hooks (useState, useEffect)
- **Routing:** React Router DOM
- **Build Tool:** Vite
- **Deployment:** Vercel

## 🚀 Quick Start

### Prerequisites
- Node.js 18 or higher
- npm or pnpm package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd kap-rent-dashboard
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:5173`

### Build for Production

```bash
npm run build
```

## 📁 Project Structure

```
kap-rent-dashboard/
├── public/                 # Static assets
├── src/
│   ├── assets/            # Images and static files
│   ├── components/        # Reusable UI components
│   │   ├── Dashboard.jsx      # Main dashboard with metrics
│   │   ├── TenantForm.jsx     # Tenant management interface
│   │   ├── ReceiptPrinter.jsx # Payment tracking & receipts
│   │   ├── ExpenseTracker.jsx # Expense management
│   │   └── Charts.jsx         # Analytics and reporting
│   ├── pages/             # Main application pages
│   │   ├── Login.jsx          # Authentication page
│   │   └── Home.jsx           # Main application layout
│   ├── data/              # Demo data and configurations
│   │   └── demoData.js        # Sample data for demonstration
│   ├── App.jsx            # Main application component
│   ├── main.jsx           # Application entry point
│   └── App.css            # Global styles
├── index.html             # HTML template
├── package.json           # Dependencies and scripts
├── tailwind.config.js     # Tailwind CSS configuration
└── vite.config.js         # Vite build configuration
```

## 🎯 Core Functionality

### Authentication & Authorization
- Secure login system with role-based access
- Session management with localStorage
- Protected routes based on user permissions

### Data Management
- Local state management with React hooks
- Real-time data updates across components
- Persistent storage for user sessions

### User Interface
- Modern, responsive design with Tailwind CSS
- Professional UI components from shadcn/ui
- Mobile-first approach with touch-friendly interface
- Consistent design system and color scheme

### Business Logic
- Automatic rent calculation based on unit types
- Financial metrics and KPI calculations
- Property occupancy rate calculations
- Revenue and expense tracking algorithms

## 📱 Responsive Design

The application is fully responsive and optimized for:
- 📱 **Mobile devices** (320px and up)
- 📱 **Tablets** (768px and up)
- 💻 **Desktop** (1024px and up)
- 🖥️ **Large screens** (1440px and up)

## 🔒 Security Features

- Role-based access control (RBAC)
- Input validation and sanitization
- Secure authentication flow
- Protected API endpoints simulation
- Session timeout management

## 📊 Analytics & Reporting

### Dashboard Metrics
- Monthly revenue and expenses
- Active tenant count and occupancy rates
- Net income and profit margins
- Pending payments and overdue accounts

### Visual Analytics
- Revenue vs. expenses trend charts
- Unit type distribution pie charts
- Property occupancy bar charts
- Monthly profit line graphs
- Expense breakdown by category

## 🚀 Deployment

### Vercel (Recommended)
1. Connect your GitHub repository to Vercel
2. Configure build settings (auto-detected for Vite)
3. Deploy with automatic CI/CD

### Alternative Platforms
- **Netlify:** Drag-and-drop deployment
- **Firebase Hosting:** Google Cloud integration
- **GitHub Pages:** Free static hosting
- **AWS S3 + CloudFront:** Enterprise-grade hosting

## 🔄 Future Enhancements

### Phase 2 Features
- [ ] Database integration (Firebase/Supabase)
- [ ] Real-time notifications and alerts
- [ ] Email integration for receipts and reminders
- [ ] Advanced reporting with PDF export
- [ ] Multi-property management
- [ ] Tenant portal for self-service

### Phase 3 Features
- [ ] Mobile application (React Native)
- [ ] Multi-language support (i18n)
- [ ] Advanced analytics and forecasting
- [ ] Integration with accounting software
- [ ] Automated rent collection
- [ ] Maintenance request system

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**KAP Rent Dashboard Team**
- Built with ❤️ using modern React and Tailwind CSS
- Deployed on Vercel for optimal performance

## 📞 Support

For support and questions:
- 📧 Email: support@kaprent.com
- 💬 Issues: [GitHub Issues](https://github.com/your-repo/issues)
- 📖 Documentation: [Wiki](https://github.com/your-repo/wiki)

---

**⭐ If you find this project helpful, please give it a star!**

![Dashboard Preview](https://via.placeholder.com/800x400/3B82F6/FFFFFF?text=KAP+Rent+Dashboard+Preview)

