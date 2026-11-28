# Power-BI-Assignment-2
Power BI &amp; DAX### Question 1: Clustered Column Chart

**Steps:**
1. Open Power BI Desktop.
2. Click on **Home → Get Data → Excel**.
3. Select the `Amazingcart.xlsx` file.
4. Select the required table and click **Load**.
5. Choose the **Clustered Column Chart** visual.
6. Drag `Country` into the X-axis.
7. Drag `Order ID` into the Y-axis.
8. Change the aggregation of Order ID to **Count**.

**Result:** Created a Clustered Column Chart showing the number of orders by country.


### Question 2: Line Chart

**Steps:**
1. Load the `Customer_Data.xlsx` file into Power BI.
2. Select the **Line Chart** visual.
3. Drag `Order Date` into the X-axis.
4. Drag `Order ID` into the Y-axis.
5. Change the aggregation to **Count**.
6. Select Date instead of Date Hierarchy.

**Result:** Created a Line Chart showing the number of orders by 

### Question 3: Pie Chart

**Steps:**
1. Load the `Employee_Layoffs.xlsx` file into Power BI.
2. Select the **Pie Chart** visual.
3. Drag `Location` into the Legend field.
4. Drag the Layoffs numerical column into Values.
5. Set the aggregation to **Sum**.

**Result:** Created a Pie Chart showing the distribution of layoffs by location.


### Question 4: Create a Calculated Column

**Steps:**
1. Select the `Customer Data` table.
2. Go to the **Table Tools / Modeling** tab.
3. Click on **New Column**.
4. Enter the following DAX formula:

```dax
New Total Price = 'Customer Data'[Quantity] * 'Customer Data'[Price]
```

5. Press **Enter**.
6. Verify the newly created column.

**Result:** Created a new calculated column using Quantity × Price.
