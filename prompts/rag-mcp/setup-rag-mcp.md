# Setup RAG MCP Prompt

Copy everything below the line and send it to Claude Code in a fresh session.

---

## Task

Build me a complete RAG (Retrieval-Augmented Generation) system as a Model Context Protocol (MCP) server so I can use it from Claude Code or Claude Desktop. This should be a fully working system that I can immediately start using to ingest and query knowledge from PDFs, websites, and plain text.

**Do NOT ingest any data yet** — just build the infrastructure so I can invoke tools to ingest later.

## Architecture

Build these components:

### 1. MCP Server (`mcps/knowledge/server.py`)

A Python MCP server using the `mcp` package (`FastMCP`) with these tools:

| Tool | Purpose | Parameters |
|---|---|---|
| `ingest_pdf` | Ingest a PDF from a local file path or URL | `source` (path or https URL), `collection` (default: "default"), `label` (human-readable name) |
| `ingest_webpage` | Scrape and ingest a webpage's text content | `url`, `collection` (default: "default"), `label` |
| `ingest_text` | Ingest raw text directly (notes, articles, transcripts) | `text`, `collection`, `label` |
| `search_knowledge` | Semantic search across a collection | `query`, `collection` (default: "default"), `n_results` (default: 5) |
| `list_collections` | Show all collections with doc/chunk counts | — |
| `list_documents` | Show all documents in a collection | `collection` (default: "default") |
| `delete_document` | Remove a document by ID or label | `doc_id_or_label`, `collection` (default: "default") |
| `delete_collection` | Permanently delete an entire collection | `collection` |

### 2. Implementation Details

**Vector Database:** ChromaDB with `PersistentClient`
- Store data at `context/vectordb/` relative to the project root
- Use cosine distance for similarity
- Each collection is an isolated namespace

**Embeddings:** ChromaDB's built-in default embedding function
- Do NOT use OpenAI or any external embedding API
- ChromaDB's default embedding function uses a local model (all-MiniLM-L6-v2 via Sentence Transformers) — no API key required
- When adding documents, pass `documents=` to `collection.add()` and let ChromaDB embed automatically — do NOT pass `embeddings=`
- When querying, pass `query_texts=` to `collection.query()` — do NOT pass `query_embeddings=`
- No need to write a custom `_embed()` function at all

**Chunking Strategy:**
- Sliding window: 1500 characters per chunk, 200-character overlap
- Minimum chunk size: 50 characters (filter out empty/tiny chunks)

**PDF Extraction:**
- Use `pypdf` (`PdfReader`) to extract text
- Insert `[Page N]` markers between pages
- If the source is an HTTPS URL, download to a temp file first, then extract, then clean up

**Web Scraping:**
- Use `httpx` to fetch the page
- Use `beautifulsoup4` to extract text content (strip nav, script, style, header, footer elements)
- Fall back gracefully if the page can't be fetched

**Metadata:** Every chunk should store:
```python
{
    "doc_id": "<md5_hash_of_source[:12]>",
    "source": "<original_source_path_or_url>",
    "label": "<human_readable_label>",
    "chunk": <chunk_index>,
    "ingested_at": "<ISO_timestamp>"
}
```

**Re-ingestion behavior:** If the same source is ingested again (same `doc_id`), delete the old chunks first, then insert new ones. This makes re-ingestion a replace, not append.

**Search output format:** For each result, show:
- Result number
- Document label
- Chunk number
- Relevance score as percentage: `(1 - cosine_distance) * 100`
- The chunk text

### 3. Dependencies (`mcps/knowledge/requirements.txt`)

```
mcp
chromadb
pypdf
httpx
beautifulsoup4
```

### 4. Registration

**Create `.mcp.json`** in the project root (or update it if it exists):

```json
{
  "mcpServers": {
    "knowledge": {
      "command": "python",
      "args": ["mcps/knowledge/server.py"]
    }
  }
}
```

No API keys are needed — ChromaDB's default embedding function runs locally. Remind me that `python` may need to be `python3` or `py -3.11` depending on my OS.

### 5. Directory Structure

Create all necessary directories:
```
mcps/knowledge/
context/vectordb/
```

### 6. System Diagram
After building everything, generate a visual system architecture diagram as an artifact (HTML with inline CSS and SVG/divs). Do NOT use Mermaid. Create a polished, image-quality diagram styled exactly like this:

Layout — two major sections stacked vertically:

INGESTION PIPELINE (top) — dashed border group containing:

A row of data source boxes (PDF, Web, Text) in light purple/green, flowing right via arrows into:
Chunker box (light gray, "1500 chars / 200 overlap") → Embedder box (light gray, "ChromaDB default (all-MiniLM-L6-v2)")
Below that row: ChromaDB box (light green, "Vectors + raw text chunks") receiving output from the embedder
MCP SERVER BOUNDARY (middle) — a salmon/peach colored box labeled "rag-mcp Server" listing all 8 tools, sitting between the two pipelines

QUERY PIPELINE (bottom) — dashed border group containing:

User query box (beige) → Claude box (light purple, "Orchestrator + generator") → Grounded response to user box (light yellow-green)
A curved arrow from Claude to the MCP server labeled "tool call"
A dashed arrow from ChromaDB back to Claude labeled "chunks"
Visual style:

Clean, professional, light pastel color palette (greens, purples, peach, beige, gray)
Rounded rectangle boxes with subtle borders
Section labels ("INGESTION PIPELINE", "QUERY PIPELINE") in small colored uppercase text above their dashed-border groups
Arrows: solid gray for data flow, dashed for context/retrieval, curved where crossing sections
White background, generous spacing, no clutter
Sized to be readable at ~1000px wide
Save the diagram to diagrams/system-diagram.html. Tell me I can open it in any browser to view or screenshot it.

## What NOT to do

- Do NOT ingest any data or create any collections
- Do NOT add Discord integration or any other platform-specific features
- Do NOT add background sync threads or cron jobs
- Do NOT add authentication beyond the API key
- Do NOT over-engineer — keep it simple and functional

## After Building

Once everything is created, give me a quick-start guide showing:
1. How to install dependencies (`pip install -r mcps/knowledge/requirements.txt`)
2. Note that no API keys are needed — embeddings run locally via ChromaDB's default model
3. Example usage for each tool (what I would say to Claude to invoke them)
4. How to verify it's working (e.g., "ingest this Wikipedia page and search it")
