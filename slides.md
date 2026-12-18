---
theme: default
routeAlias: introduction
title: Open Resource Discovery (ORD) Presentation
titleTemplate: '%s'
info: |
  A public introduction to the Open Resource Discovery specification.
colorSchema: dark
canvasWidth: 1280
aspectRatio: 16/9
transition: fade
drawings:
  enabled: false
---
<CoverSlide></CoverSlide>

---
routeAlias: why-section
deckSection: Why
---
<SectionSlide
  number="01"
  title="Why"
  text="Connect fragmented resource metadata without replacing the standards that describe it."
></SectionSlide>

---
routeAlias: metadata-silos
---
<div class="slide-shell split-slide light-slide challenge-slide">
<DeckLogo section="Metadata silos"></DeckLogo>
<section class="text-column">
<header class="slide-header">
<div class="topic-heading">
<h1>Metadata Silos</h1>
<h2>Resource metadata remains fragmented</h2>
</div>
</header>
<p class="lead small">Specialized standards describe individual resources well, but they do not provide a shared inventory of a system or landscape.</p>
<ul class="statement-list compact-list">
<li>Catalogs often integrate with every provider and format separately.</li>
<li>High-level context and relationships are expressed inconsistently.</li>
<li>Static documentation can drift from what a running system exposes.</li>
</ul>
</section>
<section class="diagram-column">
<SilosDiagram></SilosDiagram>
</section>
</div>

---
routeAlias: metadata-alignment
---
<div class="slide-shell light-slide">
<DeckLogo section="Metadata alignment"></DeckLogo>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>Metadata Alignment</h1>
<h2>One interface reduces custom adapters</h2>
</div>
<p class="slide-subtitle">ORD gives providers and consumers a common way to describe and discover metadata, while resource definitions stay in their specialized standards.</p>
</header>
<AlignmentDiagram></AlignmentDiagram>
</div>

---
routeAlias: unified-metadata-view
---
<div class="slide-shell light-slide unified-metadata-slide">
<DeckLogo section="Connected metadata"></DeckLogo>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>Connected Metadata</h1>
<h2>One Discovery API over a well-connected graph</h2>
</div>
<p class="slide-subtitle">An ORD aggregator connects resources, shared semantics, and taxonomy into one view for consumers.</p>
</header>
<UnifiedMetadataDiagram></UnifiedMetadataDiagram>
</div>

<!--
Successor to metadata-silos and metadata-alignment. Existing inventories and
specialized formats remain in place; an ORD aggregator connects their resource
descriptions and relationships in one graph, served to consumers through its
Discovery API. Entity Types provide shared semantics; Taxonomy provides context
such as Groups and Products. The graph edges illustrate relationships across
resource kinds rather than prescribing a required relationship for every resource.
This is an architecture illustration, not a claim that ORD
replaces detailed resource-definition standards.
-->

---
routeAlias: how-section
deckSection: How
---
<SectionSlide
  number="02"
  title="How"
  text="Publish a self-description, aggregate it into an effective view, and expose it for discovery."
></SectionSlide>

---
routeAlias: self-description
---
<div class="slide-shell split-slide light-slide self-description-slide">
<DeckLogo section="ORD self-description"></DeckLogo>
<section class="text-column">
<header class="slide-header">
<div class="topic-heading">
<h1>ORD Self-Description</h1>
<h2>Publish exposed resources in a common form</h2>
</div>
</header>
<p class="lead small">Applications and services publish a standard, machine-readable description of their resources and capabilities.</p>
<div class="boundary-callout">
<strong>ORD adds the shared context.</strong>
<span>Detailed contracts stay in OpenAPI, AsyncAPI, OData CSDL, A2A Agent Cards, and other formats.</span>
</div>
</section>
<section class="diagram-column">
<ProviderDiagram></ProviderDiagram>
</section>
<DeepDiveLink to="integration-dependencies" label="Dependencies" source-href="https://open-resource-discovery.org/spec-v1#ord-provider" source-label="Provider specification"></DeepDiveLink>
</div>

---
routeAlias: scope
---
<div class="slide-shell light-slide">
<DeckLogo section="ORD scope"></DeckLogo>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>ORD Scope</h1>
</div>
<p class="slide-subtitle">Standardize discovery, not every resource format.</p>
</header>
<div class="scope-grid">
<section class="scope-card does">
<p class="scope-label">ORD does</p>
<h3>Describe and connect</h3>
<ul>
<li><svg viewBox="0 0 24 24" aria-hidden="true"><rect x="3" y="3" width="7" height="7" rx="1.5"/><rect x="14" y="3" width="7" height="7" rx="1.5"/><rect x="3" y="14" width="7" height="7" rx="1.5"/><rect x="14" y="14" width="7" height="7" rx="1.5"/></svg><span>Inventory exposed resources and capabilities</span></li>
<li><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M10 13a5 5 0 0 0 7 0l3-3a5 5 0 0 0-7-7l-2 2M14 11a5 5 0 0 0-7 0l-3 3a5 5 0 0 0 7 7l2-2"/></svg><span>Link detailed machine-readable definitions</span></li>
<li><svg viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="5" r="3"/><circle cx="5" cy="19" r="3"/><circle cx="19" cy="19" r="3"/><path d="M10.5 8 6.5 16M13.5 8l4 8M8 19h8"/></svg><span>Add common identity, lifecycle, taxonomy, and relations</span></li>
<li><svg viewBox="0 0 24 24" aria-hidden="true"><rect x="3" y="8" width="6" height="9" rx="1.5"/><rect x="15" y="8" width="6" height="9" rx="1.5"/><path d="M9 12h6m-3-3 3 3-3 3"/></svg><span>Standardize publishing and discovery behavior</span></li>
</ul>
</section>
<section class="scope-card does-not">
<p class="scope-label">ORD does not</p>
<h3>Replace specialized concerns</h3>
<ul>
<li><svg viewBox="0 0 24 24" aria-hidden="true"><path d="m8 6-6 6 6 6m8-12 6 6-6 6m-3-15-2 18"/></svg><span>Replace OpenAPI, AsyncAPI, A2A, or other contracts</span></li>
<li><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M2 12h5l3-8 4 16 3-8h5"/></svg><span>Transport business data or fast-moving telemetry</span></li>
<li><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M20 10c0 6-8 12-8 12S4 16 4 10a8 8 0 1 1 16 0Z"/><circle cx="12" cy="10" r="2.5"/></svg><span>Discover unknown systems before their location is known</span></li>
<li><svg viewBox="0 0 24 24" aria-hidden="true"><rect x="4" y="10" width="16" height="12" rx="2"/><path d="M8 10V6a4 4 0 0 1 8 0v4m-4 5v3"/></svg><span>Make private or internal metadata public</span></li>
</ul>
</section>
</div>
</div>

