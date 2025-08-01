## [**AI Skills and How To Master Them**](https://www.linkedin.com/posts/chandrasekarsrinivasan_i-spent-3-hours-in-the-last-2-weeks-putting-activity-7351616833126285312-XKl5/) **A Practical Guide for Software Engineers**

Goal: Equip a skilled software engineer (familiar with Python, APIs, and cloud) with the practical, hands-on knowledge to build, deploy, and scale AI-powered systems — without getting bogged down in theory.

### Assumption: You care about shipping working AI systems, not publishing papers. 

<img src="./DK1.png" width="512" height="512" alt="Don Knuth Sells out again - apologies to Doctor Fun"/>
(\*) Stolen from Doctor Fun

### 🔍 Overview

This syllabus is designed for practicing software engineers who want to rapidly become AI engineers — capable of building and deploying AI features in real products.  
It skips academic theory and focuses on tools, patterns, and workflows used in top AI startups and product teams.  
Each section includes:

* Core skills  
* Why it matters  
* Learning resources (free & high-quality)  
* Hands-on projects  
* Bonus: Tools & Libraries


  ### LLMs (Large Language Models)

  This is the core of almost every AI product right now. think ChatGPT, Claude, Gemini. 

  #### ✅ Why It Matters

  LLMs are the "brains" of most AI products. You don’t need to train them from scratch — but you must know how to use them effectively.  
  ---

  🔧 Core Skills

  #### **1\.** Prompt Engineering

* Zero-shot, few-shot, Chain-of-Thought (CoT), role prompting  
* System vs. user messages  
* Output formatting (JSON, XML, YAML)

  #### 📚 Resources:

