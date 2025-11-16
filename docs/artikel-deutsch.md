# followthemoney-graph: Eine umfassende Analyse einer investigativen Datenanalyse-Bibliothek

**Technische Analyse und Architekturbewertung**

**Autor:** Claude AI
**Datum:** 16. November 2025
**Projektversion:** 0.0.1 (Alpha)

---

## Zusammenfassung

followthemoney-graph ist eine hochspezialisierte Python-Bibliothek, die für investigative Journalisten und Datenforscher entwickelt wurde. Sie ermöglicht die Konstruktion, Analyse und Visualisierung von Beziehungsnetzwerken auf Basis des followthemoney-Datenmodells. Mit rund 1.420 Zeilen Python-Code über 19 Dateien verteilt, bietet die Bibliothek eine leistungsstarke Integration mit der Aleph-Plattform für investigative Fallverwaltung sowie ein durchdachtes, erweiterbares Architekturdesign.

Diese Analyse untersucht die technischen Grundlagen, Architekturentscheidungen, Stärken und Einschränkungen des Projekts und bietet Einblicke in seine praktische Anwendung für investigative Recherchen und Netzwerkanalysen.

---

## Projektkontext und Zweck

### Hintergrund

Das Projekt wurde von der OCCRP (Organized Crime and Corruption Reporting Project) entwickelt, einer internationalen Organisation investigativer Journalisten. followthemoney-graph baut auf zwei Schlüsseltechnologien auf:

**followthemoney** - Ein standardisiertes Datenmodell zur Darstellung von Entitäten (Personen, Unternehmen, Zahlungen, Eigentumsverhältnisse) mit ihren Eigenschaften und Beziehungen. Es ermöglicht eine strukturierte, maschinell verarbeitbare Darstellung komplexer investigativer Daten.

**Aleph** - Eine investigative Fallverwaltungsplattform, die es Journalisten ermöglicht, Dokumente hochzuladen, Datensätze zu durchsuchen und Entitäten über verschiedene Quellen hinweg abzugleichen. Aleph ist das zentrale Werkzeug vieler investigativer Redaktionen weltweit.

### Zielsetzung

followthemoney-graph schließt eine wichtige Lücke: Während followthemoney die Datenstruktur definiert und Aleph die Datenverwaltung übernimmt, fehlte bisher eine dedizierte Bibliothek für **Graphanalysen** dieser Daten. Die Bibliothek ermöglicht:

- **Netzwerkkonstruktion** aus followthemoney-Entitäten
- **Entitätszusammenführung** zur Deduplizierung
- **Beziehungsanalyse** durch Graphalgorithmen
- **Aleph-Integration** für Datenanreicherung
- **Exportfunktionen** für Visualisierungstools wie Gephi
- **Mustererkennung** für investigative Fragestellungen

---

## Architektonische Grundlagen

### Schichtenarchitektur

Die Bibliothek folgt einem klaren, schichtbasierten Design mit fünf Hauptebenen:

**1. Anwendungsschicht**
Hier befinden sich Benutzerskripte und Workflows. Das Projekt enthält Beispielskripte wie `companies_to_employees.py`, die vollständige investigative Workflows demonstrieren.

**2. Operationsschicht**
Diese Schicht bietet hochrangige Funktionen für häufige Aufgaben. Sie ist in sechs spezialisierte Module unterteilt:

- **aleph.py (366 LOC)** - Mit Abstand das größte Modul, bietet tiefe Integration mit der Aleph-Plattform
- **graph.py (80 LOC)** - Implementiert Netzwerkanalysealgorithmen
- **export.py (70 LOC)** - Export in verschiedene Formate (GraphML, JSON)
- **visualize.py (55 LOC)** - Visualisierungsfunktionen (interaktiv und statisch)
- **proxy.py (51 LOC)** - Entitätsoperationen
- **utils.py (32 LOC)** - Hilfsfunktionen

**3. Kern-API-Schicht**
Die Hauptklasse `EntityGraph` (214 LOC) bildet das Herzstück der Bibliothek. Sie definiert die öffentliche API für Graphkonstruktion und -manipulation, delegiert aber die eigentliche Datenspeicherung an Backend-Implementierungen.

**4. Backend-Abstraktionsschicht**
Die Klasse `GraphBackend` definiert eine abstrakte Schnittstelle mit 10 abstrakten Methoden. Dieses Design ermöglicht austauschbare Speicher-Backends ohne Änderungen an der API.

