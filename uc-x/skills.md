# skills.md — UC-X Ask My Documents

skills:
  - name: retrieve_documents
    description: Loads all policy files and indexes them by document name and section number for precise retrieval.
    input: A list of strings representing the file paths to the policy documents.
    output: An indexed knowledge base mapping document names and section numbers to their exact text content.
    error_handling: Raise an error if any document fails to load or cannot be parsed into numbered sections.

  - name: answer_question
    description: Searches the indexed documents to return a single-source answer with citations or the strict refusal template.
    input: A user question string and the indexed knowledge base.
    output: A string containing the single-source answer with citations (`[Document Name, Section Number]`), or the exact refusal template.
    error_handling: If a question spans multiple documents or cannot be comprehensively answered by one source, immediately return the refusal template.
