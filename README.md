# Cafe Companion ☕🐻

Cafe Companion is a cute, interactive cafe analytics and forecasting dashboard for small cafe owners. It turns everyday sales data into understandable business metrics, visual trends, forecasts, simulations, and friendly AI-ready insights without making the owner feel like they are using complicated accounting software.

The interface uses a soft storybook cafe style inspired by gingham fabric and cozy bakery illustrations: warm cream, dusty blush pink, light latte brown, butter yellow, rounded cards, soft shadows, and Beanie — a small brown bear cafe assistant with rosy cheeks.
## 👥 Team Members

| Name | SAP ID |
|------|--------|
| Arya Raje | 950040723 |
| Shreya Mishra | 950035014 |
| Shrija Thapa | 590032089 |
| Atharva Aggarwal | 590040766 |

## Project Objective

To build a working digital artefact for a café and stress-test it to ensure that it functions correctly. Identify and fix errors in AI-generated output, analyse its limitations, and demonstrate critical thinking and problem-solving skills.

## Core Features

### 1. Interactive Dashboard
- Displays Total Revenue, Net Profit, Total Cost, Units Sold, and Profit Margin.
- Recalculates business metrics from the stored cafe data.
- Uses Indian Rupee formatting throughout.
- Includes interactive charts for weekend Revenue, Cost and Profit.
- Includes a Revenue by Category chart.
- Includes Beanie's Brew Brief, a friendly plain-language summary of current performance.

### 2. Sales / Data Entry
- Add new sales using Date, Product and Units Sold.
- Supports multiple product entries for the same date before submission.
- Automatically uses the saved selling price and unit cost for each product.
- Automatically calculates Revenue, Cost, Profit and Margin.
- Updates dashboard totals and product performance when new sales are submitted.
- Stores user changes in browser localStorage so the prototype keeps its updated state after refresh.
- Validates inputs and prevents invalid or negative sales values.

### 3. Menu Management
- Products are grouped into Coffee, Drinks and Desserts.
- Filter menu items by category.
- Click a product to open a detailed modal instead of leaving the page.
- Product details include Price, Unit Cost, Units Sold, Revenue, Profit and Profit Margin.
- Edit a product's selling price and unit cost for future use.
- Add new products.
- Delete products with confirmation.

### 4. Automatic Business Calculations
Cafe Companion calculates:

- Revenue = Selling Price x Units Sold
- Total Cost = Unit Cost x Units Sold
- Profit = Revenue - Total Cost
- Profit Margin = Profit / Revenue x 100

Numerical calculations are kept separate from AI interpretation so that AI never invents the cafe's financial values.

### 5. Forecasting / Predictions
- Uses the historical weekend time-series data to estimate future performance.
- Uses a transparent linear-trend / linear-regression style forecast rather than asking an AI model to guess numbers.
- Predicts next-weekend Units Sold, Revenue, Cost and Profit.
- Clearly separates historical actual data from predicted data.
- Displays prediction values as estimates rather than guaranteed results.
- Shows an Actual vs Predicted revenue chart, with predicted values visually differentiated.
- Forecasts update from the numerical data rather than being hard-coded AI responses.

### 6. What-If Simulator
The Forecast page contains an interactive scenario tool that lets the cafe owner test a decision before applying it.

The owner can change:
- Product
- Selling Price
- Expected Units Sold
- Unit Cost

The simulator immediately displays:
- Projected Revenue
- Projected Cost
- Projected Profit
- Projected Profit Margin

Simulation values do not change the cafe's real stored data unless changes are intentionally applied elsewhere.

### 7. Beanie Insights
Beanie is the dashboard's friendly cafe assistant — now represented by a small brown bear mascot.

The Insights area translates calculated performance into easy-to-understand observations such as:
- products doing particularly well,
- products or categories worth watching,
- possible opportunities,
- recent weekend trends,
- and what the forecast suggests may happen next.

Insight sections include ideas such as Doing Great, Worth Watching, Opportunity and Looking Ahead.

### 8. Claude AI Architecture
The project is designed to integrate Anthropic Claude as Beanie's natural-language business assistant.

Claude should NOT calculate the financial metrics or create the numerical forecast. The application calculates those first. A secure backend can then send structured calculated information to Claude, such as current revenue, profit, margin, product performance, category performance, weekend trends and forecast values.

Claude's job is to return concise, friendly interpretations and actionable recommendations for a non-technical cafe owner.

IMPORTANT: Never put an Anthropic API key directly inside `index.html` or other frontend/browser code. For the final Claude-connected version, use a backend/server endpoint and keep the API key in an environment variable.

The current prototype provides local calculated Beanie insights and preserves the architecture for a future secure Claude connection.

## Preloaded Data
The prototype includes the supplied historical cafe dataset with 18 products across Coffee, Drinks and Desserts, plus eight weekends of historical performance data from October-November 2026.

This lets the dashboard demonstrate analytics and forecasting immediately, while still accepting new user input.

## Visual Design
The interface is intentionally different from a generic admin dashboard.

Design direction:
- warm cream background,
- soft pink and cream gingham-inspired details,
- dusty blush pink,
- light latte / biscuit brown,
- butter yellow highlights,
- cocoa-brown text,
- rounded cards,
- soft shadows,
- gentle bakery motifs,
- friendly typography,
- Beanie the rosy-cheeked brown bear mascot.

The goal is "cozy storybook cafe meets intelligent business assistant."

## How to Run It

### Easiest method
1. Download the project folder or ZIP.
2. Extract the ZIP if needed.
3. Open `index.html` in a modern browser.
4. Keep an internet connection available because Chart.js is currently loaded from a CDN.

No installation is required for this prototype.

### VS Code method
1. Open the `cafe_companion` folder in VS Code.
2. Install the Live Server extension if you do not already have it.
3. Right-click `index.html`.
4. Choose **Open with Live Server**.
5. Your dashboard will open in the browser at a local address.

## How to Share It

### Quick sharing for evaluation
Send `cafe_companion.zip`. The recipient can extract it and open `index.html`.

### Share through GitHub
1. Create a new GitHub repository, for example `cafe-companion`.
2. Upload `index.html` and `README.md` to the repository.
3. Commit the files.
4. Open the repository **Settings**.
5. Open **Pages**.
6. Under Build and deployment, choose **Deploy from a branch**.
7. Select the `main` branch and `/ (root)` folder.
8. Save.
9. GitHub Pages will provide a public website link that you can submit or share.

Because this prototype is a static frontend, GitHub Pages can host it. A future version with a real Claude backend will need a host that supports server-side code (or a separate hosted API endpoint), because API keys must never be placed in a public GitHub Pages frontend.

## Suggested Project Explanation / Viva Flow

A simple way to explain the architecture is:

**Cafe owner enters sales data -> Cafe Companion calculates business metrics -> charts visualize the data -> the forecasting function predicts the next weekend -> Beanie/Claude interprets the calculated results in simple language -> the owner can use the What-If tool to test decisions.**

The important design decision is that mathematical calculations and forecasting remain deterministic and inspectable, while Claude is used for natural-language interpretation and recommendations.

## Files
- `index.html` - complete working frontend prototype, styling, calculations, charts, forecasting and interaction logic.
- `README.md` - project documentation, features, setup and sharing instructions.

## Future Production Improvements
- Move the frontend to React + TypeScript.
- Add a database for persistent products and sales transactions.
- Add user accounts / cafe profiles.
- Add a secure backend Claude endpoint.
- Add server-side persistence instead of localStorage.
- Add richer inventory tracking once real inventory data is available.
- Add confidence intervals and more advanced forecasting once a larger time-series dataset exists.
