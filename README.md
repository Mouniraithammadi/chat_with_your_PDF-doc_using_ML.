# Document Q&A with Pinecone

The current entry point reads extracted text from `data.txt`, groups sentences into passages and uses a vector index to retrieve context for answers.

## Example question

Use a short fictional handbook containing “The library opens at nine” and ask “When does the library open?” Check both the retrieved passage and the generated answer.

## Setup notes

The entry point expects `config.yaml`, `data.txt` and the `en_core_web_lg` spaCy model. Use your own local configuration and only index documents approved for external processing.
