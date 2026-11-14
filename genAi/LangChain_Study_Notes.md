# LangChain Study Notes
## Beginner-to-Advanced Revision Guide

**Sources used:** `campusX_notes.pdf`, `langchain.txt`, and `Notebook Codes (1).ipynb`, supplemented with current LangChain documentation research.

> **Version warning:** LangChain evolves quickly. These notes focus on modern Runnables/LCEL and current agent patterns. Older names such as `LLMChain`, `SequentialChain`, `ConversationBufferMemory`, and `RetrievalQA` appear in older tutorials; treat them as legacy concepts and verify migration guidance before using them in new projects.

## Contents
1. Introduction and purpose
2. Ecosystem and setup
3. Models and embeddings
4. Prompts and messages
5. Structured output and parsers
6. Runnables and LCEL
7. Chains and workflow patterns
8. Document loaders
9. Text splitting
10. Embeddings and vector stores
11. Retrievers
12. RAG
13. Conversation history and state
14. Tools and tool calling
15. Agents
16. Streaming, async, and batch
17. Callbacks, tracing, and evaluation
18. Production, security, and cost
19. Troubleshooting
20. End-to-end examples
21. Glossary and revision sheet
22. Interview questions

---

# 1. What is LangChain?

LangChain is an open-source framework for building applications powered by large language models (LLMs). It provides reusable interfaces and integrations to connect models with prompts, documents, vector stores, tools, APIs, and application logic.

A model alone can generate text. A practical application also needs input handling, prompt construction, retrieval, parsing, conversation state, tools, error handling, and monitoring. LangChain helps compose these parts.

### Simple analogy

Imagine a restaurant:
- **LLM:** chef that prepares the answer.
- **Prompt:** recipe and instructions.
- **Document loader:** brings ingredients from storage.
- **Text splitter:** portions ingredients into manageable pieces.
- **Embedding model:** represents meaning as numbers.
- **Vector store:** searchable pantry.
- **Retriever:** finds relevant ingredients.
- **Chain:** fixed recipe with steps in order.
- **Agent:** chef who chooses which tool or step is needed next.
- **State/history:** order history and context.

### What can you build?
- Conversational chatbots and knowledge assistants.
- Question answering over PDFs and company documents.
- Research and summarisation tools.
- Workflow automation.
- Natural-language interfaces to APIs and databases.
- Tool-using agents and recommendation applications.

### LangChain and related tools

| Tool | Main purpose |
|---|---|
| LangChain | Build LLM-powered workflows, integrations, and agents |
| LangGraph | Orchestrate stateful, multi-step workflows as graphs |
| LangSmith | Trace, debug, evaluate, and monitor applications |
| Hugging Face | Discover and use models, datasets, and ML tools |
| LlamaIndex | Data-centric LLM and retrieval applications |
| Haystack | Search, retrieval, and LLM pipelines |

LangChain is not itself an LLM. It connects your application to models and other systems.

# 2. Ecosystem and setup

Modern LangChain is modular. Common packages include:

| Package | Responsibility |
|---|---|
| `langchain` | High-level application and agent abstractions |
| `langchain-core` | Messages, prompts, Runnable interfaces |
| `langchain-openai` | OpenAI models and embeddings |
| `langchain-anthropic` | Anthropic integration |
| `langchain-google-genai` | Google Gemini integration |
| `langchain-cohere` | Cohere integration |
| `langchain-community` | Community integrations |
| `langchain-text-splitters` | Text splitting |
| `langchain-chroma` | Chroma vector-store integration |
| `langgraph` | Stateful orchestration |
| `langsmith` | Tracing and evaluation |

Install only the integrations you need.

### Windows PowerShell setup

```powershell
mkdir langchain-learning
cd langchain-learning
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -U langchain langchain-openai langchain-text-splitters python-dotenv
```

For PDF + Chroma work:

```powershell
python -m pip install -U pypdf langchain-community langchain-chroma
```

For Cohere:

```powershell
python -m pip install -U langchain-cohere
```

Save dependencies:

```powershell
python -m pip freeze > requirements.txt
python -m pip install -r requirements.txt
```

### API keys

Create a `.env` file:

```text
OPENAI_API_KEY=replace_with_your_key
```

Load it:

```python
from dotenv import load_dotenv
load_dotenv()
```

Add these to `.gitignore`:

```text
.venv/
.env
__pycache__/
*.pyc
```

Never commit API keys to GitHub. If exposed, revoke the key and create another.

# 3. Models and embeddings

A model is the component that processes input and produces output.

## 3.1 LLMs and chat models

Older notes distinguish:
- **LLM:** accepts text and returns text.
- **Chat model:** accepts a sequence of role-based messages and returns an AI message.

Modern applications commonly use chat models because messages support system instructions, user turns, assistant responses, and tool results.

```python
from dotenv import load_dotenv
from langchain_openai import ChatOpenAI

load_dotenv()

model = ChatOpenAI(
    model="gpt-4o-mini",
    temperature=0
)

response = model.invoke("Explain LangChain in simple words.")
print(response.content)
```

Model identifiers depend on provider availability and may change. Provider-specific integrations and API keys are required.

