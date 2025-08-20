# FNP Sales Analysis Dashboard  

This project presents an **Excel-based interactive sales dashboard** for **Ferns N Petals (FNP)**, built to analyze customer orders, revenue trends, product performance, and city-level sales distribution.  

The dashboard provides quick insights into key business KPIs such as **total revenue, order volume, customer spend, and delivery time**, while enabling drilldowns by **occasion** and **gender**.  

### Key Metrics  
- **Total Revenue:** ₹ 35,20,984  
- **Total Orders:** 1000  
- **Average Customer Spend:** ₹ 3,520.98  
- **Average Delivery Time:** 5.53 days  

### Visuals Included  
- **Revenue by Occasion** – (Anniversary, Birthday, Diwali, Holi, Raksha Bandhan, Valentine’s Day, etc.)  
- **Revenue by Month** – Seasonal demand trends across January–December  
- **Revenue by Weekday** – Order patterns across the week (Tuesday peak, midweek dip)  
- **Revenue by Category** – Top-selling product categories (Colors, Soft Toys, Sweets, etc.)  
- **Top 5 Revenue by Products** – e.g., Magnam Set, Dolores Gift, Harum Pack, Deserunt Box, Nostrum Box  
- **Top 10 Cities by Orders** – e.g., Bhatpara, Bidhannagar, Bilaspur, Dhanbad, Imphal, etc.  
- **Revenue by Products (Monthly Stacked Chart)** – Seasonality of top-selling items  

---

## Dataset Details  

The data used in this dashboard comes from `FNP_Sales_Analysis.xlsx`.  

### Sheets Overview  
- **customers** → Customer profiles (ID, Name, City, Gender, Contact, Address)  
- **orders** → Order transactions (Order ID, Product ID, Quantity, Occasion, Order/Delivery details, Revenue, etc.)  
- **products** → Product catalog (Product ID, Name, Category, Price, Occasion, Description)  
- **Dashboard** → Pre-built pivot tables & charts powering the visuals  

### Sample Fields in Orders Table  
- `Order_ID`  
- `Customer_ID`  
- `Product_ID`  
- `Quantity`  
- `Order_Date`, `Delivery_Date`  
- `Occasion`  
- `diff_order_delivery` (Delivery duration in days)  
- `Revenue`  
- `Day name of ordered date`  

---

## Insights  

- **Peak Sales Months**: March, August, and September show the highest sales activity.  
- **Weekday Trends**: Tuesday drives the most revenue, while Wednesday & Thursday dip.  
- **Category Leaders**: Colors (₹10L), Soft Toys & Sweets (~₹7L each) dominate revenue.  
- **Top Products**: *Magnam Set* (₹1.2L) leads overall revenue, followed by *Dolores Gift* and *Harum Pack*.  
- **City Contribution**: Smaller cities like Imphal, Haridwar, and Dibrugarh contribute significantly to orders.  

---
