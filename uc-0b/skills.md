# skills.md — UC-0B Summary That Changes Meaning

skills:
  - name: retrieve_policy
    description: Loads a .txt policy file and returns its content structured as numbered sections.
    input: A string representing the file path to the policy document (e.g., `policy_hr_leave.txt`).
    output: A list of dictionaries or structured objects, each containing the clause number and the original clause text.
    error_handling: Raise an error if the file cannot be found or read. If the document has no numbered sections, return the raw text under a single "General" section.

  - name: summarize_policy
    description: Takes structured sections and produces a compliant summary with clause references.
    input: The structured sections returned by `retrieve_policy`.
    output: A string containing the final summary text, with references to the original clause numbers.
    error_handling: Ensure no clauses are dropped; if input is malformed, return an error explaining which clauses failed to parse.
