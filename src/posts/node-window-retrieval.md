---
title: Beyond Chunking - Why Nodes Matter When Scaling RAG Applications
date: 2026-11-29
summary: Data Modelling and Data Retrieval techniques
tags: AI, RAG, LLM Correctness, Data Engineerings
---
# 

*Designing a retrieval architecture that is easier to evolve, observe, and trust.*

When we build our first RAG application, the architecture usually feels straightforward. Load a few documents, split them into chunks, generate embeddings, store them in a vector database, and retrieve the most relevant chunks when a user asks a question.

For a proof of concept, that is a perfectly reasonable approach.

But as the application grows, the questions we need to answer start changing. Where did this answer come from? Which version of the policy did we retrieve? Can we update one document without rebuilding the entire index? Can we retrieve a precise sentence and still give the LLM enough surrounding context?

These are no longer just retrieval problems. They are data modeling problems.

This is where I find the concept of a **Node** particularly useful.

## A node is more than a chunk

A chunk is a piece of content. A node is an addressable object that represents that content along with its identity, metadata, and relationships.

In LlamaIndex, documents represent source data, while nodes represent smaller units derived from those sources. A node could represent a sentence, a paragraph, a section, or another type of content.

Think about the difference between storing a string and storing a structured record in a database. Both contain information, but the structured record allows us to identify, query, update, and relate that information to other records.

The same principle applies to RAG.

```text
Source Document
    |
    +-- Node A: identity + content + metadata
    +-- Node B: identity + content + metadata
    +-- Node C: identity + content + metadata
              |
              +-- Embedding / searchable representation
              +-- Connection to surrounding information
              +-- Reference to the source
```

Here is a simple example using LlamaIndex:

```python
from llama_index.core.schema import TextNode

node = TextNode(
    id_="hr-policy-v3-vacation-01",
    text="Employees receive 20 paid vacation days annually.",
    metadata={
        "source": "employee_handbook.pdf",
        "section": "Vacation Policy",
        "version": 3,
        "page": 12,
        "department": "HR",
    },
)

print(node.node_id)
print(node.text)
print(node.metadata)
```

Notice that we haven't generated an embedding yet. The node already has an identity and useful information about its origin. An embedding is one representation of the node that we can calculate later.

This distinction matters. Our knowledge model should not be defined entirely by whichever embedding model or vector database we happen to use today.

## 1. Identity makes knowledge manageable

Imagine a knowledge base with 100,000 documents. Some are updated every day, some are replaced, and some are deleted.

If we only think in terms of anonymous text chunks, it becomes difficult to determine which pieces came from a particular document and which vectors should be refreshed.

With source identities and node identities, we can design a predictable ingestion lifecycle:

- Track which nodes belong to a source document.
- Detect unchanged content and avoid redundant processing.
- Reprocess affected documents or nodes when content changes.
- Remove obsolete vectors and cached content.
- Trace a retrieved node back to a specific source and version.

For example, LlamaIndex provides document-aware ingestion management with a document store. Stable source IDs and content hashes allow unchanged inputs to be skipped, while changed documents can be processed again. When connected to a compatible vector store, the pipeline can support upserts.

This is not something a node automatically solves. We still need to design stable IDs, track revisions, and ensure that our document store, vector index, and caches remain consistent.

But nodes give us the granularity and identity necessary to build that behavior.

## 2. Metadata makes retrieval more expressive

Vector similarity answers a useful question: which content is semantically close to the query?

In an enterprise application, that is rarely the only question we need to ask.

Suppose a user asks about the current vacation policy. A vector search might find three excellent semantic matches: the current policy, an old policy, and a policy applicable to a different region.

The embeddings alone may not tell us which one is appropriate.

By modeling metadata at the node level, we can constrain retrieval by version, region, department, document type, or other relevant attributes.

```python
from llama_index.core.vector_stores import (
    MetadataFilter,
    MetadataFilters,
)

filters = MetadataFilters(
    filters=[
        MetadataFilter(key="department", value="HR"),
        MetadataFilter(key="version", value=3),
    ]
)

# Assuming the index uses a vector store that supports these filters.
retriever = index.as_retriever(
    similarity_top_k=5,
    filters=filters,
)
```

A real system would determine the applicable version dynamically instead of hardcoding it. It would also enforce authorization from trusted identity and access-control data, not from a user's prompt.

The point is that retrieval becomes a combination of semantic similarity and structured constraints. Metadata is not merely decorative; it can be part of our retrieval strategy.

