##### &#x20;                           Swiggy Power BI – DAX Measures



###### ***1. Sales and Revenue Measures***



\### Total Revenue

```DAX

Total Revenue = SUM(Orders\[OrderValue])

```



\### Total Sales

```DAX

Total Sales = SUM(Orders\[NetItemSales])

```



\### Total Profit

```DAX

Total Profit = SUM(OrderItems\[ItemProfit])

```



\### Total Orders

```DAX

Total Orders = DISTINCTCOUNT(Orders\[OrderID])

```



\### Total Quantity

```DAX

Total Quantity = SUM(OrderItems\[Quantity])

```



\### Average Order Value

```DAX

Average Order Value = DIVIDE(\[Total Revenue], \[Total Orders], 0)

```



\### Profit Margin

```DAX

Profit Margin = DIVIDE(\[Total Profit], \[Total Sales], 0)

```



###### ***2. Product Measures***



\### Total Products

```DAX

Total Products = DISTINCTCOUNT(Products\[ProductID])

```



\### Total Product Revenue

```DAX

Total Product Revenue = SUM(OrderItems\[NetSales])

```



###### ***3. Customer Measures***



\### Total Customers

```DAX

Total Customers = DISTINCTCOUNT(Customers\[CustomerID])

```

###### 

###### ***4. Store Measures***



\### Total Stores

```DAX

Total Stores = DISTINCTCOUNT(Stores\[StoreID])

```



\### Average Store Rating

```DAX

Average Store Rating = AVERAGE(Stores\[StoreRating])

```



###### ***5. Returns Measures***



\###Total Returns

```DAX

Total Returns = DISTINCTCOUNT(Returns\[ReturnID])

```



###### ***6. Formatting***

\- Revenue, Sales and Profit: Currency

\- Average Order Value: Currency

\- Profit Margin: Percentage with 2 decimal places

\- Orders, Quantity, Products, Customers and Stores: Whole Number

\- Average Store Rating: Decimal Number

###### 

###### ***7. Purpose***

These DAX measures were created to calculate business KPIs and support interactive analysis across the four Power BI dashboard pages.