---
routeAlias: ord-roles
---
<div class="slide-shell light-slide">
<DeckLogo section="ORD roles"></DeckLogo>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>ORD Roles</h1>
<h2>Three roles divide the responsibilities</h2>
</div>
<p class="slide-subtitle">Providers publish a simple self-description, aggregators build a connected view, and consumers retrieve metadata through a discovery-oriented API.</p>
</header>
<RolesDiagram></RolesDiagram>
<DeepDiveLink to="aggregator-discovery" label="Discovery API"></DeepDiveLink>
</div>

---
routeAlias: pull-overview
---
<div class="slide-shell light-slide">
<DeckLogo section="Pull discovery"></DeckLogo>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>Pull Discovery</h1>
<h2>Follow links from one known entry point</h2>
</div>
<p class="slide-subtitle">An aggregator or direct consumer starts with a known system, reads its ORD configuration, then crawls the linked metadata.</p>
</header>
<DiscoveryFlowDiagram></DiscoveryFlowDiagram>
<DeepDiveLink to="pull-sequence" label="Sequence diagram"></DeepDiveLink>
</div>

---
routeAlias: ord-by-example
---
<div class="slide-shell light-slide example-slide">
<DeckLogo section="ORD by example"></DeckLogo>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>ORD by Example</h1>
</div>
<p class="slide-subtitle">Discover the Orders API and follow its contract.</p>
</header>
<OrdExampleExplorer></OrdExampleExplorer>
</div>

---
routeAlias: information-model
---
<div class="slide-shell split-slide light-slide">
<DeckLogo section="Information model"></DeckLogo>
<section class="text-column">
<header class="slide-header">
<div class="topic-heading">
<h1>Information Model</h1>
<h2>Turn resources into connected metadata</h2>
</div>
</header>
<ul class="statement-list compact-list">
<li><strong>Resources:</strong> APIs, Events, Data Products, Capabilities, Agents, and Integration Dependencies.</li>
<li><strong>Taxonomy and access context:</strong> Vendors, Products, Packages, Entity Types, Groups / Group Types, and Consumption Bundles.</li>
<li><strong>Common attributes and cross-relationships:</strong> stable design-time IDs, ownership, lifecycle, visibility, definition references, and typed links connect the concepts.</li>
</ul>
<p class="feature-status-note">Beta: Data Products, Agents, Perspectives, and ORD Overlays. Changes by release are listed in the <a href="https://github.com/open-resource-discovery/specification/blob/main/CHANGELOG.md" target="_blank" rel="noopener noreferrer">changelog ↗</a>.</p>
</section>
<section class="diagram-column">
<DataModelDiagram></DataModelDiagram>
</section>
<DeepDiveLink to="namespace-concept" label="Namespaces and IDs"></DeepDiveLink>
</div>

<!--
Resources describe what a system exposes or requires. Taxonomy and access context make those descriptions easier to understand, group, and consume.

Capabilities also provide an extensibility mechanism. A Provider can publish custom capability types and link a machine-readable capability definition when more detail is needed. ORD standardizes Agent Skills, Agent Plugins, Workflows, and Ontologies as examples.

The capability type is identified by a Specification ID, or by customType when type is custom. ORD standardizes agent-skill, agent-plugin, workflow, and ontology types, including their recommended definition formats and dependency semantics.

Beta status is collected here so it does not distract from the diagrams that follow. Data Products, Agents, Perspectives, and ORD Overlays retain their specified beta status.
Workflow capabilities can link Arazzo definitions through the standardized arazzo-v1 definition type.
-->

---
routeAlias: perspectives-overview
---
<div class="slide-shell split-slide light-slide">
<DeckLogo section="Perspectives"></DeckLogo>
<section class="text-column">
<header class="slide-header">
<div class="topic-heading">
<h1>Perspectives</h1>
<h2>Separate what is offered from what is running</h2>
</div>
</header>
<ul class="statement-list compact-list">
<li><strong>Static:</strong> a system type or version describes the reusable baseline without tenant-specific context.</li>
<li><strong>Dynamic:</strong> a system instance describes the complete runtime view, including configuration and extensions.</li>
<li><strong>System-independent:</strong> shared taxonomy can be published once outside a system context.</li>
</ul>
</section>
<section class="diagram-column">
<PerspectivesDiagram></PerspectivesDiagram>
</section>
<DeepDiveLink to="perspective-resolution" label="Resolution rules" source-href="https://open-resource-discovery.org/spec-v1/concepts/perspectives" source-label="Perspectives specification"></DeepDiveLink>
</div>

---
routeAlias: connected-landscape
---
<div class="slide-shell light-slide">
<DeckLogo section="Resource graph"></DeckLogo>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>Resource Graph</h1>
<h2>Connect APIs, events, agents, and data</h2>
</div>
<p class="slide-subtitle"><strong>Example:</strong> An order event triggers the Agent to read the order and create a shipment.</p>
</header>
<LandscapeDiagram></LandscapeDiagram>
<DeepDiveLink to="grouping-packaging" label="Taxonomy and grouping"></DeepDiveLink>
</div>

<!--
The Orders Provider publishes Order Created and the Orders API. An event handler triggers the Fulfillment Agent, which reads the order and uses the Shipping Provider's Shipment API to create a shipment. Runtime event handling and Agent logic implement that workflow.

The Agent declares dependencies on the external Event and both APIs. Each coral edge summarizes Agent.integrationDependencies → IntegrationDependency.aspects.eventResources or apiResources → the required resource. Arrow direction follows the metadata reference, from the Agent to what it needs; it does not indicate runtime data flow.

