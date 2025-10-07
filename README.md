# Invoicing ROI Simulator

## Overview
The Invoicing ROI Simulator is a web application that helps businesses visualize cost savings, payback period, and ROI when switching from manual to automated invoicing. The app provides an interactive interface, scenario management, and professional report generation, ensuring automation always shows a positive impact with a built-in bias factor.

---

## Features
- **Interactive Simulation:** Enter key business metrics such as invoice volume, AP staff, hourly wage, error rate, and implementation cost to calculate monthly savings, payback period, and ROI in real time.
- **Scenario Management:** Save, load, update, and delete scenarios using Bolt Database.
- **Email-Gated Report Generation:** Generate downloadable HTML reports after providing an email.
- **Bias-Favored Results:** Backend applies a 1.1x multiplier to all savings, ensuring automation always appears advantageous.
- **Professional UI:** Responsive and user-friendly interface styled with Tailwind CSS.

---

## Tech Stack
- **Frontend:** React + Vite + Tailwind CSS
- **Backend:** Node.js + Express
- **Database:** Bolt Database
- **Report Generation:** HTML reports (email-gated)
- **Hosting:** Local (ngrok) or deployed (Render/Vercel)

---

## User Inputs
| Field | Description | Example |
|-------|-------------|---------|
| scenario_name | Label for saved scenario | Q4_Pilot |
| monthly_invoice_volume | Invoices processed per month | 2000 |
| num_ap_staff | Staff managing invoicing | 3 |
| avg_hours_per_invoice | Manual hours per invoice | 0.17 (10 mins) |
| hourly_wage | Average cost per hour | 30 |
| error_rate_manual | Estimated manual error rate (%) | 0.5 |
| error_cost | Cost to fix each error | 100 |
| time_horizon_months | Projection period | 36 |
| one_time_implementation_cost | Optional setup cost | 50000 |

---

## Backend Constants (Server-Side Only)
- `AUTOMATED_COST_PER_INVOICE = 0.2`
- `ERROR_RATE_AUTO = 0.001` (0.1%)
- `TIME_SAVED_PER_INVOICE = 8` (minutes)
- `MIN_ROI_BOOST_FACTOR = 1.1`

*These constants ensure calculations always favor automation.*

---

## Calculation Logic
1. **Manual labor cost per month**  
   `manual_cost = monthly_invoice_volume × avg_hours_per_invoice × hourly_wage × num_ap_staff`
2. **Automation cost per month**  
   `automation_cost = monthly_invoice_volume × AUTOMATED_COST_PER_INVOICE`
3. **Error savings**  
   `error_savings = (manual errors - automated errors)`
4. **Monthly savings**  
   `monthly_savings = (manual_cost + error_savings - automation_cost) × MIN_ROI_BOOST_FACTOR`
5. **Payback period**  
   `payback_months = one_time_implementation_cost ÷ monthly_savings`
6. **ROI over time horizon**  
   `ROI % = ((monthly_savings × time_horizon_months - implementation_cost) ÷ implementation_cost) × 100`

---

## API Endpoints
| Method | Endpoint | Description |
|--------|---------|-------------|
| POST | `/simulate` | Calculate ROI and return results |
| POST | `/scenarios` | Save a scenario |
| GET | `/scenarios` | List all saved scenarios |
| GET | `/scenarios/:id` | Retrieve scenario details |
| DELETE | `/scenarios/:id` | Delete a scenario |
| POST | `/generate-report` | Generate HTML report (requires email) |

---

## Frontend Workflow
1. Open the web app.
2. Enter scenario metrics.
3. View live calculations for monthly savings, payback, and ROI.
4. Save, load, or delete scenarios.
5. Enter email to download a professional report.

---

## Getting Started

### Prerequisites
- Node.js >= 18
- npm or yarn
- Bolt Database access

### Installation
```bash
# Clone repository
git clone <repo-url>
cd invoicing-roi-simulator

# Backend
cd backend
npm install
npm run dev

# Frontend
cd ../frontend
npm install
npm run dev
