# Telecom Churn Analysis

Churn means a customer stops using the service. This project uses historical telecom data to identify customers at higher risk of leaving and proposes a pilot to test whether a support callback helps them stay.

## Files

- [Notebook](file.ipynb) walks through the data and compares two prediction models.
- [Proposal slides](AI_made_this.pdf) explain the findings and the pilot.
- [References](References.txt) lists the sources.

## Run the notebook

1. Put your course copies of `Client.csv` and `Record.csv` in a folder named `telecom` next to the notebook.
2. Open a terminal in the project folder and run these commands.

   ```bash
   python -m pip install notebook numpy pandas matplotlib scipy scikit-learn statsmodels
   jupyter notebook file.ipynb
   ```

3. Run all cells in order.
