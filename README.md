# generative_ai_data_science_lab_2026
# Generative AI for Data Science Lab

This lab uses three Jupyter notebooks to show how refining an AI prompt can improve a data science solution. Each notebook documents the initial prompt, the generated approach, the follow up prompts, and the checks used to validate the final result.

## Lab scenarios

| Scenario | Notebook | What it covers |
| --- | --- | --- |
| 1. Retail inventory analysis | [Retail_Inventory_Analysis.ipynb](Retail_Inventory_Analysis.ipynb) | Estimates inventory turnover using ending stock, flags slow sellers and stockout risks, and compares days of stock cover with supplier lead time. |
| 2. Website analytics debugging | [Website_Analytics_Debugging.ipynb](Website_Analytics_Debugging.ipynb) | Calculates bounce rate, average session duration, and pages per session. It checks for invalid inputs and compares engagement across device types. |
| 3. Customer segmentation with SQL | [Customer_Segmentation_SQL.ipynb](Customer_Segmentation_SQL.ipynb) | Uses SQLite to identify active customers, rank them by spending, and summarize their preferences. It tests tied spending and missing preferences and inspects the query plan. |

## How to run the notebooks

The notebooks use sample data defined in the code. They were run successfully in VS Code with Python 3.11.

1. Install the required packages in your Python environment.

   ```bash
   python -m pip install ipykernel pandas matplotlib
   ```

2. Open a notebook in VS Code or Jupyter and select that Python environment as the kernel.
3. Choose **Run All** to reproduce the results.

## What I learned

The prompts improved when I spelled out what each calculation should measure and how it should handle edge cases. In the website analytics notebook, defining a bounce at the session level clarified how to handle visits recorded across multiple rows. In the SQL notebook, testing two customers with the same spending showed why the ranking rule matters. Small examples with expected results made it easier to check whether the generated code followed those rules.