The Agent uses relatedEntityTypes to identify Order as its domain context. The Event and Orders API use exposedEntityTypes to reference that same Order Entity Type by ORD ID. The Shipment API exposes the Shipment Entity Type. These selected links illustrate how different resource kinds, dependencies, and business semantics form one discoverable graph.

The later Agent graph expands this scenario to reusable Skills and MCP APIs. ORD describes the contracts and dependencies; it does not configure subscriptions or execute the fulfillment workflow.
-->

---
routeAlias: enables-section
deckSection: What it enables
---
<SectionSlide
  number="03"
  title="What it enables"
  text="Reuse connected metadata across catalogs, developer tools, automation, and AI."
></SectionSlide>

---
routeAlias: outcomes
---
<div class="slide-shell light-slide">
<DeckLogo section="ORD outcomes"></DeckLogo>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>ORD Outcomes</h1>
</div>
<p class="slide-subtitle">One foundation supports many metadata-driven experiences.</p>
</header>
<div class="outcome-grid">
<section class="outcome-card"><span>01</span><svg viewBox="0 0 32 32" aria-hidden="true"><rect x="3" y="3" width="10" height="10" rx="2"/><rect x="19" y="3" width="10" height="10" rx="2"/><rect x="3" y="19" width="10" height="10" rx="2"/><rect x="19" y="19" width="10" height="10" rx="2"/></svg><h3>Catalogs</h3><p>Build searchable inventories across resource types and providers.</p></section>
<section class="outcome-card"><span>02</span><svg viewBox="0 0 32 32" aria-hidden="true"><rect x="2" y="4" width="28" height="24" rx="3"/><path d="M2 10H30M11 15L7 19L11 23M21 15L25 19L21 23M18 14L14 24"/></svg><h3>Developer tooling</h3><p>Find contracts, documentation, and access context programmatically.</p></section>
<section class="outcome-card"><span>03</span><svg viewBox="0 0 32 32" aria-hidden="true"><path d="M16 10V15M7 22V15H25V22"/><rect x="11" y="2" width="10" height="8" rx="2"/><rect x="2" y="22" width="10" height="8" rx="2"/><rect x="20" y="22" width="10" height="8" rx="2"/></svg><h3>Landscape insight</h3><p>Understand capabilities and declared dependencies across systems.</p></section>
<section class="outcome-card"><span>04</span><svg viewBox="0 0 32 32" aria-hidden="true"><rect x="5" y="8" width="22" height="20" rx="4"/><path d="M16 3V8M2 15V22M30 15V22M11 22H21"/><circle cx="11" cy="16" r="1.5"/><circle cx="21" cy="16" r="1.5"/></svg><h3>Automation &amp; AI</h3><p>Ground tools and agents in structured, discoverable metadata.</p></section>
</div>
<DeepDiveLink to="ai-discovery" label="AI &amp; Agents"></DeepDiveLink>
</div>

---
routeAlias: sap-case-study
---
<div class="slide-shell light-slide sap-case-slide">
<DeckLogo section="ORD at SAP"></DeckLogo>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>ORD at SAP</h1>
<h2>Connect product metadata and running systems</h2>
</div>
<p class="slide-subtitle">Applications describe what they offer and what is running, through the same protocol.</p>
</header>
<SapArchitectureDiagram></SapArchitectureDiagram>
</div>

<!--
Case study adapted from ../ord-public/docs/introduction.mdx#ord-architecture-at-sap
and static/img/ord-sap-architecture-overview.svg (specification 1.16.4).
https://open-resource-discovery.org/introduction#ord-architecture-at-sap

The same applications and services publish static system-type / version metadata
and dynamic system-instance metadata. UMS (Unified Metadata Service) receives
both perspectives, plus other landscape metadata such as BTP destinations and
registries. SAP Business Accelerator Hub receives the static catalog only.
Knowledge Graph combines metadata from UMS and other metadata sources, and
feeds the consumer tools alongside the aggregators.
The shared-provider model, UMS naming, and Knowledge Graph connections follow
the presentation author's updates to the older source diagram.

Consumers are selected examples, not an exhaustive inventory. Joule and
Joule Studio are included per the presentation author's update to the older diagram;
the Business Application Studio consumer label is replaced with Joule Studio.
This does not assert that SAP Build or Business Application Studio as a whole
was renamed. Current Joule Studio naming and authoring scope are described at:
https://www.sap.com/products/artificial-intelligence/joule-studio.html
https://news.sap.com/2026/05/new-joule-studio-enterprise-scale-agentic-development/

Arrows show delivery of metadata from Providers to Aggregators to Consumers.
The shared consumer connector represents access to the individual aggregators,
not a combined API or a claim that every consumer uses every source.
The original overview also shows discovery requests in the opposite direction
and runtime integrations between applications. Neither is drawn here; no arrow
implies that ORD executes business processes or transports business data.
-->

---
routeAlias: sap-landscape-examples
---
<div class="slide-shell light-slide sap-case-slide">
<DeckLogo section="SAP discovery views"></DeckLogo>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>SAP Discovery Views</h1>
<h2>See product and runtime perspectives in practice</h2>
</div>
<p class="slide-subtitle">Business Accelerator Hub for product discovery; BTP System Landscape for running systems.</p>
</header>
<SapLandscapeExamples></SapLandscapeExamples>
</div>

<!--
The annotated screenshots are copied unchanged from the ORD introduction:
../ord-public/static/img/business-accelerator-hub-example1.png
../ord-public/static/img/btp-cockpit-ucl-example.png
https://open-resource-discovery.org/introduction#ord-by-examples

The Business Accelerator Hub screenshot shows product documentation and how
APIs, Events, and Packages appear in a static catalog. The BTP System Landscape
screenshot shows actual system instances and system types, with detail views
for APIs, Events, and Consumption Bundles. It illustrates the customer landscape
aggregated by UMS, per the presentation author's updated service naming.

Use the screenshot links to inspect the original images at full size. The
existing annotations and redactions are retained; these are illustrative
screenshots from the introduction rather than captures of today's product UI.
-->

---
routeAlias: adoption
---
<div class="slide-shell light-slide">
<DeckLogo section="Static baseline, then tenant context"></DeckLogo>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>Static Baseline, Then Tenant Context</h1>
</div>
<p class="slide-subtitle">Publish a static perspective as the baseline; add a complete tenant view when metadata differs per tenant.</p>
</header>
<AdoptionDecisionGuide></AdoptionDecisionGuide>
<DeepDiveNav spec-href="https://open-resource-discovery.org/help/faq/adopt-ord-as-provider" spec-label="Provider adoption guide"></DeepDiveNav>
</div>