### Temperature

Temperature influences output variation:
- Lower values usually produce more focused and consistent responses.
- Higher values usually produce more varied and creative responses.

It does not guarantee factual correctness. Some models do not support this parameter.

## 3.2 Open-source and hosted models

Open-weight models may allow local deployment, fine-tuning, or more control, depending on licence and distribution terms. Examples include Llama, Mistral, and Gemma families.

Hosted proprietary models are accessed through provider APIs. Hugging Face is a platform/ecosystem for models, datasets, and tools; LangChain is an application framework that can integrate with models from that ecosystem.

## 3.3 Embedding models

An embedding model converts text into a numerical vector.

```text
"How do I reset my password?"
              ↓
       Embedding model
              ↓
       [0.12, -0.08, 0.31, ...]
```

Texts with related meanings often have nearby vectors. Embeddings are used for semantic search, RAG, recommendations, clustering, and similarity detection.

An embedding model is not the same as a chat model:
- Chat model: generates responses.
- Embedding model: represents content numerically.

Important: documents and queries should normally use compatible embedding models. Changing the embedding model may require re-embedding the collection.

# 4. Prompts and messages

A prompt is the instruction or input sent to a model. A good prompt explains the task, context, constraints, and expected output.

## 4.1 Static and dynamic prompts

Static:

```python
prompt = "Explain machine learning in simple language."
```

Dynamic:

```python
from langchain_core.prompts import PromptTemplate

prompt = PromptTemplate.from_template(
    "Explain {topic} in {style} language."
)

formatted = prompt.invoke({
    "topic": "vector databases",
    "style": "beginner-friendly"
})
print(formatted)
```

Prompt templates are reusable and accept runtime values.

## 4.2 Chat prompts

```python
from langchain_core.prompts import ChatPromptTemplate

prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a patient programming tutor."),
    ("human", "Explain {topic} with one example.")
])

messages = prompt.invoke({"topic": "Python decorators"})
print(messages)
```

### Message types

| Message | Purpose |
|---|---|
| System | Sets assistant behaviour and instructions |
| Human | User input |
| AI | Assistant output |
| Tool | Result returned by a tool |

## 4.3 Few-shot prompting

Few-shot prompting provides examples so the model can follow a desired pattern.

```python
from langchain_core.prompts import FewShotPromptTemplate, PromptTemplate

examples = [
    {"input": "The app crashes", "output": "Technical issue"},
    {"input": "I was charged twice", "output": "Billing issue"},
]

example_prompt = PromptTemplate.from_template(
    "Ticket: {input}\nCategory: {output}"
)

prompt = FewShotPromptTemplate(
    examples=examples,
    example_prompt=example_prompt,
    suffix="Ticket: {ticket}\nCategory:",
    input_variables=["ticket"]
)

print(prompt.invoke({"ticket": "I cannot sign in"}).to_string())
```

## 4.4 Message placeholders

A placeholder inserts message history supplied at runtime.

```python
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder

prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a helpful assistant."),
    MessagesPlaceholder("history"),
    ("human", "{question}")
])
```

A placeholder does not create persistent storage by itself. The application must supply and manage history.

# 5. Structured output and output parsers

Structured output means asking a model to return data in a defined shape rather than unrestricted prose. It is useful for extraction, classification, APIs, forms, and agents.

## 5.1 TypedDict

`TypedDict` describes expected dictionary keys and types. It primarily provides static type information; it does not itself validate values at runtime.

```python
from typing_extensions import TypedDict

class Review(TypedDict):
    summary: str
    sentiment: str
```

## 5.2 Pydantic

Pydantic validates and parses data at runtime.

```python
from pydantic import BaseModel, Field
from typing import Literal

class Review(BaseModel):
    summary: str = Field(description="Short review summary")
    sentiment: Literal["positive", "negative", "neutral"]
```

Use model structured output when supported:

```python
structured_model = model.with_structured_output(Review)
result = structured_model.invoke(
    "The delivery was quick and the product is excellent."
)
print(result.sentiment)
```

## 5.3 JSON Schema

JSON Schema describes a data structure in a language-neutral format.

```python
review_schema = {
    "title": "Review",
    "type": "object",
    "properties": {
        "summary": {"type": "string"},
        "sentiment": {
            "type": "string",
            "enum": ["positive", "negative", "neutral"]
        }
    },
    "required": ["summary", "sentiment"],
    "additionalProperties": False
}
```

| Feature | TypedDict | Pydantic | JSON Schema |
|---|---|---|---|
| Describes structure | Yes | Yes | Yes |
| Runtime validation by itself | No | Yes | Requires validator/provider |
| Python class style | Yes | Yes | No |
| Cross-language standard | No | Not directly | Yes |

## 5.4 Output parsers

Parsers convert model output into a useful representation:
- `StrOutputParser`: extracts text as a string.
- `JsonOutputParser`: parses JSON.
- `PydanticOutputParser`: parses into a Pydantic model.

