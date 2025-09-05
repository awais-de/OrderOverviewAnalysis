# Order Overview Analysis Dashboard

## Table of Contents
1. [Project Introduction](#project-introduction)
2. [Dataset Source](#dataset-source)
3. [Technologies Used](#technologies-used)
4. [Setup Instructions](#setup-instructions)
5. [How to Use](#how-to-use)
6. [Features & Visualizations](#features--visualizations)
7. [Future Improvements](#future-improvements)
8. [Contribution](#contribution)
9. [License](#license)

---

## Project Introduction

**Order Overview Analysis Dashboard** is a Power BI project designed to provide actionable insights into order management, product performance, and production efficiency. The dashboard visualizes key metrics such as total orders, units dispatched, revenue, production breakdown, and order inquiry status. The goal is to help businesses optimize their order fulfillment process and identify top-performing products and regions.

---

## Dataset Source

- The dataset used in this project contains order details, product information, production stats, and city-wise distribution. 
- Data is sourced from internal CRM and production management systems. 
- For demo purposes, sample data is embedded in the `.pbix` file.

---

## Technologies Used

- **Power BI Desktop** (.pbix)
- Data modeling (DAX, Power Query)
- Interactive visualizations (charts, tables, slicers)
- Custom themes and formatting

---

## Setup Instructions

1. **Download Power BI Desktop**
   - [Power BI Desktop Download](https://powerbi.microsoft.com/desktop/)
2. **Clone or Download this Repository**
   - `git clone https://github.com/yourusername/OrderOverviewAnalysis.git`
   - Or download as ZIP and extract.
3. **Open the Power BI File**
   - Double-click `Dashboard.pbix` or open it from Power BI Desktop.
4. **Connect Data (if required)**
   - The demo file uses embedded data. For live data, update data sources via `Home > Transform Data > Data Source Settings`.

---

## How to Use

- Open `Dashboard.pbix` in Power BI Desktop.
- Explore interactive visuals, filter by date, product, or city.
- Review key metrics and trends to inform business decisions.

---

## Features & Visualizations

### 1. Main Dashboard Overview
![Main Dashboard](P01.png)
- **Total Orders, Units, Dispatched Orders**: High-level KPIs for order management.
- **Revenue & Units Dispatched Gauges**: Visualize revenue and dispatch performance.
- **Production Breakdown**: Shows in-house vs outsourced production.
- **Top 10 Products**: Bar chart of best-selling products.
- **Total Production Trend**: Line chart showing daily production volume.
- **Order Cycle Time Tables**: Compare orders with cycle times above/below threshold.

### 2. Order Inquiry Status & Product Analysis
![Order Inquiry Status](P02.png)
- **Order Inquiries Status Pie**: Distribution of order statuses (In Consideration, Processing, Completed).
- **Order Details Table**: List of orders and associated products.
- **Product Status Tree**: Breakdown of completed, processing, and considered orders by product.
- **Top 10 Products by Inquiry**: Bar chart of most inquired products.
- **Top 5 Cities**: Horizontal bar chart showing city-wise order distribution.

### 3. Additional Previews
![Preview 1](Preview01.png)
![Preview 2](Preview02.png)
- These images provide further visual context for the dashboard layout and interactivity.

---

## Future Improvements

- Integrate real-time data sources (SQL, Excel, API).
- Add drill-through pages for detailed product and city analysis.
- Implement advanced DAX measures for deeper insights.
- Enhance mobile layout and accessibility.
- Add user documentation and video walkthroughs.

---

## Contribution

Contributions are welcome! Please open issues or submit pull requests for improvements, bug fixes, or new features.

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