<!--
Based on ../ord-public/docs/help/faq/adopt-ord-as-provider.md#scenarios
and ../ord-public/docs/spec-v1/index.md. The base specification recommends publishing a static
perspective (system-type, system-version, or both); the sap:core:v1 and sap:dp:v1
policy levels require it. When metadata differs per tenant, additionally publish
a complete system-instance perspective per tenant, including unchanged resources,
and keep the static baseline published alongside it.
-->

---
routeAlias: adoption-path
---
<div class="slide-shell light-slide">
<DeckLogo section="Build, validate, connect"></DeckLogo>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>Build, Validate, Connect</h1>
</div>
<p class="slide-subtitle">Use ORD’s published contracts, test the complete output, then make it discoverable.</p>
</header>
<AdoptionPath></AdoptionPath>
<DeepDiveNav spec-href="https://open-resource-discovery.org/spec-v1/interfaces" spec-label="Schemas &amp; interfaces"></DeepDiveNav>
</div>

<!--
Developer adoption guide based on ../ord-public/docs/help/faq/adopt-ord-as-provider.md
and ../ord-public/docs/spec-v1/concepts/implementing-ord-natively.md.
The reference application serves its static system-version baseline directly
from the application and adds a generated system-instance view per tenant.
-->

---
routeAlias: closing
---
<div class="slide-shell end-slide dark-slide">
<CoverBackdrop></CoverBackdrop>
<DeckLogo></DeckLogo>
<div class="end-layout">
<section class="end-copy">
<h2>Explore, implement, and help shape ORD</h2>
<p class="lead small">ORD is open source under <a href="https://www.apache.org/licenses/LICENSE-2.0" target="_blank" rel="noopener noreferrer">Apache 2.0</a> and governed by the <a href="https://neonephos.org/" target="_blank" rel="noopener noreferrer">NeoNephos Foundation</a> under <a href="https://linuxfoundation.eu/" target="_blank" rel="noopener noreferrer">Linux Foundation Europe</a>.</p>
<div class="next-grid">
<a href="https://open-resource-discovery.org/introduction" target="_blank" rel="noopener noreferrer"><span>ORD introduction</span><small>open-resource-discovery.org<wbr>/introduction</small></a>
<a href="https://open-resource-discovery.org/spec-v1" target="_blank" rel="noopener noreferrer"><span>ORD specification</span><small>open-resource-discovery.org<wbr>/spec-v1</small></a>
<a href="https://github.com/open-resource-discovery" target="_blank" rel="noopener noreferrer"><span>Project on GitHub</span><small>github.com<wbr>/open-resource-discovery</small></a>
</div>
</section>
<ClosingQr></ClosingQr>
</div>
<GovernanceNotice></GovernanceNotice>
</div>

---
routeAlias: deep-dive-section
deckSection: Deep dives
---
<SectionSlide
  number="04"
  title="Deep dives"
  text="Open the protocol where the conversation needs more detail, then return to the main story."
></SectionSlide>

---
routeAlias: deep-dives
---
<div class="slide-shell light-slide deep-slide">
<DeckLogo section="Overview"></DeckLogo>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>ORD Deep Dives</h1>
<h2>Explore the protocol by topic</h2>
</div>
<p class="slide-subtitle">Choose a topic, or follow the four paths from left to right.</p>
</header>
<DeepDiveIndex></DeepDiveIndex>
</div>

---
routeAlias: landscape-model
---
<div class="slide-shell light-slide deep-slide">
<DeckLogo section="System landscape"></DeckLogo>
<DeepDiveNav spec-href="https://open-resource-discovery.org/spec-v1/concepts/system-landscape-model"></DeepDiveNav>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>System Landscape</h1>
<h2>Add metadata to systems you already know</h2>
</div>
<p class="slide-subtitle">Service discovery identifies system instances; ORD describes their resources and connects them to static system and portfolio context.</p>
</header>
<LandscapeModelDiagram></LandscapeModelDiagram>
</div>

---
routeAlias: namespace-concept
---
<div class="slide-shell light-slide deep-slide">
<DeckLogo section="Namespaces"></DeckLogo>
<DeepDiveNav spec-href="https://open-resource-discovery.org/spec-v1#namespaces"></DeepDiveNav>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>Namespaces</h1>
<h2>Make ownership explicit in every identifier</h2>
</div>
<p class="slide-subtitle">System namespaces describe system-owned information; authority namespaces identify shared contracts, definitions, or taxonomy.</p>
</header>
<NamespaceConceptDiagram></NamespaceConceptDiagram>
</div>

---
routeAlias: ord-identifiers
---
<div class="slide-shell light-slide deep-slide">
<DeckLogo section="ORD IDs"></DeckLogo>
<DeepDiveNav spec-href="https://open-resource-discovery.org/spec-v1/concepts/identifiers#ord-id-construction"></DeepDiveNav>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>ORD IDs</h1>
<h2>Construct a stable type-level identifier</h2>
</div>
<p class="slide-subtitle">An ORD ID identifies the governed resource at design time. Runtime uniqueness also needs the system-instance context.</p>
</header>
<OrdIdDiagram></OrdIdDiagram>
</div>

---
routeAlias: related-identifiers
---
<div class="slide-shell light-slide deep-slide">
<DeckLogo section="Related IDs"></DeckLogo>
<DeepDiveNav spec-href="https://open-resource-discovery.org/spec-v1#id-concepts"></DeepDiveNav>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>Related IDs</h1>
<h2>Give each identifier family one job</h2>
</div>
<p class="slide-subtitle">The namespace establishes who governs the identifier; its remaining fragments determine what kind of reference it represents.</p>
</header>
<IdentifierTypesDiagram></IdentifierTypesDiagram>
</div>

<!--
Correlation IDs use the ORD Correlation ID format and are stored in correlationIds.
Resources and taxonomy such as Packages, Products, and Vendors can carry them to
correlate ORD content with identifiers in external systems of record.
-->

