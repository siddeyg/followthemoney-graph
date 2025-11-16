# Command Reference

Complete reference for all functions, methods, and operations in followthemoney-graph with usage examples.

---

## Table of Contents

1. [EntityGraph API](#entitygraph-api)
2. [Node API](#node-api)
3. [Graph Operations](#graph-operations)
4. [Aleph Operations](#aleph-operations)
5. [Export Operations](#export-operations)
6. [Visualization Operations](#visualization-operations)
7. [Proxy Operations](#proxy-operations)
8. [Utility Functions](#utility-functions)

---

## EntityGraph API

### Constructor

#### `NetworkxEntityGraph()`

Create a new graph with NetworkX backend.

```python
from followthemoney_graph.backends.networkx import NetworkxEntityGraph

G = NetworkxEntityGraph()
```

**Returns:** Empty EntityGraph instance

---

### Adding Entities

#### `add_proxy(proxy)`

Add a single entity to the graph.

```python
from followthemoney import model

person = model.make_entity("Person")
person.add("name", "John Doe")
person.make_id("john-doe")

node = G.add_proxy(person)
```

**Parameters:**
- `proxy` (Proxy): followthemoney entity

**Returns:** Node object

**Behavior:**
- Creates new Node wrapping the proxy
- Automatically creates edges if proxy has relationship properties
- Creates stub nodes for missing edge targets

---

#### `add_proxies(proxies)`

Add multiple entities to the graph.

```python
proxies = [person1, person2, company1]
nodes = G.add_proxies(proxies)
```

**Parameters:**
- `proxies` (list[Proxy]): List of entities

**Returns:** list[Node]

---

#### `add_stub(proxy_id)`

Create a placeholder node for an entity that will be added later.

```python
stub = G.add_stub("unknown-entity-id")
print(stub.is_stub)  # True

# Later, fill the stub
real_entity = model.make_entity("Company")
real_entity.id = "unknown-entity-id"
real_entity.add("name", "ACME Corp")

G.add_proxy(real_entity)  # Automatically fills the stub
```

**Parameters:**
- `proxy_id` (str): Entity ID

**Returns:** Stub Node

**Use Case:** When parsing relationships before all entities are loaded

---

### Retrieving Nodes

#### `get_node(node_id)`

Get node by its ID.

```python
node = G.get_node("node-123")
```

**Parameters:**
- `node_id` (str): Node identifier

**Returns:** Node object

**Raises:** KeyError if node doesn't exist

---

#### `get_node_by_proxy(proxy)`

Get node containing a specific proxy.

```python
node = G.get_node_by_proxy(person)
```

**Parameters:**
- `proxy` (Proxy): Entity object

**Returns:** Node object

**Raises:** KeyError if proxy not in graph

---

#### `get_node_by_proxy_id(proxy_id)`

Get node by proxy ID (handles merging).

```python
# Even if proxy was merged, this finds the merged node
node = G.get_node_by_proxy_id("original-proxy-id")
```

**Parameters:**
- `proxy_id` (str): Entity ID

**Returns:** Node object (possibly merged)

**Key Feature:** Automatically follows merge mappings

---

#### `get_node_neighborhood(node)`

Get all directly connected nodes.

```python
neighbors = G.get_node_neighborhood(node)
for neighbor in neighbors:
    print(neighbor.get("name"))
```

**Parameters:**
- `node` (Node): Starting node

**Returns:** list[Node]

---

#### `get_node_edges(node)`

Get all edges connected to a node.

```python
edges = G.get_node_edges(node)
for source, target, key, data in edges:
    print(f"{source} -> {target} (property: {data['property']})")
```

**Parameters:**
- `node` (Node): Target node

**Returns:** list[tuple] - Each tuple: (source_id, target_id, edge_key, edge_data)

---

### Merging Nodes

#### `merge_nodes(*nodes)`

Merge multiple nodes into one.

```python
node1 = G.get_node_by_proxy_id("person-1")
node2 = G.get_node_by_proxy_id("person-2")

merged = G.merge_nodes(node1, node2)

print(len(merged.proxies))  # 2
print(merged.get("name"))   # All names from both nodes
```

**Parameters:**
- `*nodes` (Node): Variable number of nodes to merge

**Returns:** Merged Node

**Behavior:**
- Combines all proxies from all nodes
- Merges all properties
- Remaps all edges to merged node
- Deletes original nodes
- Updates `_id_to_canonical` mapping

---

#### `merge_proxies(*proxies)`

Merge nodes by their proxies.

```python
merged = G.merge_proxies(person1, person2, person3)
```

**Parameters:**
- `*proxies` (Proxy): Entities whose nodes should merge

**Returns:** Merged Node

**Convenience wrapper** for `merge_nodes()`

---

### Iteration

#### `nodes(**flag_filters)`

Iterate all nodes, optionally filtered by flags.

```python
# All nodes
for node in G.nodes():
    print(node.id)

# Nodes with specific flags
for node in G.nodes(enriched=True, verified=False):
    print(f"Enriched but not verified: {node.id}")
```

**Parameters:**
- `**flag_filters` (dict): Key-value pairs to match

**Returns:** Iterator[Node]

**Example flag filtering:**
```python
G.ensure_flag(processed=False)  # Initialize flag on all nodes

for node in G.nodes():
    process(node)
    node.set_flags(processed=True)

# Later, find unprocessed nodes
unprocessed = list(G.nodes(processed=False))
```

---

#### `edges(**flag_filters)`

Iterate all edges.

```python
for source_id, target_id, key, data in G.edges():
    print(f"{source_id} -> {target_id}")
    print(f"  Property: {data.get('property')}")
    print(f"  Type: {data.get('schema')}")
```

**Parameters:**
- `**flag_filters` (dict): Edge flag filters (if supported)

**Returns:** Iterator[tuple]

**Tuple format:** `(source_id, target_id, edge_key, edge_data_dict)`

---

### Graph Properties

#### `n_nodes`

Number of nodes in graph.

```python
print(f"Graph has {G.n_nodes} nodes")
```

**Returns:** int

---

#### `n_edges`

Number of edges in graph.

```python
print(f"Graph has {G.n_edges} edges")
```

**Returns:** int

---

#### `__contains__(item)`

Check if entity or node is in graph.

```python
if person.id in G:
    print("Person is in graph")

if "node-123" in G:
    print("Node exists")
```

**Parameters:**
- `item` (str): Proxy ID or node ID

**Returns:** bool

---

### Flag Management

#### `ensure_flag(**kwargs)`

Set flag on all nodes with default value.

```python
# Initialize 'processed' flag to False for all nodes
G.ensure_flag(processed=False)

# Initialize multiple flags
G.ensure_flag(enriched=False, verified=False, priority=0)
```

**Parameters:**
- `**kwargs` (dict): Flag names and default values

**Use Case:** Prepare flags before processing

---

### Persistence

#### `to_file(fd)`

Save graph to file (JSON Lines format).

```python
with open("graph.jsonl", "w") as fd:
    G.to_file(fd)
```

**Parameters:**
- `fd` (file): File descriptor opened for writing

**Format:**
```json
{"id": "node-123", "proxy": {...}, "flags": {...}}
{"id": "node-456", "proxy": {...}, "flags": {...}}
```

**Preserves:**
- All proxies
- Node IDs
- Flags
- Merged proxy mappings

---

#### `from_file(fd)`

Load graph from file.

```python
with open("graph.jsonl") as fd:
    G = NetworkxEntityGraph.from_file(fd)

print(f"Loaded {G.n_nodes} nodes")
```

**Parameters:**
- `fd` (file): File descriptor opened for reading

**Returns:** EntityGraph instance

---

### Composition

#### `intersect(*graphs)`

Create graph containing only entities present in all input graphs.

```python
g1 = NetworkxEntityGraph()
g2 = NetworkxEntityGraph()
g3 = NetworkxEntityGraph()

# ... populate graphs ...

common = NetworkxEntityGraph.intersect(g1, g2, g3)
print(f"Common entities: {common.n_nodes}")
```

**Parameters:**
- `*graphs` (EntityGraph): Graphs to intersect

**Returns:** EntityGraph with common entities

**Use Case:** Find overlap between datasets

---

## Node API

### Properties

#### `node.id`

Unique node identifier.

```python
print(node.id)  # "node-abc123"
```

---

#### `node.proxies`

Set of all proxies in this node.

```python
for proxy in node.proxies:
    print(f"Proxy {proxy.id}: {proxy.get('name')}")
```

**Type:** set[Proxy]

---

#### `node.properties`

Merged properties from all proxies.

```python
names = node.properties.get("name", [])
countries = node.properties.get("country", [])
```

**Type:** dict

---

#### `node.schema`

FTM schema (Person, Company, etc.).

```python
if node.schema.name == "Person":
    print("This is a person")
```

**Type:** Schema object

---

#### `node.flags`

Arbitrary metadata dictionary.

```python
print(node.flags.get("enriched"))  # True/False
print(node.flags.get("score"))     # Numeric score
```

**Type:** dict

---

#### `node.edges`

Properties that create edges to other entities.

```python
for prop_name in node.edges:
    targets = node.get(prop_name)
    print(f"{prop_name}: {targets}")

# Example output:
# member: ['person-1', 'person-2']
# organization: ['company-xyz']
```

**Type:** Iterator[str]

---

#### `node.is_stub`

Whether node is a placeholder (no proxies yet).

```python
if node.is_stub:
    print("Stub node - needs to be filled")
```

**Type:** bool

---

### Methods

#### `node.get(property_name)`

Get property values.

```python
names = node.get("name")        # ["John Doe", "J. Doe"]
countries = node.get("country") # ["us"]
```

**Parameters:**
- `property_name` (str): FTM property name

**Returns:** list of values

---

#### `node.set_flags(**kwargs)`

Set flag values.

```python
node.set_flags(enriched=True, score=0.95, source="aleph")
```

**Parameters:**
- `**kwargs` (dict): Flag names and values

---

#### `node.ensure_flag(**kwargs)`

Set flag with default if not exists.

```python
node.ensure_flag(count=0)  # Set to 0 if not exists
node.flags["count"] += 1   # Increment
```

**Parameters:**
- `**kwargs` (dict): Flag names and default values

---

#### `node.has_flags(**kwargs)`

Check if flags match values.

```python
if node.has_flags(enriched=True, verified=True):
    print("Node is enriched and verified")
```

**Parameters:**
- `**kwargs` (dict): Flag names and expected values

**Returns:** bool

---

#### `node.match(other, ignore_edges=True, exact=True)`

Pattern matching for graph isomorphism.

```python
pattern_node = ...  # Node with specific schema/properties

for node in G.nodes():
    if node.match(pattern_node, exact=True):
        print(f"Match found: {node.id}")
```

**Parameters:**
- `other` (Node): Pattern to match
- `ignore_edges` (bool): Whether to ignore edge properties
- `exact` (bool): Exact vs. partial matching

**Returns:** bool

---

## Graph Operations

**Module:** `followthemoney_graph.operations.graph`

### Pattern Matching

#### `find_subgraphs_like(G, pattern, exact=True)`

Find subgraphs matching a pattern (graph isomorphism).

```python
from followthemoney_graph.operations import graph
from followthemoney import model

# Create pattern: Person -> Company
pattern = NetworkxEntityGraph()

person = model.make_entity("Person")
person.make_id("p")
pattern.add_proxy(person)

company = model.make_entity("Company")
company.make_id("c")
pattern.add_proxy(company)

link = model.make_entity("Ownership")
link.add("owner", person.id)
link.add("asset", company.id)
link.make_id("link")
pattern.add_proxy(link)

# Find all matches
matches = graph.find_subgraphs_like(G, pattern, exact=True)

for match in matches:
    print("Found pattern:")
    print(f"  Person: {match['p']}")
    print(f"  Company: {match['c']}")
```

**Parameters:**
- `G` (EntityGraph): Graph to search
- `pattern` (EntityGraph): Pattern graph
- `exact` (bool): Exact node matching vs. schema-only

**Returns:** list[dict] - Each dict maps pattern node IDs to actual node IDs

**Use Cases:**
- Find shell company structures
- Detect circular ownership
- Identify suspicious patterns

---

### Path Finding

#### `paths(G, source_nodes, target_nodes, max_length=None)`

Find shortest paths between node sets.

```python
from followthemoney_graph.operations import graph

person = G.get_node_by_proxy_id("person-1")
company = G.get_node_by_proxy_id("company-1")

# Find paths
all_paths = list(graph.paths(G, [person], [company], max_length=5))

for path in all_paths:
    print("Path:", " -> ".join(n.id for n in path))
    print(f"Length: {len(path) - 1} hops")
```

**Parameters:**
- `G` (EntityGraph): Graph to search
- `source_nodes` (list[Node]): Starting nodes
- `target_nodes` (list[Node]): Target nodes
- `max_length` (int, optional): Maximum path length

**Returns:** Generator[list[Node]]

**Use Cases:**
- Find connections between entities
- Calculate separation degrees
- Investigate relationships

---

### Degree Filtering

#### `filter_degree_min(G, min_degree)`

Keep only nodes with degree >= threshold.

```python
from followthemoney_graph.operations import graph

# Keep only highly connected nodes
G_core = graph.filter_degree_min(G, 5)
print(f"Reduced from {G.n_nodes} to {G_core.n_nodes} nodes")
```

**Parameters:**
- `G` (EntityGraph): Input graph
- `min_degree` (int): Minimum degree

**Returns:** New EntityGraph

**Use Case:** Find hub entities

---

#### `filter_degree_max(G, max_degree)`

Keep only nodes with degree <= threshold.

```python
# Remove super-connected hubs
G_filtered = graph.filter_degree_max(G, 50)
```

**Parameters:**
- `G` (EntityGraph): Input graph
- `max_degree` (int): Maximum degree

**Returns:** New EntityGraph

**Use Case:** Remove outliers

---

#### `filter_degree_range(G, degree_range)`

Keep nodes within degree range.

```python
# Keep moderately connected nodes (5-20 connections)
G_medium = graph.filter_degree_range(G, (5, 20))
```

**Parameters:**
- `G` (EntityGraph): Input graph
- `degree_range` (tuple): (min_degree, max_degree)

**Returns:** New EntityGraph

---

### K-Core Decomposition

#### `filter_kcore(G, k)`

Iteratively remove nodes with degree < k.

```python
from followthemoney_graph.operations import graph

# Keep 3-core (nodes with at least 3 connections in the core)
G_core = graph.filter_kcore(G, k=3)
```

**Parameters:**
- `G` (EntityGraph): Input graph
- `k` (int): Core number

**Returns:** New EntityGraph

**Algorithm:**
1. Remove all nodes with degree < k
2. Repeat until no more nodes can be removed
3. Return remaining graph

**Use Case:** Find tightly connected core network

---

### Component Filtering

#### `filter_component_size(G, size_range)`

Keep only components within size range.

```python
from followthemoney_graph.operations import graph

# Keep medium-sized networks (10-100 entities)
G_medium = graph.filter_component_size(G, (10, 100))

# Keep only large components
G_large = graph.filter_component_size(G, (100, float('inf')))
```

**Parameters:**
- `G` (EntityGraph): Input graph
- `size_range` (tuple): (min_size, max_size)

**Returns:** New EntityGraph

**Use Cases:**
- Filter out isolated entities
- Focus on specific network sizes
- Remove noise

---

## Aleph Operations

**Module:** `followthemoney_graph.operations.aleph`

### Data Import

#### `add_aleph_entities(G, *entity_ids, mapper=map)`

Fetch specific entities from Aleph.

```python
from followthemoney_graph.operations import aleph

entity_ids = ["entity-1", "entity-2", "entity-3"]
count = aleph.add_aleph_entities(G, *entity_ids)
print(f"Added {count} entities")

# Parallel fetching
from followthemoney_graph.operations.aleph import AlephPool

with AlephPool(max_workers=10) as executor:
    count = aleph.add_aleph_entities(G, *entity_ids, mapper=executor.map)
```

**Parameters:**
- `G` (EntityGraph): Target graph
- `*entity_ids` (str): Entity IDs to fetch
- `mapper` (function): map or executor.map for parallel execution

**Returns:** int - Number of new nodes added

---

#### `add_aleph_search(G, query, **filters)`

Search Aleph and add matching entities.

```python
from followthemoney_graph.operations import aleph

# Simple search
aleph.add_aleph_search(G, "John Doe")

# With filters
aleph.add_aleph_search(G, "ACME",
                      schema="Company",
                      countries=["us", "uk"])
```

**Parameters:**
- `G` (EntityGraph): Target graph
- `query` (str): Search query
- `**filters`: Additional Aleph search filters

**Returns:** int - Entities added

---

#### `add_aleph_collection(G, foreign_id, include=None, schema=None, publisher=True)`

Import entire collection from Aleph.

```python
from followthemoney_graph.operations import aleph

# Import all entities
count = aleph.add_aleph_collection(G, "panama-papers")
print(f"Imported {count} entities")

# Filter by schema
count = aleph.add_aleph_collection(G, "panama-papers",
                                  schema="Person")

# Specific entities only
count = aleph.add_aleph_collection(G, "panama-papers",
                                  include=["entity-1", "entity-2"])
```

**Parameters:**
- `G` (EntityGraph): Target graph
- `foreign_id` (str): Collection foreign ID
- `include` (list, optional): Specific entity IDs
- `schema` (str, optional): Filter by schema
- `publisher` (bool): Use publisher API (streaming)

**Returns:** int - Entities added

---

#### `add_list(G, list_id, **flags)` / `add_lists(G, foreign_id, collection_foreign_ids)`

Import entity lists with flag tagging.

```python
from followthemoney_graph.operations import aleph

# Import single list with flags
aleph.add_list(G, "sanctions-list",
              sanctioned=True,
              source="OFAC")

# Import all lists from collection
aleph.add_lists(G, "my-investigation",
               ["list-1-collection", "list-2-collection"])
```

**Parameters:**
- `G` (EntityGraph): Target graph
- `list_id` (str): Entity list ID
- `foreign_id` (str): Collection containing lists
- `collection_foreign_ids` (list): Collections to pull lists from
- `**flags` (dict): Flags to set on imported entities

**Returns:** int - Entities added

**Use Case:** Import watchlists, sanctions lists, etc. with tagging

---

### Enrichment

#### `enrich_xref(G, foreign_id, match_collection_ids=None, entity_schemata=None, match_schemata=None, min_score=0.5, skip_unknown_entities=True)`

Cross-reference matching with automatic merging.

```python
from followthemoney_graph.operations import aleph

# Find matches across all collections
aleph.enrich_xref(G, "my-collection", min_score=0.7)

# Match specific schemas
aleph.enrich_xref(G, "my-collection",
                 entity_schemata="Person",
                 match_schemata="Person",
                 min_score=0.5)

# Match against specific collections
aleph.enrich_xref(G, "my-collection",
                 match_collection_ids=[123, 456],
                 min_score=0.6)
```

**Parameters:**
- `G` (EntityGraph): Graph to enrich
- `foreign_id` (str): Collection foreign ID
- `match_collection_ids` (list, optional): Collections to search
- `entity_schemata` (str, optional): Schema filter for entities
- `match_schemata` (str, optional): Schema filter for matches
- `min_score` (float): Minimum match score (0-1)
- `skip_unknown_entities` (bool): Skip entities not in Aleph

**Returns:** None (modifies graph in-place)

**Behavior:**
- For each node, query Aleph's xref API
- Find entities with score >= min_score
- Automatically merge matched entities
- Flag processed nodes (xref=True)

---

#### `enrich_similar(G, min_score=120, mapper=map)`

Find similar entities (no auto-merge).

```python
from followthemoney_graph.operations import aleph

# Find similar entities
aleph.enrich_similar(G, min_score=120)

# Parallel execution
from followthemoney_graph.operations.aleph import AlephPool

with AlephPool(max_workers=20) as executor:
    aleph.enrich_similar(G, min_score=150, mapper=executor.map)
```

**Parameters:**
- `G` (EntityGraph): Graph to enrich
- `min_score` (int): Minimum similarity score
- `mapper` (function): map or executor.map

**Returns:** None

**Behavior:**
- For each node, query Aleph's match API
- Add similar entities to graph (no merge)
- Flag processed nodes (similar=True)

**Use Case:** Find potential duplicates for manual review

---

#### `expand(G, schematas=None, filters=None, mapper=map)`

Expand relationships from Aleph.

```python
from followthemoney_graph.operations import aleph

# Expand all relationships
aleph.expand(G)

# Expand only specific schemas
aleph.expand(G, schematas=["Person", "Company"])

# With filters
aleph.expand(G,
            schematas=["Person"],
            filters={"countries": ["us", "uk"]})

# Parallel execution
from followthemoney_graph.operations.aleph import AlephPool

with AlephPool(max_workers=15) as executor:
    aleph.expand(G, schematas=["Person"], mapper=executor.map)
```

**Parameters:**
- `G` (EntityGraph): Graph to expand
- `schematas` (list, optional): Schema types to expand
- `filters` (dict, optional): Aleph filters
- `mapper` (function): map or executor.map

**Returns:** None

**Behavior:**
- For each node, query Aleph for related entities
- Pull in Interval and Link entities
- Add connected entities to graph
- Flag processed nodes (expanded=True)

---

### Utilities

#### `AlephPool(max_workers=10)`

ThreadPoolExecutor with Aleph initialization.

```python
from followthemoney_graph.operations.aleph import AlephPool

with AlephPool(max_workers=20) as executor:
    # All operations support mapper=executor.map
    aleph.add_aleph_entities(G, *ids, mapper=executor.map)
    aleph.enrich_similar(G, mapper=executor.map)
    aleph.expand(G, mapper=executor.map)
```

**Parameters:**
- `max_workers` (int): Number of parallel workers

**Returns:** ThreadPoolExecutor

**Benefits:**
- 10-20x speedup for large operations
- Per-thread Aleph client with request cache
- Automatic cleanup

---

## Export Operations

**Module:** `followthemoney_graph.operations.export`

### `export_graphml(G, filename, exclude_schemas=None, slim=False)`

Export to GraphML format (Gephi, Cytoscape, etc.).

```python
from followthemoney_graph.operations import export

# Full export
export.export_graphml(G, "graph.graphml")

# Exclude schemas
export.export_graphml(G, "graph.graphml",
                     exclude_schemas=["UnknownLink", "Mention"])

# Slim mode (fewer attributes)
export.export_graphml(G, "graph.graphml", slim=True)
```

**Parameters:**
- `G` (EntityGraph): Graph to export
- `filename` (str): Output filename
- `exclude_schemas` (list, optional): Schemas to skip
- `slim` (bool): Reduce attributes for smaller file

**Format:** GraphML XML

**Use Case:** Import into visualization tools

---

### `export_followthemoney_json(G, fd)`

Export to JSON Lines (full metadata preservation).

```python
from followthemoney_graph.operations import export

with open("graph.jsonl", "w") as fd:
    export.export_followthemoney_json(G, fd)
```

**Parameters:**
- `G` (EntityGraph): Graph to export
- `fd` (file): File descriptor

**Format:**
```json
{"id": "node-123", "proxy": {...}, "flags": {...}}
```

**Preserves:** All proxies, flags, node IDs

---

## Visualization Operations

**Module:** `followthemoney_graph.operations.visualize`

### `show_entity_graph_pyvis(G, output_filename="graph.html", notebook=False)`

Interactive HTML visualization.

```python
from followthemoney_graph.operations import visualize

# Generate interactive HTML
visualize.show_entity_graph_pyvis(G, "network.html")

# In Jupyter notebook
visualize.show_entity_graph_pyvis(G, notebook=True)
```

**Parameters:**
- `G` (EntityGraph): Graph to visualize
- `output_filename` (str): HTML output file
- `notebook` (bool): Display in Jupyter notebook

**Features:**
- Interactive: drag nodes, zoom, pan
- Physics simulation
- Node labels with entity names
- Color coding by schema

---

### `show_entity_graph(G, layout="spring")`

Static matplotlib visualization.

```python
from followthemoney_graph.operations import visualize
import matplotlib.pyplot as plt

visualize.show_entity_graph(G, layout="spring")
plt.show()

# Different layouts
visualize.show_entity_graph(G, layout="circular")
visualize.show_entity_graph(G, layout="kamada_kawai")
```

**Parameters:**
- `G` (EntityGraph): Graph to visualize
- `layout` (str): NetworkX layout algorithm

**Layouts:** spring, circular, kamada_kawai, spectral, etc.

---

## Proxy Operations

**Module:** `followthemoney_graph.operations.proxy`

### `add_entities(G, *proxies)`

Add entity objects to graph.

```python
from followthemoney_graph.operations import proxy

entities = [person1, person2, company1]
proxy.add_entities(G, *entities)
```

**Equivalent to:** `G.add_proxies(proxies)`

---

### `add_entities_from_file(G, fd)`

Load entities from JSON Lines file.

```python
from followthemoney_graph.operations import proxy

with open("entities.jsonl") as fd:
    proxy.add_entities_from_file(G, fd)
```

**Parameters:**
- `G` (EntityGraph): Target graph
- `fd` (file): File with JSON Lines

---

### `merge_properties(G, property_name)`

Merge nodes with matching property values.

```python
from followthemoney_graph.operations import proxy

# Merge all nodes with same name
proxy.merge_properties(G, "name")

# Merge by registration number
proxy.merge_properties(G, "registrationNumber")
```

**Parameters:**
- `G` (EntityGraph): Graph to process
- `property_name` (str): Property to match on

**Use Case:** Automatic deduplication by ID field

---

## Utility Functions

**Module:** `followthemoney_graph.operations.utils`

### `get_node_label(node)`

Extract display name from node.

```python
from followthemoney_graph.operations.utils import get_node_label

label = get_node_label(node)
print(label)  # "John Doe" or "ACME Corp"
```

**Returns:** str - Best name for display

---

### `get_node_desc(node)`

Generate HTML description.

```python
from followthemoney_graph.operations.utils import get_node_desc

desc = get_node_desc(node)
# Returns HTML with name, countries, addresses, etc.
```

**Returns:** str - HTML description

**Use Case:** Tooltips in visualizations

---

### `is_notebook()`

Detect if running in Jupyter.

```python
from followthemoney_graph.operations.utils import is_notebook

if is_notebook():
    print("Running in Jupyter")
```

**Returns:** bool

---

## Complete Workflow Example

```python
from followthemoney_graph.backends.networkx import NetworkxEntityGraph
from followthemoney_graph.operations import aleph, graph, export, visualize
from followthemoney_graph.operations.aleph import AlephPool

# 1. Create graph
G = NetworkxEntityGraph()

# 2. Import data from Aleph
print("Importing collection...")
aleph.add_aleph_collection(G, "my-investigation")
print(f"Loaded {G.n_nodes} entities")

# 3. Cross-reference matching (parallel)
print("Finding matches...")
with AlephPool(max_workers=15) as executor:
    aleph.enrich_xref(G, "my-investigation",
                     min_score=0.5)
print(f"After dedup: {G.n_nodes} entities")

# 4. Expand relationships (parallel)
print("Expanding connections...")
with AlephPool(max_workers=15) as executor:
    aleph.expand(G,
                schematas=["Person", "Company"],
                mapper=executor.map)
print(f"After expansion: {G.n_nodes} entities, {G.n_edges} connections")

# 5. Filter to interesting networks
print("Filtering graph...")
G = graph.filter_degree_min(G, 3)  # Highly connected
G = graph.filter_component_size(G, (10, 100))  # Medium networks
print(f"Filtered: {G.n_nodes} entities")

# 6. Export
print("Exporting...")
export.export_graphml(G, "investigation.graphml")
visualize.show_entity_graph_pyvis(G, "investigation.html")

with open("investigation.jsonl", "w") as fd:
    G.to_file(fd)

print("Done!")
```

---

## Error Handling

```python
# Node not found
try:
    node = G.get_node("nonexistent")
except KeyError:
    print("Node not found")

# Proxy not in graph
try:
    node = G.get_node_by_proxy(external_proxy)
except KeyError:
    print("Proxy not in graph")

# Aleph API errors
from alephclient.errors import AlephException

try:
    aleph.add_aleph_collection(G, "invalid-collection")
except AlephException as e:
    print(f"Aleph error: {e}")

# Network errors
import requests

try:
    aleph.enrich_xref(G, "collection")
except requests.exceptions.RequestException as e:
    print(f"Network error: {e}")
```

---

## Performance Tips

1. **Use parallel operations:**
   ```python
   with AlephPool(max_workers=20) as executor:
       aleph.add_aleph_entities(G, *ids, mapper=executor.map)
   ```

2. **Filter before operations:**
   ```python
   # Filter first, then expand
   G = graph.filter_degree_min(G, 2)
   aleph.expand(G)  # Fewer nodes to process
   ```

3. **Use flags to avoid reprocessing:**
   ```python
   for node in G.nodes(enriched=False):
       enrich(node)
       node.set_flags(enriched=True)
   ```

4. **Batch export:**
   ```python
   # More efficient than node-by-node
   export.export_graphml(G, "graph.graphml")
   ```

---

**Reference Version:** 1.0
**Last Updated:** 2025-11-16
