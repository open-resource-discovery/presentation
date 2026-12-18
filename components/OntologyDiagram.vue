<script setup lang="ts">
import { assetUrl } from '../utils/asset-url'
</script>

<template>
  <figure class="ontology-diagram" aria-label="Ontology publication and consumption: an ontology Capability, an MCP API, and an Agent reference shared Entity Types">
    <!-- Canonical diagram lives in the specification; refresh with npm run sync:diagrams. -->
    <img :src="assetUrl('img/spec/ontology-publication.svg')" alt="An ontology Capability, an MCP API, and an Agent reference shared Entity Types. The Agent declares an Integration Dependency with aspects for the ontology and the MCP API, and exposes a separate A2A interaction API. Skills and plugins can use the same dependency mechanism." />
    <figcaption>
      <span><b>Connect</b> through shared Entity Types</span>
      <span><b>Require</b> through Integration Dependencies</span>
      <span><b>Complement</b> API and Event contracts</span>
    </figcaption>
  </figure>
</template>

<style scoped>
.ontology-diagram { display: flex; flex: 1; flex-direction: column; gap: 12px; min-height: 0; margin: 0; }
.ontology-diagram img { display: block; flex: 1; width: 100%; min-height: 0; object-fit: contain; }
figcaption { display: flex; justify-content: center; gap: 28px; color: var(--ord-muted); font-size: 15px; line-height: 1.35; }
figcaption b { color: var(--ord-text); }
</style>