---
routeAlias: grouping-packaging
---
<script setup>
import GroupingPackagingDiagram from './components/GroupingPackagingDiagram.vue'
</script>

<div class="slide-shell light-slide deep-slide">
<DeckLogo section="Groups &amp; Packages"></DeckLogo>
<DeepDiveNav spec-href="https://open-resource-discovery.org/spec-v1/concepts/grouping-and-bundling"></DeepDiveNav>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>Groups &amp; Packages</h1>
</div>
<p class="slide-subtitle">Choose the model by concern.</p>
</header>
<GroupingPackagingDiagram></GroupingPackagingDiagram>
</div>

---
routeAlias: perspective-resolution
---
<div class="slide-shell light-slide deep-slide">
<DeckLogo section="Perspective resolution"></DeckLogo>
<DeepDiveNav spec-href="https://open-resource-discovery.org/spec-v1/concepts/perspectives#effective-system-instance-resolution"></DeepDiveNav>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>Perspective Resolution</h1>
</div>
<p class="slide-subtitle">Select the most specific complete view.</p>
</header>
<PerspectiveResolutionDiagram></PerspectiveResolutionDiagram>
</div>

---
routeAlias: integration-dependencies
---
<div class="slide-shell light-slide deep-slide">
<DeckLogo section="Integration Dependencies"></DeckLogo>
<DeepDiveNav spec-href="https://open-resource-discovery.org/spec-v1/concepts/integration-dependency#concept"></DeepDiveNav>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>Integration Dependencies</h1>
</div>
<p class="slide-subtitle">Describe what a system needs from others.</p>
</header>
<IntegrationDependencyDiagram></IntegrationDependencyDiagram>
</div>

---
routeAlias: data-products
---
<div class="slide-shell light-slide deep-slide">
<DeckLogo section="Data Products"></DeckLogo>
<DeepDiveNav spec-href="https://open-resource-discovery.org/spec-v1/concepts/data-product"></DeepDiveNav>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>Data Products</h1>
<h2>Connect ownership, lineage, and access</h2>
</div>
<p class="slide-subtitle">ORD describes a governed data set and connects it to its input lineage, output ports, and business meaning.</p>
</header>
<DataProductDiagram></DataProductDiagram>
</div>

<!--
A Data Product is a data set exposed for consumption through APIs or Events.
The Data Product resource owns the descriptive metadata; inputPorts reference
Integration Dependencies for lineage, outputPorts reference API or Event
Resources, and entityTypes connect the data set to business semantics.
ORD describes discovery metadata and relationships, not the data transport.
The Data Product concept contains beta properties.

Sources: ../ord-public/docs/spec-v1/concepts/data-product.md and
../ord-public/spec/v1/Document.schema.yaml#DataProduct.
-->

---
routeAlias: ontologies
---
<div class="slide-shell light-slide deep-slide">
<DeckLogo section="Ontologies"></DeckLogo>
<DeepDiveNav spec-href="https://open-resource-discovery.org/spec-v1/concepts/ontologies"></DeepDiveNav>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>Ontologies</h1>
<h2>Publish shared meaning next to the contracts that use it</h2>
</div>
<p class="slide-subtitle">An ontology Capability carries the machine-readable model; Entity Types give its key concepts stable ORD IDs.</p>
</header>
<OntologyDiagram></OntologyDiagram>
</div>

<!--
An ontology is a formal, machine-readable model of shared meaning: the concepts in a
domain, how they relate, and the rules that govern them, independently of a protocol
or wire format. ORD publishes it as a Capability with type "ontology". The Capability
is the catalog entry with its own ORD ID, lifecycle, and ownership; its definitions
(at least one SHOULD be provided) carry the ontology itself.

Definition types: rdf-v1.1, rdfs-v1.1, owl-v2, shacl-v1.0, linkml, ossie-ontology,
and sap-csn-interop-effective-v1, or another Specification ID. The mediaType
identifies the serialization, so the same owl-v2 ontology can be published as
JSON-LD and Turtle. An OWL ontology and complementary SHACL shapes MAY be published
as separate definitions of the same Capability.

Not every ontology class needs an Entity Type. Publishers SHOULD create Entity Types
for concepts that other resources need to discover or reference independently, and
the ontology Capability SHOULD list them in relatedEntityTypes. relatedEntityTypes
does not establish semantic equivalence with an ontology class; ORD provides no
standard mapping from an Entity Type ORD ID to an ontology IRI.

Shared Entity Type references describe a connection, not a requirement. An Agent or
skill that needs the ontology at runtime declares an Integration Dependency with the
ontology's ORD ID in an aspect's capabilities list. An ontology import alone SHOULD NOT
be modeled as a runtime Integration Dependency. Ontologies complement API and Event
definitions, which remain authoritative for operations, payloads, and protocol behavior.

The diagram is the specification's Workforce Assistant walkthrough.
Sources: ../ord-public/docs/spec-v1/concepts/ontologies.md and
../ord-public/static/img/ontology-publication.svg (specification 1.18.0).
-->

---
routeAlias: ai-discovery
---
<div class="slide-shell light-slide deep-slide">
<DeckLogo section="AI &amp; Agents"></DeckLogo>
<DeepDiveNav spec-href="https://open-resource-discovery.org/spec-v1/concepts/ai-agents-and-protocols#agent-example"></DeepDiveNav>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>AI &amp; Agents</h1>
<h2>Connect discovery, interaction, and dependencies</h2>
</div>
<p class="slide-subtitle">Capabilities describe Agent Skills, Agent Plugins, Workflows, and custom behavior.</p>
</header>
<AiDiscoveryDiagram></AiDiscoveryDiagram>
</div>

<!--
An Agent is a conceptual resource describing autonomous task execution. It can exist without an exposed API. When it exposes an interaction contract, exposedApiResources references a separate API Resource; A2A with an Agent Card is one example, not a required protocol.

Agent.integrationDependencies references Integration Dependency resources. Their aspects support apiResources, eventResources, capabilities, and systemTypes. The central box represents that shared concept, not a single dependency instance used by every resource. Each owner describes its own external requirements. Multiple aspects combine with AND; alternatives within an aspect combine with OR.

