<script setup lang="ts">
import { assetUrl } from '../utils/asset-url'

defineProps<{ group: string }>()

const schema = 'type: object\nrequired: [title]\nproperties:\n  title:\n    type: string'
const toolkitConfig = 'outputPath: generated/\ndocsConfig:\n  - id: books\n    sourceFilePath: ./book.schema.yaml'
const folder = 'metadata/\n├── documents/\n│   └── orders.ord.json\n└── apis/\n    └── orders.openapi.json'
const serve = 'npx @open-resource-discovery/provider-server \\\n  -d ./metadata \\\n  --base-url http://127.0.0.1:8080'
const springConfig = 'ord:\n  namespace: customer\n  packages:\n    - com.example.orders.resources'
const overlay = 'action: merge\nselector:\n  operation: getOrder\ndata:\n  description: >-\n    Read the current status of an order.'
const csnBefore = '"Orders": {\n  "kind": "entity",\n  "@foo.ui.color": "blue",\n  "elements": {\n    "ID": { "type": "cds.UUID" }\n  }\n}'
const csnAfter = '"Orders": {\n  "kind": "entity",\n  "elements": {\n    "ID": { "type": "cds.UUID" }\n  }\n}'
const screens = {
  explorer: assetUrl('img/tools/explorer.png'),
  ui: assetUrl('img/tools/metadata-renderer-endpoint.png'),
  a2a: assetUrl('img/tools/a2a-agent-card-overview-2x.png'),
  mcpHeader: assetUrl('img/tools/mcp-header.png'),
  mcpTools: assetUrl('img/tools/mcp-tools.png'),
}
</script>

