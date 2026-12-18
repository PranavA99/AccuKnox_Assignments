**ACCUKNOX ASSIGNMENT-2**

**Q1) Where would you rate yourself on (LLM, Deep Learning, AI, ML). A, B, C \[A = can code independently; B = can code under supervision; C = have little or no understanding\]**

**Ans)** I would rate myself an A, due to the fact that I have built multiple projects in AI and ML topics, as well as taken extracurricular coursework to improve my skills in this domain.

**Q2) What are the key architectural components to create a chatbot based on LLM? Please explain the approach on a high-level**

**Ans)** Assuming that this is only talking about the backend, and that the chatbot needs to be constrained on the information given by the organization, the chatbot can be created using *RAG (Retrieval-Augmented Generation)*.

1.  It would first involve splitting the required documents into chunks, which are then converted into *vector* *embeddings* by an *embedding model* (like nomic-embed-text by Ollama).
2.  These embeddings are then stored in specialized databases called *vector databases*. These databases also act as the retrievers for LLMs.
3.  When a user queries the LLM, the query is converted to a vector representation, which is then compared with the data in the vector database according to some distance metric, and the required context is augmented into the query before being passed to the LLM.

Depending on the use-case, RAG can be divided into *traditional* and *agentic* RAG. While traditional RAG uses a text splitter, a vector database, an embedding model and finally the LLM to find context-aware answers to user queries, agentic RAG can forego using a specific text splitter and embedding model in exchange for using tools and sub-agents that do particular tasks in the RAG lifecycle. Figure-1 shows the differences between traditional and agentic RAG.

![Figure : Traditional V/S Agentic RAG (Credits: Sumeet Agrawal)](./AccuKnox_Assignment2_images/image-001.gif)

**Q3) Please explain vector databases. If you were to select a vector database for a hypothetical problem (you may define the problem) which one will you choose, and why?**

**Ans)** Vector databases are databases that store, and search, data of a numerical array format called embeddings. Embeddings are high-dimensional vectors (tensors) that are obtained from data sources, like text, image, audio etc., that have been operated upon by a neural network called the *embedding model*. These embeddings can be categorised as unstructured data, and they are indexed in the database in such structures that the nearest neighbour of any particular embedding can be found quickly.

If I were to choose a vector database for my RAG-based application, I would, in most cases, choose *PGVector*. The main reason is that, being a PostgreSQL extension, it provides great scalability thanks to PostgreSQL having specialized deployment options in every major cloud platform (AWS, Azure, GCP). One instance can have about 1-10 million chunks, and since PostgreSQL can be scaled seamlessly throughout multiple servers, PGVector can practically store a large number of embeddings. In addition, one can have both structured and embedding data in the same database using PGVector, along with utilizing the structured schema that SQL is known for.