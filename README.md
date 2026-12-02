# Simple NLP Chatbot

This is a small question-answering chatbot written in Python. It does not use any large language model. Instead it uses classic natural language processing: it cleans up what you type, compares it with a list of stored facts, and replies with the closest match. I made it to understand how retrieval-based chatbots work under the hood.

## The idea in plain words

The bot has a knowledge base, which is just a list of short sentences. When you ask something, it:

1. Cleans your question by lowercasing it, splitting it into words, removing common filler words like "the" and "is", and reducing each word to its base form (for example "databases" becomes "database").
2. Converts your question and every sentence in the knowledge base into numbers using TF-IDF, which gives more weight to words that are distinctive.
3. Measures how similar your question is to each stored sentence using cosine similarity.
4. Replies with the most similar sentence. If nothing is similar enough, it says it is not sure and asks you to rephrase.

It also has a few simple rules on top: it answers greetings like "hi" or "hello", and says goodbye when you type "bye" or "exit".

## What the bot knows

The built-in knowledge base covers two areas:

- A handful of NLP basics: tokenization, lemmatization, TF-IDF, cosine similarity, NLTK, spaCy and the types of chatbots.
- A glossary of around 150 programming and computer terms, from API and Array through to YAML and Zero-Day, each with a one-line definition.

You can swap in your own knowledge base too. Typing `/reload <file>` loads sentences from a text file, and `/exit` quits.

## Libraries used

- `nltk` for tokenizing, stopwords and lemmatization
- `scikit-learn` for TF-IDF and cosine similarity

```
pip install nltk scikit-learn
```

The first run downloads a few NLTK resources (punkt, wordnet, omw-1.4, stopwords). That happens automatically.

## How to run it

Open `Chatbot.ipynb` in Jupyter or Google Colab and run the cell. You will see a message that the chatbot is ready. Type a question such as:

- `What is an API?`
- `What is TF-IDF?`
- `Explain lemmatization`

Say `bye` or type `/exit` to finish.

## Limitations

- It can only repeat what is in its knowledge base. It cannot reason or put together a new answer.
- Questions worded very differently from the stored sentences may get the fallback reply.
- It has no memory of earlier messages in the conversation.

## Where it could go next

- Add a bigger knowledge base loaded from a file.
- Show the top two or three matches instead of only one.
- Add a simple web or chat window front end.

## Files

- `Chatbot.ipynb`: the full code and a sample session