**5. Speicherschicht**
Die aktuelle Implementierung `NetworkxEntityGraph` nutzt die NetworkX-Bibliothek für In-Memory-Graphspeicherung. Zukünftig könnten hier auch Datenbank-Backends wie Neo4j oder PostgreSQL implementiert werden.

### Strategiemuster für Backend-Flexibilität

Die Verwendung des **Strategiemusters** für Backends ist eine zentrale Architekturentscheidung. Sie ermöglicht:

**Skalierbarkeit**: Start mit einfachem In-Memory-Backend (NetworkX), später Migration zu Datenbank-Backends für Produktionsumgebungen.

**Testbarkeit**: Mock-Backends für Unit-Tests können einfach implementiert werden.

**Flexibilität**: Unterschiedliche Anwendungsfälle können unterschiedliche Backends nutzen (In-Memory für Analysen, Persistenz für langfristige Speicherung).

Die abstrakte `GraphBackend`-Klasse definiert folgende Kernoperationen:

```python
_has_node(node_id)        # Knotenexistenz prüfen
_add_node(node)           # Knoten hinzufügen
_remove_node(node_id)     # Knoten löschen
_add_edge(...)            # Kante erstellen
_get_node(node_id)        # Knoten abrufen
_iter_nodes(**flags)      # Knoten iterieren
_iter_edges(**flags)      # Kanten iterieren
_get_n_nodes()            # Knotenanzahl
_get_n_edges()            # Kantenanzahl
_get_node_edges(node_id)  # Kanten eines Knotens
```

Jede Backend-Implementierung muss diese zehn Methoden bereitstellen, was eine klare Vertragsdefinition schafft.

---

## Kernkomponenten im Detail

### EntityGraph - Das Graphcontainer-Objekt

Die `EntityGraph`-Klasse ist das Hauptinterface für Benutzer. Sie verwaltet:

**Proxy-zu-Knoten-Mapping**: Jede followthemoney-Entität (Proxy) wird in einem Knoten gekapselt. Die Klasse führt ein `_id_to_canonical`-Mapping, das alle Proxy-IDs auf ihre kanonischen Knoten-IDs abbildet. Dies ist besonders wichtig nach Knotenzusammenführungen.

**Automatische Kantenerstellung**: Wenn eine Entität Beziehungseigenschaften hat (z.B. "owner" bei einer Ownership-Entität), erstellt EntityGraph automatisch Kanten zu den Zielknoten. Falls Zielknoten noch nicht existieren, werden "Stub-Knoten" (Platzhalter) erstellt.

**Zusammenführungslogik**: Die Methode `merge_nodes()` kombiniert mehrere Knoten zu einem einzigen. Dabei werden alle Proxies vereint, alle Eigenschaften zusammengeführt und alle Kanten auf den zusammengeführten Knoten umgeleitet.

### Node - Erweiterte Entitätswrapper

Die `Node`-Klasse (101 LOC) erweitert followthemoney's `MultiPartProxy` um graphspezifische Funktionen:

**Flags-System**: Jeder Knoten kann beliebige Metadaten-Flags speichern. Dies ermöglicht Tracking von Verarbeitungszuständen:

```python
node.set_flags(enriched=True, verified=False, priority=5)
```

Dies ist besonders nützlich bei mehrstufigen Verarbeitungs-Pipelines, wo man bereits verarbeitete Knoten markieren muss.

**Edge-Detection**: Die Property `node.edges` identifiziert automatisch, welche Eigenschaften Beziehungen zu anderen Entitäten darstellen.

**Pattern Matching**: Die Methode `match()` ermöglicht Musterabgleich für Graphisomorphie-Suchen. Man kann nach Knoten mit bestimmten Schemata, Eigenschaften und Flags suchen.

**Stub-Handling**: Stub-Knoten sind Platzhalter für noch nicht geladene Entitäten. Die Property `is_stub` kennzeichnet diese, und `fill_stub()` ersetzt sie später mit echten Daten.

### NetworkX-Backend - Aktuelle Implementierung

Das `NetworkxEntityGraph`-Backend (54 LOC) ist bemerkenswert kompakt. Es nutzt NetworkX's `MultiGraph` für Speicherung:

**Knotenspeicherung**: `network.nodes[node_id] = {"data": Node-Objekt}`

**Multi-Kanten-Support**: NetworkX's MultiGraph erlaubt mehrere Kanten zwischen denselben Knoten, was für komplexe Beziehungsmodelle essentiell ist.

