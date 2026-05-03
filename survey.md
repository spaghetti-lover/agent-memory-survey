# Define scope
- Problem:
- Input:
    - RocketChat
    - Gmail
    - Claude sessions files
- Output:
- Constraints:
- Success metric:

# Overview

## Concept
### Storage
- Flat Memory: chunk sets, dialogue logs, experience pools
- Planar Memory: tree, graph
- Hierarchical Memory: pyramids, multi-layer graph

### Type of memory
- Working memory: Những thứ đang suy nghĩ ngay lúc này
- Procedural memory: Những kỹ năng đã thành phản xạ
- Semantic memory: Những kiến thức chung về thế giới
- Episodic memory: Ký ức về sự kiện cụ thể

## Benchmark

These are two most common benchmark for Agent Memory:
- [LoCoMo](https://github.com/snap-research/locomo.git)


- [LongMemVal](https://github.com/xiaowu0162/LongMemEval.git)

## Sota System
## Mem0
### How user interact with system

You have to handle logic to call API on your own

```mermaid
sequenceDiagram
    participant User
    participant App as Your Application
    participant Memory as Mem0 Memory

    Note over User,Memory: Session 1 – onboarding
    User->>App: "I'm a vegetarian and I love hiking"
    App->>Memory: add(messages, user_id="u1")
    Memory-->>App: [{ memory: "User is vegetarian" }, { memory: "User loves hiking" }]
    App-->>User: "Got it, I'll keep that in mind!"

    Note over User,Memory: Session 2 – personalized response
    User->>App: "Suggest me a weekend plan"
    App->>Memory: search("weekend plan", user_id="u1")
    Memory-->>App: [vegetarian, hiking memories + scores]
    App-->>User: "How about a hiking trail + vegetarian picnic?"

    Note over User,Memory: Session 3 – user corrects info
    User->>App: "Actually I eat fish now"
    App->>Memory: update(memory_id, "User eats fish, no red meat")
    Memory-->>App: updated successfully

    Note over User,Memory: Session 4 – user leaves
    User->>App: "Delete all my data"
    App->>Memory: delete(memory_id) × n
    Memory-->>App: deleted successfully
    App-->>User: "All your memories have been removed."

```

### `add()` - infer=True
```mermaid
sequenceDiagram
    participant Caller
    participant Memory
    participant EmbedModel
    participant VectorStore
    participant LLM
    participant EntityStore

    Caller->>Memory: add(messages)

    Note over Memory,VectorStore: Retrieve relevant memories
    Memory->>EmbedModel: embed(messages)
    Memory->>VectorStore: search(vectors, top_k=10)
    VectorStore-->>Memory: existing_memories

    Note over Memory,LLM: LLM fact extraction
    Memory->>LLM: extract_facts(messages + existing_memories)
    LLM-->>Memory: [facts...]

    Note over Memory: MD5 dedup + BM25 lemmatize
    Memory->>Memory: skip duplicates, normalize text

    Note over Memory,VectorStore: Batch embed & insert
Memory->>EmbedModel: embed_batch(facts)
    Memory->>VectorStore: insert_batch(vectors)

    Note over Memory,EntityStore: Entity linking (threshold ≥ 0.95)
    Memory->>EntityStore: search(entities)
    alt match found
        Memory->>EntityStore: update(link memory_id)
    else
        Memory->>EntityStore: insert(new entity)
    end

    Memory-->>Caller: [{ id, memory, event="ADD" }]

```

> So if the the duplicated memory is out of top 10 of memory retrieval, it can not be detected
=> Maybe a hybrid search (BM25 + vector search) will be more suitable

> How the case that two entity have the same name "DucAnh". Did the memories of those two entities merged into just 1 entity? How can we uniquely identify entities?
=> Need an identity resolution service

---

### `add()` — infer=False (raw insert)

```mermaid
sequenceDiagram
    participant Caller
    participant Memory
    participant EmbedModel
    participant VectorStore
    participant SQLite

    Caller->>Memory: add(messages, infer=False)

    Note over Memory,SQLite: Direct store (no LLM extraction)
    loop each non-system message
        Memory->>EmbedModel: embed(content)
        Memory->>VectorStore: insert(vector, payload)
        Memory->>SQLite: log history (event="ADD")
    end

    Memory-->>Caller: [{ id, memory, event="ADD" }]

```

---

### `search()`

```mermaid
sequenceDiagram
    participant Caller
    participant Memory
    participant EmbedModel
    participant VectorStore
    participant EntityStore
    participant Reranker

    Caller->>Memory: search(query, top_k, filters)

    Note over Memory: BM25 lemmatize + entity extract
    Memory->>EmbedModel: embed(query)

    Note over Memory,VectorStore: Hybrid search (over-fetch ×4)
    Memory->>VectorStore: semantic_search(vector, top_k×4)
    Memory->>VectorStore: bm25_search(lemmatized_query)

    Note over Memory,EntityStore: Entity boost
    loop each query entity
        Memory->>EntityStore: search(entity_vector, threshold≥0.5)
        EntityStore-->>Memory: linked_memory_ids + boost_score
    end

    Note over Memory: Additive score fusion + threshold filter
    Memory->>Memory: combined = semantic + bm25 + entity_boost

    alt rerank=True
        Memory->>Reranker: rerank(query, memories)
    end

    Memory-->>Caller: [MemoryItem { id, memory, score }]
```

#### Cach tinh entity boost
1. Lấy điểm Vector (Base Score): Truy vấn được so sánh với Vector Store bằng Cosine Similarity để thu được vector_score (thường từ 0 đến 1).
2. Khớp thực thể (Graph Search): Hệ thống trích xuất thực thể từ truy vấn và tìm các nút/cạnh tương ứng trong Graph Store (ví dụ: Neo4j). Quá trình này trả về danh sách các memory_id có chứa các thực thể này.
3. Cộng điểm (Boost): Duyệt qua kết quả của Vector Store, nếu memory_id cũng xuất hiện trong kết quả của Graph Store (tức là có chứa chi tiết thực thể trùng khớp), hệ thống sẽ cộng thêm một hằng số (thường cấu hình mặc định là 0.1 hoặc quy định trong config của Reranker/Graph) vào điểm gốc.

=> Kết quả là một bộ nhớ dù có độ tương đồng ngữ nghĩa (vector) thấp hơn một chút nhưng lại chứa chính xác thực thể (entity) thì sẽ có tổng điểm cao hơn và ưu tiên hiển thị trước

---

### `update()`

```mermaid
sequenceDiagram
    participant Caller
    participant Memory
    participant EmbedModel
    participant VectorStore
    participant SQLite
    participant EntityStore

    Caller->>Memory: update(memory_id, data)
    Memory->>EmbedModel: embed(data)
    Memory->>VectorStore: update(vector, payload)
    Memory->>SQLite: log history (old → new)

    Note over Memory,EntityStore: Entity relinking
    Memory->>EntityStore: remove old entity links
    Memory->>Memory: extract new entities
    loop each new entity
        Memory->>EntityStore: search(threshold≥0.95)
        alt match found
            Memory->>EntityStore: update links
        else
            Memory->>EntityStore: insert new entity
        end
    end

    Memory-->>Caller: update success

```

---

### `delete()`

```mermaid
sequenceDiagram
    participant Caller
    participant Memory
    participant VectorStore
    participant SQLite
    participant EntityStore

    Caller->>Memory: delete(memory_id)
    Memory->>VectorStore: delete(memory_id)
    Memory->>SQLite: log history (event="DELETE")

    Note over Memory,EntityStore: Entity cleanup
    Memory->>EntityStore: list all linked entities
    loop each entity
        alt no remaining links
            Memory->>EntityStore: delete(entity)
        else
            Memory->>EntityStore: update(remove memory_id from links)
        end
    end

    Memory-->>Caller: "Memory deleted successfully"
```

### Some drawbacks
- `remove old entity link` logic is not robust:
    - List all entity within scope (user_id, agent_id, run_id) with top_k = 10000
    - Loop through each entity, check if `memory_id` live inside entity's `linked_memory_ids`
    - If exist, delete/update entity with new memory list

    => We can solve this by creating a `linked_entity_ids` for each memory



## Zep

### How user interact with system

```mermaid
sequenceDiagram
    actor User
    participant Agent
    participant Memory as Memory Store (SQL)
    participant KG as Knowledge Graph
    participant LLM

    Note over Agent,KG: Every turn: read memory first
    Agent->>Memory: Get last N messages
    Agent->>KG: Get relevant facts (using recent msgs as query)
KG-->>Agent: facts extracted from past conversations
    Memory-->>Agent: recent message history

    Agent->>LLM: system prompt + facts + history + user message
    LLM-->>Agent: response

    Note over Agent,KG: Every turn: write memory after
    Agent->>Memory: Store [user msg, assistant msg]
    Agent->>KG: Ingest same messages
    KG-->>KG: Extract entities & relationships (async)

    Agent-->>User: response
```

---
Knowledge graph engine mechanism

### `add_episode()`

```mermaid
sequenceDiagram
    participant Caller
    participant Graphiti
    participant LLM
    participant Embedder
    participant GraphDB

    Caller->>Graphiti: add_episode(name, episode_body, reference_time, group_id)

    Note over Graphiti,GraphDB: Load context
    Graphiti->>GraphDB: retrieve_episodes() — last N episodes before reference_time
    GraphDB-->>Graphiti: previous_episodes[]

    Note over Graphiti,LLM: Step 1 — Entity extraction
    Graphiti->>LLM: extract_nodes(episode + previous_episodes)
    LLM-->>Graphiti: extracted_nodes[] (name, type, episode_indices)

    Note over Graphiti,GraphDB: Step 2 — Node deduplication
    Graphiti->>Embedder: embed(node names)
    Embedder-->>Graphiti: name_embeddings[]
    Graphiti->>GraphDB: cosine search for candidate nodes per extracted node
    GraphDB-->>Graphiti: candidate_nodes[]
    Graphiti->>Graphiti: _resolve_with_similarity() — deterministic name/type match
    alt unresolved nodes remain
        Graphiti->>LLM: _resolve_with_llm() — LLM dedup
        LLM-->>Graphiti: uuid_map (extracted uuid → canonical uuid)
    end

    Note over Graphiti,LLM: Step 3 — Relationship extraction
    Graphiti->>LLM: extract_edges(episode, resolved_nodes)
    LLM-->>Graphiti: raw_edges[] (subject, relation, object)
    Graphiti->>Graphiti: resolve_edge_pointers() via uuid_map

    Note over Graphiti,GraphDB: Step 4 — Edge deduplication & invalidation
    Graphiti->>Embedder: embed(edge facts)
    Embedder-->>Graphiti: fact_embeddings[]
    Graphiti->>GraphDB: get_between_nodes() + hybrid search for existing edges
    GraphDB-->>Graphiti: related_edges[], invalidation_candidates[]
    Graphiti->>LLM: resolve_extracted_edges() — DUPLICATE / CONTRADICTS / NEW
    LLM-->>Graphiti: resolved_edges, invalidated_edges (expired_at set), new_edges

    Note over Graphiti,LLM: Step 5 — Node attribute extraction
    Graphiti->>LLM: extract_attributes_from_nodes(nodes, new_edges)
    LLM-->>Graphiti: node summaries[]

    Note over Graphiti,GraphDB: Step 6 — Bulk persist
    Graphiti->>GraphDB: add_nodes_and_edges_bulk()
Note over GraphDB: upsert EpisodicNodes, EpisodicEdges,<br/>EntityNodes, EntityEdges,<br/>set expired_at on invalidated edges

    opt update_communities=True
        Graphiti->>LLM: update_community() per node
        LLM-->>Graphiti: refreshed community summary
        Graphiti->>GraphDB: save updated CommunityNode
    end

    Graphiti-->>Caller: AddEpisodeResults(episode, nodes, edges, communities)
```

> cái flow trống trùng khi add của Zep khá là cải tiến so với Mem0:
    - Gộp các node trùng lặp trong cùng 1 lần trích xuất sau khi goi LLM
    - Semantic Search
    - Deterministic Resolution (Giải quyết nhanh bằng thuật toán matching)
    - LLM Resolution (Ủy quyền cho LLM phân xử các ca "khó")
        + Gói các node unresolved cùng với các ứng viên (candidate nodes) của chúng, đính kèm thêm nội dung ngữ cảnh (episode_content).
        + Gửi tới LLM qua prompt dedupe_nodes.nodes.
        + LLM sẽ đóng vai trò trọng tài, đọc ngữ cảnh văn bản và xem xét attributes/summaries của candidate để phân xử:
            + Nhận định A: Đây là 2 cách gọi khác nhau của cùng 1 thực thể -> Trả về ID của candidate để Map lại (Duplicate).

            + Nhận định B: Đây là 2 thực thể hoàn toàn riêng biệt dù tên giống nhau -> Trả về ID âm (Tạo Node mới hoàn toàn).

---

### `search()` / `search_()`

```mermaid
sequenceDiagram
    participant Caller
    participant Graphiti
    participant Embedder
    participant GraphDB
    participant CrossEncoder

    Caller->>Graphiti: search(query, center_node_uuid?, group_ids?, num_results?)
    Graphiti->>Graphiti: choose SearchConfig<br/>center_node_uuid=None → EDGE_HYBRID_SEARCH_RRF<br/>center_node_uuid set → EDGE_HYBRID_SEARCH_NODE_DISTANCE

    Graphiti->>Embedder: embed(query)
    Embedder-->>Graphiti: query_vector

    par edge_search (candidate = 2×limit)
        Graphiti->>GraphDB: edge_fulltext_search() — BM25 on fact field
        GraphDB-->>Graphiti: bm25_edges[]
        Graphiti->>GraphDB: cosine similarity search on fact_embedding
        GraphDB-->>Graphiti: vector_edges[]
        Graphiti->>Graphiti: rrf() — Reciprocal Rank Fusion
        opt center_node_uuid set
            Graphiti->>GraphDB: node_distance_reranker() — boost by graph proximity
            GraphDB-->>Graphiti: reranked_edges[]
        end
        opt cross_encoder configured
            Graphiti->>CrossEncoder: rank(query, edge facts)
            CrossEncoder-->>Graphiti: neural reranked edges
        end
    and node_search
        Graphiti->>GraphDB: node_fulltext_search() + cosine search
        GraphDB-->>Graphiti: node candidates
        Graphiti->>Graphiti: rrf() / mmr() / cross_encoder rerank
and episode_search
        Graphiti->>GraphDB: episode_fulltext_search() + cosine search
        GraphDB-->>Graphiti: episode candidates
    and community_search
        Graphiti->>GraphDB: community_fulltext_search() + cosine search on name_embedding
        GraphDB-->>Graphiti: community candidates
        Graphiti->>Graphiti: rrf() / mmr() / cross_encoder rerank
    end

    Graphiti-->>Caller: SearchResults(edges, nodes, episodes, communities, scores)
```

> Mem0 chua cong bo cong thuc normalization nen ta chi biet ket qua la F(similarity score, bm25, entity boost). Zep thi su dung RFF de chuan hoa voi RFF(similarity score, bm25), cross-encoder (dai loai la dung LLM de rank dua tren cau query va edge facts) => cai thien tinh ngu nghia hon nhung ma ton token, hoac mmr() de tap trung vao do da dang hon => vi du: Cau hoi "top 10 co phieu cong ty cong nghe", neu k dung mmr() thi Apple se xuat hien nhieu do no gan lien voi tu khoa nay nhieu, nhung neu dung thi cung se co ca Microsoft, Nvidia,...


> Mot cai kha hay cua Zep la no support rerank theo khoang cach do thi:
    - Khi hệ thống phát hiện request tìm kiếm có đính kèm center_node_uuid, thay vì chỉ sắp xếp kết quả thuần túy dựa vào RRF (BM25 + Semantic), nó chuyển sang ưu tiên (hoặc áp dụng thêm) thuật toán đo lường khoảng cách đồ thị.
    - Graphiti sẽ gửi một truy vấn (Cypher/GQL) xuống Graph Database (Neo4j, FalkorDB...) để kiếm tra xem các Edge/Node kết quả vừa tìm ra nằm cách xa bao nhiêu "bước nhảy" (hops) so với center_node_uuid trên biểu đồ thực tế.
    + Nếu node đang xét giao tiếp trực tiếp (kết nối trực tiếp, khoảng cách = 1) với trọng tâm, nó được đánh điểm cao (score cao / distance ngắn) để đẩy vọt lên đầu danh sách (Boot by graph proximity).
    + Nếu node không có liên kết trực tiếp, khoảng cách của nó bị set thành Vô cực (float('inf')) và rớt xuống cuối.
    - Graph Database trả về danh sách đã được tính lại khoảng cách. Graphiti sử dụng danh sách này làm danh sách kết quả cuối cùng.
    Câu chuyện đằng sau (Tại sao lại có logic này?)
    Mục đích của việc này là để giải quyết bài toán Duy trì Ngữ cảnh (Maintain Context) trong hội thoại:
    Giả sử biểu đồ của bạn có hàng ngàn thông tin về "Sarah". Khi Agent đang nói chuyện về "Sarah (UUID: 123)" (đóng vai trò là center_node), và xuất hiện câu lệnh tìm nội dung "những chú chó yêu thích":
    Nếu chỉ có Semantic Search thuần túy, kết quả trả về có thể là "Chú chó của Bob", "Chú chó của Alice" do độ tương đồng chữ nghĩa rất cao.
Có thêm node_distance_reranker: Kết quả "Chú chó của Sarah" sẽ ngay lập tức được bẩy lên top 1 vì trên đồ thị thực tế, Node "Chó" nối trực tiếp (cách 1 hop) với Node "Sarah".
    Từ đó kết quả tìm kiếm không chỉ chính xác về mặt ngữ nghĩa, mà còn chính xác với vùng trọng tâm không gian đồ thị (Graph Space) mà ứng dụng đang quan tâm tới.

> Zep khac Mem0 o cho no khong chi tra ve cac memories lien quan de query, no con tra ve nnay de giup LLM ra ket qua meaningful hon
> ```
> {
>   "edges": [top 10 edges],
>   "nodes": [top 10 nodes],
>   "episodes": [top 10 episodes],
>   "communities": [top 10 communities]
> }
> ```
---

### `remove_episode()` (delete)

```mermaid
sequenceDiagram
    participant Caller
    participant Graphiti
    participant GraphDB

    Caller->>Graphiti: remove_episode(episode_uuid)

    Graphiti->>GraphDB: EpisodicNode.get_by_uuid(episode_uuid)
    GraphDB-->>Graphiti: episode (with entity_edges list)

    Graphiti->>GraphDB: EntityEdge.get_by_uuids(episode.entity_edges)
    GraphDB-->>Graphiti: all referenced edges

    Note over Graphiti: filter edges_to_delete — keep only edges<br/>where edge.episodes[0] == episode_uuid<br/>(co-mentioned edges are spared)

    Graphiti->>GraphDB: get_mentioned_nodes() via MENTIONS edges
    GraphDB-->>Graphiti: all EntityNodes linked to episode

    loop each mentioned node
        Graphiti->>GraphDB: COUNT MENTIONS edges across all episodes
        GraphDB-->>Graphiti: episode_count
        Graphiti->>Graphiti: add to nodes_to_delete if episode_count == 1
    end

    Graphiti->>GraphDB: Edge.delete_by_uuids(edges_to_delete)
    Graphiti->>GraphDB: Node.delete_by_uuids(nodes_to_delete)
    Graphiti->>GraphDB: episode.delete()

    Graphiti-->>Caller: removed
```

---

### update (no dedicated method)

Graphiti has **no** `update()`. Updates happen through one of three patterns:

```mermaid
sequenceDiagram
    participant Caller
    participant Graphiti
    participant LLM
    participant GraphDB

    alt Pattern 1 — Re-ingest (soft update, recommended)
        Note over Caller,GraphDB: Let dedup + bi-temporal invalidation handle it
        Caller->>Graphiti: add_episode(corrected_content, reference_time=now)
        Graphiti->>LLM: extract & resolve nodes/edges as normal
        LLM-->>Graphiti: edge marked CONTRADICTS existing fact
        Graphiti->>GraphDB: set expired_at=now on old edge, insert new edge (valid_at=now)
        Graphiti-->>Caller: old fact expired, new fact live

    else Pattern 2 — Hard replace (remove + re-add)
        Caller->>Graphiti: remove_episode(old_episode_uuid)
Graphiti->>GraphDB: hard-delete episode, owned edges, orphan nodes
        GraphDB-->>Graphiti: deleted
        Caller->>Graphiti: add_episode(corrected_content)
        Graphiti->>LLM: full extraction pipeline
        Graphiti->>GraphDB: bulk upsert
        Graphiti-->>Caller: clean replacement done

    else Pattern 3 — Direct triplet upsert (no LLM, surgical)
        Caller->>Graphiti: add_triplet(source_node, edge, target_node)
        Graphiti->>GraphDB: resolve nodes (cosine dedup), upsert (node, edge, node)
        GraphDB-->>Graphiti: persisted
        Graphiti-->>Caller: AddTripletResults(edges, nodes)
    end
```

---

### Some drawbacks

- **No dedicated `update()`** — callers must choose between re-ingesting (pattern 1, preserves history via `expired_at`) or hard remove + re-add (pattern 2, destroys history). There is no atomic "update this fact" API.

- **`remove_episode()` orphan check is O(n) per node**:
    - For each mentioned node, issues a separate `COUNT MENTIONS` query to the DB
    - With many nodes per episode this becomes N sequential round-trips
    - Could be solved by one batch query: `MATCH (e:Episodic)-[:MENTIONS]->(n) WHERE n.uuid IN $uuids RETURN n.uuid, count(e)`

- **Edge invalidation relies on LLM judgment** — whether a new fact CONTRADICTS or DUPLICATES an existing one is decided per edge pair by an LLM call. Hallucinations or context-window limits can cause incorrect invalidations or missed contradictions.

- **Community search is name-only** — `community_fulltext_search` and `community_similarity_search` operate only on `community.name`, not on `community.summary`. A query semantically matching a community's content but not its name will miss it.

- **Bi-temporal graph bloat** — invalidated edges are never hard-deleted; they remain with `expired_at` set. Over time, a frequently updated graph accumulates large numbers of expired edges that every query must filter out.
t

## Highsight
### User interaction flow
```mermaid
sequenceDiagram
    autonumber
    actor User as Người dùng
    participant App as Ứng dụng / AI Agent
    participant HS as HindSight (Bộ nhớ)
    participant LLM as Mô hình ngôn ngữ (LLM)

    User->>App: Gửi câu hỏi / Yêu cầu

    rect rgb(0, 100, 200, 0.1)
    Note right of App: BƯỚC 1: TRUY XUẤT KÝ ỨC (RECALL)
    App->>HS: Gọi API Recall (Query: "...")
    HS-->>App: Tích hợp ngữ nghĩa/đồ thị & trả về Ký ức / Sự kiện
    end

    rect rgb(200, 100, 0, 0.1)
    Note right of App: BƯỚC 2: TỔNG HỢP & PHẢN HỒI
    App->>LLM: Gửi Prompt (Câu hỏi gốc + Ký ức từ HindSight)
LLM-->>App: Trả về câu trả lời đã nắm bắt context từ quá khứ
    end

    App-->>User: Hiển thị kết quả

    rect rgb(0, 150, 50, 0.1)
    Note right of App: BƯỚC 3: GHI NHỚ LẠI (RETAIN)
    App->>HS: Gọi API Retain (Lưu lại thông tin hội thoại mới)
    Note over HS: Phân tích ẩn, trích xuất Facts, Entities<br/>và cập nhật Đồ thị liên kết & Vector DB
    end
```

### Recall and Retain
```mermaid
sequenceDiagram
    autonumber
    actor App as Client Application
    participant API as API Server
    participant DB as PostgreSQL (pgvector)
    participant Reranker as Cross-Encoder Model
    participant Extractor as LLM (JSON Structured)

    rect rgb(240, 248, 255)
    Note over App, Extractor: Phase 1: Advanced Retrieval (Recall)
    App->>API: Send Query (e.g., "Where does John work?")

    par Multi-Threaded Retrieval
        API->>DB: 2a. Vector Search (Semantic/Cosine)
        API->>DB: 2b. Keyword Search (BM25/TF-IDF)
        API->>DB: 2c. Graph Traversal (Node Expansion)
    end
    DB-->>API: Return 3 divergent result lists (Top 50 each)

    Note over API: Technique 4: Reciprocal Rank Fusion (RRF)<br/>Mathematically merge lists based on rank positions

    API->>Reranker: Send Top 50 fused candidates + Original Query
    Note over Reranker: Technique 5: Two-Stage Retrieval<br/>Compute deep cross-attention scores for exact relevance
    Reranker-->>API: Return Top 5 perfectly matched facts
    API-->>App: Return precise context for prompt injection
    end

    rect rgb(245, 255, 245)
    Note over App, Extractor: Phase 2: Advanced Ingestion (Retain)
    App->>API: Save new memory (e.g., "John moved to Google")
    API->>Extractor: Request extraction enforcing Pydantic JSON Schema
    Note over Extractor: Technique 2: Single-Pass Extraction<br/>Extract Facts, Entities, and Graph Edges in one API call
    Extractor-->>API: Return strict JSON output {facts, entities, edges}

    Note over API: Technique 3: Entity Resolution<br/>Lexical & Vector deduplication against existing DB nodes

    API->>DB: Insert deduplicated Entities (Graph Nodes)
    API->>DB: Insert Relationships (Graph Edges)
    API->>DB: Insert Facts & corresponding Vector Embeddings
    Note over DB: Technique 1: Hybrid Storage<br/>Atomic commits mapping vectors & graphs in one SQL DB

    DB-->>API: Transaction Committed
    API-->>App: 200 OK (Memory successfully stored)
    end
```

#### Các kỹ thuật cốt lõi (Core Techniques)
Để hệ thống hoạt động chính xác và hiệu quả như biểu đồ trên, HindSight áp dụng 5 kỹ thuật nâng cao sau:

##### Kỹ thuật 1: Hybrid Storage (Kho lưu trữ Lai)
Thay vì sử dụng các cơ sở dữ liệu rời rạc cho từng loại dữ liệu (như Neo4j cho Graph, Pinecone cho Vector), HindSight lưu trữ tất cả trên một hệ quản trị duy nhất: PostgreSQL với extention `pgvector`.
*   **Cách hoạt động**: Lưu Text Text nguyên bản, Vector Embeddings, và Đồ thị (Nodes & Edges) rải rác trên các bảng khác nhau (nhưng có JOIN khóa ngoại với nhau).
*   **Lợi ích**: Đảm bảo tính nhất quán dữ liệu (ACID). Có thể dùng SQL tiêu chuẩn để kết hợp tìm kiếm ngữ nghĩa với việc đi dọc theo các mối quan hệ (Graph traversal) trong cùng một query.

##### Kỹ thuật 2: Single-Pass Extraction (Trích xuất một chạm)
Ở giai đoạn Ghi nhớ (Retain), thay vì tốn tiền và thời gian gọi LLM nhiều lần (một lần tóm tắt, một lần trích xuất từ khóa...), hệ thống ép LLM thực hiện tất cả qua một lượt duy nhất thông qua _Structured Outputs_ (Ví dụ: Pydantic JSON Schema).
*   **Cách hoạt động**: Prompt đưa ra nguyên tắc bắt buộc LLM phải trả về 1 cục JSON cố định với 3 mảng: `facts` (sự thật tổng quát), `entities` (thực thể đích danh tĩnh), `edges` (mối liên kết giữa các thực thể).
*   **Lợi ích**: Tiết kiệm API costs gấp 3 lần, tăng tốc độ xử lý và dập tắt hoàn toàn rủi ro LLM "tự biên tự diễn" định dạng string rác.

##### Kỹ thuật 3: Entity Resolution (Phân giải/Gộp thực thể)
Ngăn chặn cơ sở dữ liệu bị "rác hóa" bởi các thực thể trùng lặp theo thời gian (ví dụ hôm qua lưu thực thể "JS", nay lại lưu thêm "JavaScript").
*   **Cách hoạt động**: Khi một thực thể mới chuẩn bị được thêm vào Graph, nó phải đi qua bộ lọc: Đầu tiên là so sánh chính tả (Lexical/Levenshtein). Nếu không khớp, tiếp tục lấy khoảng cách Vector của từ mới so với các từ cũ trong CSDL. Nếu khoảng cách siêu gần (Cosine Similarity > 0.85), chúng bị xác định là một và bị gộp (Deduplication).
*   **Lợi ích**: Đồ thị tri thức (Knowledge Graph) liên tục được làm sạch, tập trung và thu gọn. Trí nhớ dài hạn không bị phình to vô ích.

##### Kỹ thuật 4: Reciprocal Rank Fusion - RRF (Hợp nhất theo thứ hạng)
Hệ thống sử dụng nhiều máy tìm kiếm khác nhau (Vector tìm ý nghĩa, BM25 tìm từ khoá chính xác, Graph tìm theo liên kết lưới). Điểm số trả về của các máy này là khác nhau hoàn toàn (một bên chấm tỷ lệ %, một bên chấm điểm tần suất TF-IDF), không thể đem cộng vào nhau được.
*   **Cách hoạt động**: Thuật toán RRF xóa bỏ điểm gốc tự nhiên, chỉ quan tâm đến thứ hạng (VD: Ký ức A xếp thứ 2 ở máy Vector, nhưng văng khỏi top 50 ở máy BM25. Ký ức B đứng thứ 3 ở Vector và hạng 1 ở BM25. Công thức toán RRF sẽ cộng dồn rank và công nhận B là kết quả uy tín hơn).
*   **Lợi ích**: Dung hòa ưu nhược điểm của các cỗ máy tìm kiếm. Đảm bảo Ký ức trả về có cả sự liên quan ngữ cảnh lẫn chi tiết từ vựng khớp hoàn hảo.

##### Kỹ thuật 5: Two-Stage Retrieval (Truy xuất hai giai đoạn)
Các hệ vector thông thường (Bi-encoder) rất tốc độ để quét 1 triệu tài liệu nhưng chúng không hiểu cụm từ đảo ngược (Ví dụ: "Người giúp việc" vs "Việc giúp người").
*   **Cách hoạt động**:
    1. Bước quét nhanh: Dùng Vector DB lọc từ 1 triệu ký ức xuống chỉ còn Top 50.
    2. Bước chuyên sâu (Chính là Technique 5): Quẳng Top 50 này qua một mô hình Cross-encoder độc lập. Cross-encoder đọc câu hỏi và từng kết quả trong Top 50 _cùng một lúc_, soi chiếu từng chủ vị, cấu trúc câu để xếp hạng (Rerank) lại.
*   **Lợi ích**: Đẩy lùi các kết quả "trùng lặp từ nhưng ngược nghĩa" xuống mốc dưới cùng. Chỉ để lại top 5 kết quả có ý nghĩa phản hồi sâu sắc nhất để đưa về cho LLM tham khảo (Prompt Injection), giải quyết triệt để vấn đề RAG trả lời lan man, sai sự thật (Hallucination).


## GoClaw

![image](https://hackmd.io/_uploads/r12PTHPp-l.png)

### User Interaction Overview
```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Pipe as Agent Pipeline
    participant L0 as L0: AutoInjector
    participant MemTool as L1/L2: Memory & KG Tools
    participant Bus as DomainEventBus
    participant Worker as Background Workers
    participant DB as PostgreSQL (pgvector + FTS)

    rect rgb(240, 248, 255)
    Note over User, DB: Phase 1: Context Retrieval & Active Turn
    User->>Pipe: Gửi tin nhắn

    Pipe->>L0: Trigger AutoInject(recent_context, user_msg)
    Note over L0, DB: Technique 1: FTS-Biased Hybrid Search<br/>Kết hợp FTS (0.7) + Vector (0.3)
    L0->>DB: Tìm kiếm abstract của các session cũ
    DB-->>L0: Trả về L0 abstracts
    L0-->>Pipe: Tiêm "Memory Context" vào System Prompt

    Pipe->>Pipe: Agent Loop (Suy nghĩ/Gọi Tool)

    opt L1 Explicit Search (Khi Agent chủ động tìm bộ nhớ)
        Pipe->>MemTool: Call memory_search(query)
        MemTool->>DB: Tìm kiếm hybrid trên memory_chunks
        DB-->>MemTool: Snippets
        MemTool->>DB: UPDATE recall_score
        Note over DB: Technique 5: Recall Scoring<br/>Chấm điểm tần suất sử dụng ký ức
MemTool-->>Pipe: Trả về văn bản ký ức chi tiết
    end

    opt L2 Knowledge Graph Traversal (Chủ động tìm KG)
        Pipe->>MemTool: Call knowledge_graph_search(entity_id)
        Note over MemTool, DB: Technique 2: Single-Query Multi-Hop Traversal<br/>Duyệt đồ thị đệ quy bằng CTE
        MemTool->>DB: Truy vấn đệ quy lấy nodes & edges
        DB-->>MemTool: Trả về dữ liệu mảng đồ thị đa bước
        MemTool-->>Pipe: Trả về ngữ cảnh đồ thị
    end

    Pipe-->>User: Trả lời người dùng
    end

    rect rgb(245, 255, 245)
    Note over Pipe, DB: Phase 2: Post-Session Consolidation & Extraction
    Pipe->>Bus: session.completed event

    Bus->>Worker: episodicWorker.Handle()
    Worker->>Worker: LLM tạo L0 abstract (1 câu) & L1 summary
    Worker->>DB: Lưu vào episodic_summaries
    Worker->>Bus: episodic.created event

    Bus->>Worker: semanticWorker.Handle()
    Note over Worker: Technique 3: Low-Temp Semantic Extraction<br/>Trích xuất Entities & Edges với Temp=0.2
    Worker->>Worker: Lọc facts có confidence >= 0.75
    Worker->>DB: Ingest Entities & Relations (L2)
    Note over DB: Technique 6: Temporal Graph State<br/>Gắn nhãn thời gian valid_from/valid_until
    Worker->>Bus: entity.upserted event

    Bus->>Worker: dedupWorker.Handle()
    Note over Worker, DB: Technique 4: Hybrid Entity Deduplication<br/>Gộp thực thể trùng lặp KNN + Jaro-Winkler
    Worker->>DB: Auto-merge hoặc gắn cờ chờ duyệt
    end
```

#### Các kỹ thuật cốt lõi (Core Techniques)
Để hệ thống bộ nhớ 3 lớp hoạt động chính xác và trơn tru tải cao, GoClaw áp dụng 6 kỹ thuật nâng cao sau:

##### Kỹ thuật 1: FTS-Biased Hybrid Search (Tìm kiếm lai thiên về từ khóa)
Ở lớp L0 (Working Memory) và L1 (Episodic Memory), hệ thống không phụ thuộc hoàn toàn vào Vector Search vì LLM thường cần truy vấn chính xác danh từ riêng.

- Cách hoạt động: PostgreSQL thực hiện song song cả Text Search (FTS) và Vector Embeddings. Thuật toán sau đó trộn kết quả theo tỷ lệ cứng: Score = FTS × 0.7 + Vector × 0.3.
- Lợi ích: Tối ưu tốc độ để tra cứu các mã định danh/tên riêng (nhờ trọng số FTS cao) trong khi vẫn bắt được nét nghĩa tương đồng của Vector, tránh việc "hiểu ý mà sai tên".

##### Kỹ thuật 2: Single-Query Multi-Hop Traversal (Duyệt đồ thị đa bước bằng một truy vấn)
Tại lớp L2 (Semantic Knowledge Graph), thay vì gọi database qua lại nhiều lần (N+1 query) để tìm bạn của bạn của bạn, GoClaw gom gọn vào một truy vấn SQL.
- Cách hoạt động: Sử dụng Recursive CTE (Truy vấn đệ quy) của PostgreSQL v5 với cơ chế chặn vòng lặp vô hạn (NOT id = ANY(path)). Đặt Timeout cứng 5 giây, quét sâu từ 3-5 tầng (depth) giới hạn.
- Lợi ích: Giải quyết bài toán đồ thị phức tạp ngay trong core của Postgres mà không cần hệ quản trị GraphDB chuyên dụng (như Neo4j), tối ưu cực hạn độ trễ cho Agent.

##### Kỹ thuật 3: Low-Temp Semantic Extraction (Trích xuất ngữ nghĩa cực chuẩn)
Khi đẩy dữ liệu từ L1 (Session Lịch sử) sang L2 (Knowledge Graph), dữ liệu phải đạt tính toàn vẹn rất cao, không được lẫn ảo giác (hallucination).

- Cách hoạt động: Cấu hình LLM với Temperature = 0.2 (Siêu thấp) kết hợp prompt ép xuất ra định dạng JSON cấu trúc chặt chẽ. Sau khi tách, code sẽ lọc bỏ toàn bộ các Entity/Relation có confidence < 0.75.
- Lợi ích: Knowledge graph sạch rác, các Facts được chắt lọc chuẩn xác, loại bỏ nguy cơ lưu nhầm thông tin không đáng tin cậy vào trí nhớ dài hạn.

##### Kỹ thuật 4: Hybrid Entity Deduplication (Khử trùng lặp thực thể theo nhóm lai)
Graph Database rất dễ bị phình to bởi các thực thể giống hệt nhau nhưng gõ cách điệu (vd: "Go lang" và "Golang").

- Cách hoạt động: Khi một thực thể L2 mới ra đời, nó chạy ngầm qua 2 thuật toán: Đầu tiên dùng K-Nearest Neighbors (KNN) dò xem Vector có gần nhau siêu sát không (similarity >= 0.98). Sau đó kết hợp so sánh mặt chữ bằng Jaro-Winkler (match >= 0.85). Nếu thỏa mãn cả 2, chúng tự động gộp (Auto-merge); nếu chỉ được ngưỡng 0.90, sẽ đưa vào danh sách chờ admin duyệt.
- Lợi ích: Giữ cho Knowledge Graph gọn gàng, không bị phân mảnh thông tin, giúp LLM nhìn được toàn cảnh về một object.

##### Kỹ thuật 5: Recall Scoring (Chấm điểm tín hiệu gợi nhớ)
Để phân loại "Ký ức quan trọng cần giữ" và "Chuyện vặt vãnh", hệ thống đánh giá tần suất dữ liệu được gọi lên từ L1.

- Cách hoạt động: Mỗi lần Tool memory_search trúng một chunk dữ liệu, hệ thống âm thầm cập nhật recall_score dựa trên trung bình động Welford (chạy trong mốc 0 đến 1). Lớp Dreaming Worker sau đó sẽ tự động tóm tắt các đoạn có điểm cao nhất thành tệp dài hạn thật cô đọng.
- Lợi ích: Bắt chước trí não con người: Chuyện gì hay nhớ tới thì in hằn sâu, chuyện gì không nhớ sẽ nhạt nhòa, tiết kiệm Context Window của LLM.

##### Kỹ thuật 6: Temporal Graph State (Trạng thái đồ thị theo trục thời gian)
Sự thật có thể thay đổi (Ví dụ: "Anh A làm ở X" (năm 2024), nhưng sang năm 2026 thì "Anh A làm ở Y").
- Cách hoạt động: Dùng phương pháp Time-traveling, gán thêm trường valid_from và valid_until trên toàn bộ Nodes và Edges của cấu trúc L2. Khi có Fact mới phủ định Fact cũ, Fact cũ được cập nhật thẻ valid_until = NOW() thay vì xóa đi.
- Lợi ích: Đảm bảo Agent không bị dính Hallucination về mốc thời gian, có thể truy vấn ngữ cảnh theo chính xác một thời điểm bất kỳ trong quá khứ (as_of timestamp query).