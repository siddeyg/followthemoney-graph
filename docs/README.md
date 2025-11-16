# followthemoney-graph Documentation

Complete documentation for the followthemoney-graph library.

**Project Version:** 0.0.1 (Alpha)
**Documentation Version:** 1.0
**Last Updated:** 2025-11-16

---

## Quick Links

- **[Architecture Guide](architecture.md)** - System design and component architecture
- **[Command Reference](command-reference.md)** - Complete API reference with examples
- **[Usage Guide](../claude.md)** - Comprehensive usage patterns and examples

---

## Documentation Structure

### 1. Main Documentation

#### [claude.md](../claude.md) - Comprehensive Analysis
**Recommended starting point** - Complete project analysis including:
- Executive summary
- Project structure
- Core modules and components
- Key functionality overview
- Usage patterns and examples
- Aleph integration guide
- Installation and configuration
- Known limitations

**Target Audience:** New users, developers evaluating the library

**Length:** ~15,000 words

---

### 2. Architecture Documentation

#### [architecture.md](architecture.md) - System Design
Deep dive into the technical architecture:
- Layered architecture overview
- Component responsibilities
- Backend abstraction system
- Data flow diagrams
- Caching architecture
- Threading model
- Extension points
- Performance characteristics

**Target Audience:** Contributors, advanced users, architects

**Length:** ~8,000 words

---

### 3. API Documentation

#### [command-reference.md](command-reference.md) - Complete API Reference
Exhaustive reference for all functions and methods:
- EntityGraph API (construction, retrieval, merging)
- Node API (properties, methods)
- Graph operations (filtering, pattern matching)
- Aleph operations (import, enrichment, expansion)
- Export and visualization
- Utility functions
- Complete workflow examples
- Error handling patterns

**Target Audience:** All users, reference documentation

**Length:** ~12,000 words

---

## Getting Started

### Quick Start (5 minutes)

```python
from followthemoney import model
from followthemoney_graph.backends.networkx import NetworkxEntityGraph

# 1. Create graph
G = NetworkxEntityGraph()

# 2. Create entities
person = model.make_entity("Person")
person.add("name", "John Doe")
person.make_id("john")

company = model.make_entity("Company")
company.add("name", "ACME Corp")
company.make_id("acme")

# 3. Create relationship
ownership = model.make_entity("Ownership")
ownership.add("owner", person.id)
ownership.add("asset", company.id)
ownership.make_id("john-acme")

# 4. Add to graph
G.add_proxies([person, company, ownership])

# 5. Query
print(f"Graph: {G.n_nodes} nodes, {G.n_edges} edges")
for node in G.nodes():
    print(f"  {node.get('name')}")
```

**Next Steps:** Read [claude.md](../claude.md) for comprehensive usage patterns

---

### Installation

```bash
# Basic installation
pip install followthemoney-graph

# With examples
pip install followthemoney-graph[examples]

# Development
git clone https://github.com/occrp/followthemoney-graph.git
cd followthemoney-graph
pip install -e .
```

---

## Documentation by Use Case

### I want to...