ORD defines agent-skill and agent-plugin types, agent-skill-zip and agent-plugin-zip definitions, Capability.integrationDependencies, and Capability subset selection through skillName. A plugin bundles skills and assets. ORD treats skill and plugin archives as opaque, format-neutral artifacts and does not prescribe their internal layout or format version.

API subsets can select MCP tools by operationId using the tool name. The accepted SEP-2127 Server Card format excludes static tool lists, so a consumer obtains tool definitions through runtime tools/list or demo-specific metadata. Plugin subsets use skillName. Runtime loading, invocation, and configuration remain the responsibility of the consumer. Agents and Capabilities also relate to Entity Types, Groups, labels, and tags; the main resource graph and other deep dives cover that context.
-->

---
routeAlias: agent-model
---
<div class="slide-shell light-slide deep-slide">
<DeckLogo section="Agent model"></DeckLogo>
<DeepDiveNav spec-href="https://open-resource-discovery.org/spec-v1/concepts/ai-agents-and-protocols#connectivity--protocols"></DeepDiveNav>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>Agent Model</h1>
<h2>Relationships and cardinalities</h2>
</div>
<p class="slide-subtitle">Describe ownership, domain context, optional interaction APIs, and external requirements.</p>
</header>
<AgentModelDiagram></AgentModelDiagram>
</div>

<!--
An Agent is a conceptual resource describing autonomous task execution. It can exist without an exposed API. When it exposes an interaction contract, exposedApiResources references a separate API Resource; A2A with an Agent Card is one example, not a required protocol.

The diagram is a resource model: one box per concept, with multiplicity shown by 1 or 0..n rather than stacked copies. Every Agent belongs to one Package; Products, Groups, Entity Types, successor Agents, interaction APIs, and Integration Dependencies are optional relationships. Product assignments can also be inherited from the Package.

Agent.integrationDependencies references Integration Dependency resources. Their aspects support apiResources, eventResources, capabilities, and systemTypes. Capability references can point to Agent Skills, Agent Plugins, Workflows, or custom Capability types. Multiple mandatory aspects combine with AND; alternatives within an aspect combine with OR. Arrows show metadata references, not runtime calls.

Agent.definitions (beta) can link machine-readable information describing the Agent itself, independently of its exposed API protocols. Each definition type is a Specification ID; A2A Agent Cards remain definitions of the exposed API Resource.

The next slide covers the agent-skill and agent-plugin types, agent-skill-zip and agent-plugin-zip definitions, Capability.integrationDependencies, and plugin subset selection through skillName. A plugin bundles skills and assets. ORD treats skill and plugin archives as opaque, format-neutral artifacts and does not prescribe their internal layout or format version.

API subsets can select MCP tools by operationId using the tool name. The accepted SEP-2127 Server Card format excludes static tool lists, so a consumer obtains tool definitions through runtime tools/list or demo-specific metadata. Plugin subsets use skillName. Runtime loading, invocation, and configuration remain the responsibility of the consumer. Agents and Capabilities also relate to Entity Types, Groups, labels, and tags; the main resource graph and other deep dives cover that context.
-->

---
routeAlias: skills-preview
---
<div class="slide-shell light-slide deep-slide">
<DeckLogo section="Agent Skills &amp; Plugins"></DeckLogo>
<DeepDiveNav spec-href="https://open-resource-discovery.org/spec-v1/concepts/ai-agents-and-protocols#agent-skills-as-capabilities" spec-label="Agent Skills guidance"></DeepDiveNav>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>Agent Skills &amp; Plugins</h1>
<h2>Make reusable agent capabilities discoverable</h2>
</div>
</header>
<SkillsPreviewDiagram></SkillsPreviewDiagram>
</div>

---
routeAlias: metadata-skills-boundary
---
<div class="slide-shell light-slide deep-slide">
<DeckLogo section="Skills &amp; API metadata"></DeckLogo>
<DeepDiveNav spec-href="https://open-resource-discovery.org/spec-v1/concepts/ai-agents-and-protocols#ai-hints-on-ord-resources"></DeepDiveNav>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>Skills &amp; API Metadata</h1>
<h2>Keep knowledge governed and workflows reusable</h2>
</div>
<p class="slide-subtitle">Keep shared, tenant-aware API meaning in governed metadata; let skills describe how an agent applies it in a workflow.</p>
</header>
<MetadataSkillsBoundaryDiagram></MetadataSkillsBoundaryDiagram>
</div>

---
routeAlias: versioning-lifecycle
---
<div class="slide-shell light-slide deep-slide">
<DeckLogo section="Lifecycle signals"></DeckLogo>
<DeepDiveNav spec-href="https://open-resource-discovery.org/spec-v1/concepts/versioning-and-lifecycle"></DeepDiveNav>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>Lifecycle Signals</h1>
</div>
<p class="slide-subtitle">Separate identity, change, and maturity.</p>
</header>
<LifecycleDiagram></LifecycleDiagram>
</div>

---
routeAlias: api-lifecycle
---
<script setup>
import ApiLifecycleDiagram from './components/ApiLifecycleDiagram.vue'
</script>

<div class="slide-shell light-slide deep-slide">
<DeckLogo section="API lifecycle"></DeckLogo>
<DeepDiveNav spec-href="https://open-resource-discovery.org/spec-v1/concepts/versioning-and-lifecycle#lifecycle"></DeepDiveNav>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>API Lifecycle</h1>
</div>
<p class="slide-subtitle">Evolve, allow migration, then retire.</p>
</header>
<ApiLifecycleDiagram></ApiLifecycleDiagram>
</div>

---
routeAlias: ord-overlays
---
<div class="slide-shell light-slide deep-slide">
<DeckLogo section="ORD Overlays"></DeckLogo>
<DeepDiveNav spec-href="https://open-resource-discovery.org/spec-v1/interfaces/OrdOverlay"></DeepDiveNav>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>ORD Overlays</h1>
</div>
<p class="slide-subtitle">Enrich a definition without changing its source.</p>
</header>
<OverlayDiagram></OverlayDiagram>
</div>

<!--
ORD Overlays (ord:overlay:v1) and OpenAPI Overlays (oas-overlay-v1) are complementary.
New overlay publications SHOULD use standalone Overlay Resources that reference the
patch file through definitions. Each Overlay Resource selects exactly one input
resource definition through targets, including its type, media type, and explicit
visibility. Attaching ord:overlay:v1 or oas-overlay-v1 files as API or Event resource
definitions is deprecated; existing attached definitions remain valid and supported.
The standalone Overlay Resource is alpha; the ORD Overlay document format is beta.
The sap:core:v1 policy level requires SAP publishers to use ord:overlay:v1 for
published overlays.

