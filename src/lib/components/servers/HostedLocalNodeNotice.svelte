<!--
  On Pano Host no local node ever runs: Minecraft servers live apart from the website and are added
  from the Pano Host account. Shown wherever the panel would otherwise offer a local node.
-->
<div class="alert alert-info d-flex flex-wrap align-items-start gap-2 mb-3" role="note">
  <i class="fa-solid fa-circle-info mt-1" aria-hidden="true"></i>
  <div class="flex-grow-1 min-w-0">{$_('pages.servers.nodes.local-hosted')}</div>
  <a
    class="btn btn-sm btn-primary text-capitalize"
    href={panoHostUrl}
    target="_blank"
    rel="noopener noreferrer">
    <i class="fa-solid fa-plus me-1" aria-hidden="true"></i>
    {$_('pages.servers.nodes.local-hosted-action')}
  </a>
</div>

<script>
  import { _ } from 'svelte-i18n';

  import { PANO_WEBSITE_URL } from '$lib/variables.js';

  const panoHostUrl = `${String(PANO_WEBSITE_URL || 'https://panomc.com').replace(/\/+$/, '')}/host`;
</script>
