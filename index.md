
# Savidi Avram

Data Science Portfolio 

[https://github.com/GX17-SA/data-science-portfolio](https://github.com/GX17-SA/data-science-portfolio)

## About me

Master’s student in Data Science, focusing on marketing analytics. I like turning transaction data into charts that a decision maker can read in a minute. 

## Technical skills

- Python: pandas, NumPy, SciPy
- Visualization: Plotly, interactive dashboards with Dash
- Jupyter notebooks, Git and GitHub
- Data cleaning and exploratory data analysis
- GitHub and project documentation

## Project showcase

### The impact of discounts on e-commerce sales

**Research question.** Does the discount percentage significantly affect the total sales volume and profit margins of different product categories in an online store located in the United States?

![Profit margin by discount band](images/02_bar_profit_margin_by_band.png)

**What the chart shows.** Profit margin falls steadily as discounts grow. Furniture turns unprofitable above 20% discount and Technology above 30%; Office Supplies has no order lines between 20% and 50%, and its losses start above 50%. Units sold per order line do not rise with the discount. Order lines above 20% are 14% of all lines but lose $135K, while the rest earn $422K. **Limitation:** this is observational sample data, so it shows association, not cause, and part of the margin drop at deep discounts is arithmetic.

- Project repository: [data-science-project](https://github.com/GX17-SA/data-science-project)
- Tools: Python, pandas, SciPy, Plotly, Dash
- **Status:** Completed
  
## Project 2: US Domestic Flight Delay Drivers (team project, CISC7204)

**Question:** Where do flight delay minutes come from, and are they spread evenly across flights?

![Lorenz curve of positive arrival-delay minutes, 61.7 million US domestic flights](images/04_lorenz_delay_concentration.png)

**What the chart shows:** Flights are sorted from worst to best along the x-axis, and the curve shows how many delay minutes they add up to. If delay were spread evenly, the curve would follow the dotted diagonal. Instead, the worst 1% of flights carry 25.0% of all positive delay minutes and the worst 5% carry 58.3% (Gini 0.876). The mean delay is +13.3 minutes, but the median flight arrives 6.0 minutes early, so the average hides a small group of very bad days.

**Other findings from the project:**
- Of the delay minutes that carriers attribute to a cause, 73.3% are internal (carrier delay plus late aircraft) and 26.7% are system causes (weather, air traffic control, security). The largest single cause is the previous flight arriving late (38.8%), not weather.
- Airports fall into four groups that stay stable when the data is resampled.
- Whether a flight will be seriously late can be ranked only weakly (AUC 0.69), and the result does not improve on later years.

**Limitation:** The data is administrative and the cause of each delay is reported by the airline itself, so the findings describe how delay is reported, not what caused it. Cause shares also cover only flights that arrived 15+ minutes late (about 19% of all flights).

**My role:** A team of six; I was responsible for acceptance. I wrote the checklist that defined when each deliverable counted as done, kept the milestone register and the feedback log, and prepared for the live delivery of the deck. The pipeline and models were built by other team members.

**Data:** US Bureau of Transportation Statistics, Reporting Carrier On-Time Performance (public).

**Repository:** [https://github.com/Macau-litianhao/CISC7204-MC663312-2026GitHub/tree/bc4a57a9312cd03d47f69cf5a906baff62f8fd14/cisc7204-SemesterProject-2026-MC663312]

**Status:** Completed (course submission). 
