BUCKSTRACK
Track. Analyze. Plan. Achieve. A personal spending analysis, investment tracking and financial goal management web app (front-end prototype).
> Demo only. It does not connect to any bank or broker, and it never asks for banking credentials. Data you enter stays in your own browser (localStorage). Nothing here is financial, investment or tax advice.
Features
Expenses
Daily check-in ("What did you spend today?") with a streak counter and catchy reminders
Overview, analytics (7d / 30d / 90d / 1y), transactions (add, edit, delete, search, filter, sort), budgets with overspending warnings, savings goals, calculated insights
Investments
Portfolio (stocks, SIP / mutual funds, ETFs, FD / RD, PPF / EPF / NPS, gold, bonds, real estate, crypto) with allocation chart
SIP and growth calculator
Bills & Tax: contract notes, fund statements, dividends, charges and tax payments, with an estimated capital-gains tax and money-management tips (editable rates, simplified, verify with a CA)
Options guide
Product
Loading screen, sign-in / profile setup with compulsory Terms & Conditions
AI assistant that explains the app, answers spending questions and can add transactions, budgets and goals
Market-style animated background, light and dark themes, responsive layout, reduced-motion support
Run locally
No build step. Open `index.html` in a browser, or serve the folder:
```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```
Deploy free with GitHub Pages
Repository Settings > Pages > Deploy from a branch > main / (root). Your site appears at `https://<your-username>.github.io/buckstrack/`.
Project structure
```
buckstrack/
├── index.html   # page shell, loads Chart.js and fonts from CDNs
├── styles.css   # design tokens, layout, components, animation
├── script.js    # data model, router, pages, charts, check-in, assistant
├── assets/      # place for images or logos
└── README.md
```
Tech
Layer	Choice
Structure	HTML5
Styling	CSS3
Logic	Vanilla JavaScript
Charts	Chart.js 4.4.1
Background / icons	Canvas / SVG
Storage	localStorage (JSON)
Known limitations
No live market prices. Users enter current values.
No real bank or broker data. Everything is user-entered.
Sign-in is a profile on the device, not real authentication. There is no server, so no server-side encryption yet.
The tax estimate is simplified (no loss carry-forward, cess, surcharge or exemptions).
Browser notifications only work while the app is open.
The AI assistant uses the Claude runtime available on claude.ai. On GitHub Pages or locally it falls back to a built-in helper. To use a live AI there, add a small backend that calls an AI API and keep the API key on the server.
Roadmap
Backend, database, real accounts, encrypted storage
Consent-based data import (for example India's Account Aggregator framework) and optional live prices
Push notifications, mobile app, shared budgets, report export
Personalised insights from the user's own history
Team
Asmi Rajnor, Armaan, Mukund, Abhay
