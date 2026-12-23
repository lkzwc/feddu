---
sidebar: false
date: 2026-12-23
---
# RAG 
>检索增强生成RAG（Retrieval-Augmented Generation）

## 向量
就是把一段文字用一串数字表示出来，让计算机可以比较语义上的相似度。核心是语义越接近的句子，它们的向量在数学空间里离得越近。
负责把文字转成向量的模型，叫 Embedding 模型；存储这些向量并支持快速相似度搜索的数据库，叫向量数据库，比如 Milvus、Chroma、Qdrant 等。

举几个例子感受一下：

文本	向量（简化示意）
我喜欢吃鱼	[0.21, 0.85, 0.13, ...]
我爱吃海鲜	[0.23, 0.82, 0.15, ...]
今天天气真好	[0.88, 0.12, 0.41, ...]

使用流程：
* 将问题转化为向量
* 去向量库中查找最接近语义的文档块
* 将整个文档块交给模型
* 模型给出结论

## 语义分块
一般我们通用的语义分块大概是500词左右，但是如果刚好我们分块就在整个语义的上下文中，这样就会导致上下文丢失
解决思路就是，计算相邻句子的 embedding 相似度，选择相似度最低的位置作为切点，说明话题变了，就在这里切一刀，

## 层级索引（Parent-Child Retrieval）
在分块中，始终会有一些问题，比如分块小的时候会造成上下文丢失，分块大的时候，会造成干扰上下文，那有没有更好的方式呢，就是层级索引
我们可以将层级索引简单理解为一个目录，按照层级匹配，检索用小章节命中，然后返回它的大章节给LLM
注意：我们在建立向量的时候只用小的章节 向量索引的膨胀倍数约等于父块与子块的尺寸比（常见 2~4 倍）

```
# 1. 离线阶段：文档先切大块，再在大块内切小块
for each document:
    parent_chunks = split_into_sections(document)
    for each parent in parent_chunks:
        child_chunks = split_into_paragraphs(parent)
        # 只对小块建向量索引，但保留它属于哪个大块
        for each child in child_chunks:
            index.insert(embed(child), child, parent_id=parent.id)
            
# 2. 在线阶段：用小块做精确匹配
matched_children = index.search(embed(query), k=5)
# 3. 但返回的是小块所属的大块，保证上下文完整
parent_ids = unique([child.parent_id for child in matched_children])
context = [get_parent_chunk(pid) for pid in parent_ids]
# 4. 把大块作为上下文交给大模型
answer = LLM.generate(context + query)
```

## Hybrid Search 混合检索
> 向量搜索负责语义理解，BM25 负责精确匹配，通过 RRF（Reciprocal Rank Fusion 倒数排序融合）算法，把两边的结果合并成一个排序。

## Agentic RAG
> 主要借用Agent的能力 让Agent自主决策要去怎么做，比如开始去检查向量，搜索web，如果信息数据够用，则返回，如果不够用继续深度检索，换关键字等等适用于多步推理或动态源选择场景

## GraphRAG
> 图谱检索举个例子，假设文档库里有两段话。

文档 A 写着 “张三是 AI 部门的负责人”
文档 B 写着 “AI 部门属于技术中心”
用户问：“张三属于哪个中心？”
传统向量检索大概率只能搜到文档 A，但要回答这个问题，必须把 A 和 B 连起来推理：张三 → AI 部门 → 技术中心。

具体方式如下：
* 用 LLM 逐篇读文档，抽取里面的实体（人、部门、产品等）和关系，构建成一张图谱
* 用 Leiden 算法对图谱做社区划分，把关联紧密的实体聚成一团，然后让 LLM 为每个社区生成一段摘要
* 提问时先定位到相关实体，沿着关系拿到子图


## Corrective RAG（CRAG）
不管我们怎么优化检索，总会有搜不到或者搜歪了的情况，这时候大模型如果还硬着头皮拿这些内容去回答，那就避免不了一本正经地胡说八道。

而 CRAG 就是 把搜到的资料过滤一遍 来解决这个问题的。

具体做法就是在检索和生成之间插一个质检员，逐个审查检索到的文档是否和问题相关，然后根据审查结果走不同的分支。

* 打分高的，说明资料靠谱，直接喂给大模型生成答案
* 打分低的，说明内部知识库里压根没找着相关内容，干脆回退到 Web 搜索兜底
* 打分模糊的，就两边的结果合一起送进去
```
# 1. 先跑一遍常规检索
docs = retriever.search(query, k=5)

# 2. 逐个让 LLM 判断文档是否和问题相关
relevant_docs = []
for each doc in docs:
    score = LLM.judge("这段内容和问题相关吗？", query, doc)
    if score > threshold:
        relevant_docs.append(doc)

# 3. 根据审查结果走不同分支
if len(relevant_docs) > 0:
    answer = LLM.generate(relevant_docs + query)
else:
    new_query = LLM.rewrite(query)
    web_results = web_search(new_query)
    answer = LLM.generate(web_results + query)

```
