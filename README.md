# Document Q&A with Pinecone

The current entry point reads extracted text from `data.txt`, groups sentences into passages and uses a vector index to retrieve context for answers.

## Example question

Use a short fictional handbook containing “The library opens at nine” and ask “When does the library open?” Check both the retrieved passage and the generated answer.

## Setup notes

The entry point expects `config.yaml`, `data.txt` and the `en_core_web_lg` spaCy model. Use your own local configuration and only index documents approved for external processing.

## Trace an answer

[main.py](main.py) splits text on sentence boundaries and combines three segments at a time. The `start()` function writes passage vectors under sequential IDs. `support(q)` looks up a matching passage and passes its text to [chatGpt.py](chatGpt.py).

Keep the index and source document together. If you edit or reorder the document, rebuild the index so that an ID still points to the intended passage. The repository expects you to supply `data.txt` yourself.

---

**Topics** · [python](https://github.com/topics/python) · [document-question-answering](https://github.com/topics/document-question-answering) · [pinecone](https://github.com/topics/pinecone) · [spacy](https://github.com/topics/spacy) · [openai](https://github.com/topics/openai) · [semantic-search](https://github.com/topics/semantic-search)
