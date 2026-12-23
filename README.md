# 公众评论中的讨论主题与情绪

一批中文评论在讨论什么？不同主题下的情绪分布是否相同？这个项目用 **Jieba 分词、LDA 主题模型和 SnowNLP 情感评分**，把原始 JSON 转换为主题权重、分组文本和情绪分布图。

[主题建模](main.py) · [分主题情感分析](sentiment_class.py) · [文本处理函数](utils.py) · [English guide](#english-guide) · [项目介绍](https://chengshu228.github.io/projects/nlp/) · [Project overview](https://chengshu228.github.io/en/projects/nlp/)

*Chinese public-comment analysis with topic modeling and sentiment scoring. The repository contains the analysis scripts. The original posts are excluded.*

## 从原始评论到分析结果

| 处理阶段 | 脚本 | 输入与输出 |
| --- | --- | --- |
| 合并记录 | [merge.py](merge.py) | 遍历 `豆瓣小组/` 下的子目录，将从 `0.json` 起连续编号的记录写入 `data/merge.json` |
| 提取评论 | [comments.py](comments.py) | 逐行读取 JSON 中的 `comments` 字段，统一部分大小写，写入 `data/comments.txt` |
| 比较主题数 | [main.py](main.py) | 分词、去停用词，比较 2、3、4 个主题的困惑度，保存模型和可视化 |
| 分组分析 | [sentiment_class.py](sentiment_class.py) | 对 `data/result_class1.txt` 至 `result_class4.txt` 分别评分、绘图 |
| 全量分析 | [sentiment_all.py](sentiment_all.py) | 单独读取 `data/source.txt`，需自行准备这个输入文件 |

## 如何读结果

[主程序](main.py)将各组困惑度写入 `result_topic_list.txt`，随后固定加载四主题模型。更换语料时，应结合主题词和代表性评论重新选择主题数，并同步调整分组脚本。情感分数反映模型对文字倾向的判断，解释反讽、转述时需要回看原文。

## 复现实验前

- 准备有使用权限的 UTF-8 样本，每行一条 JSON 记录，例如 `{"comments":"地铁开通后，通勤时间缩短了。"}`。提取脚本直接拼接字段，分词前应核对换行与文档边界。
- 建立 `data/`、`model/`、`figure/`，补齐停用词表和词云背景图。脚本使用 Windows 路径与本地中文字体。
- 依赖包括 scikit-learn、Jieba、SnowNLP、WordCloud 和 pyLDAvis。原代码引用 `pyLDAvis.sklearn`，安装时需核对接口兼容性。

## English guide

Use a small authorized or synthetic sample to check document boundaries before fitting a model. For example, create a UTF-8 `data/merge.json` with these two lines in a working copy.

```jsonl
{"comments":"新车站让上班方便了。\n"}
{"comments":"晚高峰的换乘通道太挤了。\n"}
```

[comments.py](comments.py) writes each field directly, so the escaped line breaks keep the two comments separate. Adjust the Windows paths on other platforms and verify that `data/comments.txt` has two lines. This fixture tests extraction only.

For topic modeling, prepare the stopword list, mask image and output folders, then inspect [main.py](main.py). It evaluates two to four topics and subsequently loads a four-topic model. Review representative comments before interpreting [sentiment by topic](sentiment_class.py). The repository excludes the original posts.
