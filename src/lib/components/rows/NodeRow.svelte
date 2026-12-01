<style>
  /* L19 — thirteen columns have to fit beside the sidebar at 1440 px, so the usage cells take
     only what the gauge and its figure need ("used /" over "total" when room is short) and the
     name keeps a width of its own instead of being squeezed to a letter per line. */
  .usage-cell {
    vertical-align: middle;
  }

  .name-cell {
    min-width: 7rem;
    max-width: 14rem;
  }
</style>

<tr
  class="row-action"
  class:table-active={selected}
  use:rowLink={`${base}/servers/nodes/${node.id}`}>
  <th scope="row" class="align-middle text-center">
    <div class="dropdown position-static">
      <button
        type="button"
        class="btn btn-link"
        data-bs-toggle="dropdown"
        title={$_('pages.servers.nodes.column-actions')}
        aria-label={$_('pages.servers.nodes.column-actions')}>
        <span class="fas fa-ellipsis-v"></span>
      </button>
      <div class="dropdown-menu dropdown-menu-start text-capitalize">
        <a class="dropdown-item" href="{base}/servers/nodes/{node.id}" title={$_('buttons.view')}>
          <i class="fas fa-eye me-2"></i>
          {$_('buttons.view')}
        </a>
        {#if panoHost}
          <!-- Managed on panomc.com: no rename, no delete, the link goes there instead. -->
          <a
            class="dropdown-item"
            href={panoHostManageUrl(node)}
            target="_blank"
            rel="noopener noreferrer">
            <i class="fa-solid fa-arrow-up-right-from-square me-2"></i>
            {$_('pages.servers.nodes.pano-host-manage')}
          </a>
        {:else}
          <button type="button" class="dropdown-item" on:click={onRename}>
            <i class="fa-solid fa-pen me-2"></i>
            {$_('pages.servers.nodes.rename-action')}
          </button>
        {/if}
        {#if canUpdate}
          <button type="button" class="dropdown-item" disabled={updating} on:click={onUpdate}>
            {#if updating}
              <span class="spinner-border spinner-border-sm me-2" aria-hidden="true"></span>
            {:else}
              <i class="fa-solid fa-arrow-up-from-bracket me-2"></i>
            {/if}
            {$_('pages.servers.nodes.update-title')}
          </button>
        {/if}
        {#if !panoHost}
          <button type="button" class="dropdown-item link-danger" on:click={onDelete}>
            <i class="fa-solid fa-trash me-2"></i>
            {$_('buttons.delete')}
          </button>
        {/if}
      </div>
    </div>
  </th>
  <td class="name-cell text-break align-middle">
    <a
      class="rounded focus-ring text-decoration-none d-block text-truncate"
      href="{base}/servers/nodes/{node.id}">
      {getNodeDisplayName(node)}
    </a>
  </td>
  <td class="align-middle text-nowrap">
    <span class="badge text-bg-{nodeStatusColour(node)}">{$_(nodeStatusLabel(node))}</span>
  </td>
  <td class="align-middle text-nowrap">
    {kindLabel(node)}
    {#if node?.localUnavailable}
      <!-- A local node kept from before this Pano moved to Pano Host: shown, never started. -->
      <span class="badge text-bg-secondary ms-1"
        >{$_('pages.servers.nodes.local-unavailable-hosted')}</span>
    {/if}
    {#if panoHost}
      <span
        class="badge text-bg-primary ms-1"
        data-node-pano-host
        use:tooltip={[$_('pages.servers.nodes.pano-host-managed'), { placement: 'top' }]}>
        {$_('pages.servers.nodes.pano-host-badge')}
      </span>
      {#if node.hostUnavailable}
        <span
          class="badge text-bg-secondary ms-1"
          use:tooltip={[$_('pages.servers.nodes.pano-host-unlinked-hint'), { placement: 'top' }]}>
          {$_('pages.servers.nodes.pano-host-unlinked')}
        </span>
      {/if}
    {/if}
  </td>
  <td class="align-middle text-break">
    {node.version || '—'}
    {#if node.updateAvailable && !updateUnderway}
      <span
        class="badge text-bg-warning ms-1"
        use:tooltip={[
          node.platformVersion
            ? $_('pages.servers.nodes.update-hint', {
                values: { version: node.platformVersion },
              })
            : '',
          { placement: 'top' },
        ]}>
        {$_('pages.servers.nodes.update-available')}
      </span>
    {/if}
    {#if node.unreachable}
      <!-- Too old to reach this Pano: the jar is replaced by hand, so the download is right here. -->
      <span
        class="badge text-bg-danger ms-1"
        data-node-unreachable
        use:tooltip={[$_('pages.servers.nodes.unreachable-hint'), { placement: 'top' }]}>
        <i class="fa-solid fa-circle-exclamation me-1" aria-hidden="true"></i>
        {$_('pages.servers.nodes.unreachable')}
      </span>
      {#if safePath(node.unreachable.downloadPath)}
        <a
          class="ms-1"
          href={safePath(node.unreachable.downloadPath)}
          download
          aria-label={$_('pages.servers.nodes.unreachable-download')}
          use:tooltip={[$_('pages.servers.nodes.unreachable-download'), { placement: 'top' }]}>
          <i class="fa-solid fa-download" aria-hidden="true"></i>
        </a>
      {/if}
    {/if}
    {#if updateProgress}
      <DaemonUpdateProgress progress={updateProgress} compact class="mt-1" />
    {/if}
  </td>
  <td class="align-middle text-break font-monospace">{systemOf(node)}</td>
  <td class="align-middle">{serverCountOf(node)}</td>
  <td class="usage-cell">
    <div class="d-flex align-items-center gap-2">
      <VitalsGauge
        value={ratio(metrics.cpu, 100)}
        text=""
        label={$_('pages.servers.nodes.column-cpu')}
        detail={cpuText(metrics.cpu)}
        dangerAbove={90}
        size="34px" />
      <span class="small font-monospace">{cpuText(metrics.cpu)}</span>
    </div>
  </td>
  <td class="usage-cell">
    <div class="d-flex align-items-center gap-2">
      <VitalsGauge
        value={ratio(metrics.memUsed, metrics.memTotal)}
        text=""
        label={$_('pages.servers.nodes.column-memory')}
        detail={bytesText(metrics.memUsed, metrics.memTotal)}
        dangerAbove={90}
        size="34px" />
      <span class="small font-monospace">{bytesText(metrics.memUsed, metrics.memTotal)}</span>
    </div>
  </td>
  <td class="usage-cell">
    <div class="d-flex align-items-center gap-2">
      <VitalsGauge
        value={ratio(metrics.diskUsed, metrics.diskTotal)}
        text=""
        label={$_('pages.servers.nodes.column-disk')}
        detail={bytesText(metrics.diskUsed, metrics.diskTotal)}
        dangerAbove={90}
        size="34px" />
      <span class="small font-monospace">{bytesText(metrics.diskUsed, metrics.diskTotal)}</span>
    </div>
  </td>
  <td class="align-middle text-nowrap">
    {#if node.lastSeen}
      <DateComponent time={node.lastSeen} relativeFormat />
    {:else}
      <span class="text-body-secondary">{$_('pages.servers.nodes.never-seen')}</span>
    {/if}
  </td>
  <td class="align-middle text-nowrap">
    {#if nodeBootstrapBadge(node)}
      <span class="badge text-bg-{nodeBootstrapBadge(node).colour}">
        {$_(nodeBootstrapBadge(node).label)}
      </span>
    {:else}
      <span class="text-body-secondary">—</span>
    {/if}
  </td>
  <td class="align-middle text-nowrap">{node.runtime || NodeRuntimes.PROCESS}</td>
</tr>

<script>
  import { rowLink } from '$lib/rowLink.util.js';

  import { createEventDispatcher } from 'svelte';
  import { _ } from 'svelte-i18n';

  import { base } from '@panomc/sdk/core/js/basePath.js';

  import DateComponent from '$lib/components/Date.svelte';
  import DaemonUpdateProgress from '$lib/components/servers/DaemonUpdateProgress.svelte';
  import VitalsGauge from '$lib/components/servers/VitalsGauge.svelte';
  import { formatBytes } from '$lib/string.util.js';
  import {
    getNodeDisplayName,
    isPanoHostNode,
    nodeBootstrapBadge,
    NodeKinds,
    NodeRuntimes,
    nodeStatusColour,
    nodeStatusLabel,
    panoHostManageUrl,
  } from '$lib/nodes.util.js';
  import tooltip from '$lib/tooltip.util';

  export let node;
  export let metrics = {};
  export let canUpdate = false;
  export let updating = false;
  export let updateProgress = null;
  export let updateUnderway = false;
  export let selected = false;

  const dispatch = createEventDispatcher();

  $: panoHost = isPanoHostNode(node);

  /** A download path of this Pano only; anything else gets no link. */
  function safePath(path) {
    return typeof path === 'string' && path.startsWith('/') && !path.startsWith('//') ? path : '';
  }

  function onRename() {
    dispatch('rename', { node });
  }

  function onUpdate() {
    dispatch('update', { node });
  }

  function onDelete() {
    dispatch('delete', { node });
  }

  function kindLabel(current) {
    return $_(
      String(current?.kind || '').toUpperCase() === NodeKinds.LOCAL
        ? 'pages.servers.nodes.kind-local'
        : 'pages.servers.nodes.kind-remote',
    );
  }

  function systemOf(current) {
    const resources = current?.resources || {};

    return (
      [current?.os ?? resources.os, current?.arch ?? resources.arch].filter(Boolean).join('/') ||
      '—'
    );
  }

  function serverCountOf(current) {
    if (Number.isFinite(Number(current?.serverCount))) {
      return Number(current.serverCount);
    }

    return Array.isArray(current?.servers) ? current.servers.length : 0;
  }

  function ratio(used, total) {
    if (used == null || !total) {
      return null;
    }

    return Math.max(0, Math.min(100, Math.round((used / total) * 100)));
  }

  function cpuText(value) {
    const cpu = value == null ? null : Math.max(0, Math.min(100, Math.round(Number(value))));

    return cpu == null || !Number.isFinite(cpu) ? '—' : `${cpu}%`;
  }

  function bytesText(used, total) {
    if (used == null || total == null) {
      return '—';
    }

    return `${formatBytes(used, 1)} / ${formatBytes(total, 1)}`;
  }
</script>