#### Build a Graph from Entities
→ See [command-reference.md#entitygraph-api](command-reference.md#entitygraph-api)
→ Examples in [claude.md#usage-patterns](../claude.md#usage-patterns)

#### Integrate with Aleph
→ See [command-reference.md#aleph-operations](command-reference.md#aleph-operations)
→ Deep dive in [claude.md#aleph-integration](../claude.md#aleph-integration)

#### Filter and Analyze Networks
→ See [command-reference.md#graph-operations](command-reference.md#graph-operations)
→ Examples in [claude.md#pattern-6-graph-filtering-pipeline](../claude.md#pattern-6-graph-filtering-pipeline)

#### Export for Visualization
→ See [command-reference.md#export-operations](command-reference.md#export-operations)
→ Examples in [claude.md#pattern-5-visualization-and-export](../claude.md#pattern-5-visualization-and-export)

#### Understand the Architecture
→ See [architecture.md](architecture.md)

#### Implement a Custom Backend
→ See [architecture.md#backend-system](architecture.md#backend-system)
→ Examples in [architecture.md#extension-points](architecture.md#extension-points)

#### Contribute to the Project
→ See [architecture.md](architecture.md) for design patterns
→ See [claude.md#testing](../claude.md#testing) for testing approach

---

## Key Concepts

### Entity and Proxy

**Entity:** A thing in the real world (person, company, payment, etc.)

**Proxy:** followthemoney's representation of an entity with properties

```python
from followthemoney import model

person = model.make_entity("Person")  # Create proxy
person.add("name", "John Doe")         # Add properties
person.make_id("john-doe")             # Generate ID
```

**Learn more:** [followthemoney documentation](https://followthemoney.tech/)

---

### Node

**Node:** Graph representation of one or more merged proxies

```python
# Add proxy to graph -> creates node
node = G.add_proxy(person)

# Node wraps proxy(ies)
assert person in node.proxies

# Access properties
print(node.get("name"))  # ["John Doe"]

# Merge nodes
merged = G.merge_nodes(node1, node2)
print(len(merged.proxies))  # 2 or more
```

**Learn more:** [command-reference.md#node-api](command-reference.md#node-api)

---

### Graph Backend

**Backend:** Storage implementation (NetworkX, Neo4j, PostgreSQL, etc.)

```python
# Current implementation: NetworkX (in-memory)
from followthemoney_graph.backends.networkx import NetworkxEntityGraph
G = NetworkxEntityGraph()

# Future: Database-backed
# from followthemoney_graph.backends.neo4j import Neo4jEntityGraph
# G = Neo4jEntityGraph(uri="bolt://localhost:7687")
```

**Learn more:** [architecture.md#backend-system](architecture.md#backend-system)

---

### Flags

**Flags:** Arbitrary metadata for tracking processing state

```python
# Initialize flags
G.ensure_flag(processed=False, score=0)

# Set flags
node.set_flags(processed=True, score=0.95, source="aleph")

# Query by flags
for node in G.nodes(processed=False):
    process(node)
    node.set_flags(processed=True)
```

**Learn more:** [command-reference.md#flag-management](command-reference.md#flag-management)

---

## Common Workflows

### Workflow 1: Basic Graph Construction

```python
from followthemoney_graph.backends.networkx import NetworkxEntityGraph

# Load entities from file
G = NetworkxEntityGraph()
with open("entities.jsonl") as fd:
    G = NetworkxEntityGraph.from_file(fd)

# Merge duplicates
from followthemoney_graph.operations import proxy
proxy.merge_properties(G, "registrationNumber")

# Export
with open("deduped.jsonl", "w") as fd:
    G.to_file(fd)
```

**Full example:** [claude.md#pattern-2-entity-deduplication](../claude.md#pattern-2-entity-deduplication)

---

### Workflow 2: Aleph Investigation

```python
from followthemoney_graph.backends.networkx import NetworkxEntityGraph
from followthemoney_graph.operations import aleph, graph, export

G = NetworkxEntityGraph()

# Import collection
aleph.add_aleph_collection(G, "my-case")

# Cross-reference matching
aleph.enrich_xref(G, "my-case", min_score=0.5)

# Expand relationships
aleph.expand(G, schematas=["Person", "Company"])

# Filter and export
G = graph.filter_degree_min(G, 3)
export.export_graphml(G, "network.graphml")
```

**Full example:** [claude.md#pattern-3-aleph-workflow](../claude.md#pattern-3-aleph-workflow)

---

### Workflow 3: Network Analysis

```python
from followthemoney_graph.operations import graph

# Filter pipeline
G = graph.filter_degree_min(G, 2)           # Remove isolated nodes
G = graph.filter_kcore(G, k=2)              # Find 2-core
G = graph.filter_component_size(G, (5, 50)) # Medium networks

# Find patterns
pattern = create_shell_company_pattern()
matches = graph.find_subgraphs_like(G, pattern)

# Analyze paths
person = G.get_node_by_proxy_id("person-1")
company = G.get_node_by_proxy_id("company-1")
paths = list(graph.paths(G, [person], [company]))
```

**Full example:** [claude.md#pattern-6-graph-filtering-pipeline](../claude.md#pattern-6-graph-filtering-pipeline)

---

### Workflow 4: Parallel Processing

```python
from followthemoney_graph.operations.aleph import AlephPool
from followthemoney_graph.operations import aleph

# Parallel Aleph operations
with AlephPool(max_workers=20) as executor:
    # Fetch entities in parallel
    aleph.add_aleph_entities(G, *entity_ids, mapper=executor.map)

    # Enrich in parallel
    aleph.enrich_similar(G, min_score=120, mapper=executor.map)

    # Expand in parallel
    aleph.expand(G, schematas=["Person"], mapper=executor.map)
```

**Full example:** [claude.md#pattern-4-parallel-processing](../claude.md#pattern-4-parallel-processing)

---

## API Overview

### Core Classes

| Class | Module | Purpose |
|-------|--------|---------|
| `EntityGraph` | `entity_graph` | Base graph API |
| `NetworkxEntityGraph` | `backends.networkx` | NetworkX implementation |
| `Node` | `node` | Entity wrapper with graph features |
| `GraphBackend` | `backends.graph_backend` | Abstract backend interface |

### Main Operations Modules

| Module | LOC | Purpose |
|--------|-----|---------|
| `operations.aleph` | 366 | Aleph integration |
| `operations.graph` | 80 | Graph algorithms |
| `operations.export` | 70 | Export functions |
| `operations.visualize` | 55 | Visualization |
| `operations.proxy` | 51 | Entity operations |
| `operations.utils` | 32 | Utilities |

### Most Used Functions

**Graph Construction:**
- `G.add_proxy(proxy)` - Add entity
- `G.add_proxies(proxies)` - Add multiple
- `G.merge_nodes(*nodes)` - Merge duplicates

**Retrieval:**
- `G.get_node_by_proxy_id(id)` - Get node by entity ID
- `G.nodes(**flags)` - Iterate nodes
- `G.edges()` - Iterate edges

**Aleph:**
- `aleph.add_aleph_collection(G, id)` - Import collection
- `aleph.enrich_xref(G, id, min_score)` - Cross-reference
- `aleph.expand(G, schematas)` - Expand relationships

**Filtering:**
- `graph.filter_degree_min(G, n)` - Degree filter
- `graph.filter_kcore(G, k)` - K-core
- `graph.filter_component_size(G, range)` - Component filter

**Export:**
- `export.export_graphml(G, file)` - GraphML export
- `visualize.show_entity_graph_pyvis(G, file)` - Interactive HTML

**Full reference:** [command-reference.md](command-reference.md)

---

## Technical Specifications

### Requirements

**Python:** 3.7+

**Core Dependencies:**
- followthemoney
- alephclient
- networkx[all]
- redis (optional)

**Visualization:**
- pyvis (interactive HTML)
- matplotlib (static plots)

### Performance

**NetworkX Backend:**
- **Nodes:** 1M-10M (RAM dependent)
- **Edges:** 10M-100M
- **Operations:** O(1) to O(n!)
- **Storage:** In-memory only

**Parallel Operations:**
- **Workers:** 10-50 (I/O bound)
- **Speedup:** 10-20x for Aleph operations

### Limitations

**Current (v0.0.1):**
- Alpha status (incomplete features)
- In-memory only (NetworkX backend)
- Some backend methods not implemented
- Limited CLI

**Full details:** [claude.md#known-limitations](../claude.md#known-limitations)

---

## Examples

### Code Examples

**Repository:**
- `examples/companies_to_employees.py` - Aleph workflow example

**Documentation:**
- [claude.md](../claude.md) - 7 complete usage patterns
- [command-reference.md](command-reference.md) - Function-level examples

### Example Use Cases

**Investigative Journalism:**
- Cross-reference leaks datasets
- Find company ownership chains
- Identify shell company networks
- Trace money flows

**Research:**
- Entity deduplication
- Network analysis
- Pattern detection
- Data integration

**Data Engineering:**
- Entity resolution
- Graph construction from ETL
- Data quality assessment
- Relationship extraction

---

## Contributing

### Development Setup

```bash
# Clone repository
git clone https://github.com/occrp/followthemoney-graph.git
cd followthemoney-graph

# Install in development mode
pip install -e .

# Run tests
nosetests

# Run with coverage
nosetests --with-coverage --cover-package=followthemoney_graph
```

### Code Structure

**Core:**
- `followthemoney_graph/entity_graph.py` - Main API
- `followthemoney_graph/node.py` - Node wrapper
- `followthemoney_graph/backends/` - Storage backends

**Operations:**
- `followthemoney_graph/operations/aleph.py` - Aleph integration
- `followthemoney_graph/operations/graph.py` - Algorithms
- `followthemoney_graph/operations/export.py` - Export
- `followthemoney_graph/operations/visualize.py` - Visualization

**Tests:**
- `followthemoney_graph/tests/test_entity_graph.py` - Unit tests

### Design Patterns

**Architecture:** [architecture.md](architecture.md)

**Key Patterns:**
- Strategy Pattern (backends)
- Lazy Delegation (EntityGraph → Backend)
- Factory Pattern (graph construction)
- Flag-based metadata tracking

---

## Resources

### External Documentation

**followthemoney:**
- Website: https://followthemoney.tech/
- GitHub: https://github.com/alephdata/followthemoney

**Aleph:**
- Website: https://docs.alephdata.org/
- GitHub: https://github.com/alephdata/aleph

**NetworkX:**
- Website: https://networkx.org/
- Documentation: https://networkx.org/documentation/

### Related Projects

- **alephclient** - Python client for Aleph API
- **followthemoney-store** - FTM entity storage
- **followthemoney-enrich** - Entity enrichment plugins

---

## Support and Community

**Issues:** https://github.com/occrp/followthemoney-graph/issues

**Maintainer:** OCCRP (Organized Crime and Corruption Reporting Project)

**License:** MIT

---

## Version History

**v0.0.1 (Alpha)** - Current
- Initial release
- NetworkX backend
- Aleph integration
- Basic graph operations
- Export and visualization
- Known incomplete features

**Planned:**
- v0.1.0: Complete backend interface, bug fixes
- v0.2.0: Database backends (Neo4j, PostgreSQL)
- v1.0.0: Stable API, production-ready

---

## Document Index

| Document | Purpose | Audience | Length |
|----------|---------|----------|--------|
| [claude.md](../claude.md) | Comprehensive analysis & guide | All users | ~15k words |
| [architecture.md](architecture.md) | Technical architecture | Developers, contributors | ~8k words |
| [command-reference.md](command-reference.md) | API reference | All users | ~12k words |
| **README.md** (this file) | Documentation index | All users | ~2k words |

---

**Total Documentation:** ~37,000 words

**Last Updated:** 2025-11-16

**Feedback:** Please report documentation issues at https://github.com/occrp/followthemoney-graph/issues