```python
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate
from langchain_openai import ChatOpenAI

prompt = ChatPromptTemplate.from_template(
    "Explain {topic} in two sentences."
)
llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)

chain = prompt | llm | StrOutputParser()
print(chain.invoke({"topic": "RAG"}))
```

Parsing JSON is not the same as validating business rules. Validate required fields, ranges, and allowed values.

# 6. Runnables and LCEL

A Runnable accepts an input, performs an operation, and returns an output. Prompts, models, parsers, and retrievers can be Runnables.

**LCEL (LangChain Expression Language)** composes Runnables using expressions such as:

```python
chain = prompt | model | StrOutputParser()
```

The pipe operator passes the output of one step to the next.

## 6.1 RunnableSequence

Runs steps in order.

```python
from langchain_core.runnables import RunnableLambda

add_one = RunnableLambda(lambda x: x + 1)
multiply_two = RunnableLambda(lambda x: x * 2)

sequence = add_one | multiply_two
print(sequence.invoke(3))  # 8
```

## 6.2 RunnableParallel

Sends the same input to multiple operations and returns a dictionary.

```python
from langchain_core.runnables import RunnableParallel, RunnableLambda

workflow = RunnableParallel(
    uppercase=RunnableLambda(lambda x: x.upper()),
    length=RunnableLambda(lambda x: len(x))
)

print(workflow.invoke("hello"))
# {'uppercase': 'HELLO', 'length': 5}
```

## 6.3 RunnablePassthrough

Forwards input unchanged.

```python
from langchain_core.runnables import RunnablePassthrough
print(RunnablePassthrough().invoke("hello"))
```

## 6.4 RunnableLambda

Wraps a Python function.

```python
from langchain_core.runnables import RunnableLambda

def clean_text(text: str) -> str:
    return text.strip().lower()

cleaner = RunnableLambda(clean_text)
print(cleaner.invoke("  HELLO  "))
```

## 6.5 RunnableBranch

Conditional routing, similar to `if/elif/else`.

```python
from langchain_core.runnables import RunnableBranch, RunnableLambda

branch = RunnableBranch(
    (lambda x: x["score"] >= 50,
     RunnableLambda(lambda x: "Pass")),
    RunnableLambda(lambda x: "Fail")
)

print(branch.invoke({"score": 72}))
```

## 6.6 Common execution methods

| Method | Purpose |
|---|---|
| `invoke()` | One input |
| `batch()` | Multiple inputs |
| `stream()` | Progressive output |
| `ainvoke()` | Async invocation |
| `abatch()` | Async batch |
| `astream()` | Async streaming |

# 7. Chains and workflow patterns

A chain connects multiple operations.

- **Simple:** Input → Prompt → Model → Parser → Output.
- **Sequential:** output of one step becomes input to the next.
- **Parallel:** independent steps run on the same input.
- **Conditional:** choose a path based on a condition.

Example sequential workflow:

```python
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)
parser = StrOutputParser()

write_prompt = ChatPromptTemplate.from_template(
    "Write a short paragraph about {topic}."
)
summary_prompt = ChatPromptTemplate.from_template(
    "Summarise this paragraph in one sentence:\n{text}"
)

write_chain = write_prompt | llm | parser
summary_chain = (
    {"text": write_chain}
    | summary_prompt
    | llm
    | parser
)

print(summary_chain.invoke({"topic": "cloud computing"}))
```

### Older chain classes

Older material may show `LLMChain`, `SequentialChain`, `SimpleSequentialChain`, `RetrievalQA`, `ConversationalRetrievalChain`, `RouterChain`, `MultiPromptChain`, or `SQLDatabaseChain`. Treat these as historical patterns unless current documentation for your installed version recommends them. Modern projects commonly use Runnables, current retrieval patterns, or LangGraph for stateful orchestration.

# 8. Document loaders

A document loader reads content and converts it into LangChain `Document` objects.

A Document commonly contains:

```python
Document(
    page_content="The actual text",
    metadata={"source": "manual.pdf", "page": 1}
)
```

- `page_content`: text.
- `metadata`: source, page, author, date, category, etc.

Metadata helps with source tracking and filtering.

## 8.1 TextLoader

```python
from langchain_community.document_loaders import TextLoader

loader = TextLoader("notes.txt", encoding="utf-8")
docs = loader.load()
print(docs[0].page_content)
```

## 8.2 PDF loading

Install `pypdf` and the community integration:

```bash
python -m pip install -U pypdf langchain-community
```

```python
from langchain_community.document_loaders import PyPDFLoader

loader = PyPDFLoader("document.pdf")
docs = loader.load()

for doc in docs:
    print(doc.metadata)
    print(doc.page_content[:300])
```

A PDF loader may return one Document per page. Scanned PDFs require OCR because text extraction cannot read text that exists only inside page images.

### PDF loader selection

| PDF | Possible approach |
|---|---|
| Simple text PDF | PyPDF-based loader |
| Tables/complex layout | PDFPlumber or layout-aware extraction |
| Scanned/image PDF | OCR pipeline |
| Need layout or image data | Layout-aware parser such as PyMuPDF or Unstructured |

Test extraction quality on representative pages.

## 8.3 WebBaseLoader

```bash
python -m pip install -U beautifulsoup4
```

