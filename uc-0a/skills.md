# skills.md — UC-0A Complaint Classifier

skills:
  - name: classify_complaint
    description: Classifies a single citizen complaint row into an official category and priority level.
    input: A single complaint row dictionary containing at least the `complaint_id` and `description` fields.
    output: A dictionary containing `complaint_id`, `category`, `priority`, `reason`, and `flag` fields.
    error_handling: If the input is missing the `description` or if the description is genuinely ambiguous, set `category` to 'Other' and `flag` to 'NEEDS_REVIEW'. Do not crash on unexpected inputs.

  - name: batch_classify
    description: Reads a CSV file of complaints, applies `classify_complaint` to each row, and writes the results to an output CSV.
    input: Two strings representing file paths: `input_path` (the CSV to read) and `output_path` (the CSV to write).
    output: Writes a CSV file containing the classifications with columns `complaint_id`, `category`, `priority`, `reason`, and `flag`.
    error_handling: Must flag nulls or missing fields, must not crash on bad rows, and must produce an output CSV even if some individual row classifications fail.
