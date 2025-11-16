# Architecture Documentation

## Overview

followthemoney-graph implements a **layered architecture** with **pluggable backends** using the **Strategy Pattern**. This design allows the library to scale from in-memory NetworkX graphs to persistent database backends without changing the API.

---

## Architectural Layers

```
┌─────────────────────────────────────────────────────────┐
│                Application Layer                         │
│  - User scripts and workflows                           │
│  - Example scripts (examples/)                          │
└──────────────┬──────────────────────────────────────────┘
               │
     ┌─────────▼────────────────┐
     │  Operations Layer         │
     │  High-level functions     │
     │  ┌──────────────────────┐ │
     │  │ aleph.py (366 LOC)   │ │  Aleph integration
     │  │ graph.py (80 LOC)    │ │  Graph algorithms
     │  │ export.py (70 LOC)   │ │  Export/import
     │  │ visualize.py (55 LOC)│ │  Visualization
     │  │ proxy.py (51 LOC)    │ │  Entity operations
     │  │ utils.py (32 LOC)    │ │  Utilities
     │  └──────────────────────┘ │
     └─────────┬────────────────┘
               │
    ┌──────────▼──────────────────┐
    │   Core API Layer            │
    │   ┌─────────────────────┐   │
    │   │ EntityGraph         │   │  Main API
    │   │ (entity_graph.py)   │   │  214 LOC
    │   │ - add_proxy()       │   │
    │   │ - merge_nodes()     │   │
    │   │ - get_node()        │   │
    │   │ - nodes(), edges()  │   │
    │   └─────────────────────┘   │
    └──────────┬────────────────┬─┘
               │                │
       ┌───────▼──────┐    ┌────▼──────────┐
       │ Node         │    │ Supporting    │
       │ (node.py)    │    │ Systems       │
       │ 101 LOC      │    │ - cache.py    │
       │              │    │ - lib/        │
       └──────────────┘    └───────────────┘
               │
   ┌───────────▼────────────────────┐
   │   Backend Abstraction Layer    │
   │   ┌──────────────────────────┐ │
   │   │ GraphBackend (abstract)  │ │
   │   │ 34 LOC                   │ │
   │   │ 10 abstract methods      │ │
   │   └──────────────────────────┘ │
   └───────────┬────────────────────┘
               │
   ┌───────────▼────────────────────┐
   │   Storage Layer                │
   │   ┌──────────────────────────┐ │
   │   │ NetworkxEntityGraph      │ │  Current
   │   │ (networkx.py, 54 LOC)    │ │
   │   │ nx.MultiGraph storage    │ │
   │   └──────────────────────────┘ │
   │                                 │
   │   Future implementations:       │
   │   - Neo4j backend               │
   │   - PostgreSQL backend          │
   │   - TinkerPop/Gremlin backend   │
   └─────────────────────────────────┘
```

---

## Core Components

### 1. EntityGraph (Core API)

**File:** `followthemoney_graph/entity_graph.py`
**Lines of Code:** 214
**Purpose:** Main API for graph construction and manipulation

#### Responsibilities

1. **Proxy Management**
   - Add entities to graph: `add_proxy()`, `add_proxies()`
   - Create stub nodes: `add_stub()`
   - Proxy-to-node mapping: `_id_to_canonical`

2. **Node Operations**
   - Retrieve nodes: `get_node()`, `get_node_by_proxy()`, `get_node_by_proxy_id()`
   - Merge nodes: `merge_nodes()`, `merge_proxies()`
   - Node iteration: `nodes(**flags)`

3. **Edge Management**
   - Automatic edge creation from entity properties
   - Edge iteration: `edges(**flags)`
   - Neighbor discovery: `get_node_neighborhood()`

4. **Graph Operations**
   - Composition: `intersect()`
   - Persistence: `to_file()`, `from_file()`
   - Metadata: `ensure_flag()`, `n_nodes`, `n_edges`

#### Design Patterns

**Lazy Delegation:**
```python
def add_node(self, node):
    """Public API method"""
    # Validation and pre-processing
    self._id_to_canonical[node.id] = node.id
    # Delegate to backend
    self._add_node(node)  # Abstract method
```

**Proxy ID Remapping:**
```python
# When nodes merge:
# Before: proxy_1 -> node_1, proxy_2 -> node_2
# After merge:
# proxy_1 -> node_merged
# proxy_2 -> node_merged

self._id_to_canonical = {
    "proxy_1_id": "merged_node_id",
    "proxy_2_id": "merged_node_id",
}
```

---

### 2. Node (Entity Wrapper)

**File:** `followthemoney_graph/node.py`
**Lines of Code:** 101
**Purpose:** Extend followthemoney's MultiPartProxy with graph features

#### Extension Features

