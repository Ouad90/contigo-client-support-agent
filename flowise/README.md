# Flowise chatflow

Place the exported chatflow here as `contigo-client-support-agent.json`.

## How to export

1. Open the chatflow in Flowise.
2. Click the settings icon (top right) and choose **Export Chatflow**.
3. Save the file in this folder.

## Before committing

The export lists credentials by name only, but check it anyway:

- Search the file for `apiKey`, `key`, `token` and `password`. No real values should appear.
- The Qdrant URL (`http://host.docker.internal:6333`) is a local address and is safe to publish.

## Running it yourself

1. Start Qdrant locally: `docker run -p 6333:6333 qdrant/qdrant`
2. Import the chatflow in Flowise (**Add New → Load Chatflow**).
3. Add your own Google Gemini credential to the chat model and embedding nodes.
4. Load the knowledge-base documents into the `contigo_knowledge_base` collection with a document store or an upsert flow.
5. Recreate the custom tool `loan_status_lookup` (Flowise **Tools** page) if it is not included in the export.