Sources: ../ord-public/spec/v1/Document.schema.yaml#Overlay and CHANGELOG.md 1.17.2.
-->

---
routeAlias: ai-enrichment
---
<div class="slide-shell light-slide deep-slide">
<DeckLogo section="AI enrichment"></DeckLogo>
<DeepDiveNav spec-href="https://open-resource-discovery.org/spec-v1/concepts/ai-agents-and-protocols#ai-hints-on-ord-resources"></DeepDiveNav>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>AI Enrichment</h1>
</div>
<p class="slide-subtitle">Help AI choose a resource, then use it well.</p>
</header>
<AiEnrichmentDiagram></AiEnrichmentDiagram>
</div>

---
routeAlias: ord-extensibility
---
<script setup>
import ExtensibilityDiagram from './components/ExtensibilityDiagram.vue'
</script>

<div class="slide-shell light-slide deep-slide">
<DeckLogo section="ORD extensions"></DeckLogo>
<DeepDiveNav spec-href="https://open-resource-discovery.org/spec-v1/interfaces/Document#capability"></DeepDiveNav>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>ORD Extensions</h1>
<h2>Add domain meaning at the right extension point</h2>
</div>
<p class="slide-subtitle">Keep the shared discovery model; add domain-specific meaning where ORD provides an extension mechanism.</p>
</header>
<ExtensibilityDiagram></ExtensibilityDiagram>
</div>

---
routeAlias: visibility
---
<div class="slide-shell light-slide deep-slide">
<DeckLogo section="Metadata visibility"></DeckLogo>
<DeepDiveNav spec-href="https://open-resource-discovery.org/spec-v1/interfaces/Document#api-resource_visibility"></DeepDiveNav>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>Metadata Visibility</h1>
</div>
<p class="slide-subtitle">Expose metadata only to its intended audience.</p>
</header>
<VisibilityDiagram></VisibilityDiagram>
</div>

<!--
Visibility is declared per resource and per resource definition, not per Package.
One Package can therefore group resources with different visibility; each resource
and its definitions remain subject to their own visibility rules.

Sources: ../ord-public/spec/v1/Document.schema.yaml#visibility and
../ord-public/docs/spec-extensions/policy-levels/sap-core-v1.md#package.
-->

---
routeAlias: policy-validation
---
<div class="slide-shell light-slide deep-slide">
<DeckLogo section="Policy validation"></DeckLogo>
<DeepDiveNav spec-href="https://open-resource-discovery.org/spec-extensions/policy-levels"></DeepDiveNav>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>Policy Validation</h1>
<h2>Evolve governance without breaking validity</h2>
</div>
<p class="slide-subtitle">Keep a stable validity gate, then let providers declare and shift-left validate the policies their resources meet.</p>
</header>
<PolicyValidationDiagram></PolicyValidationDiagram>
</div>

<!--
Policy levels are Specification IDs and can be defined by any organization.
The example is intentionally vendor-neutral. Multiple independently owned policy
concerns can apply to the same published resources and evolve on separate version
tracks. Document-level policyLevels can be overridden at Package or resource level.
Providers can compare the same content against current and next policy versions
before changing their declared target. Aggregators still validate retrieved ORD
documents and add checks that require a connected landscape.

Presenter context: the API Metadata Validator demonstrates this model through a
CLI/library, layered versioned rulesets, and configurable failure severity. It is
currently internal and planned for future open sourcing; do not present it as a
publicly available tool yet.

Sources: ../ord-public/docs/spec-extensions/policy-levels/index.mdx,
../ord-public/spec/v1/Document.schema.yaml#policyLevels, and
../ord-public/docs/spec-v1/index.md#validation-rules.
-->

---
routeAlias: pull-sequence
---
<div class="slide-shell light-slide deep-slide">
<DeckLogo section="Pull sequence"></DeckLogo>
<DeepDiveNav spec-href="https://open-resource-discovery.org/spec-v1#pull-transport-sequence-diagram"></DeepDiveNav>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>Pull Sequence</h1>
<h2>Discover, fetch, then follow definitions</h2>
</div>
<p class="slide-subtitle">Service discovery supplies known system instances; ORD begins at the provider's well-known configuration.</p>
</header>
<PullSequenceDiagram></PullSequenceDiagram>
</div>

---
routeAlias: aggregator-discovery
---
<div class="slide-shell light-slide deep-slide">
<DeckLogo section="Aggregation"></DeckLogo>
<DeepDiveNav spec-href="https://open-resource-discovery.org/spec-v1#ord-discovery-api"></DeepDiveNav>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>Aggregation</h1>
<h2>Turn provider metadata into a useful discovery view</h2>
</div>
<p class="slide-subtitle">Keep provider publishing simple; let the aggregator do the work for consumers.</p>
</header>
<div class="aggregation-grid">
<section class="aggregation-card"><span class="aggregation-number">01 · Collect</span><h3>Crawl and validate</h3><p>Fetch ORD documents and linked definitions. Validate identities, references, and consistency across providers.</p></section>
<section class="aggregation-card"><span class="aggregation-number">02 · Resolve</span><h3>Connect the view</h3><p>Resolve the effective perspective and relationships. Preserve visibility and metadata access boundaries.</p></section>
<section class="aggregation-card"><span class="aggregation-number">03 · Serve</span><h3>Support discovery</h3><p>Offer a consumer API that can support search, filtering, pagination, and expansion over the connected metadata.</p></section>
</div>
<div class="aggregation-note"><strong>Each aggregator defines its Discovery API contract.</strong><span>ORD standardizes provider interfaces and aggregation responsibilities; a common Discovery API contract is not yet standardized.</span></div>
</div>

---
routeAlias: push-preview
---
<div class="slide-shell light-slide deep-slide">
<DeckLogo section="Push transport · proposal"></DeckLogo>
<DeepDiveNav spec-href="https://github.com/open-resource-discovery/specification/pull/187" spec-label="Push proposal"></DeepDiveNav>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>Push Transport</h1>
</div>
<p class="slide-subtitle">Preview provider-initiated metadata delivery.</p>
</header>
<PushPreviewDiagram></PushPreviewDiagram>
</div>