```python
class Node(MultiPartProxy):
    """MultiPartProxy + graph-specific features"""

    def __init__(self, *args, flags=None, **kwargs):
        super().__init__(*args, **kwargs)
        self.flags = flags or {}  # Metadata

    @property
    def edges(self):
        """Properties that create edges"""
        return (name for name, prop in self.schema.properties.items()
                if not prop.stub and prop.range)

    @property
    def is_stub(self):
        """Whether node is a placeholder"""
        return len(self.proxies) == 0

    def match(self, other, ignore_edges=True, exact=True):
        """Pattern matching for graph isomorphism"""
        # Compare: schema, flags, properties, context

    def fill_stub(self, proxy):
        """Replace placeholder with real data"""
        self.proxies = {proxy}
```

#### MultiPartProxy Features

From followthemoney library:

```python
multipart.proxies        # Set of underlying Proxy objects
multipart.properties     # Merged property dict
multipart.parts          # All proxy IDs
multipart.golden_proxy   # Primary proxy for display
multipart.schema         # FTM schema (Person, Company, etc.)

# Property access
multipart.get("name")        # All name values
multipart.names              # Name properties
multipart.addresses          # Address properties
multipart.countries          # Extracted countries
```

---

### 3. Backend System

**Purpose:** Abstract storage implementation to allow swappable backends

#### Abstract Interface (GraphBackend)

**File:** `followthemoney_graph/backends/graph_backend.py`
**Lines of Code:** 34

```python
class GraphBackend:
    """Must implement 10 methods"""

    # Node operations
    def _has_node(self, node_id) -> bool:
        """Check if node exists"""
        raise NotImplementedError

    def _add_node(self, node) -> None:
        """Store node"""
        raise NotImplementedError

    def _remove_node(self, node_id) -> None:
        """Delete node"""
        raise NotImplementedError

    def _get_node(self, node_id) -> Node:
        """Retrieve node"""
        raise NotImplementedError

    # Edge operations
    def _add_edge(self, source, target, key, **data) -> None:
        """Create edge"""
        raise NotImplementedError

    def _get_node_edges(self, node_id) -> list:
        """Get all edges for node"""
        raise NotImplementedError

    # Iteration
    def _iter_nodes(self, **flags) -> Iterator[Node]:
        """Iterate nodes with flag filtering"""
        raise NotImplementedError

    def _iter_edges(self, **flags) -> Iterator[tuple]:
        """Iterate edges with flag filtering"""
        raise NotImplementedError

    # Metrics
    def _get_n_nodes(self) -> int:
        """Count nodes"""
        raise NotImplementedError

    def _get_n_edges(self) -> int:
        """Count edges"""
        raise NotImplementedError
```

#### NetworkX Implementation

**File:** `followthemoney_graph/backends/networkx.py`
**Lines of Code:** 54

```python
import networkx as nx
from followthemoney_graph.backends.graph_backend import GraphBackend
from followthemoney_graph.entity_graph import EntityGraph

class NetworkxEntityGraph(GraphBackend, EntityGraph):
    """NetworkX MultiGraph backend"""

    def __init__(self):
        super().__init__()
        self.network = nx.MultiGraph()

    def _add_node(self, node):
        self.network.add_node(node.id, data=node)

    def _get_node(self, node_id):
        return self.network.nodes[node_id]["data"]

    def _has_node(self, node_id):
        return node_id in self.network

    def _remove_node(self, node_id):
        self.network.remove_node(node_id)

    def _add_edge(self, source, target, key, **data):
        self.network.add_edge(source, target, key=key, **data)

    def _get_node_edges(self, node_id):
        return list(self.network.edges(node_id, keys=True, data=True))

    def _iter_nodes(self, **flags):
        for node_id in self.network.nodes():
            node = self._get_node(node_id)
            if node.has_flags(**flags):
                yield node

    def _iter_edges(self, **flags):
        for source, target, key, data in self.network.edges(keys=True, data=True):
            # Filter by edge flags if needed
            yield (source, target, key, data)

    def _get_n_nodes(self):
        return self.network.number_of_nodes()

    def _get_n_edges(self):
        return self.network.number_of_edges()
```

**Storage Structure:**

```
NetworkX MultiGraph
├── Nodes: {node_id: {"data": Node object}}
├── Edges: Multi-edge support with keys
└── In-memory: All data in RAM
```

---

### 4. Operations Layer

**Purpose:** High-level functions for common graph workflows

#### Aleph Operations (aleph.py - 366 LOC)

**Largest module** - Deep integration with Aleph investigative platform

**Key Functions:**
- Data import: `add_aleph_collection()`, `add_aleph_search()`, `add_aleph_entities()`
- Enrichment: `enrich_xref()`, `enrich_similar()`, `expand()`
- Performance: AlephPool for parallel execution, 2048-entry request cache