```python
from langchain_community.document_loaders import WebBaseLoader

loader = WebBaseLoader("https://example.com")
docs = loader.load()
print(docs[0].page_content[:500])
```

Useful for many static HTML pages. JavaScript-heavy sites may require browser-based extraction or an official API. Respect site terms and access restrictions.

## 8.4 CSVLoader

```python
from langchain_community.document_loaders import CSVLoader

loader = CSVLoader(file_path="employees.csv")
docs = loader.load()
print(docs[0].page_content)
```

A row can be represented as a document. For analytics or relational querying, pandas or a database may be more suitable.

## 8.5 DirectoryLoader and glob patterns

```python
from langchain_community.document_loaders import DirectoryLoader, TextLoader

loader = DirectoryLoader(
    "documents",
    glob="**/*.txt",
    loader_cls=TextLoader,
    loader_kwargs={"encoding": "utf-8"}
)
docs = loader.load()
```

| Pattern | Meaning |
|---|---|
| `*.pdf` | PDFs in current folder |
| `data/*.csv` | CSV files in data folder |
| `**/*.txt` | Text files in all subfolders |
| `**/*` | Matching files recursively; filter carefully |

`**` means recursive directory matching.

## 8.6 `load()` vs `lazy_load()`

- `load()` loads all results and returns a list.
- `lazy_load()` yields documents incrementally as an iterator/generator.

```python
for doc in loader.lazy_load():
    print(doc.page_content[:100])
```

Use lazy loading for large collections when the loader supports it.

# 9. Text splitting

Text splitting breaks long documents into smaller chunks.

Why?
- Embedding and language models have input limits.
- Smaller coherent chunks often improve retrieval focus.
- Large documents can contain unrelated topics.
- Smaller units can be processed incrementally.

### Chunk size and overlap

- **Chunk size:** target size of each chunk (characters or tokens depending on splitter).
- **Overlap:** repeated content between adjacent chunks to preserve context across boundaries.

Too little overlap can lose context. Too much overlap causes duplication, storage cost, and retrieval noise.

## 9.1 RecursiveCharacterTextSplitter

This common splitter tries larger boundaries first (such as paragraphs), then smaller boundaries if needed.

```bash
python -m pip install -U langchain-text-splitters
```

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter

splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,
    chunk_overlap=150
)

chunks = splitter.split_documents(docs)
print("Number of chunks:", len(chunks))
print(chunks[0].page_content)
```

### Types of splitting

| Strategy | Description |
|---|---|
| Length-based | Split by character or token size |
| Structure-based | Split using headings, paragraphs, lines |
| Document-aware | Respect pages, sections, HTML, code |
| Semantic | Use meaning/topic changes to choose boundaries |

Best practices: preserve headings, retain metadata, inspect chunks, avoid breaking tables where possible, and tune using retrieval evaluation. One chunk size is not ideal for every dataset.

# 10. Embeddings and vector stores

An embedding is a numerical vector representing content. Semantically related text often has nearby vectors.

Keyword search looks for matching words. Semantic search attempts to find related meaning even when wording differs.

## 10.1 Vector store capabilities

1. Store vectors and associated documents.
2. Search for similar vectors.
3. Filter by metadata where supported.
4. Add, update, and delete records.
5. Persist data when the backend supports it.

A lightweight vector store/library may focus on indexing and similarity search. A production vector database often adds persistence, filtering, scaling, access control, backups, and replication. The distinction is not absolute.

Examples: FAISS, Chroma, Pinecone, Qdrant, Weaviate, and Milvus.

## 10.2 Chroma example

```bash
python -m pip install -U langchain-chroma langchain-openai
```

```python
from langchain_chroma import Chroma
from langchain_openai import OpenAIEmbeddings

embeddings = OpenAIEmbeddings(model="text-embedding-3-small")

vector_store = Chroma.from_documents(
    documents=chunks,
    embedding=embeddings,
    collection_name="langchain_notes",
    persist_directory="./chroma_db"
)
```

Integration parameters can change; consult the current Chroma reference if an argument is rejected.

## 10.3 Similarity search

```python
results = vector_store.similarity_search(
    query="What is a Runnable?",
    k=3
)

for doc in results:
    print(doc.page_content)
    print(doc.metadata)