* [Prompt Engineering Guide](https://www.promptingguide.ai/) – The definitive free guide  
* [Google Cloud: Prompt Design](https://cloud.google.com/blog/products/ai-machine-learning/how-to-design-prompts-for-ai)  
* [OpenAI Prompt Engineering Best Practices](https://platform.openai.com/docs/guides/prompt-engineering)

  #### 🛠️ Hands-on:

  Build a prompt that turns a user query into structured JSON with intent, entities, and action.  
  ---

  ### **2\.** Fine-Tuning LLMs (PEFT, LoRA, QLoRA)

* Adapt models to your domain (e.g., legal, medical, customer support)  
* Use Parameter-Efficient Fine-Tuning (PEFT) to avoid full retraining

  #### 📚 Resources:

* [Unsloth: Finetuning LLMs Guide](https://docs.unsloth.ai/) – Fast, beginner-friendly, GPU-efficient  
* [Hugging Face PEFT Documentation](https://huggingface.co/docs/peft/index)  
* [LoRA Explained (YouTube)](https://www.youtube.com/watch?v=OZA8oZ6-wiY) – Visual, intuitive  
* [QLoRA: Efficient Finetuning Paper (arXiv)](https://arxiv.org/abs/2305.14314)  
* [Finetuning LLMs \- PEFT, LoRA and QLoRA Explained \- YouTube](https://www.google.com/search?q=https://www.youtube.com/watch%3Fv%3Di_i2-a-2n3E)

  #### 🛠️ Hands-on:

  Use Unsloth to fine-tune Mistral-7B on a custom dataset (e.g., GitHub issue summaries → PR descriptions).

  #### 🔧 Tools:

* unsloth, peft, transformers, bitsandbytes


  ### Embeddings & Vector Search

* Turn text into vectors for semantic search  
* Power RAG, recommendations, clustering

  #### 📚 Resources:

* [What Are Embeddings? – OpenAI](https://platform.openai.com/docs/guides/embeddings)  
* [Sentence Transformers (Hugging Face)](https://www.sbert.net/)  
* [IBM: Chunking Strategies for RAG](https://www.ibm.com/thought-leadership/institute-business-value/report/chunking-strategies-rag)  
* [Databricks: Mastering Chunking](https://community.databricks.com/t5/data-science/mastery-in-chunking-strategies-for-rag/ba-p/53118)

  #### 🛠️ Hands-on:

  Ingest 100 Wikipedia articles into a vector DB and build a semantic search engine.

  #### 🔧 Tools:

* sentence-transformers, chromadb, pinecone, weaviate, qdrant  
    
  ---

  ### **4\.** Function Calling

* Let LLMs call your APIs, tools, or internal systems  
* Critical for building AI agents and workflows

  #### 📚 Resources:

* [Martin Fowler: Function Calling with LLMs](https://martinfowler.com/articles/function-calling-llms.html)  
* [Prompt Engineering Guide: Function Calling](https://www.promptingguide.ai/techniques/function_calling)  
* [OpenAI Function Calling Docs](https://platform.openai.com/docs/guides/function-calling)

  #### 🛠️ Hands-on:

  Build an AI assistant that uses function calling to fetch weather, book meetings, or search your internal docs.

  #### 🔧 Tools:

* OpenAI, Anthropic, Google Gemini, llama-index, langchain  
  ---

  ### **5\.** Handling Hallucinations

* LLMs make things up. In production, this is unacceptable.  
* Use grounding, RAG, and validation layers

  #### 📚 Resources:

* [Google: Reducing Hallucinations in LLMs](https://ai.googleblog.com/2023/03/reducing-hallucinations-in-large.html)  
* [Anthropic: Responsible AI](https://docs.anthropic.com/claude/docs)

  #### 🛠️ Hands-on:

  Add a “cite sources” requirement to your RAG system and validate outputs against retrieved context.

  ## 2\. 🔍 RAG (Retrieval-Augmented Generation)

  *The backbone of AI assistants that answer questions using your data.*

  #### ✅ Why It Matters

  You can’t retrain an LLM for every new document. RAG lets you inject real-time, accurate context into prompts.  
  ---

  #### 🔧 Core Skills

  ### **1\.** Chunking & Indexing

* Split documents into meaningful chunks  
* Balance context preservation vs. retrieval precision

  #### 📚 Resources:

* [IBM: Chunking Strategies for RAG](https://www.ibm.com/thought-leadership/institute-business-value/report/chunking-strategies-rag)  
* [Databricks: Mastering Chunking](https://community.databricks.com/t5/data-science/mastery-in-chunking-strategies-for-rag/ba-p/53118)  
* [LlamaIndex: Advanced Chunking](https://docs.llamaindex.ai/en/stable/modules/ingestion/transformations/)

  #### 🛠️ Hands-on:

  Try recursive, sentence-window, and semantic chunking on a PDF manual. Compare retrieval quality.  
  ---

  ### 2\. Vector Databases

* Store and retrieve embeddings at scale

  #### 📚 Resources:

* [What is a Vector Database? – Elastic](https://www.elastic.co/guide/en/elasticsearch/reference/current/dense-vector.html)  
* [Pinecone: Getting Started](https://docs.pinecone.io/)  
* [Weaviate: Open-Source Vector DB](https://weaviate.io/developers/weaviate)  
* [Qdrant: Docs & Tutorials](https://qdrant.tech/documentation/)

  #### 🔧 Tools:

* chromadb (local), pinecone (cloud), weaviate, qdrant, pgvector (PostgreSQL)  
  ---

  ### 3\. Smart Retrieval Pipelines

* Hybrid search (keyword \+ semantic)  
* Re-ranking (e.g., with Cohere, BAAI)  
* Multi-hop retrieval

  #### 📚 Resources:

* [Haystack: Building Search Pipelines](https://haystack.deepset.ai/)  
* [LlamaIndex: Query Pipelines](https://docs.llamaindex.ai/en/stable/module_guides/querying/pipelines/)

  #### 🛠️ Hands-on:

  Build a RAG system that pulls from Slack, Notion, and PDFs, then re-ranks results before passing to LLM.  
  ---

  ### **4\.** Dynamic Context Injection

* Inject user history, preferences, or real-time data into prompts

  #### 🛠️ Hands-on:

  Personalize responses based on user role, past queries, or CRM data.  
  ---

  ### 5\. Grounded & Truthful Responses

* Prevent hallucinations by forcing citations  
* Use self-verification or answer validation

  #### 📚 Resources:

* [Google: Grounded Generation](https://ai.google/research/pubs/pub51485)  
* [LangChain: Self-Consistency & ReAct](https://docs.langchain.com/docs/components/agents/)  
  ---

  ## 3\. 🤯 Agentic AI & AI Agents

  *The future: AI that acts, not just responds.*  
  ✅ Why It Matters  
  Single prompts are limited. Agents can plan, use tools, remember, and collaborate.  
  ---

  #### 🔧 Core Skills

  ### **1\.** Agent Design Patterns

* Planner, Executor, Researcher, Critic roles  
* Reflexion, ReAct, ToT (Tree of Thoughts)

  #### 📚 Resources:

* [IBM: Types of AI Agents](https://www.ibm.com/topics/ai-agents)  
* [11 Lessons to Build AI Agents](https://github.com/microsoft/ai-agents-for-beginners) – *Microsoft GitHub repo with code*  
* [Stanford: Generative Agents Paper](https://arxiv.org/abs/2304.03442)

  #### 🛠️ Hands-on:

  Build a 2-agent team: one researches, one writes a report.  
  ---

  ### **2\.** Long-Term Memory

* Episodic (past interactions), semantic (knowledge), generative (learned insights)

  #### 📚 Resources:

* [LangChain: Memory](https://docs.langchain.com/docs/components/memory/)  
* [LlamaIndex: Persistent Storage](https://docs.llamaindex.ai/en/stable/module_guides/storing/storage_context/)

  #### 🔧 Tools:

* redis, chromadb, weaviate for memory storage  
  ---

  ### **3\.** Multi-Agent Communication

* Message passing, coordination, task delegation

  #### 📚 Resources:

* [AutoGen: Framework for Multi-Agent Systems](https://microsoft.github.io/autogen/)  
* [NudgeBee: AI Agent Workflows](https://nudgebee.com/ai-agent-workflows)

  #### 🛠️ Hands-on:

  Use AutoGen to create a team of agents that debug code, write docs, and file tickets.  
  ---

  ### **4\.** Tool Orchestration

* Let agents use APIs, CRMs, calendars, etc.

  #### 📚 Resources:

* [LangChain: Tools & Agents](https://docs.langchain.com/docs/components/agents/)  
* [OpenAI: Assistants API (Tool Use)](https://platform.openai.com/docs/assistants/overview)

  #### 🛠️ Hands-on:

  Build an agent that books a meeting using Google Calendar API after confirming availability via email.  
  ---

  ## 4\. 🛠️ AI Engineer (Production Focus)

  *Ship AI systems that are fast, reliable, and cost-effective.*  
  ---

  🔧 Core Skills

  ### **1\.** AI Workflow Orchestration

* Chain LLMs, tools, memory, and logic  
  📚 Resources:  
* [LangChain: Expression Language (LCEL)](https://docs.langchain.com/docs/concepts/#langchain-expression-language)  
* [LlamaIndex: Pipelines](https://docs.llamaindex.ai/en/stable/module_guides/pipelines/)  
* [NoCode MBA: Build AI Workflows with Make](https://nocode.mba/guides/build-ai-workflows-using-make/)  
* [TeamAI: AI Automated Workflows](https://www.teamai.com/blog/how-to-set-up-ai-automated-workflows)  
  🔧 Tools:  
* langchain, llama-index, n8n, make.com, prefect  
  ---

  ### **2\.** Model Deployment & Versioning

* Serve models via APIs  
* Track versions, inputs, outputs  
  📚 Resources:  
* [Hugging Face Inference Endpoints](https://huggingface.co/inference-endpoints)  
* [BentoML: Model Serving](https://www.bentoml.com/)  
* [TorchServe](https://pytorch.org/serve/)  
  🛠️ Hands-on:  
  Wrap a fine-tuned model in BentoML and deploy it to AWS.  
  ---

  ### **3\.** Security & API Gateways

* Rate limiting, auth (API keys, OAuth), input sanitization  
  📚 Resources:  
* [AWS API Gateway \+ LLMs](https://aws.amazon.com/api-gateway/)  
* [Auth0: Secure AI APIs](https://auth0.com/)  
  ---

  ### **4\.** CI/CD for AI

* Test prompts, evaluate outputs, automate deployment  
  📚 Resources:  
* [PromptFlow (Microsoft)](https://github.com/microsoft/promptflow)  
* [Weights & Biases: Testing LLMs](https://wandb.ai/)  
* [Arize: LLM Evaluation](https://docs.arize.com/arize/)  
  🛠️ Hands-on:  
  Set up a GitHub Actions pipeline that runs prompt tests before deploying a new agent version.  
  ---

  ### **5\.** Cost & Latency Optimization

* Use smaller models (Phi-3, Gemma, Llama 3 8B), caching, batching  
  📚 Resources:  
* [Google: Gemma Models](https://blog.google/technology/gemma/)  
* [ServerlessLLM on GitHub](https://github.com/alexcw/ServerlessLLM) – *Run LLMs serverless on Cloudflare, Vercel*  
  🛠️ Hands-on:  
  Compare latency/cost of GPT-4 vs. Llama 3 8B via Groq or Together.ai.  
  ---

  ### **6\.** Responsible AI

* Avoid bias, protect privacy, ensure explainability  
  📚 Resources:  
* [Google: Responsible AI Practices](https://ai.google/responsibilities/responsible-ai-practices/)  
* [Microsoft: Responsible AI](https://www.microsoft.com/ai/responsible-ai)  
* [IBM: AI Fairness 360](https://aif360.mybluemix.net/)  
  ---

  ## 5\. 🧱 ML Engineer (Old-School but Essential)

  *For when LLMs aren’t enough — classification, forecasting, anomaly detection.*  
  ---

  🔧 Core Skills

  ### **1\.** Data Cleaning & Feature Engineering

  📚 Resources:  
* [DataCamp: Guide to Data Cleaning](https://www.datacamp.com/tutorial/data-cleaning-python)  
* [Feature Engineering Guide – DataCamp](https://www.datacamp.com/tutorial/feature-engineering)  
  🛠️ Hands-on:  
  Clean a messy dataset (e.g., user logs) and engineer features for churn prediction.  
  ---

  ### **2\.** Classical ML

  📚 Resources:  
* [XGBoost Docs](https://xgboost.readthedocs.io/)  
* [Scikit-learn Tutorials](https://scikit-learn.org/stable/tutorial/index.html)  
* [Coursera: Statistical Modeling](https://www.coursera.org/learn/statistical-modeling)  
  ---

  ### **3\.** Deep Learning

  📚 Resources:  
* [Deep Learning Tutorial – GeeksforGeeks](https://www.geeksforgeeks.org/deep-learning/)  
* [PyTorch Tutorials](https://pytorch.org/tutorials/)  
* [TensorFlow Guide](https://www.tensorflow.org/tutorials)  
  ---

  ### **4\.** MLOps

  📚 Resources:  
* [MLflow: Tracking & Deployment](https://mlflow.org/)  
* [Weights & Biases](https://wandb.ai/)  
* [Elastic: MLOps Pipeline Tutorial](https://www.elastic.co/guide/en/machine-learning/current/ml-getting-started.html)  
  🛠️ Hands-on:  
  Use MLflow to track experiments, log models, and deploy a scikit-learn model.  
  ---

  ## 🎯 Final Project: Build an AI Agent That Does Your Job

  Goal: Build a multi-agent system that:  
* Reads your emails  
* Summarizes key points  
* Books meetings  
* Writes status updates  
* Pulls data from your tools (Notion, Jira, etc.)  
  Use:  
* LLM \+ RAG \+ Function Calling \+ Memory \+ Orchestration  
  Deploy it. Monitor it. Iterate.  
  ---

  ## 📚 Bonus: Fast-Track Learning Path (4 Weeks)

|  |  |  |
| ----- | ----- | ----- |
| 1 | LLMs & Prompting | Master prompting, build a RAG chatbot |
| 2 | RAG & Vector DBs | Add chunking, indexing, retrieval |
| 3 | Agents & Workflows | Build a multi-agent researcher |
| 4 | Production AI | Deploy, secure, optimize, monitor |

  ---

  ## 🧰 Toolkit Summary

|  |  |
| ----- | ----- |
| LLMs | OpenAI, Anthropic, Gemini, Mistral, Llama 3 |
| Prompting | LangChain, LlamaIndex, PromptFlow |
| Vector DBs | Chroma, Pinecone, Weaviate, Qdrant |
| Fine-Tuning | Unsloth, PEFT, LoRA, QLoRA |
| Agents | AutoGen, LangChain Agents, CrewAI |
| Workflows | Make.com, n8n, Prefect |
| Deployment | BentoML, TorchServe, Hugging Face Inference |
| Monitoring | Arize, Weights & Biases, MLflow |



<img src="./DK2.png" width="512" height="512" alt="Don Knuth Sells out again - apologies to Doctor Fun"/>
(\*) Stolen from Doctor Fun