Be deliberate about which metadata is included in embeddings or passed into the LLM. Operational identifiers, sensitive attributes, and internal bookkeeping may be useful to the application without being useful to the model.

## 3. Relationships allow context to be reconstructed

One of the limitations of conventional chunking is that splitting text can lose the structure connecting neighboring pieces of information.

Consider a policy represented by three nodes:

```text
Node A: Only full-time employees who have completed probation are eligible.
Node B: Employees receive 20 paid vacation days annually.
Node C: Unused vacation days may be carried forward, up to a maximum of five.
```

The semantic match for "How many vacation days do employees get?" may be Node B. But Nodes A and C contain important qualifications.

Instead of embedding all three sentences as a single large piece of text, we can model them individually and preserve relationships between them.

```python
from llama_index.core.schema import (
    TextNode,
    NodeRelationship,
    RelatedNodeInfo,
)

node_a = TextNode(
    id_="a",
    text="Only full-time employees who have completed probation are eligible.",
)

node_b = TextNode(
    id_="b",
    text="Employees receive 20 paid vacation days annually.",
)

node_b.relationships[NodeRelationship.PREVIOUS] = (
    RelatedNodeInfo(node_id=node_a.node_id)
)
node_a.relationships[NodeRelationship.NEXT] = (
    RelatedNodeInfo(node_id=node_b.node_id)
)
```

Relationships can represent source lineage, ordering, and hierarchical structure. They do not cause neighboring content to be retrieved automatically; a retrieval or postprocessing strategy must use them.

This opens up an interesting architectural choice. We can search at one level of granularity and reconstruct context at another.

## 4. Sentence Window Retrieval: a practical example of node modeling

Sentence Window Retrieval is a great demonstration of why I like separating the content we index from the context we generate with.

The approach is simple:

- Split a document into sentence-level nodes.
- Use the individual sentence as the primary semantic search unit.
- Store neighboring sentences separately as window metadata.
- Expand the matched node before passing context to the generator.

```text
Document:   S1    S2    S3    S4    S5    S6    S7
                              ^
                        Matched sentence

Window:           [S2    S3    S4    S5    S6]
                  |                         |
                  +---- Context for LLM ----+
```

Here is how that looks in LlamaIndex:

```python
from llama_index.core import Document, VectorStoreIndex
from llama_index.core.node_parser import SentenceWindowNodeParser
from llama_index.core.postprocessor import MetadataReplacementPostProcessor

document = Document(
    id_="employee-policy",
    text=(
        "Full-time employees qualify after probation. "
        "Employees receive 20 paid vacation days annually. "
        "Up to five unused days may be carried forward."
    ),
)

parser = SentenceWindowNodeParser.from_defaults(
    window_size=2,
    window_metadata_key="window",
    original_text_metadata_key="original_text",
)

nodes = parser.get_nodes_from_documents([document])

index = VectorStoreIndex(nodes)

query_engine = index.as_query_engine(
    similarity_top_k=2,
    node_postprocessors=[
        MetadataReplacementPostProcessor(
            target_metadata_key="window"
        )
    ],
)

response = query_engine.query(
    "How many vacation days do employees get, and who qualifies?"
)

print(response)
```

This example assumes an embedding model and LLM have been configured. With a window size of two, a matched sentence can be expanded with up to two sentences on each side, subject to document boundaries.

The benefit is not that sentences are universally better than chunks. It is that our search representation and generation context no longer have to be the same.

This introduces new tuning decisions, too. Sentence-level indexing can create more vectors than paragraph-level indexing. Larger windows can introduce noise, duplicate overlapping evidence, and increase prompt tokens.

I would benchmark those choices rather than assume the more sophisticated retrieval method is always better.

## 5. Nodes make retrieval strategies composable

Once the node becomes a common abstraction, we can build different retrieval strategies around it without rewriting the whole application.

For example:

| Strategy | Node modeling approach |
| --- | --- |
| Sentence window | Sentence nodes with surrounding context metadata |
| Hierarchical retrieval | Small child nodes linked to larger parent sections |
| Hybrid search | Lexical and vector representations associated with the same node |
| Reranking | Candidate nodes scored again for a particular query |
| Citation-aware generation | Nodes linked to source locations and versions |

A small node may be an excellent search target. A larger parent node might be better evidence for generation.

A node-based design gives us a way to represent both and decide when to move between them.

This is useful in long-form technical manuals, financial reports, policies, and other documents where meaning depends on a nearby definition, heading, exception, or qualifier.

## 6. Observability becomes more useful when evidence has identity

When a RAG response is incorrect, I don't want the only available debugging information to be the user's question and the final answer.

