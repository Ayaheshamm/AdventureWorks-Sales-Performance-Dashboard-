# AdventureWorks Sales Performance Dashboard 📈

An interactive three-page Power BI dashboard providing deep-dive analytics into the global sales performance of AdventureWorks, utilizing DirectQuery mode for real-time data connectivity.

## 📊 Project Insights
* **Financial Scale**: Tracked **$109.85M** in total sales and **$905.45** average order value.
* **Global Footprint**: Identified the **Southwest ($24.18M)** as the leading sales territory.
* **Product Hierarchy**: Conducted decomposition analysis identifying **Bikes** as the core revenue-generating category.
* **Order Volume**: Successfully managed and visualized data for **121K total orders**.
* **Inventory Throughput**: Monitored the movement of **275K total units** across all regions.

## 🛠️ Technical Features
* **DirectQuery Mode**: Established a live connection to the AdventureWorks SQL database to ensure real-time reporting capabilities.
* **Advanced Data Modeling**: 
    * Integrated relational tables including Products, SalesPersons, Territories, and Fact Order Details.
    * Developed a custom **Dates table** using DAX for time-intelligence analysis.
* **DAX Engineering**: Authored complex measures for `Sales Growth %`, `Total Due`, `Tax`, and `Freight` calculations.
* **Interactive UI/UX**:
    * **Multi-Page Navigation**: Structured into Overview, Analysis, and Drill-through pages.
    * **Advanced Visuals**: Implemented **Decomposition Trees** for root-cause analysis and **Correlation Charts** for Sales vs. Tax.
    * **AI Integration**: Incorporated a **Q&A visual** for natural language data querying.

## 📂 Repository Structure
* `AdventureWorks_Sales.pbix`: The final Power BI report file.
* `Screenshots/`: High-resolution previews of the Overview, Analysis, and Drill-through pages.

## 🚀 How to Use
1. Ensure access to the **AdventureWorks2022** SQL database.
2. Open the `.pbix` file using Power BI Desktop.
3. Update the data source settings to point to your local SQL instance.
4. Use the navigation buttons to explore the different analytical views.
