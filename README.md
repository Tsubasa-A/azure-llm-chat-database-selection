# Azure LLM Chat Database Technology Selection

## Table of Contents
- 1. Introduction
- 2. Overview of the body received by inference AI models
- 3. Database definitions for storing chats in a Web SaaS architecture on Azure infrastructure
- 4. External requirements definition for synchronization

## 1. Introduction
> [!TIP]
> This article is based on the specifications of Azure, OpenAI, and browsers as of May 2026.

The high-level design summarized here is still an area that requires human decision-making and trial-and-error within the currently researched scope.
I believe this is not yet achievable even with recently popular tools such as Claude Code.
	
The following sample code is prepared for beginners who cannot yet conceptualize how to use an LLM API.
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/4050042/42720c58-84c5-4e26-8187-c2174cd00cb2.png)
	
Up to line 18, the code defines which AI model in which Azure tenant the request will be sent to.
Line 21 contains the prompt sent to the AI. It is the minimum code required to ask a question.
Line 29 defines the error message displayed when an exception occurs.
	
## 2. Overview of the body received by inference AI models
For most inference AI models, not limited to OpenAI, a response is generated when the request body contains the following three roles and their corresponding content.
    
| Role (OpenAI) | How the inference AI interprets it |
|---|---|
| system | Recognized as behavioral rules for the AI response |
| user | Recognized as a user statement |
| assistant | Recognized as the AI's own previous statement |
	
■Example body when sending a POST request to Azure OpenAI
At minimum, only the prompt is required. In other words, only `[messages > user+content]` is necessary.

```json
{
	  "messages": [
	    {
	      "role": "system",
	      "content": "あなたはお笑い芸人です。質問に1行で答えてください。"
	    },
	    {
	      "role": "user",
	      "content": "面白いことを3行で言って"
	    }
	  ],
	  "tools": [
	    {
	      "type": "function",
	      "function": {
	        "name": "handle_cost",
	        "parameters": {
	          "type": "object",
	          "properties": {
	            "cost": {
	              "type": "number",
	              "description": "最大文字数",
	              "const": 1000
	            }
	          },
	          "required": ["cost"]
	        }
	      }
	    }
	  ]
	}
```
	
■Response example
```json
{role: "assistant", content: "お笑い芸人とかけまして寿司屋とときます。その心は…どちらも見習いはうまいネタを提供できないでしょう。"}
```

> [!TIP]
> The design principle of `system` gives it higher priority than `user`, so in this example the response is typically returned in a single line.
> Older AI model versions may behave inconsistently and fail to follow the `system` instruction.
> Since `system` has the highest priority, developers typically define it as the AI behavior specification. System stability is maintained by preventing end users from modifying it.
> When configuring LLM behavior based on individual users, such as memory features in ChatGPT or Copilot, that data is stored in a separate memory layer with lower priority than `system`.
> Incidentally, when multiple `system` instructions conflict, the later-defined `system` instruction tends to take precedence.
> Conflict resolution between `system` instructions does not appear to be formally defined yet as a design principle, though it may become standardized in the future.

The LLM APIs called by systems do not internally retain past chat history. This is currently a common design across mainstream LLMs.
If responses should be generated based on previous interactions, the past messages must be included in every API request.
Therefore, the JSON must be persisted somewhere, and the main topic of this article is how that persistence should be designed.
The `tools` object inside the JSON has a deeply nested structure. Therefore, the entire JSON should be stored directly in the database.

> [!TIP]
> Although `assistant` represents the response, if it is modified and sent again via POST, the AI recognizes it as its own previous response.
	
■Example variable declaration for storing chat history in a database
```javascript
const messages = [
    {role: "system", content: "あなたはお笑い芸人です。質問に1行で答えてください。"},
    {role: "user", content: "面白いことを3行で言って"},
    {role: "assistant", content: "お笑い芸人とかけまして寿司屋とときます。その心は…どちらも見習いはうまいネタを提供できないでしょう。"}
]
```
	
## 3. Database definitions for storing chats in a Web SaaS architecture on Azure infrastructure
### 1. Non-functional requirements [Should chats be stored in the system database?]
The decision should be made from two perspectives: whether chats may contain confidential information, and storage cost considerations.
To control storage costs, separate design considerations are required for summarization, structuring, and deletion of old chats.

The available options are as follows:
  - Store in the system database
	→ Store as plaintext or encrypted
  - Store in the browser storage area of the user's local environment
    → Store in IndexedDB or OPFS

> [!TIP]
> The reason JSON is managed in a database rather than directories is to safely and accurately handle large-scale read/write operations when data volume increases.

