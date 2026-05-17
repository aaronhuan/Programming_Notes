> Machines can't read; only see numbers

## Foundations  of Text
*Tokenization*: Breaking text into smaller units called **tokens**
can be words, subwords, or characters.
i.e.
`"Tokenization is crucial for NLP"` ->
`['Tokenization', 'is', 'crucial', 'for', 'NLP', '.']`

---

*Stemming*: informal process of converting words to base forms using heuristic rules.
i.e.
`"University"` `"Universitie"` `"University's"`->
`univers` 
BUT limitation is that other words like *universe* can be mapped to `univers` despite no semantic relationships

*Lemmatization*: More formal way to find roots using vocab from a dictionary. 
i.e. `"bats"`-> `"bat"` , `are`-> `be`

---

*stop words*: common words that don't carry or carry little semantic meaning
i.e. "the", "is", "and", "in"

open removed to improve processing efficiency and model accuracy.

---

*one hot encoding*: technique to convert categorical data into binary format that ml models can process.

i.e.
```
Fruit Price
Apple 5
Mango 10
Apple 15
Orange 20
```

after:
```
Fruit_Apple Fruit_Mango Fruit_Orange Price
     1           0            0         5
     0           1            0         10
     1           0            0         15
     0           0            1         20
```

--- 

*TF-IDF* (Term Frequency-Inverse Document Frequency): statistical method used to evaluate the important of a word in a document relative to a collection of documents, combining term frequency and inverse document frequency.

TF (Term Frequency)- how often a word appears in document. 
num word appearance / total word in doc

IDF (Inverse Document Frequency)- how rare a word is across all documents in the corpus

nltk spaCy

## Meaningful math


## transformers 
all you need is attention


## industrial tools 
- Pytorch
- Hugging Face
- Vector db
- Langchain / LangGraph