```

## 10.4 Metadata filtering

```python
results = vector_store.similarity_search(
    query="LangChain agents",
    k=5,
    filter={"category": "AI"}
)
```

Filter syntax varies by backend.

# 11. Retrievers

A retriever accepts a query and returns relevant documents.

```python
retriever = vector_store.as_retriever(
    search_kwargs={"k": 4}
)
documents = retriever.invoke("Explain embeddings")
```

### Similarity search

Returns the top `k` nearest documents.

```python
retriever = vector_store.as_retriever(
    search_type="similarity",
    search_kwargs={"k": 4}
)
```

### MMR: Maximal Marginal Relevance

MMR balances relevance and diversity to avoid returning many near-duplicate chunks.

```python
retriever = vector_store.as_retriever(
    search_type="mmr",
    search_kwargs={
        "k": 4,
        "fetch_k": 15,
        "lambda_mult": 0.5
    }
)
```

- `k`: final result count.
- `fetch_k`: candidate pool.
- `lambda_mult`: relevance/diversity balance; details are integration-specific.

Other strategies:
- Metadata filtering.
- Hybrid keyword + vector search.
- Multi-query retrieval.
- Parent/child retrieval.
- Contextual compression.
- Reranking.

If retrieval is poor, inspect the source documents, chunks, query, embedding model, `k`, filters, and whether reranking or hybrid search is needed.

# 12. Retrieval-Augmented Generation (RAG)

RAG combines retrieval with generation. The application retrieves relevant external documents and supplies them as context to the model.

Benefits:
- Use private or organisation-specific documents.
- Use information that changes after model training.
- Ground answers in source material.
- Keep knowledge separate from model weights.

RAG does not guarantee truth. Retrieval can be wrong, documents can be outdated, and models can misinterpret context.

## 12.1 Ingestion/indexing phase

```text
PDF / Website / TXT / CSV
          ↓
    Document Loader
          ↓
       Documents
          ↓
        Splitter
          ↓
        Chunks
          ↓
     Embedding Model
          ↓
         Vectors
          ↓
       Vector Store
```

## 12.2 Retrieval and generation phase

```text
User Question
      ↓
Query / Retrieval
      ↓
Relevant Chunks
      ↓
Prompt + Question + Context
      ↓
       LLM
      ↓
Grounded Answer
```

## 12.3 Minimal RAG example

Assume `chunks` has already been loaded and created.

```python
from langchain_chroma import Chroma
from langchain_openai import OpenAIEmbeddings, ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

embeddings = OpenAIEmbeddings(model="text-embedding-3-small")

vector_store = Chroma.from_documents(
    chunks,
    embedding=embeddings,
    collection_name="company_knowledge"
)

retriever = vector_store.as_retriever(
    search_kwargs={"k": 4}
)

prompt = ChatPromptTemplate.from_template("""
Answer using only the context below.
If the answer is not present, say the documents do not provide enough information.

Context:
{context}

Question:
{question}
""")

llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)

def format_docs(documents):
    return "\n\n".join(doc.page_content for doc in documents)

rag_chain = (
    {
        "context": retriever | format_docs,
        "question": lambda x: x
    }
    | prompt
    | llm
    | StrOutputParser()
)

answer = rag_chain.invoke("What is the purpose of LangChain?")
print(answer)
```

This is an illustrative LCEL pipeline. For production, add source metadata, error handling, access controls, retrieval evaluation, and citation formatting.

## 12.4 RAG vs fine-tuning

| RAG | Fine-tuning |
|---|---|
| Retrieves external information at query time | Changes model behaviour through training |
| Useful for changing knowledge | Useful for style, format, or task behaviour |
| Update documents without retraining the model | Requires a training process |
| Requires a retrieval system | Requires suitable data and model support |

They solve different problems and may be combined.

## 12.5 Improving RAG

- Improve document extraction.
- Add useful metadata.
- Tune chunk size and overlap.
- Use hybrid search when keyword matching matters.
- Rerank candidates.
- Limit irrelevant context.
- Ask the model to abstain when evidence is missing.
- Return source identifiers or citations.
- Evaluate retrieval separately from answer generation.

# 13. Conversation history and state

Many model API calls are stateless: the model does not automatically remember previous requests. The application must send relevant history or retrieve stored state.

Example:

```text
User: My name is Alex.
Assistant: Nice to meet you, Alex.
User: What is my name?
Application sends relevant history + latest question.
Assistant: Your name is Alex.
```

Without history or a stored fact, the next request may not know the earlier name.

### Older memory classes

Older tutorials may show:
- `ConversationBufferMemory`
- `ConversationBufferWindowMemory`
- `ConversationSummaryMemory`
- `ConversationEntityMemory`
- Custom memory classes

Treat these as historical concepts; do not assume they are the recommended approach for new projects.

### Modern stateful workflows

LangGraph supports graph-based orchestration and persistence/checkpointing. A checkpoint can save workflow state so a process can resume or continue, depending on the configured checkpointer and storage.

Distinguish:
- **Conversation history:** messages exchanged.
- **Application state:** structured values needed by the workflow.
- **Checkpoint:** persisted snapshot of graph state.
- **Long-term memory:** information intentionally retained and retrieved across sessions.

Do not retain all messages forever by default. Consider relevance, retention, privacy, and token cost.

# 14. Tools and tool calling

A tool is a function/API an AI model can request the application to execute. Examples include calculators, search APIs, weather APIs, database queries, and ticket creation.

```python
from langchain.tools import tool

@tool
def multiply(a: int, b: int) -> int:
    """Multiply two integers and return the result."""
    return a * b

print(multiply.invoke({"a": 6, "b": 7}))
```

The docstring describes the tool and type annotations describe inputs.

### Tool-calling flow

```text
User request
    ↓
Model decides a tool is needed
    ↓
Model emits structured tool call
    ↓
Application executes the tool
    ↓
Tool result is returned to model
    ↓