> Browsers (Web SaaS) cannot access local device directories directly.
> In modern installable application architectures, UI layers are often implemented using Electron or Tauri with "HTML, CSS, and TypeScript" to reduce development cost, while integrating with lightweight SQLite databases.
  
### 2. Architecture requirements when storing in the system database [Which database should be selected?]
The recommended resources are as follows:
  - PostgreSQL
  - CosmosDB

The reason is that the following two LLM-related capabilities are more mature than in other Azure RDB products:
  - JSONB: Allows JSON structures to be stored without modification and supports advanced path-based searches.
  - Embedding vector: Quantifies semantic relationships between chats and words during storage and retrieval, enabling semantic similarity searches. This makes it easier to associate user prompts with semantically similar chats. Since vectors are persistently stored, unnecessary data cleanup must be handled separately.

There are three differences between PostgreSQL and CosmosDB:
  - PostgreSQL is generally less expensive. CosmosDB may distribute data across multiple servers internally even when partitioning is used. Cross-chat searches can therefore incur multi-server execution costs, and CosmosDB tends to be more expensive due to its advanced capabilities.
  - CosmosDB tends to provide lower latency under massive access loads.
This is because CosmosDB has stronger auto-scaling capabilities than many other databases based on data volume and workload.
  - While behavior depends on actual database usage patterns, the following tendencies are commonly observed:
CosmosDB tends to be faster for single-chat searches.
PostgreSQL tends to be faster for searches across multiple chats.
		
### 3. Architecture requirements when not storing in the system database [Which storage technology should be selected?]
  - Recommended technologies when storing data on local devices (Windows, Mac, iPhone, etc.) are as follows:
      - Browser-native IndexedDB + language libraries
      - Browser-native OPFS + SQLite WASM
  
  - From an implementation difficulty perspective, simple chat persistence can be achieved using only IndexedDB. It is relatively easy to implement.
However, if more advanced capabilities are required (local RAG, vector search, high-speed full-text search, large chunk storage, etc.), one of the above approaches becomes necessary. The implementation difficulty is comparable to setting up a local MySQL database server, so it is not particularly intimidating.

  - As of 2026, the question of which approach provides greater stability is also related to why developers choose SQLite WASM and how they evaluate the development experience.

> [!TIP]
> Historically speaking, IndexedDB is a mature technology and operates stably on major browsers unless extremely outdated versions are used.
> IndexedDB is essentially an object-based storage mechanism similar to JSON that only provides some database-like parameters.
> Libraries that enhance its database-like capabilities (examples: Dexie, RxDB, PouchDB) have been stable and widely used for many years.
> Since around 2024, most major browsers have supported a database engine called SQLite WASM.
> It is used together with OPFS, a long-standing browser-standard directory management feature.
		
> Most capabilities of SQLite WASM can already be achieved with existing technologies, but SQLite WASM is a pure database engine, resulting in cleaner code and implementation design.
> However, the ecosystem is currently in a transitional phase, and the stability of older technologies remains attractive.

> Especially when adopting SQLite WASM, validation across major browsers is required after implementation.
> Naturally, development companies must also verify behavior across OS versions and browser versions.
> Among Edge, Chrome, and Safari, which are commonly considered for compatibility guarantees, Safari is often said to be the most likely to exhibit compatibility issues during testing.

- There are two points worth explaining from the end-user perspective. Both approaches behave similarly.
    - Users do not need to be aware of the underlying technology during usage.
No initial configuration is required on the end-user side.
    To explain further, IndexedDB and OPFS are standard browser features.
SQLite WASM can be invoked on the backend side similarly to ordinary libraries.

    - From a programmer's perspective, the method of data access differs.
IndexedDB uses API calls because it is not a pure database engine. Even with additional libraries, the experience is conceptually similar.

      ```javascript
      store.put(...)
      ```
      
      SQLite WASM executes database queries.
      ```sql
      SELECT * FROM messages WHERE role='user'
      ```

## 4. External requirements definition for synchronization
When both Web SaaS and desktop applications exist and store chats, the synchronization options are as follows:
  - Synchronize. In case of conflict, either the cloud or the local copy is treated as authoritative. Alternatively, rules such as last updated timestamp may take precedence.
  - Synchronize. In case of conflict, both cloud and local copies are treated as authoritative, and differences are merged.
  - Do not synchronize

> [!TIP]
> As of 2026, IndexedDB and OPFS data are stored only in the local environment across all browsers.
> Browser features such as password synchronization can store data in the cloud and share it across devices, but these storage mechanisms do not use the same synchronization model.