# RAG
## 1、RAG流程
两个部分：
1. 准备部分(提问前）
    1.1 分片 + 1.2 索引
2. 回答部分(提问后)
    1.3 召回 + 1.4 重排 + 1.5 生成

### 1.1、分片
不同的文本切分策略
1. 固定大小块
   按照预设的字符数或Token数直接切分，比如每500个Token一块，完全不管句子或段落边界在哪
` from langchain.text_splitter import RecursiveCharacterTextSplitter  

splitter = RecursiveCharacterTextSplitter(  
    chunk_size=500,  
    chunk_overlap=50  
)  

 chunks = splitter.split_text(long_text)`
   【优点】
        1、速度快、行为可预测，对大规模、结构混乱的数据集很实用
   【缺点】
        2、语义被切散，Embedded的语义表达能力下降
   
    在实践中一般会在相邻分块之间设置一定的重叠来缓解。切分文本时，连续的分块之间通常会加入一小段重叠区域来维持上下文的连贯。所谓重叠，就是前一个分块的尾部几句话，在下一个分块的开头再出现一次，这么做是为了防止跨越分块边界的关键信息丢失。没有重叠的话，检索器可能只拿到部分内容LLM 因此漏掉了关键上下文，给出残缺甚至误导性的回答。重叠量一般控制在分块长度的 10% 到 20%，在冗余和效率之间找一个平衡点。固定大小分块适合的场景包括日志文件、邮件、代码仓库，以及结构参差不齐的大型语料库
<img width="640" height="360" alt="86974ab082064bb6ad5a5b02afe3fe83" src="https://github.com/user-attachments/assets/f1f0fdae-2326-451c-905a-dd713b0375d6" />



### 1.2、索引
### 1.3、召回
### 1.4、重排
### 1.5、生成