<template>
  <section class="showcase" :class="`showcase-${group}`" aria-label="Tool example">
    <template v-if="group === 'specification'">
      <span class="example-label">Schema-first generation workflow</span>
      <div class="generation">
        <div class="generation-inputs">
          <article class="artifact source-model">
            <span>Author · JSON Schema in YAML</span>
            <h3>book.schema.yaml</h3>
            <pre>{{ schema }}</pre>
          </article>
          <article class="artifact toolkit-config">
            <span>Configure · inputs and output</span>
            <h3>spec-toolkit.config.yaml</h3>
            <pre>{{ toolkitConfig }}</pre>
          </article>
        </div>
        <div class="generation-step"><code>spec-toolkit -c spec-toolkit.config.yaml</code><span class="generation-action">Generate &amp; validate <i aria-hidden="true">↓</i></span></div>
        <div class="outputs">
          <article class="artifact"><span>Publish</span><h3>Machine-readable contracts</h3><p>Validate examples and publish consistent JSON Schema, TypeScript types, and plugin outputs from one source schema.</p></article>
          <article class="artifact"><span>Explain</span><h3>Human-readable documentation</h3><p>Generate Markdown documentation from that same source schema.</p></article>
        </div>
      </div>
    </template>

    <template v-else-if="group === 'reference'">
      <figure class="tool-screen explorer-screen">
        <div class="explorer-viewport"><img :src="screens.explorer" alt="Actual ORD Explorer sample catalog showing resource categories and API cards with descriptions, release status, protocols, and ORD IDs"></div>
        <figcaption>ORD Explorer · built-in sample catalog · detail view <a :href="screens.explorer" target="_blank" rel="noopener noreferrer">Full screenshot ↗</a></figcaption>
      </figure>
    </template>

    <template v-else-if="group === 'publishing'">
      <span class="example-label">Example · serve a metadata folder</span>
      <div class="publish-example">
        <article class="artifact"><span>Input files</span><pre>{{ folder }}</pre></article>
        <span class="step-arrow" aria-hidden="true">↓</span>
        <article class="artifact endpoint"><span>Discover over HTTP</span><h3>/.well-known/open-resource-discovery</h3><p>Configuration → ORD Documents → resource definitions</p></article>
      </div>
      <div class="command"><span>Start the Provider server</span><pre>{{ serve }}</pre></div>
      <p class="takeaway">One reusable server turns a metadata directory into an ORD Provider API.</p>
    </template>

    <template v-else-if="group === 'framework-publishing'">
      <span class="example-label">Example · add ORD to a Spring Boot project</span>
      <div class="framework-flow">
        <article class="artifact"><span>Your application</span><h3>orders-service</h3><p>Spring Boot already knows the application and its resources.</p></article>
        <span class="flow-arrow" aria-hidden="true">→</span>
        <article class="artifact framework"><span>Framework support</span><h3>ORD starter</h3><p>Scans ORD annotations and can load static documents.</p></article>
        <span class="flow-arrow" aria-hidden="true">→</span>
        <article class="artifact endpoint"><span>Provider API</span><h3>Discovery endpoints</h3><p>Configuration and ORD documents are exposed automatically.</p></article>
      </div>
      <div class="command spring-config"><span>application.yml · point the starter at your resource packages</span><pre>{{ springConfig }}</pre></div>
      <p class="takeaway">Application teams declare metadata; framework integration handles generation and endpoint wiring.</p>
    </template>

    <template v-else-if="group === 'overlays'">
      <span class="example-label">Example · enrich the <code>getOrder</code> operation</span>
      <div class="overlay-example">
        <article class="artifact"><span>Original OpenAPI</span><h3>getOrder</h3><p>Operation has no description.</p></article>
        <span class="overlay-plus" aria-hidden="true">+</span>
        <article class="artifact overlay-patch"><span>ORD Overlay · patch excerpt</span><pre>{{ overlay }}</pre></article>
        <span class="step-arrow" aria-hidden="true">↓ Apply overlay</span>
        <article class="artifact enriched"><span>Consumer’s enriched view</span><h3>getOrder</h3><p>Read the current status of an order.</p></article>
      </div>
      <p class="takeaway">Author in the editor; validate and apply with the TypeScript or Go tools.</p>
    </template>

    <template v-else-if="group === 'ui'">
      <div class="renderer-overview">
        <span class="example-label">Several definition formats, one consistent view</span>
        <div class="format-list"><span>OpenAPI</span><span>AsyncAPI</span><span>CSN</span><span>A2A</span><span>MCP Server Cards</span><span>ORD Overlays</span></div>
        <i aria-hidden="true">↓</i>
        <div class="renderer-product"><strong>Metadata Renderer</strong><span>Detect format and render</span></div>
      </div>
      <figure class="tool-screen renderer-preview"><img :src="screens.ui" alt="Metadata Renderer displaying the GET pets endpoint from its built-in Petstore OpenAPI example"></figure>
    </template>

    <template v-else-if="group === 'a2a'">
      <div class="a2a-overview">
        <span class="example-label">Read an Agent Card before sending a task</span>
        <div class="protocol-flow"><span>Discover with ORD</span><i aria-hidden="true">↓</i><span>Inspect Agent Card</span><i aria-hidden="true">↓</i><span>Interact with A2A</span></div>
      </div>
      <figure class="tool-screen a2a-preview"><img :src="screens.a2a" alt="A2A Editor Overview tab displaying the Solar System Explorer Agent Card and its expanded Solar System Weather skill with example prompts"></figure>
    </template>

    <template v-else-if="group === 'mcp'">
      <span class="example-label">Playground prototype · static tool metadata*</span>
      <figure class="tool-screen detail-crops"><img :src="screens.mcpHeader" alt="MCP Server Card UI prototype displaying an Orders server"><span class="tools-crop"><img :src="screens.mcpTools" alt="Prototype get_order and create_shipment metadata, outside the accepted Server Card format"></span><figcaption>MCP Server Card playground · prototype card and tool details · example data</figcaption></figure>
      <div class="protocol-flow"><span>Discover with ORD</span><i aria-hidden="true">→</i><span>Inspect MCP Server Card</span><i aria-hidden="true">→</i><span>Connect &amp; list tools</span></div>
      <p class="takeaway">SEP-2127 is an accepted, optional extension. * Static tool lists shown here are demo-specific; standard discovery uses <code>tools/list</code> at runtime.</p>
    </template>

    <template v-else-if="group === 'compaction'">
      <span class="example-label">Example · remove an unneeded annotation</span>
      <div class="compaction-example">
        <article class="artifact"><span>Source CSN · excerpt</span><pre>{{ csnBefore }}</pre></article>
        <article class="artifact enriched"><span>Compacted CSN · excerpt</span><pre>{{ csnAfter }}</pre></article>
      </div>
      <article class="artifact rule"><span>Rule for this example</span><code>csn.preserve: []</code><p>Remove annotations and private properties. Retain the entity and its ID element.</p></article>
      <div class="command"><span>Run the CLI</span><pre>metadata-compactor -i input.json -r rules.json -o compacted.json</pre></div>
      <p class="takeaway">CSN JSON is supported today; more formats are planned. Rules choose what to retain.</p>
    </template>
  </section>
</template>

