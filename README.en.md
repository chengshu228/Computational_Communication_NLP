[简体中文](https://github.com/chengshu228/Computational_Communication_NLP/blob/main/README.md)　|　[**English**](https://github.com/chengshu228/Computational_Communication_NLP/blob/main/README.en.md)

# Topics and sentiment in Chinese public comments

What do people discuss, and how does sentiment vary by topic? The scripts combine **Jieba tokenization, LDA topic modeling and SnowNLP sentiment scoring** to produce topic weights, grouped text and sentiment plots.

[Project overview](https://chengshu228.github.io/en/projects/nlp/) · [Topic model](main.py) · [Sentiment by topic](sentiment_class.py) · [Text utilities](utils.py)

## Follow a comment through the pipeline

| Step | Script | Input and output |
| --- | --- | --- |
| Merge | [merge.py](merge.py) | Reads consecutively numbered JSON files starting at `0.json` under each `豆瓣小组/` subfolder and writes `data/merge.json`. |
| Extract | [comments.py](comments.py) | Reads the `comments` field, normalizes selected terms and writes `data/comments.txt`. |
| Model | [main.py](main.py) | Tokenizes the text, removes stopwords, compares perplexity for two to four topics and saves models and visualizations. |
| Score groups | [sentiment_class.py](sentiment_class.py) | Reads `data/result_class1.txt` through `result_class4.txt` and plots sentiment by group. |
| Score the full corpus | [sentiment_all.py](sentiment_all.py) | Reads a separately prepared `data/source.txt`. |

## Read the results

The main script records perplexity in `result_topic_list.txt` and then loads a four-topic model. For a new corpus, inspect topic terms and representative comments before selecting the number of topics. Update the grouping script to match. Check the source text for sarcasm and quotations when interpreting the sentiment scores.

## Check extraction with two records

Use a small authorized or synthetic sample to check document boundaries before fitting a model. For example, create a UTF-8 `data/merge.json` with these two lines in a working copy.

```jsonl
{"comments":"新车站让上班方便了。\n"}
{"comments":"晚高峰的换乘通道太挤了。\n"}
```

[comments.py](comments.py) writes each field directly, so the escaped line breaks keep the two comments separate. Adjust the Windows paths on other platforms and verify that `data/comments.txt` has two lines. This fixture tests extraction only.

## Before modeling

The original posts are excluded. Use authorized UTF-8 data, create `data/`, `model/` and `figure/`, and supply a stopword list, a word-cloud mask and a Chinese font. Check Windows paths and compatibility with the original `pyLDAvis.sklearn` import. Other dependencies include scikit-learn, Jieba, SnowNLP and WordCloud.