Model creates final response
```

The model requests the tool; the application/runtime executes it. The model does not automatically gain access to your computer.

### Tool safety

- Validate inputs and permissions.
- Limit tool access.
- Require confirmation for destructive or financial actions.
- Apply timeouts and rate limits.
- Log important actions.
- Never expose secrets in tool descriptions or outputs.

# 15. Agents

An agent is a model-driven workflow that can choose tools and call them in a loop until it completes a task or reaches a stopping condition.

| Chain | Agent |
|---|---|
| Fixed sequence | Chooses steps dynamically |
| Predictable flow | Flexible flow |
| Often easier to test | More complex to test |
| Good for known workflows | Good when tool choice depends on request |

### Modern agent example

The modern high-level LangChain agent API uses `create_agent`. Model identifiers and provider configuration must match installed packages and your account.

```python
from langchain.agents import create_agent
from langchain.tools import tool
from langchain_openai import ChatOpenAI

@tool
def add_numbers(a: int, b: int) -> int:
    """Add two integers."""
    return a + b

model = ChatOpenAI(model="gpt-4o-mini", temperature=0)

agent = create_agent(
    model=model,
    tools=[add_numbers],
    system_prompt="You are a helpful assistant. Use tools when useful."
)

result = agent.invoke({
    "messages": [
        {"role": "user", "content": "What is 125 plus 375?"}
    ]
})
print(result)
```

Inspect returned state/messages for the final assistant response; exact structure can depend on version.

### Agent design principles

- Give tools clear descriptions.
- Keep tools relevant and limited.
- Set iteration/time limits.
- Validate tool arguments.
- Handle failures.
- Require human approval for high-impact actions.
- Test success and failure paths.

An agent is not always better than a chain. Use a fixed workflow when the steps are known.

# 16. Streaming, async, and batch

## Streaming

Streaming returns output progressively.

```python
for chunk in model.stream("Explain semantic search simply."):
    print(chunk.content, end="", flush=True)
```

Useful for interactive chat interfaces. Provider support varies.

## Async

Async methods help with I/O-heavy workloads and concurrent requests.

```python
import asyncio

async def main():
    result = await model.ainvoke("Explain embeddings.")
    print(result.content)

asyncio.run(main())
```

In notebooks or environments with an existing event loop, use `await` directly rather than starting another loop.

## Batch

```python
questions = [
    "What is LangChain?",
    "What is RAG?",
    "What is an embedding?"
]

responses = model.batch(questions)

for response in responses:
    print(response.content)
```

Batching may improve throughput, but provider rate limits and request sizes still apply.

# 17. Callbacks, tracing, and evaluation

Callbacks and tracing help observe what happens inside multi-step applications.

Useful events and measurements include:
- Runnable start and end.
- Model inputs and outputs.
- Tool calls and results.
- Errors and latency.
- Token usage when provider metadata supports it.

**LangSmith** supports tracing, debugging, evaluation, and monitoring. Configuration uses an API key and environment settings; consult current LangSmith docs for exact variable names.

Tracing is useful when a RAG answer is wrong. It helps determine whether:
1. The document was not loaded.
2. The text was split poorly.
3. Retrieval selected wrong chunks.
4. The prompt omitted context.
5. The model misunderstood context.
6. Output parsing failed.

## Evaluation

Test deterministic components independently: prompt formatting, cleaning, metadata extraction, tool functions, output validation, and branch conditions.

```python
def clean_text(text: str) -> str:
    return text.strip().lower()

def test_clean_text():
    assert clean_text("  HELLO  ") == "hello"
```

For RAG, evaluate separately:
- **Retrieval:** did the right source appear?
- **Generation:** is the answer supported, relevant, complete, and properly cited?

Build test questions including easy questions, multi-document questions, missing-answer questions, ambiguous questions, and conflicting-source questions.

# 18. Production, security, reliability, and cost

## Security
- Keep keys in environment variables or a secrets manager.
- Never commit secrets.
- Restrict tool permissions.
- Validate input and tool arguments.
- Treat retrieved documents as untrusted content.
- Defend against prompt injection in documents and web pages.
- Avoid unnecessary logging of sensitive data.
- Apply authentication and authorisation to private knowledge bases.

## Reliability
- Set request timeouts.
- Use bounded retries for transient failures.
- Handle rate limits.
- Validate structured output.
- Provide fallback behaviour.
- Set limits on agent steps and tool execution.
- Log errors without exposing secrets.

## Cost
Costs may depend on input/output tokens, model, and provider pricing. Control costs by:
- Using smaller models for simple tasks.
- Keeping prompts concise.
- Retrieving only relevant context.
- Limiting output length.
- Caching repeated results where appropriate.
- Batching when supported.
- Monitoring provider usage and billing.

## Deployment architecture

```text
Frontend
   ↓ HTTP
FastAPI / Backend
   ↓
LangChain workflow
   ├── Chat model
   ├── Retriever / Vector DB
   ├── Tools / APIs
   └── State / Checkpointer
   ↓
