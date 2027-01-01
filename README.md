# ☕ Starbucks Coffee Analysis Dashboard (Power BI)

An interactive Power BI dashboard analyzing the nutritional and caffeine profile of **242 Starbucks beverages** across menu categories, designed with a clean, brand-aligned Starbucks aesthetic.

![Dashboard Preview](https://github.com/rajvardhanpatil190306-eng/Starbucks-Coffee-Analysis-/blob/main/assets/dashboard-preview.png)
> *Tip: Export or screenshot your finished Power BI report and save it as `assets/dashboard-preview.png` so it renders right here on GitHub!*

---

## 📊 Key Metrics & Visuals
* **KPI Cards:**
  * **Average Sugar (g)**
  * **Average Caffeine (mg)**
  * **Average Calories (kcal)**
  * **Total Beverages**
* **Visualizations:**
  * **Average Calories by Category** — Column chart comparing caloric averages across beverage categories.
  * **Beverage Category Distribution** — Donut chart showing menu share by category.
  * **Average Caffeine (mg) by Category** — Horizontal bar chart highlighting caffeine levels across categories.
  * **Interactive Category Slicer** — Filter all KPIs and charts dynamically by beverage category.

---

## 📁 Project Structure
* `Starbucks Coffee Analysis.pbip` — Power BI Project entry point (open this in Power BI Desktop).
* `Starbucks Coffee Analysis.Report/` — Report definition (PBIR JSON layout, visuals, and custom `StarbucksTheme.json`).
* `Starbucks Coffee Analysis.SemanticModel/` — Data model, relationships, and DAX measures.
* `Starbucks Coffee Analysis.pbix` — Standalone Power BI workbook.
* `starbucks.csv` — Source dataset (242 rows, 18 nutritional attributes including Calories, Sugar, Fat, Protein, and Caffeine).

---

## 🛠️ Tools & Skills Demonstrated
* **Power BI Desktop** (PBIP / PBIR project format)
* **DAX** (KPI aggregations & dynamic filtering)
* **Custom JSON Theme** (`StarbucksTheme.json` for consistent typography and brand colors)
* **Data Visualization & UI/UX Design** (16:9 grid alignment, decluttered axes, visual hierarchy)

---

## 🚀 How to View Locally
1. Clone this repository:
   ```bash
   git clone https://github.com/rajvardhanpatil190306-eng/Starbucks-Coffee-Analysis-.git
   ```
2. Open `Starbucks Coffee Analysis.pbip` (or `.pbix`) in **Power BI Desktop**.
