# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an MCP (Model Context Protocol) server that provides semantic memory capabilities using Qdrant vector database. It exposes two primary tools: `qdrant-store` for storing information with embeddings and `qdrant-find` for semantic search. The server is built on FastMCP and supports multiple transport protocols (stdio, sse, streamable-http).

## Development Setup

This project uses `uv` for dependency management and requires Python 3.10+.

```bash
# Install dependencies
uv sync

# Install pre-commit hooks
uv run pre-commit install
```

## Common Commands

### Testing
```bash
# Run all tests
uv run pytest

# Run specific test file
uv run pytest tests/test_qdrant_integration.py

# Run specific test function
uv run pytest tests/test_qdrant_integration.py::test_store_and_search

# Run with verbose output
uv run pytest -v
```

### Linting and Formatting
```bash
# Run all pre-commit hooks manually
uv run pre-commit run --all-files

# Run specific hooks
uv run ruff check .
uv run ruff format .
uv run isort .
uv run mypy .
```

### Running the Server Locally

```bash
# Development mode with MCP inspector (opens browser at localhost:5173)
QDRANT_URL=":memory:" COLLECTION_NAME="test" fastmcp dev src/mcp_server_qdrant/server.py

# Run with uvx (production mode)
QDRANT_URL="http://localhost:6333" COLLECTION_NAME="my-collection" uvx mcp-server-qdrant

# With SSE transport for remote connections
QDRANT_URL="http://localhost:6333" COLLECTION_NAME="my-collection" uvx mcp-server-qdrant --transport sse
```

## Code Architecture

### Entry Point and Initialization Flow

1. **main.py** - CLI entry point that parses transport protocol argument
2. **server.py** - Creates singleton `QdrantMCPServer` instance with settings from environment variables
3. **mcp_server.py** - Core `QdrantMCPServer` class that extends FastMCP

The initialization chain: `main()` → imports `server.py` → instantiates `QdrantMCPServer` → calls `setup_tools()`

### Core Components

**QdrantMCPServer (mcp_server.py:26-200)**
- Main server class extending FastMCP
- Initializes and wires together: settings, embedding provider, Qdrant connector
- Dynamically registers MCP tools based on configuration (read-only mode, filterable fields, default collection)

**QdrantConnector (qdrant.py:26-171)**
- Encapsulates all Qdrant database operations
- Handles collection creation with proper vector configuration
- Auto-creates collections on first store operation
- Stores entries with structure: `{document: str, metadata: dict}`

**Settings System (settings.py)**
- Three main settings classes loaded from environment variables:
  - `ToolSettings` - Customizable tool descriptions
  - `QdrantSettings` - Connection, collection, search limits, filterable fields
  - `EmbeddingProviderSettings` - Provider type and model configuration
- Validates mutually exclusive configs (e.g., cannot have both QDRANT_URL and QDRANT_LOCAL_PATH)

**Embedding Providers (embeddings/)**
- Abstract interface: `EmbeddingProvider` base class
- Factory pattern: `create_embedding_provider()` instantiates based on settings
- Currently only FastEmbed is implemented
- Provider responsibilities:
  - `embed_documents()` and `embed_query()` - Generate embeddings
  - `get_vector_name()` - Returns vector name for Qdrant named vectors
  - `get_vector_size()` - Returns dimensionality for collection creation

### Advanced Filtering System

The filtering system allows exposing structured metadata filters to MCP clients:

1. **FilterableField (settings.py:51-72)** - Configuration for each filterable field with:
   - Field name, type (keyword/integer/float/boolean), and description
   - Condition operator (==, !=, >, >=, <, <=, any, except)
   - Required flag
   - If `condition` is None, field is indexed but not exposed to MCP tools

2. **Dynamic Tool Wrapping (common/wrap_filters.py)** - Transforms the `find` function:
   - Removes generic `query_filter` parameter
   - Adds individual parameters for each FilterableField
   - Dynamically modifies function signature and annotations for FastMCP introspection
   - Converts individual field values back into Qdrant Filter objects

3. **Filter Construction (common/filters.py)** - Builds Qdrant filters and payload indexes

This design allows the MCP server to expose a clean, domain-specific API to LLM clients while maintaining full Qdrant filtering capabilities internally.

### Tool Registration Logic (mcp_server.py:88-199)

The `setup_tools()` method conditionally registers tools based on configuration:

1. Start with base `store` and `find` functions
2. Apply filter wrapping if `filterable_fields` are configured
3. Apply `make_partial_function` to remove `collection_name` parameter if default collection is set
4. Apply `make_partial_function` to remove `query_filter` if no filters and `allow_arbitrary_filter=False`
5. Register `qdrant-find` always
6. Register `qdrant-store` only if `read_only=False`

This creates different tool signatures based on environment configuration without code duplication.

## Configuration Patterns

**Environment Variable Loading**
- Settings use Pydantic's `BaseSettings` with `validation_alias` for env var names
- Import of `server.py` triggers settings instantiation, so environment must be set before import
- This is why `main.py` imports `server` after parsing CLI args

**Extensibility Points**
- Custom embedding providers: Implement `EmbeddingProvider` and add to factory
- Custom entry formatting: Override `QdrantMCPServer.format_entry()`
- Custom tool descriptions: Set `TOOL_STORE_DESCRIPTION` and `TOOL_FIND_DESCRIPTION` env vars

## Testing Approach

- Tests use `:memory:` mode for Qdrant (no external dependencies)
- Pytest fixtures provide `embedding_provider` and `qdrant_connector`
- Async tests marked with `@pytest.mark.asyncio`
- Each test uses a unique collection name (uuid) to avoid conflicts

## Important Implementation Details

**Metadata Storage**
- User-provided metadata is nested under `METADATA_PATH` constant ("metadata") in Qdrant payload
- This separates it from internal fields like "document"
- When retrieving, it's extracted from `payload.get("metadata")`

**Collection Auto-Creation**
- Collections are created lazily on first store operation
- Vector config uses provider's `get_vector_name()` for named vectors
- Cosine distance is hardcoded as the similarity metric
- Payload indexes are created for filterable fields during collection creation

**Entry Point Behavior**
- The `mcp-server-qdrant` command is defined in `pyproject.toml` → points to `main.py:main()`
- Default transport is `stdio` (suitable for local MCP clients like Claude Desktop)
- SSE and streamable-http transports enable remote connections (e.g., Cursor/Windsurf)

**Metadata Parameter Handling**
- `metadata` parameter in `store()` is typed as non-optional but defaults to `None`
- This is a workaround for MCP clients like Cursor that don't handle optional dict parameters correctly
- Comment at mcp_server.py:99-101 explains this design decision