Response
```

LangChain is an orchestration layer, not a complete deployment platform. You still need API design, authentication, storage, monitoring, and infrastructure.

# 19. Common mistakes and troubleshooting

| Problem | Likely reason | Check |
|---|---|---|
| `ModuleNotFoundError` | Package missing from active environment | Activate `.venv`; install correct integration |
| Authentication error | Missing/invalid key | Check environment variable and provider account |
| Model not found | Wrong/unavailable model ID | Check provider model catalogue |
| Prompt variable error | Missing or misspelled variable | Compare placeholders with invoke input |
| Invalid JSON | Model returned malformed output | Use structured output and validation |
| Poor RAG answers | Bad extraction, chunks, or retrieval | Inspect source documents and retrieved chunks |
| Duplicate results | Similar chunks dominate | Try MMR, reranking, or better chunking |
| PDF text missing | Scanned/image-only PDF | Use OCR or layout-aware parser |
| Web loader misses content | JavaScript-rendered page | Use approved browser/API extraction |
| High API cost | Too much context or repeated calls | Reduce context, choose model, cache, monitor |
| Agent loops | Poor tool descriptions or no limits | Improve schemas and configure limits |

### Debugging sequence

1. Confirm active Python interpreter.
2. Confirm packages are installed in that environment.
3. Test one direct model invocation.
4. Test prompt formatting independently.
5. Test each Runnable separately.
6. Inspect retrieved documents before calling the model.
7. Inspect final prompt/context.
8. Add tracing and structured error handling.

# 20. End-to-end examples

## A. Prompt → model → parser

```python
from dotenv import load_dotenv
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

load_dotenv()

llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)

prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a programming tutor. Use simple language."),
    ("human", "Explain {concept} and give one Python example.")
])

chain = prompt | llm | StrOutputParser()
print(chain.invoke({"concept": "list comprehension"}))
```

## B. Ticket classification with structured output

```python
from typing import Literal
from pydantic import BaseModel, Field
from langchain_openai import ChatOpenAI

class Ticket(BaseModel):
    category: Literal["Billing", "Technical", "Account", "Other"]
    priority: Literal["Low", "Medium", "High"]
    reason: str = Field(description="Short reason for classification")

llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)
classifier = llm.with_structured_output(Ticket)

result = classifier.invoke(
    "I was charged twice for the same subscription."
)

print(result.category)
print(result.priority)
print(result.reason)
```

## C. Calculator tool

```python
from langchain.tools import tool

@tool
def calculate_percentage(value: float, percentage: float) -> float:
    """Calculate a percentage of a numeric value."""
    return value * percentage / 100