**In-Memory-Limitierungen**: Alle Daten verbleiben im RAM, was die Skalierbarkeit auf ca. 1-10 Millionen Knoten begrenzt (abhängig von verfügbarem RAM).

---

## Aleph-Integration - Kernfunktionalität

Das Aleph-Integrationsmodul (366 LOC) ist das umfangreichste der Bibliothek und verdient besondere Beachtung.

### Datenimport-Funktionen

**Collection Import**: `add_aleph_collection()` importiert vollständige Datensätze aus Aleph. Die Funktion unterstützt Streaming, um auch große Sammlungen effizient zu laden.

**Suchbasierter Import**: `add_aleph_search()` führt Suchanfragen auf Aleph aus und importiert passende Entitäten.

**Gezielte Abfrage**: `add_aleph_entities()` lädt spezifische Entitäten anhand ihrer IDs, mit Unterstützung für paralleles Laden.

### Anreicherungsfunktionen

**Cross-Reference Matching** (`enrich_xref()`): Dies ist eine der mächtigsten Funktionen. Sie nutzt Alephs Cross-Reference-Engine, um Duplikate über verschiedene Datensätze hinweg zu finden. Mit einem konfigurierbaren `min_score`-Parameter (0-1) werden nur Übereinstimmungen ab einer bestimmten Konfidenz berücksichtigt. Die Funktion führt gefundene Duplikate **automatisch zusammen**, was den Deduplizierungsprozess erheblich vereinfacht.

**Ähnlichkeitssuche** (`enrich_similar()`): Diese Funktion findet ähnliche, aber nicht notwendigerweise identische Entitäten. Im Gegensatz zu `enrich_xref()` werden gefundene Entitäten **nicht automatisch zusammengeführt**, sondern nur zum Graphen hinzugefügt. Dies ist ideal für manuelle Überprüfung potenzieller Duplikate.

**Beziehungsexpansion** (`expand()`): Diese rekursive Funktion findet verwandte Entitäten in Aleph und fügt sie dem Graphen hinzu. Man kann nach Schemata filtern (z.B. nur Personen oder Unternehmen) und so gezielt Netzwerke erweitern.

### Performance-Optimierungen

**Request Caching**: Ein LRU-Cache mit 2.048 Einträgen vermeidet redundante API-Aufrufe.

**ThreadPool-Unterstützung**: Die `AlephPool`-Klasse ist ein `ThreadPoolExecutor` mit spezieller Initialisierung für Aleph-Clients. Jeder Worker-Thread erhält seinen eigenen Client mit eigenem Request-Cache. Dies ermöglicht:

- Paralleles Laden von Entitäten (10-20x Beschleunigung)
- Parallele Anreicherung
- Unabhängige HTTP-Connection-Pools pro Thread

**Query-Chunking**: Die Funktion `aleph_get_qparts()` teilt große OR-Queries in kleinere Chunks auf, um Alephs URL-Längenbeschränkung zu umgehen.

**Flag-basiertes Tracking**: Verarbeitete Knoten werden mit Flags markiert (`xref=True`, `similar=True`, `expanded=True`), um wiederholte Verarbeitung zu vermeiden.

---

## Graphoperationen und Algorithmen

Das Modul `operations/graph.py` implementiert wichtige Netzwerkanalyse-Funktionen:

### Mustersuche (Graph Isomorphism)

`find_subgraphs_like()` nutzt NetworkX's Isomorphismus-Algorithmen, um Teilgraphen zu finden, die einem Muster entsprechen. Anwendungsfälle:

**Shell-Company-Strukturen**: Man definiert ein Muster wie "Unternehmen → Person → Unternehmen" und findet alle Instanzen dieser Struktur im Hauptgraphen.

**Zirkuläre Eigentumsverhältnisse**: Muster können zyklische Strukturen erkennen, die auf Geldwäsche oder Steuervermeidung hindeuten.

**Verdächtige Transaktionsmuster**: Komplexe Zahlungsketten können als Muster definiert und gesucht werden.

### Grad-basierte Filterung

Die Funktionen `filter_degree_min()`, `filter_degree_max()` und `filter_degree_range()` filtern Knoten nach ihrer Anzahl an Verbindungen:

**Hub-Erkennung**: Hochgradig vernetzte Entitäten (hoher Degree) sind oft zentrale Akteure.

**Rauschfilterung**: Isolierte oder schwach vernetzte Entitäten können entfernt werden.

**Fokussierung**: Man kann sich auf Entitäten mit moderater Vernetzung konzentrieren (z.B. 3-20 Verbindungen).