<style scoped>
.showcase { display: flex; min-width: 0; flex-direction: column; gap: 14px; }
.example-label { color: var(--ord-muted); font-size: 12px; font-weight: 750; letter-spacing: .04em; text-transform: uppercase; }
.example-label code { border-radius: 3px; background: var(--ord-accent-teal-bg); color: var(--ord-brand); font-size: 12.5px; letter-spacing: 0; padding: 1px 4px; text-transform: none; }
.artifact { min-width: 0; border: 1px solid var(--ord-sep); border-radius: var(--ord-radius); background: var(--ord-card-bg); padding: 16px 18px; }
.artifact > span, .command > span { display: block; color: var(--ord-muted); font-size: 12px; font-weight: 700; margin-bottom: 8px; }
.artifact h3 { font-size: 20px; font-weight: 750; line-height: 1.2; margin: 0 0 7px; }
.artifact p { color: var(--ord-muted); font-size: 16px; line-height: 1.35; }
pre, code { color: #334554; font-family: var(--ord-mono); font-size: 16px; line-height: 1.55; }
pre { margin: 0; background: transparent; padding: 0; white-space: pre-wrap; }
.generation { display: flex; flex-direction: column; gap: 12px; }
.showcase-specification { gap: 6px; }
.showcase-specification .generation { gap: 8px; }
.generation-inputs { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 10px; }
.generation-inputs .artifact { padding: 14px 16px; }
.generation-inputs h3 { font-size: 17px; }
.generation-inputs pre { font-size: 13px; line-height: 1.4; }
.source-model { background: var(--ord-accent-sky-bg); }
.toolkit-config { background: var(--ord-card-bg); }
.generation-step { display: flex; align-items: center; justify-content: center; gap: 14px; color: var(--ord-brand); font-size: 17px; }
.generation-step code { color: var(--ord-brand); font-size: 14px; font-weight: 700; }
.generation-action { display: flex; align-items: center; gap: 7px; font-size: 14px; font-weight: 700; }
.generation-action i { font-size: 22px; font-style: normal; }
.outputs { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 10px; }
.outputs .artifact { background: var(--ord-accent-teal-bg); padding: 15px 12px; }
.outputs h3 { font-size: 17px; }
.outputs p { font-size: 15px; }
.takeaway { color: var(--ord-muted); font-size: 16px; line-height: 1.4; margin: 0; }
.step-arrow { display: block; color: var(--ord-brand); font-size: 18px; font-weight: 650; text-align: center; line-height: 1; }
.publish-example { display: flex; flex-direction: column; gap: 8px; }
.showcase-publishing .publish-example { display: grid; grid-template-columns: minmax(0, 1fr) 28px minmax(0, 1fr); align-items: stretch; }
.showcase-publishing .publish-example .step-arrow { align-self: center; transform: rotate(-90deg); }
.publish-example pre { line-height: 1.5; }
.endpoint { background: var(--ord-accent-sky-bg); }
.endpoint h3 { font-size: 17px; font-family: var(--ord-mono); }
.endpoint p { font-size: 15px; }
.command { border: 1px solid var(--ord-sep); border-radius: var(--ord-radius); background: var(--ord-card-bg); padding: 14px 18px; }
.command pre { font-size: 14px; line-height: 1.55; }
.framework-flow { display: grid; grid-template-columns: minmax(0, 1fr) 22px minmax(0, 1fr) 22px minmax(0, 1fr); gap: 8px; align-items: stretch; }
.framework-flow .artifact { display: flex; min-height: 150px; flex-direction: column; justify-content: center; padding: 14px; }
.framework-flow .artifact > span { margin-bottom: 6px; }
.framework-flow .artifact h3 { font-size: 18px; }
.framework-flow .artifact p { font-size: 14px; line-height: 1.35; }
.framework { background: var(--ord-accent-teal-bg); }
.flow-arrow { display: flex; align-items: center; justify-content: center; color: var(--ord-brand); font-size: 22px; font-weight: 700; }
.spring-config { background: var(--ord-accent-sky-bg); }
.spring-config pre { font-size: 15px; }
.overlay-example { display: grid; grid-template-columns: minmax(0, 1fr) 18px minmax(0, 1.3fr); gap: 10px; align-items: center; }
.showcase-overlays { gap: 6px; }
.showcase-overlays .artifact { padding: 12px 16px; }
.overlay-plus { color: var(--ord-brand); font-size: 26px; text-align: center; }
.overlay-patch { background: var(--ord-accent-violet-bg); }
.overlay-example pre { font-size: 15px; }
.overlay-example .step-arrow { grid-column: 1 / -1; font-size: 16px; padding: 7px 0; }
.overlay-example .enriched { grid-column: 1 / -1; }
.enriched { background: var(--ord-accent-teal-bg); }
.showcase-ui { display: grid; grid-template-columns: 340px minmax(0, 1fr); align-items: center; gap: 18px; }
.renderer-overview { display: flex; flex-direction: column; gap: 14px; }
.format-list { display: flex; flex-wrap: wrap; justify-content: center; gap: 7px; }
.format-list span { color: var(--ord-text); border: 1px solid var(--ord-sep); border-radius: var(--ord-radius); background: var(--ord-accent-sky-bg); padding: 9px 11px; font-size: 14px; font-weight: 650; }
.renderer-overview > i { color: var(--ord-brand); font-size: 22px; font-style: normal; font-weight: 700; line-height: 1; text-align: center; }
.renderer-product { display: flex; min-height: 83px; flex-direction: column; justify-content: center; gap: 5px; border: 1px solid var(--ord-sep); border-radius: var(--ord-radius); background: var(--ord-accent-teal-bg); text-align: center; }
.renderer-product strong { color: var(--ord-text); font-size: 18px; }
.renderer-product span { color: var(--ord-muted); font-size: 13px; }
.tool-screen { flex-shrink: 0; margin: 0; overflow: hidden; border: 1px solid var(--ord-sep); border-radius: var(--ord-radius); background: #fff; }
.tool-screen img { display: block; width: 100%; }
.showcase-ui .tool-screen img { width: 100%; height: auto; }
.showcase-a2a { display: grid; grid-template-columns: 340px minmax(0, 1fr); align-items: center; gap: 18px; }
.a2a-overview { display: flex; flex-direction: column; gap: 14px; }
.showcase-a2a .protocol-flow { flex-direction: column; gap: 8px; }
.showcase-a2a .protocol-flow span { width: 100%; flex: none; }
.showcase-a2a .a2a-preview img { width: 100%; height: auto; }
/* Two crops of the same playground view, side by side at the same scale; the header crop keeps its content area. */
.showcase-mcp .detail-crops { display: grid; grid-template-columns: minmax(0, 420fr) minmax(0, 632fr); align-items: start; gap: 14px; padding: 14px 14px 0; }
.showcase-mcp .detail-crops > img, .showcase-mcp .tools-crop { width: 100%; border: 1px solid var(--ord-sep); border-radius: 6px; }
.showcase-mcp .detail-crops > img { aspect-ratio: 420 / 176; object-fit: cover; object-position: left top; }
/* Show only the inner Tools card (x 24–656, y 0–130 of the 680×142 capture), not the surrounding page card edges. */
.showcase-mcp .tools-crop { display: block; aspect-ratio: 632 / 130; overflow: hidden; }
.showcase-mcp .tools-crop img { width: calc(100% * 680 / 632); max-width: none; margin-left: calc(-100% * 24 / 632); }
.showcase-mcp .detail-crops figcaption { grid-column: 1 / -1; margin: 0 -14px; }
.tool-screen figcaption { padding: 8px 12px; color: var(--ord-muted); background: var(--ord-card-bg); font-size: 11px; line-height: 1.3; }
.explorer-viewport { height: 378px; overflow: hidden; }
.explorer-viewport img { width: 100%; height: 100%; object-fit: cover; object-position: 50% 85%; }
.explorer-screen figcaption { display: flex; align-items: center; justify-content: space-between; }
.explorer-screen a { color: var(--ord-brand); font-weight: 700; text-decoration: none; }
.explorer-screen a:hover { text-decoration: underline; }
.explorer-screen a:focus-visible { outline: 2px solid var(--ord-brand); outline-offset: 2px; }
.protocol-flow { display: flex; align-items: center; gap: 9px; }
.protocol-flow span { color: var(--ord-text); flex: 1; border: 1px solid var(--ord-sep); border-radius: var(--ord-radius); background: var(--ord-accent-sky-bg); padding: 12px 9px; font-size: 14px; font-weight: 650; line-height: 1.3; text-align: center; }
.protocol-flow i { color: var(--ord-brand); font-style: normal; }
.compaction-example { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; }
.compaction-example .artifact { padding: 16px 14px; }
.showcase-compaction .compaction-example .artifact { padding-block: 12px; }
.showcase-compaction .rule { padding-block: 12px; }
.showcase-compaction .command { padding-block: 10px; }
.compaction-example pre { font-size: 14px; }
.rule { display: grid; grid-template-columns: 180px 1fr; gap: 5px 12px; align-items: start; }
.rule > span { grid-column: 1 / -1; }
.rule code { font-size: 16px; background: transparent; padding: 0; }
.rule p { font-size: 15px; }
.showcase-compaction .command pre { font-size: 13px; }
.showcase-compaction { gap: 8px; }
.showcase-mcp { gap: 12px; }
</style>