I want to know which nodes were considered, which ones were rejected, which were expanded, and what finally reached the LLM.

A useful retrieval trace might look like this:

```json
{
  "query_id": "q-1024",
  "retrieved": [
    {"node_id": "policy-v3-12", "score": 0.91},
    {"node_id": "policy-v3-13", "score": 0.87}
  ],
  "context_node_ids": ["policy-v3-11", "policy-v3-12", "policy-v3-13"],
  "source_version": 3,
  "retrieval_strategy": "sentence_window"
}
```

This is an illustrative application trace, not a built-in logging schema.

It allows us to investigate failures at a more meaningful level. For example, did the retriever miss the evidence entirely? Did expansion introduce conflicting information? Did the LLM ignore a restriction that was present in the final context?

We can then connect these traces to feedback functions such as Context Relevance, Groundedness, and Answer Relevance.

I would evaluate the raw retrieved nodes separately from the final expanded context. A sentence can be highly relevant to a query while its surrounding window contains distracting material. Measuring only one stage hides that distinction.

Node-level IDs also help us compare different retrieval experiments on the same corpus and build evaluations that reference expected evidence, provided we account for changes in node boundaries when the corpus is reprocessed.

## 7. What changes when we scale?

A node model is useful, but making it work at scale requires discipline.

Here are a few design choices I would make explicit early:

- **Granularity:** Choose sentence, paragraph, or section boundaries based on the corpus and query patterns.
- **Identity:** Define source and node IDs with deliberate revision semantics.
- **Storage:** Decide where canonical content, vectors, metadata, and relationships live. Avoid needless duplication.
- **Ingestion:** Make processing idempotent and reconcile partial failures between storage systems.
- **Security:** Apply access restrictions before retrieval and again when expanding to neighboring or parent nodes.
- **Context budget:** Deduplicate overlapping windows and limit expansion by available tokens.
- **Evaluation:** Track evidence recall, context relevance, groundedness, latency, index size, and cost across realistic queries.

For instance, consider one million sentences with 1,536-dimensional float32 embeddings. The raw vectors alone would occupy approximately 6.1 GB (decimal), before index structures, metadata, replicas, and other overhead. Storing an expanded window independently for every sentence can add further duplication.

A more storage-conscious design could store neighbor references and materialize windows at query time, trading storage duplication for extra reads and implementation complexity.

These are architecture trade-offs, not universal rules.

## 8. A mental model for production RAG

I find it useful to separate three concerns:

```text
Knowledge model          Search representation       Generation context
----------------         ---------------------       ------------------
Documents and nodes  --> Embeddings / lexical    --> Selected evidence
IDs and metadata         indexes                     Expanded windows
Relationships            Candidate ranking           Citations
```

The knowledge model describes what the information is and how it is connected.

The search representation determines how we locate it.

The generation context determines what evidence the LLM actually receives.

These concerns are related, but they do not need to be identical. A healthy architecture lets us improve one of them without unnecessarily coupling changes to the other two.

## Final thoughts

There is nothing wrong with starting a RAG application using simple text chunks. What matters is recognizing when that abstraction is no longer enough.

As the knowledge base grows and requirements become more complex, the application needs to reason about provenance, freshness, structure, access, and relationships—not just semantic similarity.

Nodes offer a practical foundation for modeling those concerns. They help us create retrieval pipelines that are more flexible, easier to evaluate, and easier to maintain.

The real value isn't the Node class itself. Every framework has its own implementation of similar concepts. The value is the architectural principle behind it: treat retrieved knowledge as structured, addressable evidence rather than anonymous pieces of text.

**A vector helps us find information. A node helps us understand, manage, and use that information.**

---

### References

- [LlamaIndex — Documents and Nodes](https://developers.llamaindex.ai/python/framework/module_guides/loading/documents_and_nodes/)
- [LlamaIndex — Defining and Customizing Nodes](https://developers.llamaindex.ai/python/framework/module_guides/loading/documents_and_nodes/usage_nodes/)
- [LlamaIndex — Sentence Window Retrieval](https://developers.llamaindex.ai/python/examples/node_postprocessor/metadatareplacementdemo/)
- [LlamaIndex — Ingestion Pipeline and Document Management](https://developers.llamaindex.ai/python/examples/ingestion/document_management_pipeline/)
- [LlamaIndex — Document Stores](https://developers.llamaindex.ai/python/framework/module_guides/storing/docstores/)

*The code snippets illustrate the documented APIs; they assume the required LlamaIndex packages and model configuration. Live retrieval and model calls have not been executed.*