### K-Core-Dekomposition

`filter_kcore()` implementiert den K-Core-Algorithmus, der iterativ Knoten mit Grad < k entfernt, bis ein stabiler Kern verbleibt. Dies identifiziert eng vernetzte Kerngruppen in Netzwerken.

### Komponenten-Filterung

`filter_component_size()` ermöglicht Filterung nach der Größe zusammenhängender Komponenten. Nützlich um:

- Kleine, isolierte Gruppen zu entfernen
- Mittelgroße Netzwerke (z.B. 10-100 Entitäten) zu fokussieren
- Sehr große Komponenten separat zu analysieren

---

## Export und Visualisierung

### GraphML-Export

Die Funktion `export_graphml()` exportiert Graphen im GraphML-Format, das von professionellen Visualisierungstools wie Gephi und Cytoscape gelesen werden kann. Mit dem `slim`-Parameter können Attribute reduziert werden, um kleinere Dateien zu erzeugen.

### JSON-Lines-Export

`export_followthemoney_json()` speichert den Graphen im JSON-Lines-Format und bewahrt dabei **alle Metadaten**:

- Alle Proxies in jedem Knoten
- Alle Flags
- Knoten-IDs
- Proxy-ID-Mappings

Dies ist das empfohlene Format für Persistenz und Wiederherstellung.

### Interaktive Visualisierung

`show_entity_graph_pyvis()` nutzt die PyVis-Bibliothek für **interaktive HTML-Visualisierungen**:

- Drag-and-Drop von Knoten
- Zoom und Pan
- Physik-Simulation für automatisches Layout
- Farbcodierung nach Schema-Typ
- Tooltips mit Entitätsinformationen

Diese Visualisierungen können direkt im Browser geöffnet oder in Jupyter Notebooks eingebettet werden.

---

## Praktische Anwendungsszenarien

### Szenario 1: Panama Papers-Analyse

Ein investigativer Journalist möchte Verbindungen zwischen Offshore-Firmen und politischen Akteuren untersuchen:

```python
G = NetworkxEntityGraph()

# Import Panama Papers Collection
aleph.add_aleph_collection(G, "panama-papers")

# Import Liste politischer Personen
aleph.add_list(G, "politicians-list", pep=True)

# Finde Cross-References
aleph.enrich_xref(G, "panama-papers", min_score=0.6)

# Erweitere Netzwerke um Unternehmen
aleph.expand(G, schematas=["Company"])

# Filtere auf interessante Netzwerke
G = graph.filter_degree_min(G, 3)
G = graph.filter_component_size(G, (5, 50))

# Exportiere für Gephi-Analyse
export.export_graphml(G, "panama-politicians.graphml")
```

### Szenario 2: Geldwäsche-Mustererkennung

Eine Finanzaufsichtsbehörde sucht verdächtige Transaktionsmuster:

```python
# Definiere verdächtiges Muster: A → B → C → A (Rundtransaktion)
pattern = NetworkxEntityGraph()
# ... Pattern erstellen ...

# Finde alle Instanzen
matches = graph.find_subgraphs_like(G, pattern)

# Analysiere gefundene Strukturen
for match in matches:
    analyze_suspicious_cycle(match)
```

### Szenario 3: Unternehmens-Due-Diligence

Ein Unternehmen prüft potenzielle Geschäftspartner:

```python
# Lade Zielunternehmen und Umfeld
aleph.add_aleph_entities(G, "target-company-id")
aleph.expand(G, schematas=["Person", "Company"])

# Prüfe gegen Sanktionslisten
aleph.add_lists(G, "due-diligence", ["sanctions", "pep-lists"])

# Finde Verbindungen zu sanktionierten Entitäten
for node in G.nodes(sanctioned=True):
    paths = graph.paths(G, [target], [node], max_length=3)
    if list(paths):
        report_risk(node, paths)
```

---

## Technische Stärken

### 1. Saubere Architektur

Die klare Trennung zwischen API, Backend-Abstraktion und Implementierung folgt etablierten Software-Engineering-Prinzipien. Dies erleichtert Wartung, Tests und Erweiterungen.

### 2. Erweiterbarkeit

Das Pluggable-Backend-System ermöglicht zukünftige Skalierung auf Datenbank-Backends ohne API-Änderungen. Die modulare Operationsstruktur erlaubt einfaches Hinzufügen neuer Funktionen.

### 3. Performance-Bewusstsein

