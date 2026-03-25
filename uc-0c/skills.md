# skills.md — UC-0C Number That Looks Right

skills:
  - name: load_dataset
    description: Reads the CSV dataset, validates columns, and reports missing data prior to any computation.
    input: A string representing the file path to the CSV budget data.
    output: A dataset object (e.g., a list of dictionaries or a DataFrame) and a summary string reporting the null count and specific rows containing null `actual_spend` values.
    error_handling: Raise an error if required columns (`period`, `ward`, `category`, `budgeted_amount`, `actual_spend`, `notes`) are missing.

  - name: compute_growth
    description: Computes the specified growth type on a per-ward, per-category basis and shows the formula used.
    input: The dataset object, the target `ward`, the target `category`, and the `growth_type`.
    output: A per-period table (e.g., a dictionary or list of rows) showing the computed growth and the formula used for each period.
    error_handling: If `growth_type` is undefined, raise an error asking for clarification. If a row has a null `actual_spend`, output the `notes` explicitly instead of a computed number.
