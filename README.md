# Searchable Private Notes, ie. Month-end incidents

Instead of searching privave notes/logs/text documents by exact wording, sometimes we want to prompt for an answer. We don't want to send the documents to AI because of credential reasons. 
This is where it can help.

This notebook indexes Markdown files under `notes/`, retrieves the matching journal entry (JE) excerpt for a question, and generates a local response using cached `GPT-2` weights. All embeddings (`all-MiniLM-L6-v2`), vector storage (`chroma/`), and text generation run completely offline on your machine with no external API calls.

Run the cells from top to bottom whenever you add or edit Markdown notes.

input prompt in the last cell:
_ = answer_question("Why was there a problem about logistics?")

a prompted answer will be generate, along with the original log (ranked by match, high to low):
<img width="1167" height="950" alt="image" src="https://github.com/user-attachments/assets/46981193-7783-4707-8e06-0e0c57240181" />