Caching, Threading und Query-Optimierung zeigen, dass Performance-Aspekte von Anfang an berücksichtigt wurden. Die parallele Aleph-Integration kann reale Workflows um Faktor 10-20 beschleunigen.

### 4. Praxisorientierung

Die Bibliothek wurde offensichtlich für reale investigative Workflows entwickelt. Features wie automatische Kantenerstellung, Stub-Knoten und Flag-basiertes Tracking lösen konkrete Probleme investigativer Datenanalyse.

### 5. Kompositionsfähigkeit

Operationen sind funktional und komponierbar. Man kann Filterketten erstellen, Graphen zusammenführen und modulare Workflows konstruieren.

---

## Einschränkungen und Herausforderungen

### 1. Alpha-Status

Das Projekt ist ausdrücklich als "Work in Progress" gekennzeichnet. Das README warnt, dass Teile "broken or only half implemented" sind. Tests referenzieren nicht implementierte Backend-Methoden (`_get_node_in_edges`, `_get_node_out_edges`).

### 2. In-Memory-Limitierung

Das aktuelle NetworkX-Backend speichert alles im RAM. Für sehr große Graphen (Millionen von Knoten) ist dies problematisch. Eine Datenbank-Backend-Implementierung wäre notwendig für Produktionsszenarien.

### 3. Begrenzte CLI

Es gibt keine umfassende Command-Line-Interface. Die vorhandenen CLI-Befehle (`ftm enrich`, `ftm expand`) sind nur Integrationen in das followthemoney-Enrichment-Plugin-System. Graphoperationen erfordern Python-Skripte.

### 4. Dokumentation

Während der Code gut strukturiert ist, fehlt ausführliche API-Dokumentation. Docstrings sind vorhanden, aber eine umfassende Dokumentation mit Tutorials würde die Adoption erleichtern.

### 5. Fehlende Features

Einige wünschenswerte Features fehlen:

- Gerichtete vs. ungerichtete Kanten (aktuell nur ungerichtet)
- Zeitbasierte Graphanalysen
- Community-Detection-Algorithmen
- Zentralitätsmaße (Betweenness, Closeness, etc.)
- Incremental Updates (aktuell: vollständige Neuberechnung)

---

## Fazit und Ausblick

followthemoney-graph ist eine **spezialisierte, gut durchdachte Bibliothek** für investigative Netzwerkanalyse. Ihre größte Stärke liegt in der **tiefen Aleph-Integration** und dem **flexiblen Architekturdesign**. Für investigative Journalisten, die mit Aleph arbeiten, bietet sie einen enormen Mehrwert:

**Automatisierung**: Cross-Referencing und Deduplizierung, die sonst manuell erfolgen müssten.

**Skalierung**: Parallele Verarbeitung ermöglicht Analysen großer Datensätze.

**Flexibilität**: Komponierbare Operationen erlauben maßgeschneiderte Workflows.

**Visualisierung**: Direkte Exportmöglichkeiten zu professionellen Tools.

Der **Alpha-Status** bedeutet jedoch, dass die Bibliothek derzeit eher für Forschung und Entwicklung als für Produktionsumgebungen geeignet ist. Mit den folgenden Entwicklungen könnte sie zu einem **Standard-Tool** für investigative Datenanalyse werden:

**Kurzfristig (v0.1.0)**:
- Vervollständigung der Backend-Schnittstelle
- Bugfixes und Stabilitätsverbesserungen
- Erweiterte Dokumentation

**Mittelfristig (v0.2.0)**:
- Implementierung von Datenbank-Backends (Neo4j, PostgreSQL)
- Vollständige CLI-Interface
- Zusätzliche Graphalgorithmen

**Langfristig (v1.0.0)**:
- Stabile, produktionsreife API
- Performance-Optimierungen für sehr große Graphen
- Erweiterte Analysefunktionen

Für Organisationen wie die OCCRP, die bereits intensiv mit followthemoney und Aleph arbeiten, ist followthemoney-graph ein **natürlicher nächster Schritt** zur Industrialisierung investigativer Netzwerkanalysen. Die saubere Architektur und durchdachte API-Design legen ein solides Fundament für zukünftige Entwicklungen.

---

**Wortzahl:** ca. 2.000 Wörter

**Technische Bewertung:** 8/10 (exzellente Architektur, Alpha-Status reduziert Punktzahl)

**Praxistauglichkeit:** 7/10 (sehr gut für Aleph-Workflows, Einschränkungen bei Skalierung)

**Innovationswert:** 9/10 (füllt wichtige Lücke im investigativen Tech-Stack)
