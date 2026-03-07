# LangChain Framework 🦜

> Framework para construir aplicaciones con LLMs.

---

## Chain Básico

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

llm = ChatOpenAI(model="gpt-4o", temperature=0)
prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a {role} expert."),
    ("human", "{question}"),
])

chain = prompt | llm | StrOutputParser()
response = chain.invoke({"role": "Python", "question": "Explain decorators"})
```

---

## RAG Chain

```python
from langchain_community.vectorstores import Chroma
from langchain_openai import OpenAIEmbeddings
from langchain.chains import create_retrieval_chain
from langchain.chains.combine_documents import create_stuff_documents_chain

vectorstore = Chroma(embedding_function=OpenAIEmbeddings())
retriever = vectorstore.as_retriever(search_kwargs={"k": 5})

qa_chain = create_retrieval_chain(retriever, create_stuff_documents_chain(llm, prompt))
result = qa_chain.invoke({"input": "What is our refund policy?"})
```

---

## Tools & Agents

```python
from langchain.agents import create_tool_calling_agent, AgentExecutor
from langchain.tools import tool

@tool
def search_database(query: str) -> str:
    """Search the product database."""
    return db.search(query)

agent = create_tool_calling_agent(llm, [search_database], prompt)
executor = AgentExecutor(agent=agent, tools=[search_database])
result = executor.invoke({"input": "Find cheapest laptop"})
```

---

## Conceptos Relacionados

- [[LLM Fundamentals]] - LLMs
- [[RAG Architecture]] - RAG
- [[ML Model Serving]] - Serving

---

*"LangChain: composable AI applications."*
