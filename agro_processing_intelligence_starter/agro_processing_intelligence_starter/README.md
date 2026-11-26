# Agro-Processing Production & Quality Intelligence System

## Project status
Starter dataset and project design. This is a **simulated portfolio case study**. It does not represent actual operating records or verified factory results.

## Business scenario
A fictional tomato-processing business wants to monitor production yield, waste, downtime, product quality, supplier performance, energy use and production costs.

## Dataset files
- `data/suppliers.csv`: supplier reference table.
- `data/production_batches.csv`: 300 simulated production batches.
- `data/quality_tests.csv`: simulated pH, soluble-solids (°Brix) and moisture checks.
- `data/inventory_transactions.csv`: illustrative inventory movements.

## Planned tools
Python (pandas, NumPy, Matplotlib), SQL, Excel and Power BI.

## Important analytical caution
The specification limits in `quality_tests.csv` are illustrative project assumptions, not regulatory or product-release standards. Do not use them to make real food-safety decisions. Microbiological safety testing and applicable Nigerian/industry standards would need qualified laboratory procedures and authoritative specifications.

## First analysis questions
1. What is the total raw tomato input and finished product output?
2. What is the overall process yield?
3. Which production line has the highest average downtime?
4. What proportion of quality tests are marked `Review`?
5. Which suppliers have the highest average waste rate in their associated batches?

## Suggested repository structure
```text
agro-processing-intelligence/
├── data/
├── notebooks/
├── sql/
├── reports/
├── dashboard/
├── README.md
└── requirements.txt
```
