# followthemoney-graph: Comprehensive Analysis

**Project Status:** Alpha (v0.0.1) - Work in Progress
**Author:** OCCRP (Organized Crime and Corruption Reporting Project)
**License:** MIT
**Purpose:** Graph utilities library for followthemoney entity relationship analysis

---

## Executive Summary

followthemoney-graph is a sophisticated Python library that builds entity relationship graphs on top of the followthemoney data model. It provides powerful tools for:

- **Graph construction** from followthemoney entities
- **Entity deduplication** through node merging
- **Aleph integration** for investigative data enrichment
- **Graph algorithms** for network analysis
- **Multiple export formats** (GraphML, JSON, HTML)
- **Pluggable backend architecture** for scalability

The project consists of ~1,420 lines of Python code across 19 files, with deep integration into the Aleph investigative case management ecosystem.

---

## Table of Contents

1. [Project Structure](#project-structure)
2. [Core Architecture](#core-architecture)
3. [Key Components](#key-components)
4. [Usage Patterns](#usage-patterns)
5. [Aleph Integration](#aleph-integration)
6. [Operations Reference](#operations-reference)
7. [Backend System](#backend-system)
8. [Testing](#testing)
9. [Installation](#installation)
10. [Known Limitations](#known-limitations)

---

## Project Structure

```
followthemoney-graph/
├── followthemoney_graph/          # Main package (1,413 LOC)
│   ├── __init__.py               # Package exports
│   ├── entity_graph.py           # Core EntityGraph class (214 LOC)
│   ├── node.py                   # Node wrapper class (101 LOC)
│   ├── cache.py                  # Caching abstractions (39 LOC)
│   ├── cli.py                    # CLI commands (48 LOC)
│   ├── backends/                 # Pluggable graph backends
│   │   ├── graph_backend.py      # Abstract base class (34 LOC)
│   │   └── networkx.py           # NetworkX implementation (54 LOC)
│   ├── operations/               # High-level operations
│   │   ├── aleph.py             # Aleph API integration (366 LOC)
│   │   ├── graph.py             # Graph algorithms (80 LOC)
│   │   ├── proxy.py             # Proxy/entity operations (51 LOC)
│   │   ├── export.py            # Export functions (70 LOC)
│   │   ├── visualize.py         # Visualization (55 LOC)
│   │   └── utils.py             # Utility functions (32 LOC)
│   └── lib/                      # Library utilities
│       ├── entity_graph_tracker.py    # Change tracking (71 LOC)
│       └── graph_helper.py            # Helper functions (19 LOC)
├── examples/
│   └── companies_to_employees.py # Usage example
├── setup.py                      # Package configuration
└── README.md                     # Brief description
```

---

## Core Architecture

### Design Pattern: Strategy Pattern with Pluggable Backends

```
┌─────────────────────────────────────────────────────────┐
│           User Application Code                         │
└──────────────┬──────────────────────────────────────────┘
               │
     ┌─────────▼────────────────┐
     │  High-level Operations    │
     │  - aleph.py (366 LOC)     │
     │  - graph.py (80 LOC)      │
     │  - export.py (70 LOC)     │
     │  - visualize.py (55 LOC)  │
     └─────────┬────────────────┘
               │
    ┌──────────▼──────────────────┐
    │   EntityGraph API           │
    │  - add_proxy()              │
    │  - merge_nodes()            │
    │  - get_node()               │
    │  - nodes(), edges()         │
    └──────────┬────────────────┬─┘
               │                │
       ┌───────▼──────┐    ┌────▼──────────┐
       │ Node         │    │ Cache System   │
       │ - Wraps      │    │ - RedisCache  │
       │   MultiProxy │    └────────────────┘
       └──────────────┘
               │
   ┌───────────▼────────────────────┐
   │   Backend System               │
   │   ┌──────────────────────────┐ │
   │   │ GraphBackend (abstract)  │ │
   │   │ 10 abstract methods      │ │
   │   └──────────┬───────────────┘ │
   │              │                  │
   │   ┌──────────▼───────────────┐ │
   │   │ NetworkxEntityGraph      │ │
   │   │ nx.MultiGraph storage    │ │
   │   └──────────────────────────┘ │
   └────────────────────────────────┘
```

### Class Hierarchy

**EntityGraph (entity_graph.py:214 LOC)**
- Base class defining graph operations
- Delegates storage to backend implementations
- Manages node-to-proxy mappings
- Handles proxy ID remapping after merges

**NetworkxEntityGraph (backends/networkx.py:54 LOC)**
- Concrete implementation using NetworkX MultiGraph
- In-memory graph storage
- Implements 10 abstract backend methods

**Node (node.py:101 LOC)**
- Extends followthemoney's MultiPartProxy
- Adds graph-specific features: edges, flags, matching
- Represents one or more merged entity proxies

---

## Key Components

### 1. EntityGraph - Core Graph Container

**Location:** `followthemoney_graph/entity_graph.py:1`

**Primary Methods:**

```python
# Construction
add_proxy(proxy) -> Node
add_proxies(proxies) -> list[Node]
add_stub(proxy_id) -> Node  # Create placeholder

# Node access
get_node(node_id) -> Node
get_node_by_proxy(proxy) -> Node
get_node_by_proxy_id(proxy_id) -> Node
get_node_neighborhood(node) -> list[Node]

# Node merging
merge_nodes(*nodes) -> Node
merge_proxies(*proxies) -> Node

# Iteration
nodes(**flag_filters) -> Iterator[Node]
edges(**flag_filters) -> Iterator[tuple]

# Persistence
to_file(fd)
from_file(fd) -> EntityGraph

# Composition
intersect(*graphs) -> EntityGraph
```

**Key Features:**
- Automatic edge creation from entity properties
- Stub node creation for missing entities
- Proxy ID remapping after merges
- Flag-based node filtering
- Graph intersection for common entities

---

### 2. Node - Enhanced Entity Wrapper

**Location:** `followthemoney_graph/node.py:1`

**Key Additions to MultiPartProxy:**

```python
# Graph-specific properties
node.edges                # Properties that link to other entities
node.flags                # Arbitrary metadata dict
node.is_stub              # Whether node lacks real data

# Methods
node.set_flags(**kwargs)          # Set metadata
node.ensure_flag(**kwargs)        # Set with default
node.has_flags(**kwargs)          # Check flag values
node.match(other, exact=True)     # Pattern matching
node.fill_stub(proxy)             # Fill placeholder
```

**Use Cases:**
- Track enrichment status: `node.set_flags(enriched=True)`
- Pattern matching for graph isomorphism
- Distinguish real entities from placeholders

---

### 3. Backend System - Pluggable Storage

**Abstract Interface:** `followthemoney_graph/backends/graph_backend.py:1`

**Required Methods:**

```python
_has_node(node_id) -> bool
_add_node(node) -> None
_remove_node(node_id) -> None
_add_edge(source, target, key, **data) -> None
_iter_edges(**flags) -> Iterator
_iter_nodes(**flags) -> Iterator
_get_n_nodes() -> int
_get_n_edges() -> int
_get_node(node_id) -> Node
_get_node_edges(node_id) -> list
```

**Current Implementation:** NetworkX backend using `nx.MultiGraph()`

**Future Possibilities:**
- Neo4j backend for persistent graph database
- PostgreSQL backend with pg_graph
- Apache TinkerPop/Gremlin backend

---

### 4. Aleph Operations - Investigative Data Integration

**Location:** `followthemoney_graph/operations/aleph.py:1` (366 LOC - largest module)

**Core Functions:**

#### Data Import
```python
# Fetch specific entities
add_aleph_entities(G, *entity_ids, mapper=map)

# Search and import
add_aleph_search(G, query_string, **filters)

# Import entire collection
add_aleph_collection(G, foreign_id, schema=None)

# Import entity lists with flags
add_lists(G, foreign_id, collection_foreign_ids)
```

#### Enrichment
```python
# Cross-reference matching (auto-merge)
enrich_xref(G, foreign_id,
           match_collection_ids=None,
           min_score=0.5,
           skip_unknown_entities=True)

# Find similar entities
enrich_similar(G, min_score=120, mapper=map)

# Expand relationships
expand(G, schematas=None, filters=None, mapper=map)
```

#### Performance Features
- **Request caching:** 2048-entry LRU cache
- **ThreadPool support:** AlephPool for parallel API calls
- **Query chunking:** Avoid URL length limits
- **Flag tracking:** Skip already-enriched nodes

**Example Workflow:**

```python
from followthemoney_graph.backends.networkx import NetworkxEntityGraph
from followthemoney_graph.operations import aleph

G = NetworkxEntityGraph()

# Load collection
aleph.add_aleph_collection(G, "panama-papers")
# => 10,523 entities added

# Find matches
aleph.enrich_xref(G, "panama-papers", min_score=0.5)
# => Auto-merged 234 matching entities

# Expand relationships
aleph.expand(G, schematas=["Person"])
# => Added 1,457 related persons
```

---

### 5. Graph Operations - Network Analysis

**Location:** `followthemoney_graph/operations/graph.py:1` (80 LOC)

**Available Operations:**

```python
# Pattern matching (graph isomorphism)
find_subgraphs_like(G, pattern_graph, exact=True)
# Returns: list of node mappings matching the pattern

# Shortest paths
paths(G, source_nodes, target_nodes, max_length=None)
# Returns: generator of paths (lists of nodes)

# Degree filtering
filter_degree_min(G, min_degree)
filter_degree_max(G, max_degree)
filter_degree_range(G, (min, max))

# K-core decomposition
filter_kcore(G, k)
# Iteratively removes nodes with degree < k

# Component size filtering
filter_component_size(G, (min_size, max_size))
# Keeps only components within size range
```

**Example: Find Shell Companies**

```python
from followthemoney_graph.operations import graph
from followthemoney import model

# Create pattern: Company -> Person -> Company
pattern = NetworkxEntityGraph()
c1 = model.make_entity("Company")
c1.make_id("c1")
p = model.make_entity("Person")
p.make_id("p")
c2 = model.make_entity("Company")
c2.make_id("c2")

# Connect: c1 -[ownership]-> p -[ownership]-> c2
link1 = model.make_entity("Ownership")
link1.add("asset", c1.id)
link1.add("owner", p.id)
link1.make_id("link1")

link2 = model.make_entity("Ownership")
link2.add("asset", c2.id)
link2.add("owner", p.id)
link2.make_id("link2")

pattern.add_proxies([c1, p, c2, link1, link2])

# Find all matching patterns in main graph
matches = graph.find_subgraphs_like(G, pattern)
for match in matches:
    print(f"Found shell structure: {match}")
```

---

### 6. Export and Visualization

**Location:** `followthemoney_graph/operations/export.py:1` (70 LOC)

**Export Formats:**

```python
# GraphML for Gephi/Cytoscape
export_graphml(G, filename,
              exclude_schemas=None,
              slim=False)

# JSON Lines (preserves all metadata)
with open("graph.jsonl", "w") as fd:
    export_followthemoney_json(G, fd)
```

**Visualization:** `followthemoney_graph/operations/visualize.py:1` (55 LOC)

```python
# Interactive HTML (PyVis)
show_entity_graph_pyvis(G,
                       output_filename="graph.html",
                       notebook=False)

# Static matplotlib
show_entity_graph(G, layout="spring")
```

---

### 7. Caching System

**Location:** `followthemoney_graph/cache.py:1` (39 LOC)

**Abstract Cache Interface:**

```python
class Cache:
    def get(self, key): pass
    def has(self, key): pass
    def store(self, key, value): pass
```

**RedisCache Implementation:**

```python
cache = RedisCache()
cache.store("key", {"data": "value"})  # 90-day expiration
result = cache.get("key")  # JSON deserialized
```

**Configuration:**
```bash
export ENRICH_REDIS_URL="redis://localhost:6379/0"
```

---

## Usage Patterns

### Pattern 1: Basic Graph Construction

```python
from followthemoney import model
from followthemoney_graph.backends.networkx import NetworkxEntityGraph

# Create graph
G = NetworkxEntityGraph()

# Create entities
company = model.make_entity("Company")
company.add("name", "ACME Corp")
company.add("jurisdiction", "us")
company.make_id("acme-corp")

person = model.make_entity("Person")
person.add("name", "John Doe")
person.add("nationality", "us")
person.make_id("john-doe")

# Create relationship
ownership = model.make_entity("Ownership")
ownership.add("owner", person.id)
ownership.add("asset", company.id)
ownership.add("percentage", "25")
ownership.make_id("john-acme-ownership")

# Add to graph (automatic edge creation)
G.add_proxies([company, person, ownership])

print(f"Graph: {G.n_nodes} nodes, {G.n_edges} edges")
# => Graph: 3 nodes, 2 edges

# Query
node = G.get_node_by_proxy(company)
print(f"Company node: {node.id}")
print(f"Properties: {node.get('name')}")
```

---

### Pattern 2: Entity Deduplication

```python
# Create duplicate entities
company1 = model.make_entity("Company")
company1.add("name", "ACME Corporation")
company1.add("country", "us")
company1.make_id("acme-1")

company2 = model.make_entity("Company")
company2.add("name", "ACME Corp.")
company2.add("address", "123 Main St")
company2.make_id("acme-2")

G.add_proxies([company1, company2])
print(f"Before merge: {G.n_nodes} nodes")
# => Before merge: 2 nodes

# Merge duplicates
merged = G.merge_proxies(company1, company2)

print(f"After merge: {G.n_nodes} nodes")
# => After merge: 1 node

print(f"Merged names: {merged.get('name')}")
# => ['ACME Corporation', 'ACME Corp.']

print(f"Merged countries: {merged.get('country')}")
# => ['us']

print(f"Merged addresses: {merged.get('address')}")
# => ['123 Main St']

# All proxy IDs map to merged node
assert G.get_node_by_proxy_id(company1.id) == merged
assert G.get_node_by_proxy_id(company2.id) == merged
```

---

### Pattern 3: Aleph Workflow

```python
from followthemoney_graph.backends.networkx import NetworkxEntityGraph
from followthemoney_graph.operations import aleph, graph, export

G = NetworkxEntityGraph()

# Step 1: Import collection
print("Importing collection...")
count = aleph.add_aleph_collection(G, "my-investigation")
print(f"Imported {count} entities")

# Step 2: Cross-reference matching
print("Finding duplicates...")
aleph.enrich_xref(G,
                 "my-investigation",
                 min_score=0.5)
print(f"After dedup: {G.n_nodes} nodes")

# Step 3: Find similar entities
print("Finding similar entities...")
aleph.enrich_similar(G, min_score=120)

# Step 4: Expand relationships
print("Expanding connections...")
aleph.expand(G, schematas=["Person", "Company"])

print(f"Final: {G.n_nodes} nodes, {G.n_edges} edges")

# Step 5: Filter to interesting networks
G_filtered = graph.filter_component_size(G, (10, 100))
G_core = graph.filter_degree_min(G_filtered, 3)

# Step 6: Export
export.export_graphml(G_core, "investigation.graphml")
```

---

### Pattern 4: Parallel Processing

```python
from followthemoney_graph.operations.aleph import AlephPool
from followthemoney_graph.operations import aleph

G = NetworkxEntityGraph()

# Thousands of entity IDs to fetch
entity_ids = [...]  # 5,000 IDs

# Process in parallel with 20 workers
with AlephPool(max_workers=20) as executor:
    count = aleph.add_aleph_entities(
        G,
        *entity_ids,
        mapper=executor.map  # Parallel execution
    )

print(f"Fetched {count} entities in parallel")
```

---

### Pattern 5: Change Tracking

```python
from followthemoney_graph.lib import EntityGraphTracker

# Track all modifications
with EntityGraphTracker(G) as tracker:
    # Perform operations
    aleph.add_aleph_search(G, "John Doe")
    G.merge_proxies(proxy1, proxy2)
    aleph.expand(G, schematas=["Person"])

# Get change summary
changes = tracker.get_changes()
print(f"Nodes added: {len(changes['nodes_new'])}")
print(f"Edges added: {len(changes['edges_new'])}")
print(f"Nodes merged: {changes['merge']}")
print(f"Time: {changes['time_tracking']:.2f}s")
```

---

### Pattern 6: Graph Filtering Pipeline

```python
from followthemoney_graph.operations import graph

# Start with large graph
print(f"Original: {G.n_nodes} nodes")

# Filter 1: Keep only highly connected nodes
G = graph.filter_degree_min(G, 3)
print(f"After degree filter: {G.n_nodes} nodes")

# Filter 2: Remove outliers (super-connected hubs)
G = graph.filter_degree_max(G, 50)
print(f"After hub removal: {G.n_nodes} nodes")

# Filter 3: Keep medium-sized components
G = graph.filter_component_size(G, (10, 100))
print(f"After component filter: {G.n_nodes} nodes")

# Filter 4: K-core (iterative pruning)
G = graph.filter_kcore(G, k=2)
print(f"After k-core: {G.n_nodes} nodes")
```

---

## Aleph Integration

### What is Aleph?

Aleph is an investigative data platform developed by OCCRP that allows journalists and investigators to:
- Upload and index document collections
- Search across multiple datasets
- Cross-reference entities for matching
- Build investigation timelines
- Collaborate on cases

### Integration Architecture

```
┌──────────────────────────────────────────┐
│  followthemoney-graph                    │
│  ┌────────────────────────────────────┐  │
│  │ operations/aleph.py                │  │
│  │ - add_aleph_collection()           │  │
│  │ - enrich_xref()                    │  │
│  │ - enrich_similar()                 │  │
│  │ - expand()                         │  │
│  └──────────────┬─────────────────────┘  │
│                 │                         │
│  ┌──────────────▼─────────────────────┐  │
│  │ AlephAPI (from alephclient)        │  │
│  │ - 2048-entry LRU cache             │  │
│  │ - ThreadPool support               │  │
│  └──────────────┬─────────────────────┘  │
└─────────────────┼─────────────────────────┘
                  │ HTTP/JSON
                  │
       ┌──────────▼──────────────┐
       │  Aleph Server           │
       │  - Search API           │
       │  - Match API            │
       │  - Collections API      │
       │  - Entities API         │
       └─────────────────────────┘
```

### Key Integration Points

#### 1. Collection Import

```python
aleph.add_aleph_collection(G, "collection-foreign-id",
                          include=None,      # Specific entity IDs
                          schema=None,       # Filter by schema
                          publisher=True)    # Stream from API
```

**Use Case:** Import all entities from "Panama Papers" collection

---

#### 2. Cross-Reference Matching

```python
aleph.enrich_xref(G, "collection-foreign-id",
                 match_collection_ids=[123, 456],
                 entity_schemata="Person",
                 match_schemata="Company",
                 min_score=0.5,
                 skip_unknown_entities=True)
```

**How It Works:**
1. For each node in graph, query Aleph's xref API
2. Find entities in other collections with similarity score >= min_score
3. Automatically merge matched entities into graph
4. Combine all property values

**Use Case:** Find same companies across "Offshore Leaks" and "Panama Papers"

---

#### 3. Similar Entity Discovery

```python
aleph.enrich_similar(G, min_score=120, mapper=map)
```

**How It Works:**
1. For each node, use Aleph's `/match` API
2. Find lookalike entities based on names, dates, countries
3. Add similar entities to graph (no auto-merge)
4. Flag enriched nodes to avoid re-processing

**Use Case:** Find persons with similar names for manual review

---

#### 4. Relationship Expansion

```python
aleph.expand(G,
            schematas=["Person", "Company"],
            filters={"countries": ["us", "uk"]},
            mapper=map)
```

**How It Works:**
1. For each node, query Aleph for related entities
2. Pull in Interval (time-based) and Link (relationship) entities
3. Recursively add connected entities
4. Skip already-present nodes

**Use Case:** Find all employees, board members, and subsidiaries

---

### ThreadPool Support

```python
from followthemoney_graph.operations.aleph import AlephPool

with AlephPool(max_workers=20) as executor:
    # Parallel entity fetching
    aleph.add_aleph_entities(G, *entity_ids, mapper=executor.map)

    # Parallel similarity search
    aleph.enrich_similar(G, mapper=executor.map)

    # Parallel expansion
    aleph.expand(G, mapper=executor.map)
```

**Benefits:**
- 10-20x speedup for large datasets
- Per-thread request caching
- Automatic worker pool management

---

## Operations Reference

### Graph Operations (graph.py)

| Function | Parameters | Returns | Description |
|----------|------------|---------|-------------|
| `find_subgraphs_like` | `G, pattern, exact=True` | list[dict] | Find subgraph isomorphisms matching pattern |
| `paths` | `G, sources, targets, max_length=None` | generator | Shortest paths between node sets |
| `filter_degree_min` | `G, min_degree` | EntityGraph | Keep nodes with degree >= min |
| `filter_degree_max` | `G, max_degree` | EntityGraph | Keep nodes with degree <= max |
| `filter_degree_range` | `G, (min, max)` | EntityGraph | Keep nodes in degree range |
| `filter_kcore` | `G, k` | EntityGraph | K-core decomposition (iterative pruning) |
| `filter_component_size` | `G, (min, max)` | EntityGraph | Keep components in size range |

---

### Aleph Operations (aleph.py)

| Function | Parameters | Description |
|----------|------------|-------------|
| `add_aleph_entities` | `G, *entity_ids, mapper=map` | Fetch specific entities by ID (parallel) |
| `add_aleph_search` | `G, query, **filters` | Search Aleph and add matching entities |
| `add_aleph_collection` | `G, foreign_id, schema=None` | Import entire collection |
| `add_list` | `G, list_id, **flags` | Import entity list with flag tagging |
| `add_lists` | `G, foreign_id, collection_ids` | Import multiple lists |
| `enrich_xref` | `G, foreign_id, min_score=0.5` | Cross-reference matching (auto-merge) |
| `enrich_similar` | `G, min_score=120, mapper=map` | Find similar entities (no merge) |
| `expand` | `G, schematas=None, mapper=map` | Expand relationships |

---

### Export Operations (export.py, visualize.py)

| Function | Parameters | Description |
|----------|------------|-------------|
| `export_graphml` | `G, filename, slim=False` | Export to GraphML (Gephi, Cytoscape) |
| `export_followthemoney_json` | `G, fd` | Export to JSON Lines |
| `show_entity_graph_pyvis` | `G, filename, notebook=False` | Interactive HTML visualization |
| `show_entity_graph` | `G, layout="spring"` | Static matplotlib visualization |

---

### Proxy Operations (proxy.py)

| Function | Parameters | Description |
|----------|------------|-------------|
| `add_entities` | `G, *proxies` | Add entity objects to graph |
| `add_entities_from_file` | `G, fd` | Load entities from JSON Lines |
| `merge_properties` | `G, property_name` | Merge nodes with matching property values |

---

## Backend System

### Abstract Interface (graph_backend.py)

The backend system uses the **Strategy Pattern** to allow different storage implementations:

```python
from followthemoney_graph.backends.graph_backend import GraphBackend

class GraphBackend:
    """Must implement 10 methods"""

    def _has_node(self, node_id):
        raise NotImplementedError

    def _add_node(self, node):
        raise NotImplementedError

    def _remove_node(self, node_id):
        raise NotImplementedError

    def _add_edge(self, source, target, key, **data):
        raise NotImplementedError

    def _iter_edges(self, **flags):
        raise NotImplementedError

    def _iter_nodes(self, **flags):
        raise NotImplementedError

    def _get_n_nodes(self):
        raise NotImplementedError

    def _get_n_edges(self):
        raise NotImplementedError

    def _get_node(self, node_id):
        raise NotImplementedError

    def _get_node_edges(self, node_id):
        raise NotImplementedError
```

### NetworkX Implementation (networkx.py)

```python
from followthemoney_graph.backends.networkx import NetworkxEntityGraph
import networkx as nx

class NetworkxEntityGraph(GraphBackend, EntityGraph):
    def __init__(self):
        super().__init__()
        self.network = nx.MultiGraph()

    def _add_node(self, node):
        self.network.add_node(node.id, data=node)

    def _get_node(self, node_id):
        return self.network.nodes[node_id]["data"]

    def _iter_nodes(self, **flags):
        for node_id in self.network.nodes():
            node = self._get_node(node_id)
            if node.has_flags(**flags):
                yield node

    # ... 7 more method implementations
```

**Storage Structure:**
- **Nodes:** `network.nodes[node_id] = {"data": Node}`
- **Edges:** Multi-edge support with keys
- **In-memory:** All data in RAM

---

### Future Backend Possibilities

#### Neo4j Backend
```python
class Neo4jEntityGraph(GraphBackend, EntityGraph):
    def __init__(self, uri, user, password):
        self.driver = GraphDatabase.driver(uri, auth=(user, password))

    def _add_node(self, node):
        with self.driver.session() as session:
            session.run("CREATE (n:Entity {id: $id, data: $data})",
                       id=node.id, data=node.to_dict())
```

#### PostgreSQL Backend
```python
class PostgresEntityGraph(GraphBackend, EntityGraph):
    def __init__(self, connection_string):
        self.conn = psycopg2.connect(connection_string)

    def _add_node(self, node):
        self.conn.execute(
            "INSERT INTO nodes (id, data) VALUES (%s, %s)",
            (node.id, json.dumps(node.to_dict()))
        )
```

---

## Testing

### Test Suite (test_entity_graph.py:177 LOC)

**Framework:** nose (test discovery)

**Test Coverage:**

| Test | Location | Purpose |
|------|----------|---------|
| `test_create_nodes` | test_entity_graph.py:20 | Node creation and retrieval |
| `test_create_edges` | test_entity_graph.py:35 | Edge relationship creation |
| `test_merge` | test_entity_graph.py:50 | Node merging with edge remapping |
| `test_ensure_flag` | test_entity_graph.py:75 | Flag initialization |
| `test_intersect_basic` | test_entity_graph.py:90 | Graph intersection |

**Test Utilities:**

```python
def random_proxies(schema="LegalEntity"):
    """Generate random test entity"""
    proxy = model.make_entity(schema)
    proxy.add("name", random_string())
    proxy.make_id(random_string())
    return proxy

def create_link(sources, targets):
    """Create test relationship"""
    proxy = model.make_entity("UnknownLink")
    for s in sources:
        proxy.add("subject", s)
    for t in targets:
        proxy.add("object", t)
    proxy.make_id(random_string())
    return proxy
```

**Running Tests:**

```bash
# Run all tests
nosetests

# Run specific test
nosetests followthemoney_graph/tests/test_entity_graph.py:test_merge

# With coverage
nosetests --with-coverage --cover-package=followthemoney_graph
```

---

## Installation

### Via pip

```bash
# Basic installation
pip install followthemoney-graph

# With examples
pip install followthemoney-graph[examples]

# Development installation
git clone https://github.com/occrp/followthemoney-graph.git
cd followthemoney-graph
pip install -e .
```

### Dependencies

**Core:**
- `followthemoney` - Entity data model
- `alephclient` - Aleph API client
- `requests` - HTTP library
- `redis` - Redis client (optional)
- `networkx[all]` - Graph algorithms

**Visualization:**
- `pyvis` - Interactive HTML graphs
- `matplotlib` - Static visualization

**Utilities:**
- `tqdm` - Progress bars
- `normality` - String normalization

### Configuration

**Redis Caching (Optional):**

```bash
export ENRICH_REDIS_URL="redis://localhost:6379/0"
```

Without this, caching is disabled (no-op Cache class).

---

## Known Limitations

### 1. Alpha Status

**From README:**
> "VERY MUCH A WORK IN PROGRESS"
> "Some parts of this are broken or only half implemented"

**Implications:**
- API may change in future versions
- Not recommended for production use
- Some operations may fail unexpectedly

---

### 2. Incomplete Backend Methods

**Tests reference missing methods:**

```python
# Used in tests but not implemented:
G.get_node_in_edges(node)   # ❌ Not in GraphBackend
G.get_node_out_edges(node)  # ❌ Not in GraphBackend
```

**Current workaround:** Use `get_node_edges()` which returns all edges.

---

### 3. Limited CLI

**Current CLI only supports:**
- `ftm enrich <enricher>` - Enrichment plugin integration
- `ftm expand <enricher>` - Expansion plugin integration

**No built-in CLI for:**
- Graph construction from files
- Graph filtering operations
- Export operations
- Visualization

**Workaround:** Use Python scripts (see `examples/`)

---

### 4. In-Memory Only

**NetworkX backend limitations:**
- All data stored in RAM
- No persistence across sessions
- Limited scalability (millions of nodes may be problematic)

**Workaround:**
- Export/import via JSON Lines for persistence
- Implement custom backend for large datasets

---

### 5. ThreadPool Only for Aleph

**Parallel execution only supported for:**
- `add_aleph_entities()`
- `enrich_similar()`
- `expand()`

**Not parallelized:**
- Graph filtering operations
- Node merging
- Local graph algorithms

---

## Key Strengths

1. **Clean Architecture:** Backend abstraction enables future scaling
2. **Rich Aleph Integration:** Deep integration with investigative workflows
3. **Composable Operations:** Functional, chainable graph transformations
4. **Flag-Based Metadata:** Flexible node tagging for custom workflows
5. **Multi-Proxy Support:** Natural handling of entity merging and deduplication
6. **Multiple Export Formats:** GraphML, JSON, HTML for different use cases

---

## Conclusion

**followthemoney-graph** is a powerful tool for investigative journalists and researchers working with entity relationship data. Its tight integration with the Aleph platform makes it particularly valuable for:

- Cross-referencing entities across multiple data sources
- Building networks from investigative datasets
- Deduplicating and merging entity records
- Visualizing complex relationship networks
- Exporting to analysis tools like Gephi

While currently in alpha status, its clean architecture and pluggable backend design position it well for future scaling to production-grade systems. The library is best suited for research, investigative journalism, and development work rather than production deployments.

**Recommended For:**
- Investigative journalists using Aleph
- Data analysts working with followthemoney entities
- Researchers analyzing relationship networks
- Developers building investigative tools

**Not Recommended For:**
- Production systems requiring stability guarantees
- Real-time graph applications
- Very large graphs (millions of nodes) without custom backend
- Applications requiring graph database features (queries, transactions)

---

**Documentation Version:** 1.0
**Last Updated:** 2025-11-16
**Project Version:** 0.0.1 (alpha)