---
routeAlias: tools-ecosystem-section
deckSection: Tools & ecosystem
---
<SectionSlide
  number="05"
  title="Tools &amp; ecosystem"
  text="Open-source building blocks for publishing, exploring, enriching, rendering, and governing ORD metadata."
  backdrop="orbit"
></SectionSlide>

---
routeAlias: tools-ecosystem
---
<div class="slide-shell light-slide deep-slide">
<DeckLogo section="Overview"></DeckLogo>
<header class="slide-header wide-header">
<div class="topic-heading">
<h1>Tools &amp; Ecosystem</h1>
<h2>Move from specification to working software</h2>
</div>
<p class="slide-subtitle">Nine toolsets help you publish ORD, explore metadata, and build integrations.</p>
</header>
<ToolsEcosystemIndex></ToolsEcosystemIndex>
</div>

---
routeAlias: project-specification
---
<ProjectGroupSlide group="specification"></ProjectGroupSlide>

<!--
Spec Toolkit is a generic command-line tool for a schema-first specification workflow. One run produces Markdown reference documentation, distributable JSON Schema, and TypeScript types. It also validates configured examples, and optional plugins can add other formats. The simplified Book example is illustrative. The ORD specification uses Spec Toolkit and is a reference example, not a second tool presented on this slide.
-->

---
routeAlias: project-reference
---
<ProjectGroupSlide group="reference"></ProjectGroupSlide>

<!--
Walk through the task: connect to a Provider, choose a perspective, discover which resources it offers, then inspect their descriptions, relationships, and referenced definitions.
The slide uses the user-supplied screenshot of the actual Explorer's built-in sample catalog.
Resource categories, metadata filters, descriptions, protocols, release status, and ORD IDs are visible.
The CSS viewport focuses on the catalog; the Full screenshot link opens the original image.
Sample IDs remain as the real tool displays them.
The Beta filter is resource release status, not a feature maturity badge.
The standalone Explorer link opens its built-in sample catalog.
The live reference Provider embeds the same Explorer components and switches between public system-version metadata and demo-authenticated system-instance metadata.
-->

---
routeAlias: project-publishing
---
<ProjectGroupSlide group="publishing"></ProjectGroupSlide>

<!--
The folder is a generic example following the Provider server README: documents belong under documents/, while native definitions live elsewhere under the metadata root. The command serves that folder as an ORD Provider API.
-->

---
routeAlias: project-framework-publishing
---
<ProjectGroupSlide group="framework-publishing"></ProjectGroupSlide>

<!--
Framework-level support avoids reimplementing the ORD endpoints in each application. The Spring Boot starter can scan packages for ORD annotations, load static documents, or combine both approaches. It auto-configures the discovery configuration and ORD document endpoints. ord-maven supplies Java models and annotations generated from the ORD specification.
-->

---
routeAlias: project-overlays
---
<ProjectGroupSlide group="overlays"></ProjectGroupSlide>

<!--
The operation already exists in OpenAPI with operationId getOrder. The overlay selector matches it and merges a description into the consumer view. The shown YAML is a patch excerpt. Use the browser editor for authoring and the TypeScript or Go tools for applying it; the source definition stays unchanged.
-->

---
routeAlias: project-ui
---
<ProjectGroupSlide group="ui"></ProjectGroupSlide>

<!--
Metadata Renderer accepts a definition, detects its format, and selects the specialized view. The screenshot shows the GET /pets endpoint from the built-in Petstore OpenAPI example in the public playground.
-->

---
routeAlias: project-a2a
---
<ProjectGroupSlide group="a2a"></ProjectGroupSlide>

<!--
The screenshot shows the expanded Solar System Weather skill from the built-in Solar System Explorer Agent Card in the real A2A Editor. No task was sent to the example endpoint. The Skills field belongs to A2A protocol metadata and is distinct from ORD Skill Capabilities. ORD discovers and relates resources; A2A handles agent interaction. The other tools cover VS Code, test servers, and the combined discovery/delegation demo.
-->

---
routeAlias: project-mcp
---
<ProjectGroupSlide group="mcp"></ProjectGroupSlide>

<!--
SEP-2127 was merged on 2026-10-06 and is Final on the Extensions Track: Server Cards are an accepted, optional MCP extension, not a mandatory part of core MCP. The accepted format describes remote server identity, transport endpoints, and supported protocol versions. It deliberately excludes static tools, resources, prompts, capabilities, and negotiated extension support; consumers list primitives and negotiate capabilities at runtime.
The screenshots were captured on 2026-10-04 using the playground's prototype format. Its tool lists and capability fields are outside the accepted contract; playground validation does not establish conformance to the accepted extension. The demo's static tool pre-selection is a custom experiment, while its ORD-based server discovery remains applicable. Server Cards can be linked as ORD resource definitions; AI Catalog is a complementary domain-level discovery mechanism. The recommended card location is <streamable-http-url>/server-card, with /.well-known/ai-catalog.json for the domain catalog. The card does not grant runtime access, and calls still use MCP. No example tool was invoked.
Grounding: https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/2127-mcp-server-cards.md and https://github.com/modelcontextprotocol/ext-server-card/blob/main/docs/discovery.md. The extension repository README still contains pre-acceptance experimental wording as of 2026-10-07; the merged Final SEP is the status reference.
-->

---
routeAlias: project-compaction
---
<ProjectGroupSlide group="compaction"></ProjectGroupSlide>

<!--
The compactor reduces large metadata files so they use less context in an LLM. Rules let the publisher trim to the essentials or choose what metadata to share. Its scope is broader than CSN; CSN JSON is the currently supported format and more formats are planned. The worked example compares CSN excerpts: an empty csn.preserve allowlist removes the UI annotation while keeping Orders and its ID element. This is one explicit reduction rule, not a universal claim that annotations are unneeded. Rules also control custom types and associations. No size or token savings were measured.
-->

---
routeAlias: project-registry
hide: true
---
<!-- Deferred until a registry schema and specification are available. -->
<ProjectGroupSlide group="registry"></ProjectGroupSlide>
