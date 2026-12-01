From Treatment Diary of Frozen Shoulder to Knowledge Graph: LLM-Based Information Extraction

Leye Zhang1，Shijiao Tang1，Hongjun Zhang2

（1. Nanjing Audit University Jinshen College, Nanjing, 210023, China;

2. Wanshi Antecedence Digital Intelligence Traffic Technology Co., Ltd, Nanjing, 210016, China）

Abstract：Taking a ten-year treatment diary of frozen shoulder written by the third author as the data source, this paper uses a large language model(LLM) to perform information extraction and construct a frozen shoulder knowledge graph. Each extracted record takes a fixed four-field form (thing, disease, effect, record), in which “thing” denotes drugs, foods, behaviors and other factors acting on the disease, “disease” is confined to frozen shoulder and triceps brachii soreness, and “effect” is confined to effective, ineffective and aggravating; each record quotes the corresponding original sentence verbatim so that it can be traced back manually. The 4232-character diary is split at paragraph boundaries into 6 chunks, each of which is sent to the cloud-based Doubao LLM to output a JSON array; the whole extraction takes 43 s and yields 127 records. The records are then written into the Neo4j graph database with MERGE statements, forming a knowledge graph of 103 nodes and 127 relationships. The results show that a colloquial treatment diary can be converted, through information extraction with a general-purpose LLM, into a visualizable and queryable knowledge graph.

Keywords: knowledge graph; large language model; information extraction; frozen shoulder; treatment diary

从肩周炎治疗日记到知识图谱
——基于LLM信息抽取

张乐业1，唐仕蛟1，张洪俊2

（1. 南京审计大学金审学院，南京210023；

2. 万世先行数智交通科技有限公司，南京210016）
3. 
摘要：以作者历时十载的肩周炎治疗日记为数据源，用大语言模型做信息抽取，构建肩周炎知识图谱。每条抽取记录按固定格式输出（药物，疾病，效果，原文摘录）。药物包含食物、行为等，疾病限定为肩周炎与肱三头肌酸痛，效果限定为有效、无效、加重，每条记录逐字摘录对应原文以便人工溯源。日记全文4232 字，按段落边界切为 6 片，逐片调用云端豆包大模型输出 JSON 数组，耗时 43 s得到 127 条抽取记录。记录用 MERGE 语句写入 Neo4j图数据库，形成含 103 个节点、127 条关系的知识图谱。结果表明，口语化的治疗日记，可以用通用大模型做信息抽取，转化为可视化的知识图谱。

关键词：知识图谱；大语言模型；信息抽取；肩周炎；治疗日记 

