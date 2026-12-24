
-- SWIGGY BUSINESS PERFORMANCE ANALYSIS --
-- SQL Portfolio Project --

-- 1. View all orders
SELECT *
FROM Orders;

-- 2. Total Revenue
SELECT SUM(OrderValue) AS Total_Revenue
FROM Orders;

-- 3. Total Orders
SELECT COUNT(DISTINCT OrderID) AS Total_Orders
FROM Orders;

-- 4. Revenue by City
SELECT City, SUM(OrderValue) AS Total_Revenue
FROM Orders
GROUP BY City
ORDER BY Total_Revenue DESC;

-- 5. Revenue by Payment Method
SELECT PaymentMethod, SUM(OrderValue) AS Total_Revenue
FROM Orders
GROUP BY PaymentMethod
ORDER BY Total_Revenue DESC;

-- 6. Total Profit
SELECT SUM(ItemProfit) AS Total_Profit
FROM OrderItems;

-- 7. Best-Selling Products
SELECT
    ProductID,
    SUM(Quantity) AS Total_Quantity
FROM OrderItems
GROUP BY ProductID
ORDER BY Total_Quantity DESC;

-- 8. Product Category Revenue
SELECT
    P.Category,
    SUM(OI.NetSales) AS Category_Revenue
FROM OrderItems OI
JOIN Products P
    ON OI.ProductID = P.ProductID
GROUP BY P.Category
ORDER BY Category_Revenue DESC;

-- 9. Customer Count by Segment
SELECT
    CustomerSegment,
    COUNT(DISTINCT CustomerID) AS Total_Customers
FROM Customers
GROUP BY CustomerSegment;

-- 10. Top 10 Customers by Revenue
SELECT
    O.CustomerID,
    SUM(O.OrderValue) AS Customer_Revenue
FROM Orders O
GROUP BY O.CustomerID
ORDER BY Customer_Revenue DESC
LIMIT 10;

-- 11. Store Performance
SELECT
    StoreID,
    SUM(OrderValue) AS Store_Revenue
FROM Orders
GROUP BY StoreID
ORDER BY Store_Revenue DESC;

-- 12. Return Analysis
SELECT
    ReturnReason,
    COUNT(ReturnID) AS Total_Returns,
    SUM(RefundAmount) AS Total_Refund
FROM Returns
GROUP BY ReturnReason
ORDER BY Total_Refund DESC;
