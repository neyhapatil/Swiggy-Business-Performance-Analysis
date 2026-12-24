##### &#x20;                        Swiggy Dataset – Data Cleaning Report



***1. Project Overview***

The Swiggy dataset was prepared for business performance and customer analytics using Power BI.



***2. Dataset Tables***

The project uses six main tables:

\- Orders

\- OrderItems

\- Customers

\- Stores

\- Products

\- Returns



***3. Data Preparation***

The following preparation steps were performed using Power Query:



\- Imported the required Excel tables into Power BI.

\- Reviewed the columns and data types.

\- Changed date columns to Date format where required.

\- Changed numerical columns to appropriate whole number or decimal formats.

\- Set ID columns to Text format.

\- Prepared tables for data modelling and analysis.



***4. Data Modelling***

The tables were connected using their relevant identifiers to support analysis across orders, products, customers, stores and returns.



***5. Data Quality Considerations***

\- Checked the data structure and column types.

\- Considered duplicate identifiers and missing values during preparation.

\- Preserved order-line records separately from order-level records.

\- Avoided removing repeated OrderID values from OrderItems because an order can contain multiple products.



***6. Important Data Limitation***

The Order Status demo values (Delivered, Cancelled and Pending) were simulated for dashboard practice. They are not verified operational Swiggy records.



***7. Tools Used***

\- Microsoft Excel

\- Power BI

\- Power Query

\- DAX



***8. Conclusion***

The prepared dataset was used to develop a multi-page Power BI dashboard covering sales, product performance, customer and store analysis, and executive insights.