print(calculate_percentage.invoke({
    "value": 25000,
    "percentage": 12
}))
```

This demonstrates a tool function. Register it with an agent if you want the model to decide when to use it.

# 21. Glossary

| Term | Meaning |
|---|---|
| LLM | Large Language Model |
| Chat model | Model that works with role-based messages |
| Prompt | Instruction/input sent to a model |
| PromptTemplate | Reusable prompt with variables |
| Embedding | Numerical representation of content |
| Vector | Ordered list of numbers |
| Vector store | System for storing/searching vectors |
| Document | Content plus metadata |
| Document loader | Reads data into Document objects |
| Text splitter | Breaks documents into chunks |
| Chunk | One segment of a document |
| Retriever | Finds relevant documents for a query |
| RAG | Retrieval-Augmented Generation |
| Runnable | Composable LangChain operation |
| LCEL | LangChain Expression Language |
| Chain | Connected sequence of operations |
| Tool | Function/API a model can request |
| Tool calling | Structured request to invoke a tool |
| Agent | Model-driven loop that can choose tools |
| State | Data maintained during a workflow |
| Checkpoint | Saved workflow state |
| Callback | Hook for observing execution |
| Tracing | Recording workflow execution |
| Streaming | Receiving output progressively |
| Batch | Processing multiple inputs together |
| MMR | Retrieval strategy balancing relevance/diversity |
| Reranking | Reordering retrieved candidates by relevance |

# 22. Quick revision sheet

### Fundamentals
- LangChain builds LLM-powered applications; it is not itself an LLM.
- Provider integrations connect applications to model services.
- LangGraph is useful for stateful orchestration.
- LangSmith supports tracing and evaluation.

### Models
- Chat models work with messages.
- Embedding models convert content into vectors.
- Temperature influences response variation.
- Provider-specific packages may be required.

### Prompts
- Static prompt: fixed instruction.
- Dynamic prompt: contains variables.
- System: behavioural instructions.
- Human: user input.
- AI: assistant output.
- Few-shot: examples included in prompt.
- `MessagesPlaceholder`: inserts history supplied by the application.

### Structured output
- TypedDict: type description, not runtime validation by itself.
- Pydantic: runtime validation and parsing.
- JSON Schema: language-neutral schema.
- Parser: converts model output to a representation.

### Runnables and LCEL
- Runnable: component that accepts input and returns output.
- `|`: sequential composition.
- Sequence: execute in order.
- Parallel: independent tasks on same input.
- Lambda: wrap Python function.
- Passthrough: forward input unchanged.
- Branch: conditional routing.
- Common methods: `invoke`, `batch`, `stream`, `ainvoke`.

### RAG
- Load → Split → Embed → Store → Retrieve → Generate.
- Vector store stores embeddings and associated data.
- Retriever returns relevant documents.
- Similarity search finds close vectors.
- MMR balances relevance and diversity.
- Metadata supports filtering and source tracking.
- RAG can reduce unsupported answers but cannot guarantee correctness.

### Agents
- Chain: fixed workflow.
- Agent: dynamically selects tools/actions.
- Tool descriptions and schemas matter.
- Validate permissions and inputs.
- Add limits and human approval for risky actions.

# 23. Interview and practice questions

**1. What is LangChain?**  
An open-source framework for developing LLM-powered applications, with interfaces and integrations for models, prompts, retrieval, tools, and workflows.

**2. Why do we need LangChain?**  
A model API alone does not manage an entire application workflow. LangChain connects model calls with prompts, documents, tools, parsing, and other components.

**3. Difference between an LLM and an embedding model?**  
An LLM generates or interprets language. An embedding model converts content into vectors used for semantic similarity and retrieval.

**4. What is a prompt template?**  
A reusable structure with variables filled at runtime to create model input.

**5. What is few-shot prompting?**  
Providing examples of the desired input/output pattern so a model can follow it for a new input.

**6. What is structured output?**  
Asking a model to return data in a defined structure, such as a Pydantic object or JSON schema.

**7. What is LCEL?**  
A way to compose Runnables using expressions such as `prompt | model | parser`.

**8. What is a Runnable?**  
A composable component that accepts input and produces output. Prompts, models, parsers, and retrievers can be Runnables.

**9. RunnableSequence vs RunnableParallel?**  
Sequence passes each step's output to the next. Parallel sends the same input to multiple steps and returns their results together.

**10. What is a document loader?**  
A component that reads data from a source and converts it into Document objects containing content and metadata.

**11. Why is text splitting needed?**  
Long documents can exceed model/embedding input limits. Smaller coherent chunks can make retrieval more focused.

**12. What is chunk overlap?**  
Text repeated between adjacent chunks to reduce loss of context at boundaries.

**13. What is an embedding?**  
A numerical vector representing semantic information in content.

**14. What is a vector store?**  
A system that stores embeddings and supports similarity search, often with original documents and metadata.

**15. What is a retriever?**  
A component that accepts a query and returns relevant documents.

**16. What is RAG?**  
Retrieval-Augmented Generation retrieves external information and provides it to a model as context before generating an answer.

**17. Explain the RAG pipeline.**  
Load documents, split into chunks, create embeddings, store vectors, retrieve relevant chunks, add them to a prompt, and generate an answer.

**18. What is MMR?**  
Maximal Marginal Relevance balances relevance and diversity so results are less likely to be near-duplicates.

**19. Chain vs agent?**  
A chain follows a predefined workflow. An agent can choose tools and actions dynamically.

**20. What is tool calling?**  
The model produces a structured request to use a tool. The application executes it and may return the result to the model.

**21. Why is conversation history needed?**  
Model calls are often stateless. The application must provide previous messages or retrieve stored state when earlier context is needed.

**22. What is streaming?**  
Delivering output progressively rather than waiting for the full response.

**23. What is LangSmith?**  
A platform for tracing, debugging, evaluating, and monitoring LLM application runs.

**24. How would you debug incorrect RAG answers?**  
Inspect document extraction, chunks, metadata, retrieved documents, final prompt, model output, and citations. Evaluate retrieval and generation separately.

**25. What security risks exist in agent applications?**  
Tools may perform sensitive actions and retrieved content may contain prompt injection. Validate inputs, restrict permissions, sandbox where needed, protect secrets, and require confirmation for high-impact actions.

---

# Further learning: official references

Use official documentation as the source of truth because APIs and integrations evolve.

- LangChain documentation: https://docs.langchain.com/
- Python API reference: https://reference.langchain.com/python/
- LangChain GitHub: https://github.com/langchain-ai/langchain
- LangGraph documentation: https://docs.langchain.com/oss/python/langgraph/overview
- LangSmith documentation: https://docs.langchain.com/langsmith/home
- Hugging Face: https://huggingface.co/docs

## Suggested learning order

1. Set up Python and a virtual environment.
2. Call one chat model directly.
3. Practise prompts and message roles.
4. Build a prompt → model → parser Runnable.
5. Learn parallel and conditional Runnables.
6. Load and split a PDF.
7. Create embeddings and a vector store.
8. Build a basic RAG application.
9. Add source metadata and evaluate retrieval.
10. Create a custom tool.
11. Build an agent with safe, limited tools.
12. Learn LangGraph for durable state and branching.
13. Add tracing, tests, and production safeguards.

**Final advice:** Do not memorise every class name. Understand the data flow:

**User input → prompt/model → optional retrieval or tools → output parsing → response.**

For RAG, remember **Load → Split → Embed → Store → Retrieve → Generate**.

For an agent, remember **Model → Choose tool → Execute tool → Observe result → Continue or finish**.

Practise each component independently before combining everything into a large application. When code fails, check your installed package versions and the current official integration documentation.