**Architecture:**

```python
# Global cached client
alephclient = AlephAPI(timeout=60)
alephclient._request = lru_cache(2048)(alephclient._request)

# ThreadPool with per-thread client
def AlephPool(*args, **kwargs):
    kwargs["initializer"] = aleph_initializer(...)
    return ThreadPoolExecutor(*args, **kwargs)
```

#### Graph Operations (graph.py - 80 LOC)

**Network analysis algorithms**

- Pattern matching: `find_subgraphs_like()` using graph isomorphism
- Path finding: `paths()` for shortest paths
- Filtering: `filter_degree_*()`, `filter_kcore()`, `filter_component_size()`

**Uses NetworkX algorithms internally:**
```python
import networkx as nx

def find_subgraphs_like(G, match, exact=True):
    matcher = nx.isomorphism.GraphMatcher(G.network, match.network, ...)
    return list(matcher.subgraph_isomorphisms_iter())
```

#### Export Operations (export.py - 70 LOC)

**Export formats:**
- GraphML: `export_graphml()` for Gephi/Cytoscape
- JSON Lines: `export_followthemoney_json()` for persistence

#### Visualization (visualize.py - 55 LOC)

**Visualization options:**
- Interactive HTML: `show_entity_graph_pyvis()` using PyVis
- Static plots: `show_entity_graph()` using matplotlib

---

## Data Flow

### Graph Construction Flow

```
1. User creates proxies (followthemoney entities)
   ↓
2. add_proxy() called
   ↓
3. EntityGraph wraps proxy in Node
   ↓
4. Node added to backend via _add_node()
   ↓
5. If proxy has edge properties:
   ↓
   a. Target node IDs extracted
   ↓
   b. Stub nodes created for missing targets
   ↓
   c. Edges created via _add_edge()
```

### Node Merging Flow

```
1. merge_nodes(node_a, node_b) called
   ↓
2. New merged Node created
   ↓
3. All proxies from both nodes combined
   ↓
4. Merged node added to backend
   ↓
5. All proxy IDs remapped to merged node
   ↓
6. Old nodes removed from backend
   ↓
7. Edges remapped to merged node
   ↓
8. Return merged node
```

### Aleph Enrichment Flow

```
1. enrich_xref(G, foreign_id, min_score=0.5)
   ↓
2. For each node in graph:
   ↓
   a. Query Aleph xref API
   ↓
   b. Get matching entities with scores
   ↓
   c. Filter by min_score
   ↓
   d. For each match:
      ↓
      i. Fetch full entity from Aleph
      ↓
      ii. Add to graph (or get existing)
      ↓
      iii. Merge matched nodes
   ↓
3. Flag enriched nodes to avoid re-processing
```

---

## Caching Architecture

### Cache Abstraction

**File:** `followthemoney_graph/cache.py`
**Lines of Code:** 39

```python
class Cache:
    """Abstract cache interface"""
    def get(self, key): pass
    def has(self, key): pass
    def store(self, key, value): pass

class RedisCache(Cache):
    """Redis implementation"""
    def __init__(self):
        url = os.environ.get("ENRICH_REDIS_URL")
        self.redis = redis.from_url(url)

    def store(self, key, value):
        key = f"ftm:enrich:{normalize(key)}"
        self.redis.set(key, json.dumps(value), ex=7776000)  # 90 days

    def get(self, key):
        key = f"ftm:enrich:{normalize(key)}"
        value = self.redis.get(key)
        return json.loads(value) if value else None
```

### Multi-Level Caching

**Level 1: Aleph Request Cache**
- LRU cache (2048 entries)
- Caches HTTP responses
- Shared across operations

**Level 2: Redis Cache**
- Persistent cache
- 90-day expiration
- Shared across processes

---

## Threading Architecture

### AlephPool Design

```python
from concurrent.futures import ThreadPoolExecutor

def aleph_initializer(initializer=None):
    """Initialize Aleph client in each worker thread"""
    global alephclient

    def init_worker(*args):
        alephclient = AlephAPI(timeout=60)
        alephclient._request = lru_cache(2048)(alephclient._request)
        if initializer:
            initializer(*args)

    return init_worker

def AlephPool(*args, **kwargs):
    """ThreadPoolExecutor with Aleph initialization"""
    kwargs["initializer"] = aleph_initializer(kwargs.get("initializer"))
    return ThreadPoolExecutor(*args, **kwargs)
```

### Usage Pattern

```python
with AlephPool(max_workers=20) as executor:
    # Each worker has its own Aleph client with request cache
    aleph.add_aleph_entities(G, *entity_ids, mapper=executor.map)
```

**Benefits:**
- Parallel API calls (20x speedup)
- Per-thread HTTP connection pooling
- Independent request caches per worker
- Automatic worker cleanup

---

## Extension Points

### 1. Custom Backend Implementation

```python
from followthemoney_graph.backends.graph_backend import GraphBackend
from followthemoney_graph.entity_graph import EntityGraph

class MyCustomBackend(GraphBackend, EntityGraph):
    def __init__(self, connection_string):
        super().__init__()
        self.db = MyDatabase(connection_string)

    def _add_node(self, node):
        self.db.execute("INSERT INTO nodes ...")

    # Implement remaining 9 methods
```

### 2. Custom Operations

```python
from followthemoney_graph.operations import graph

def my_custom_filter(G, custom_param):
    """Custom filtering logic"""
    filtered = NetworkxEntityGraph()
    for node in G.nodes():
        if my_condition(node, custom_param):
            filtered.add_node(node)
    return filtered
```

### 3. Custom Enrichment

```python
def enrich_from_custom_source(G, api_endpoint):
    """Custom enrichment from external API"""
    for node in G.nodes(enriched=False):
        data = requests.get(f"{api_endpoint}/match", json=node.to_dict())
        for match in data.json():
            matched_node = G.add_proxy(parse_entity(match))
            G.merge_nodes(node, matched_node)
        node.set_flags(enriched=True)
```

---

## Performance Characteristics

### Time Complexity

| Operation | NetworkX Backend | Notes |
|-----------|------------------|-------|
| `add_node()` | O(1) | Dict insertion |
| `get_node()` | O(1) | Dict lookup |
| `merge_nodes()` | O(e) | e = number of edges to remap |
| `nodes()` | O(n) | n = number of nodes |
| `edges()` | O(e) | e = number of edges |
| `filter_degree_min()` | O(n + e) | Full graph scan |
| `find_subgraphs_like()` | O(n! * e) | NP-complete problem |

### Space Complexity

| Component | Space | Notes |
|-----------|-------|-------|
| NetworkX graph | O(n + e) | All nodes and edges in RAM |
| Proxy mappings | O(p) | p = total proxies across all nodes |
| Request cache | O(c) | c = cache size (2048 entries) |

### Scalability Limits (NetworkX Backend)

- **Nodes:** ~1-10 million (depends on RAM)
- **Edges:** ~10-100 million
- **Parallel workers:** 10-50 (I/O bound)

For larger graphs, implement database-backed backend.

---

## Security Considerations

### 1. Aleph Authentication

```python
# Set in environment or .env file
export ALEPH_API_KEY="your-api-key"
export ALEPH_HOST="https://aleph.example.com"
```

**Best Practices:**
- Never commit API keys to version control
- Use environment variables or secret management
- Rotate keys regularly

### 2. Redis Security

```python
export ENRICH_REDIS_URL="redis://:password@localhost:6379/0"
```

**Recommendations:**
- Use password authentication
- Enable TLS for remote Redis
- Restrict network access to Redis port

### 3. Data Privacy

- Entity data may contain PII (personally identifiable information)
- Redis cache stores entity data for 90 days
- GraphML exports contain all entity properties
- Consider data retention policies

---

## Testing Strategy

### Unit Tests

**File:** `followthemoney_graph/tests/test_entity_graph.py`
**Coverage:** Core graph operations

**Test Utilities:**
```python
def random_proxies(schema="LegalEntity"):
    """Generate random test entities"""

def create_link(sources, targets):
    """Create test relationship entities"""
```

### Integration Testing

**Recommended:**
- Mock Aleph API responses
- Test with real Aleph instance (if available)
- Test large graphs (performance benchmarks)

### Test Execution

```bash
# All tests
nosetests

# Specific test
nosetests followthemoney_graph/tests/test_entity_graph.py:test_merge

# With coverage
nosetests --with-coverage --cover-package=followthemoney_graph
```

---

## Future Enhancements

### Planned Features

1. **Complete Backend Interface**
   - Implement `_get_node_in_edges()` and `_get_node_out_edges()`
   - Directed edge support

2. **Database Backends**
   - Neo4j backend for persistent graphs
   - PostgreSQL backend with pg_graph
   - Support for distributed graphs

3. **Enhanced CLI**
   - Full command-line interface
   - Graph construction from files
   - Export operations
   - Visualization commands

4. **Performance Optimizations**
   - Batch operations for bulk imports
   - Lazy loading for large graphs
   - Incremental updates

5. **Advanced Operations**
   - Community detection algorithms
   - Centrality measures
   - Time-based graph evolution

---

## Conclusion

The architecture of followthemoney-graph demonstrates:

- **Clean separation of concerns** through layered design
- **Extensibility** via pluggable backends
- **Performance optimization** through caching and threading
- **Practical focus** on investigative journalism workflows

The Strategy Pattern for backends enables the library to start simple (NetworkX) and scale to production (database backends) without API changes.
