<style>
  .pairing-code {
    font-size: 2.25rem;
    letter-spacing: 0.35rem;
  }

  .private-key-input {
    font-size: 0.8125rem;
  }

  .fingerprint {
    word-break: break-all;
  }

  /* The tab that is open is the dialog's subject, so it wears the primary colour rather than the
     emphasis colour Bootstrap's tabs default to. */
  .nav-tabs {
    --bs-nav-tabs-link-active-color: var(--bs-primary);
  }
</style>

<!--
  Add node (SM-24c + SM-40/41/42). Four ways onto a machine: the local daemon Pano runs itself,
  a command the admin pastes on the other machine, an SSH session Pano opens for them, and a
  Coolify deployment. The last two hand their credentials over once and never store them — the
  form clears them as soon as the request is away (§2.4.10, §2.7).
-->
<div
  aria-hidden="true"
  aria-labelledby="addNodeTitle"
  class="modal fade"
  id="addNode"
  role="dialog"
  tabindex="-1"
  bind:this={modalElement}>
  <div class="modal-dialog modal-dialog-centered modal-dialog-scrollable">
    <div class="modal-content">
      <div class="modal-header">
        <h5 class="modal-title" id="addNodeTitle">{$_('pages.servers.nodes.add-title')}</h5>
        <button
          class="btn-close"
          aria-label={$_('buttons.close')}
          data-bs-dismiss="modal"
          type="button"
          disabled={bootstrapRunning}>
        </button>
      </div>

      <div class="modal-body">
        <div class="mb-3">
          <ul class="nav nav-tabs">
            {#each TABS as entry (entry.id)}
              <li class="nav-item">
                <!-- A disabled button swallows pointer events, so the tooltip sits outside. While a node is being
                     set up the other tabs are closed without a tooltip. -->
                <span
                  class="d-inline-block"
                  use:tooltip={[
                    !bootstrapRunning && tabDisabledReason(entry)
                      ? $_(tabDisabledReason(entry))
                      : '',
                  ]}>
                  <button
                    type="button"
                    class="nav-link"
                    class:active={tab === entry.id}
                    disabled={!!tabDisabledReason(entry)}
                    onclick={() => selectTab(entry.id)}>
                    <i class="{entry.icon} me-1" aria-hidden="true"></i>
                    {$_(entry.label)}
                  </button>
                </span>
              </li>
            {/each}
          </ul>
        </div>

        {#if localNodeHosted && phase === Phases.FORM}
          <!-- Pano Host never runs a local node: its tab stays closed and this says where servers come from. -->
          <HostedLocalNodeNotice />
        {/if}

        {#if tab === 'manual'}
          {#if pairingUnavailable}
            <div class="alert alert-warning mb-0 d-flex align-items-start" role="alert">
              <i class="fa-solid fa-triangle-exclamation me-3 mt-1" aria-hidden="true"></i>
              <div>{$_('pages.servers.nodes.pairing-unavailable')}</div>
            </div>
          {:else}
            <div class="text-center py-2">
              {#if pairingLoading && !code}
                <span class="spinner-border" role="status" aria-hidden="true"></span>
              {:else}
                <div class="pairing-code font-monospace fw-semibold">{code || '——————'}</div>
                <div class="small text-body-secondary mt-1">
                  {$_('pages.servers.nodes.pairing-refresh', {
                    values: { seconds: secondsLeft },
                  })}
                </div>
              {/if}
            </div>

            <div class="btn-group btn-group-sm w-100 mt-3" role="group">
              {#each PLATFORMS as entry (entry.id)}
                <button
                  type="button"
                  class="btn btn-outline-primary"
                  class:active={platform === entry.id}
                  onclick={() => (platform = entry.id)}>
                  <i class="{entry.icon} me-1" aria-hidden="true"></i>
                  {$_(entry.label)}
                </button>
              {/each}
            </div>

            <div class="input-group mt-3">
              <input
                id="addNodeCommand"
                type="text"
                aria-label={$_('pages.servers.nodes.pairing-command')}
                class="form-control font-monospace"
                value={commandText}
                readonly />
              <button
                class="btn btn-outline-primary"
                type="button"
                onclick={copyCommand}
                aria-label={$_('components.modals.connect-server.copy')}
                use:tooltip={[
                  copied
                    ? $_('components.modals.connect-server.copied')
                    : $_('components.modals.connect-server.copy'),
                  { hideOnClick: false },
                ]}>
                <i class="fa-regular fa-clipboard" aria-hidden="true"></i>
              </button>
            </div>

            <!-- A backend from before the ready-made commands (§2.4.10): what is shown is the
                 panel's own guess, so the address in it is worth a look. -->
            {#if code && !installCommand && !installCommandWindows}
              <div class="alert alert-warning mt-3 mb-0 d-flex align-items-start" role="alert">
                <i class="fa-solid fa-triangle-exclamation me-3 mt-1" aria-hidden="true"></i>
                <div>{$_('components.modals.add-node.pano-url.unsupported')}</div>
              </div>
            {/if}

            {@render advancedPanoUrl('addNodeManualPanoUrl', 'mt-3')}
          {/if}
        {:else if phase === Phases.PROGRESS}
          <NodeBootstrapLog
            lines={bootstrapLines}
            status={bootstrapStatus}
            percent={bootstrapPercent}
            error={bootstrapError} />

          {#if bootstrapRefusal}
            <!-- Another system's words (§2.7): rendered as text, and never as a key. -->
            <div class="alert alert-danger d-flex align-items-start mt-3 mb-0" role="alert">
              <i class="fa-solid fa-circle-exclamation me-3 mt-1" aria-hidden="true"></i>
              <div class="min-w-0">
                <b>{$_(bootstrapRefusalLabel)}</b>
                <div class="text-break">{bootstrapRefusal}</div>
              </div>
            </div>
          {/if}
        {:else if phase === Phases.FINGERPRINT}
          <div class="alert alert-warning d-flex align-items-start" role="alert">
            <i class="fa-solid fa-triangle-exclamation me-3 mt-1" aria-hidden="true"></i>
            <div class="min-w-0">
              <b>{$_('components.modals.add-node.fingerprint-label')}</b>
              <div><code class="fingerprint">{bootstrapFingerprint}</code></div>
            </div>
          </div>

          <div class="d-flex flex-wrap gap-2">
            <button
              type="button"
              class="btn btn-primary"
              disabled={submitting}
              onclick={confirmFingerprint}>
              {#if submitting}
                <span class="spinner-border spinner-border-sm me-1" aria-hidden="true"></span>
              {/if}
              {$_('components.modals.add-node.fingerprint-confirm')}
            </button>
            <button
              type="button"
              class="btn btn-outline-secondary"
              disabled={submitting}
              onclick={backToForm}>
              {$_('buttons.cancel')}
            </button>
          </div>
        {:else if tab === 'local'}
          <!-- The local daemon is one click, not a form: Pano starts it next to itself. -->
        {:else if tab === 'ssh'}
          <form id="addNodeSshForm" class="row g-3" onsubmit={onSubmitSsh}>
            <div class="col-md-8">
              <input
                aria-label={$_('components.modals.add-node.host-label')}
                id="addNodeSshHost"
                type="text"
                class="form-control"
                autocomplete="off"
                spellcheck="false"
                placeholder="node.example.com"
                bind:value={sshHost} />
            </div>

            <div class="col-md-4">
              <input
                aria-label={$_('components.modals.add-node.port-label')}
                placeholder={$_('components.modals.add-node.port-label')}
                id="addNodeSshPort"
                type="number"
                class="form-control"
                min="1"
                max="65535"
                bind:value={sshPort} />
            </div>

            <div class="col-md-6">
              <input
                aria-label={$_('components.modals.add-node.username-label')}
                id="addNodeSshUsername"
                type="text"
                class="form-control"
                autocomplete="off"
                spellcheck="false"
                placeholder="root"
                bind:value={sshUsername} />
            </div>

            <div class="col-md-6">
              <input
                aria-label={$_('components.modals.add-node.name-label')}
                id="addNodeSshName"
                type="text"
                class="form-control"
                maxlength="64"
                placeholder={$_('components.modals.add-node.name-placeholder')}
                bind:value={sshName} />
            </div>

            <div class="col-12">
              <span class="form-label d-block text-capitalize">
                {$_('components.modals.add-node.auth-label')}
              </span>
              <div class="btn-group btn-group-sm w-100" role="group">
                {#each AUTH_TYPES as entry (entry.id)}
                  <button
                    type="button"
                    class="btn btn-outline-primary text-capitalize"
                    class:active={sshAuthType === entry.id}
                    onclick={() => (sshAuthType = entry.id)}>
                    {$_(entry.label)}
                  </button>
                {/each}
              </div>
            </div>

            {#if sshAuthType === 'password'}
              <div class="col-12">
                <input
                  aria-label={$_('components.modals.add-node.ssh-password-label')}
                  placeholder={$_('components.modals.add-node.ssh-password-label')}
                  id="addNodeSshPassword"
                  type="password"
                  class="form-control"
                  autocomplete="new-password"
                  bind:value={sshPassword} />
              </div>
            {:else}
              <div class="col-12">
                <textarea
                  aria-label={$_('components.modals.add-node.private-key-label')}
                  id="addNodeSshKey"
                  class="form-control font-monospace private-key-input"
                  rows="5"
                  spellcheck="false"
                  placeholder="-----BEGIN OPENSSH PRIVATE KEY-----"
                  bind:value={sshPrivateKey}></textarea>
                <div class="form-text">
                  {$_('components.modals.add-node.private-key-hint')}
                </div>
              </div>

              <div class="col-12">
                <input
                  aria-label={$_('components.modals.add-node.passphrase-label')}
                  placeholder={$_('components.modals.add-node.passphrase-label')}
                  id="addNodeSshPassphrase"
                  type="password"
                  class="form-control"
                  autocomplete="new-password"
                  bind:value={sshPassphrase} />
              </div>
            {/if}

            <div class="col-12">
              <div class="form-check form-switch">
                <input
                  class="form-check-input"
                  type="checkbox"
                  role="switch"
                  id="addNodeSshSudo"
                  bind:checked={sshSudo} />
                <label class="form-check-label" for="addNodeSshSudo">
                  {$_('components.modals.add-node.sudo-label')}
                </label>
                <div class="form-text">{$_('components.modals.add-node.sudo-hint')}</div>
              </div>
            </div>

            {@render advancedPanoUrl('addNodeSshPanoUrl', 'col-12')}

            {@render currentPasswordField('addNodeSshCurrentPassword')}
          </form>
        {:else if tab === 'coolify'}
          <form id="addNodeCoolifyForm" class="row g-3" onsubmit={onSubmitCoolify}>
            <div class="col-md-7">
              <input
                aria-label={$_('components.modals.add-node.coolify-url-label')}
                id="addNodeCoolifyUrl"
                type="url"
                class="form-control"
                autocomplete="off"
                spellcheck="false"
                placeholder="https://coolify.example.com"
                bind:value={coolifyUrl} />
            </div>

            <div class="col-md-5">
              <input
                aria-label={$_('components.modals.add-node.name-label')}
                id="addNodeCoolifyName"
                type="text"
                class="form-control"
                maxlength="64"
                placeholder={$_('components.modals.add-node.name-placeholder')}
                bind:value={coolifyName} />
            </div>

            <div class="col-12">
              <input
                aria-label={$_('components.modals.add-node.coolify-token-label')}
                placeholder={$_('components.modals.add-node.coolify-token-label')}
                id="addNodeCoolifyToken"
                type="password"
                class="form-control"
                autocomplete="new-password"
                bind:value={coolifyToken} />
            </div>

            <div class="col-md-6">
              <input
                aria-label={$_('components.modals.add-node.coolify-server-label')}
                placeholder={$_('components.modals.add-node.coolify-server-label')}
                id="addNodeCoolifyServer"
                type="text"
                class="form-control font-monospace"
                autocomplete="off"
                spellcheck="false"
                bind:value={coolifyServerUuid} />
            </div>

            <div class="col-md-6">
              <input
                aria-label={$_('components.modals.add-node.coolify-project-label')}
                placeholder={$_('components.modals.add-node.coolify-project-label')}
                id="addNodeCoolifyProject"
                type="text"
                class="form-control font-monospace"
                autocomplete="off"
                spellcheck="false"
                bind:value={coolifyProjectUuid} />
              <div class="form-text">
                {$_('components.modals.add-node.coolify-project-hint')}
              </div>
            </div>

            <div class="col-md-4">
              <input
                aria-label={$_('components.modals.add-node.coolify-environment-label')}
                placeholder={$_('components.modals.add-node.coolify-environment-label')}
                id="addNodeCoolifyEnvironment"
                type="text"
                class="form-control"
                autocomplete="off"
                spellcheck="false"
                bind:value={coolifyEnvironment} />
            </div>

            <div class="col-md-4">
              <input
                aria-label={$_('components.modals.add-node.coolify-volume-label')}
                placeholder={$_('components.modals.add-node.coolify-volume-label')}
                id="addNodeCoolifyVolume"
                type="text"
                class="form-control"
                autocomplete="off"
                spellcheck="false"
                bind:value={coolifyDataVolume} />
            </div>

            <div class="col-md-4">
              <input
                aria-label={$_('components.modals.add-node.coolify-ports-label')}
                id="addNodeCoolifyPorts"
                type="text"
                class="form-control font-monospace"
                class:is-invalid={coolifyPortRange.trim() !== '' && !coolifyPortRangeValid}
                autocomplete="off"
                spellcheck="false"
                placeholder="25565-25600"
                bind:value={coolifyPortRange} />
              <div class="invalid-feedback">
                {$_('components.modals.add-node.coolify-ports-invalid')}
              </div>
            </div>

            {@render advancedPanoUrl('addNodeCoolifyPanoUrl', 'col-12', true)}

            {@render currentPasswordField('addNodeCoolifyCurrentPassword')}
          </form>
        {/if}
      </div>
      {#if phase === Phases.FORM && tab === 'local'}
        <div class="modal-footer">
          <button
            type="button"
            class="btn btn-secondary w-100 text-capitalize"
            disabled={localSetupBusy || bootstrapRunning || !!tabDisabledReason(TABS[0])}
            onclick={setupLocalNode}>
            {#if localSetupBusy}
              <span class="spinner-border spinner-border-sm me-1" aria-hidden="true"></span>
            {/if}
            {$_('components.modals.add-node.local-submit')}
          </button>
        </div>
      {/if}
      {#if phase === Phases.FORM && (tab === 'ssh' || tab === 'coolify')}
        <div class="modal-footer">
          <button
            type="submit"
            class="btn btn-primary w-100"
            form={tab === 'ssh' ? 'addNodeSshForm' : 'addNodeCoolifyForm'}
            disabled={submitting || (tab === 'ssh' ? !sshValid : !coolifyValid)}>
            {#if submitting}
              <span class="spinner-border spinner-border-sm me-1" aria-hidden="true"></span>
            {/if}
            {$_('buttons.save')}
          </button>
        </div>
      {/if}
    </div>
  </div>
</div>

{#snippet currentPasswordField(id)}
  <div class="col-12">
    <div class="form-floating">
      <input
        {id}
        type="password"
        class="form-control form-control-lg"
        autocomplete="current-password"
        placeholder=" "
        bind:value={currentPassword} />
      <label for={id}>{$_('components.modals.add-node.current-password-label')}</label>
    </div>
  </div>
{/snippet}

<!--
  The address the node should use to reach Pano. Folded away because the website URL is right
  almost every time; the setups where it is not (NAT, an SSH tunnel, a lab network) are the ones
  where nothing else works at all.
-->
{#snippet advancedPanoUrl(id, wrapperClass, withCoolifyImage)}
  <div class={wrapperClass}>
    <button
      type="button"
      class="btn btn-link btn-sm p-0 text-decoration-none"
      aria-controls="{id}Panel"
      aria-expanded={advancedOpen}
      onclick={() => (advancedOpen = !advancedOpen)}>
      <i class="fa-solid fa-chevron-{advancedOpen ? 'down' : 'right'} me-1" aria-hidden="true"></i>
      {$_('components.modals.add-node.pano-url.advanced')}
    </button>

    {#if advancedOpen}
      <div class="mt-2" id="{id}Panel">
        <input
          aria-label={$_('components.modals.add-node.pano-url.label')}
          {id}
          type="url"
          class="form-control"
          class:is-invalid={!panoUrlValid}
          autocomplete="off"
          spellcheck="false"
          maxlength={PANO_URL_MAX_LENGTH}
          placeholder={panoUrl}
          bind:value={panoUrlOverride}
          onchange={onPanoUrlOverrideCommitted} />
        <div class="invalid-feedback">
          {$_('components.modals.add-node.pano-url.invalid')}
        </div>
        <div class="form-text">{$_('components.modals.add-node.pano-url.hint')}</div>

        {#if withCoolifyImage}
          <!-- Where the image comes from is the same kind of answer as where Pano is: right by
               default, and only wrong on a host that cannot reach the published registry. -->
          <div class="row g-3 mt-0">
            <div class="col-md-8">
              <input
                aria-label={$_('components.modals.add-node.coolify-image-label')}
                id="addNodeCoolifyImage"
                type="text"
                class="form-control font-monospace"
                class:is-invalid={!coolifyImageValid}
                autocomplete="off"
                spellcheck="false"
                maxlength={COOLIFY_IMAGE_MAX_LENGTH}
                placeholder="ghcr.io/panomc/pano-node"
                bind:value={coolifyImage} />
              <div class="invalid-feedback">
                {$_('components.modals.add-node.coolify-image-invalid')}
              </div>
            </div>

            <div class="col-md-4">
              <input
                aria-label={$_('components.modals.add-node.coolify-image-tag-label')}
                placeholder={$_('components.modals.add-node.coolify-image-tag-label')}
                id="addNodeCoolifyImageTag"
                type="text"
                class="form-control font-monospace"
                class:is-invalid={!coolifyImageTagValid}
                autocomplete="off"
                spellcheck="false"
                maxlength={COOLIFY_IMAGE_TAG_MAX_LENGTH}
                bind:value={coolifyImageTag} />
              <div class="invalid-feedback">
                {$_('components.modals.add-node.coolify-image-tag-invalid')}
              </div>
            </div>

            <div class="col-12">
              <div class="form-text mt-0">
                {$_('components.modals.add-node.coolify-image-hint')}
              </div>
            </div>
          </div>
        {/if}
      </div>
    {/if}
  </div>
{/snippet}

<script context="module">
  import { errorCode, errorDetails } from '$lib/apiError.util.js';
  /** @type {(() => void) | null} */
  let openModal = null;

  /** Open the add-node modal. */
  export function show() {
    openModal?.();
  }

  /**
   * `25565-25600` — the shape Coolify wants for `ports_exposes` (§2.4.10).
   *
   * @param {string} value
   * @returns {boolean}
   */
  export function isPortRangeValid(value) {
    const match = /^(\d{1,5})-(\d{1,5})$/.exec(String(value || '').trim());

    if (!match) {
      return false;
    }

    const from = Number(match[1]);
    const to = Number(match[2]);

    return from >= 1 && to <= 65535 && from <= to;
  }

  /** As long as a registry reference may be, the same as the backend's `MAX_IMAGE_LENGTH`. */
  export const COOLIFY_IMAGE_MAX_LENGTH = 255;

  /** Docker's own tag limit, which the backend's `IMAGE_TAG` carries too. */
  export const COOLIFY_IMAGE_TAG_MAX_LENGTH = 128;

  /**
   * Mirrors `PanelCoolifyBootstrapNodeAPI.IMAGE_NAME`: what a registry reference may contain,
   * such as `registry.example.com:5000/team/pano-node`. Lower case, because that is all a
   * repository name is allowed to be. An empty value is not a reference — the caller decides
   * whether that is fine.
   *
   * @param {string} value
   * @returns {boolean}
   */
  export function isCoolifyImageValid(value) {
    const trimmed = String(value || '').trim();

    return (
      trimmed !== '' &&
      trimmed.length <= COOLIFY_IMAGE_MAX_LENGTH &&
      /^[a-z0-9.:/_-]+$/.test(trimmed)
    );
  }

  /**
   * Mirrors `PanelCoolifyBootstrapNodeAPI.IMAGE_TAG`, which is case-sensitive unlike the name.
   *
   * @param {string} value
   * @returns {boolean}
   */
  export function isCoolifyImageTagValid(value) {
    return /^[A-Za-z0-9._-]{1,128}$/.test(String(value || '').trim());
  }

  /** Comfortably past the longest legal host plus a scheme, port and path — as the backend has it. */
  export const PANO_URL_MAX_LENGTH = 255;

  /**
   * Mirrors the backend's `PanoUrlOverride`: an http(s) URL with a real host, nothing longer than
   * a hostname can be. An empty value is not a URL — the caller decides whether that is fine.
   *
   * @param {string} value
   * @returns {boolean}
   */
  export function isPanoUrlValid(value) {
    const trimmed = String(value || '').trim();

    if (trimmed === '' || trimmed.length > PANO_URL_MAX_LENGTH) {
      return false;
    }

    let url;

    try {
      url = new URL(trimmed);
    } catch {
      return false;
    }

    return (url.protocol === 'http:' || url.protocol === 'https:') && url.hostname !== '';
  }
</script>

<script>
  import { getContext, onMount } from 'svelte';
  import { _ } from 'svelte-i18n';
  import copy from 'copy-to-clipboard';

  import { browser } from '$app/env';

  import ApiUtil from '$lib/api.util.js';
  import tooltip from '$lib/tooltip.util';
  import { hasPermission, Permissions } from '$lib/auth.util.js';
  import {
    cacheNode,
    fetchLocalNodeStatus,
    fetchNodeStatus,
    fetchNodes,
    getNodeDisplayName,
    isNodeOnline,
    requestLocalNodeSetup,
    setAddNodeOpener,
  } from '$lib/nodes.util.js';
  import {
    isEndpointUnavailable,
    serverActionErrorKey,
    showServerActionError,
  } from '$lib/servers.util.js';
  import {
    onNode,
    onNodePairingCode,
    onTaskProgress,
    subscribeNodePairingCode,
    subscribeNodes,
  } from '$lib/panelRealtime.js';

  import NodeBootstrapLog from '$lib/components/servers/NodeBootstrapLog.svelte';
  import HostedLocalNodeNotice from '$lib/components/servers/HostedLocalNodeNotice.svelte';
  import { showError, showSuccess } from '$lib/components/ToastContainer.svelte';

  const TABS = [
    {
      id: 'local',
      icon: 'fa-solid fa-house-laptop',
      label: 'pages.servers.nodes.tab-local',
      requiresManageNodes: true,
    },
    {
      id: 'manual',
      icon: 'fa-solid fa-terminal',
      label: 'pages.servers.nodes.tab-manual',
    },
    {
      id: 'ssh',
      icon: 'fa-solid fa-key',
      label: 'pages.servers.nodes.tab-ssh',
      requiresManageNodes: true,
    },
    {
      id: 'coolify',
      icon: 'fa-solid fa-cloud',
      label: 'pages.servers.nodes.tab-coolify',
      requiresManageNodes: true,
    },
  ];

  const PLATFORMS = [
    { id: 'linux', icon: 'fa-brands fa-linux', label: 'pages.servers.nodes.platform-linux' },
    { id: 'windows', icon: 'fa-brands fa-windows', label: 'pages.servers.nodes.platform-windows' },
  ];

  const AUTH_TYPES = [
    {
      id: 'password',
      label: 'components.modals.add-node.auth-password',
    },
    { id: 'key', label: 'components.modals.add-node.auth-key' },
  ];

  /** Where an SSH or Coolify bootstrap currently stands. */
  const Phases = Object.freeze({
    FORM: 'FORM',
    /** SSH only: Pano saw the host key for the first time and wants it confirmed. */
    FINGERPRINT: 'FINGERPRINT',
    PROGRESS: 'PROGRESS',
  });

  /** The pairing code rotates every 30 s (§2.4.3), so the countdown starts there. */
  const PAIRING_CODE_SECONDS = 30;

  /**
   * The code is pushed over the panel socket (`nodePairingCode`). Only when a push is this late —
   * after opening, after the shown code expired, or after the override changed — is it fetched
   * over HTTP once instead (socket down, or a Pano without the feed).
   */
  const PUSH_GRACE_MS = 4_000;

  /** The box is a live tail, not an archive — older lines are dropped. */
  const MAX_LOG_LINES = 500;

  /** How often the local tab asks the supervisor whether its daemon has paired yet. */
  const LOCAL_POLL_INTERVAL_MS = 2_000;

  /** A daemon that has not paired in this long is not going to: the log next to Pano says why. */
  const LOCAL_SETUP_TIMEOUT_MS = 90_000;

  const siteInfo = getContext('siteInfo');

  let modalElement = $state();
  let modalInstance;

  let tab = $state('manual');
  let localSetupBusy = $state(false);
  /** A local node is already paired: there is only one, so its tab stays closed. */
  let localNodeExists = $state(false);
  /** This Pano runs on Pano Host, where a local node is never run: its tab stays closed. */
  let localNodeHosted = $state(false);

  let code = $state('');
  let command = $state('');
  let installCommand = $state('');
  let installCommandWindows = $state('');
  let platform = $state('linux');
  /** @type {number|string} seconds, or '...' while the next code is on its way */
  let secondsLeft = $state(PAIRING_CODE_SECONDS);
  let pairingLoading = $state(false);
  let pairingUnavailable = $state(false);
  let copied = $state(false);

  let phase = $state(Phases.FORM);
  let submitting = $state(false);

  let sshHost = $state('');
  let sshPort = $state(22);
  let sshUsername = $state('root');
  let sshAuthType = $state('password');
  let sshPassword = $state('');
  let sshPrivateKey = $state('');
  let sshPassphrase = $state('');
  let sshSudo = $state(true);
  let sshName = $state('');

  let coolifyUrl = $state('');
  let coolifyToken = $state('');
  let coolifyServerUuid = $state('');
  let coolifyProjectUuid = $state('');
  let coolifyEnvironment = $state('production');
  let coolifyName = $state('');
  let coolifyDataVolume = $state('pano-node-data');
  let coolifyPortRange = $state('25565-25600');
  /**
   * Where the node image comes from, when it is not the one Pano publishes (§2.4.10). Empty is
   * the normal answer: the backend then deploys `ghcr.io/panomc/pano-node` at its own version.
   */
  let coolifyImage = $state('');
  let coolifyImageTag = $state('');

  /**
   * The address the node should use to reach Pano instead of the website URL (§2.4.10). Shared by
   * the three tabs on purpose: it is one machine's view of one Pano, whichever way it is set up.
   */
  let panoUrlOverride = $state('');
  let advancedOpen = $state(false);

  /** Required by every destructive/provisioning endpoint (§2.7). */
  let currentPassword = $state('');

  /** @type {string[]} the relayed install-script output, oldest first. */
  let bootstrapLines = $state([]);
  let bootstrapStatus = $state('PENDING');
  let bootstrapPercent = $state(0);
  let bootstrapError = $state('');
  /**
   * What the provider said when it refused the deployment — Coolify's own sentence, not an
   * error code. It is rendered as text, never looked up as a translation key.
   */
  let bootstrapRefusal = $state('');
  /** The label above [bootstrapRefusal]: which system is being quoted. */
  let bootstrapRefusalLabel = $state('components.modals.add-node.coolify-refused');
  let bootstrapFingerprint = $state('');
  /** Polls the local daemon's status while the local tab waits for it to pair (SM-31). */
  let localPollTimer = null;
  let localPollStartedAt = 0;
  /** `{ taskId, taskUuid }` of the running bootstrap, whichever the backend answered with. */
  let bootstrapTaskIds = [];
  /** Set once a frame matched by id, so unmatched frames stop being accepted. */
  let matchedTaskById = false;
  /** Node ids that already existed when the bootstrap started — the new one is the other one. */
  let knownNodeIds = new Set();

  let countdownTimer;
  /** When the shown code stops being valid, on this browser's clock. */
  let pairingExpiresAt = 0;
  /** When the HTTP fallback kicks in if nothing has been pushed by then. */
  let pairingFallbackAt = 0;
  let pairingFallbackInFlight = false;
  /** @type {{ release: () => void, update: (panoUrl: string|null) => void } | null} */
  let pairingSubscription = null;
  /** The override the subscription was last sent with. */
  let pairingPanoUrl = null;
  let copiedTimer;
  let releaseNodes = null;

  const canManageNodes = $derived(hasPermission(Permissions.MANAGE_NODES));
  const bootstrapRunning = $derived(
    phase === Phases.PROGRESS && bootstrapStatus !== 'FAILED' && bootstrapStatus !== 'DONE',
  );

  /** Where the panel itself reaches Pano — the default, and the placeholder for the override. */
  const panoUrl = $derived(
    String($siteInfo?.websiteUrl || '').trim() || (browser ? window.location.origin : ''),
  );

  const panoUrlTrimmed = $derived(panoUrlOverride.trim());

  /** Empty means "use the website URL", which is always valid. */
  const panoUrlValid = $derived(panoUrlTrimmed === '' || isPanoUrlValid(panoUrlTrimmed));

  /**
   * The install one-liner. `GET /api/v1/panel/nodes/pairing-code` returns a ready-made
   * `installCommand` / `installCommandWindows` (§2.4.10); the hand-built fallback keeps the tab
   * useful against a backend that only returns the code.
   */
  const commandText = $derived(
    (platform === 'windows' ? installCommandWindows : installCommand) ||
      command ||
      `pano-node --pano ${(panoUrlValid && panoUrlTrimmed) || panoUrl || '<pano-url>'} --code ${code || '<code>'}`,
  );

  const sshValid = $derived(
    sshHost.trim().length > 0 &&
      sshUsername.trim().length > 0 &&
      Number(sshPort) >= 1 &&
      Number(sshPort) <= 65535 &&
      sshName.trim().length > 0 &&
      currentPassword.length > 0 &&
      panoUrlValid &&
      (sshAuthType === 'password' ? sshPassword.length > 0 : sshPrivateKey.trim().length > 0),
  );

  const coolifyPortRangeValid = $derived(isPortRangeValid(coolifyPortRange));
  // Both image fields are optional, so an empty one is valid — and is simply not sent.
  const coolifyImageValid = $derived(
    coolifyImage.trim() === '' || isCoolifyImageValid(coolifyImage),
  );
  const coolifyImageTagValid = $derived(
    coolifyImageTag.trim() === '' || isCoolifyImageTagValid(coolifyImageTag),
  );

  const coolifyValid = $derived(
    coolifyUrl.trim().length > 0 &&
      coolifyToken.length > 0 &&
      coolifyServerUuid.trim().length > 0 &&
      coolifyEnvironment.trim().length > 0 &&
      coolifyName.trim().length > 0 &&
      coolifyDataVolume.trim().length > 0 &&
      coolifyPortRangeValid &&
      coolifyImageValid &&
      coolifyImageTagValid &&
      panoUrlValid &&
      currentPassword.length > 0,
  );

  /**
   * @param {{ id: string, requiresManageNodes?: boolean }} entry
   * @returns {string} the i18n key explaining why the tab is closed, or '' when it is open.
   */
  function tabDisabledReason(entry) {
    if (bootstrapRunning && entry.id !== tab) {
      return 'components.modals.add-node.busy';
    }

    if (entry.requiresManageNodes && !canManageNodes) {
      return 'components.modals.add-node.no-permission';
    }

    if (entry.id === 'local' && localNodeHosted) {
      return 'pages.servers.nodes.local-hosted';
    }

    if (entry.id === 'local' && localNodeExists) {
      return 'components.modals.add-node.local-exists';
    }

    return '';
  }

  /**
   * @param {string} next
   */
  function selectTab(next) {
    tab = next;
    phase = Phases.FORM;

    // The command shown on the manual tab depends on the override, which may have been typed on
    // another tab since it was last fetched.
    if (next === 'manual') {
      refreshPairingCode();
    }
  }

  /**
   * Sets up the local node on the progress screen, like the other tabs: the daemon is started
   * by the backend, and the modal then watches it pair instead of closing on a toast and
   * leaving the outcome to be found on the nodes page.
   */
  async function setupLocalNode() {
    if (localSetupBusy) {
      return;
    }

    localSetupBusy = true;

    await beginBootstrap();

    phase = Phases.PROGRESS;
    bootstrapStatus = 'RUNNING';
    bootstrapPercent = 10;
    pushBootstrapLine($_('components.modals.add-node.local-starting'));

    const result = await requestLocalNodeSetup();

    localSetupBusy = false;

    if (result.status === 'network') {
      backToForm();

      return;
    }

    if (result.status === 'unavailable') {
      failLocalSetup($_('pages.servers.nodes.local-setup-unavailable'));

      return;
    }

    if (result.status === 'error') {
      if (result.error === 'LOCAL_NODE_DISABLED_HOSTED') {
        localNodeHosted = true;
      }

      // The backend's own sentence when it has one; the translated code otherwise.
      failLocalSetup(result.message || $_(serverActionErrorKey(result.error)));

      return;
    }

    describeLocalStatus(result.local || {});

    if (result.local?.status === 'FAILED' || result.local?.givenUp) {
      failLocalSetup(result.local.error || $_('components.modals.add-node.local-failed-generic'));

      return;
    }

    bootstrapPercent = 60;
    pushBootstrapLine($_('components.modals.add-node.local-waiting'));

    localPollStartedAt = Date.now();
    localPollTimer = setInterval(() => void pollLocalNode(), LOCAL_POLL_INTERVAL_MS);
    void pollLocalNode();
  }

  /** @param {Record<string, any>} local the supervisor's status object */
  function describeLocalStatus(local) {
    if (local.javaMajor) {
      pushBootstrapLine(
        $_('components.modals.add-node.local-java', {
          values: { major: local.javaMajor, path: local.javaPath || '' },
        }),
      );
    }

    if (local.pid) {
      pushBootstrapLine(
        $_('components.modals.add-node.local-daemon-started', { values: { pid: local.pid } }),
      );
    }
  }

  async function pollLocalNode() {
    if (phase !== Phases.PROGRESS || bootstrapStatus === 'DONE' || bootstrapStatus === 'FAILED') {
      stopLocalPoll();

      return;
    }

    const status = await fetchLocalNodeStatus();

    // A transient miss is not a failure; the next tick asks again.
    if (status.status !== 'ok' || !status.local) {
      return;
    }

    const local = status.local;

    if (local.status === 'FAILED' || local.givenUp) {
      failLocalSetup(local.error || $_('components.modals.add-node.local-failed-generic'));

      return;
    }

    if (local.nodeId != null) {
      const node = await fetchNodeStatus(local.nodeId);

      if (node && isNodeOnline(node)) {
        finishLocalSetup(node);

        return;
      }
    }

    if (Date.now() - localPollStartedAt > LOCAL_SETUP_TIMEOUT_MS) {
      failLocalSetup(
        $_('components.modals.add-node.local-timeout', {
          values: { seconds: Math.round(LOCAL_SETUP_TIMEOUT_MS / 1000) },
        }),
      );
    }
  }

  /** @param {object} node */
  function finishLocalSetup(node) {
    stopLocalPoll();

    if (bootstrapStatus === 'DONE') {
      return;
    }

    knownNodeIds.add(Number(node.id));
    pushBootstrapLine($_('components.modals.add-node.local-connected'));
    bootstrapStatus = 'DONE';
    bootstrapPercent = 100;

    void showSuccess('components.modals.add-node.node-ready', {
      name: getNodeDisplayName(node),
    });

    hide();
  }

  /** @param {string} text the reason, rendered as text */
  function failLocalSetup(text) {
    stopLocalPoll();

    bootstrapRefusal = String(text || '').trim();
    bootstrapRefusalLabel = 'components.modals.add-node.local-failed';
    bootstrapError = '';
    bootstrapStatus = 'FAILED';
    phase = Phases.PROGRESS;
  }

  function stopLocalPoll() {
    if (localPollTimer) {
      clearInterval(localPollTimer);
      localPollTimer = null;
    }
  }

  /** @param {string} text */
  function pushBootstrapLine(text) {
    bootstrapLines = [...bootstrapLines, text].slice(-MAX_LOG_LINES);
  }

  async function loadPairingCode() {
    pairingLoading = true;

    // The commands are built by the backend, so the override has to travel with the request —
    // the code itself is the same code either way.
    const query =
      panoUrlTrimmed && panoUrlValid ? `?panoUrl=${encodeURIComponent(panoUrlTrimmed)}` : '';

    const body = await ApiUtil.get({
      path: `/panel/nodes/pairing-code${query}`,
      handler: (response) => response,
    });

    pairingLoading = false;

    // `undefined`/`null` is the network-error path; ApiUtil already raised the splash.
    if (body === undefined || body === null) {
      return;
    }

    if (isEndpointUnavailable(body)) {
      pairingUnavailable = true;

      return;
    }

    if (body.error) {
      await showServerActionError(body.error);

      return;
    }

    pairingUnavailable = false;
    code = String(body.code ?? body.pairingCode ?? '');
    command = String(body.command ?? '');
    installCommand = String(body.installCommand ?? '');
    installCommandWindows = String(body.installCommandWindows ?? '');
    setPairingExpiry(Date.now() + remainingSeconds(body) * 1000);
  }

  /** @param {number} expiresAt this browser's clock */
  function setPairingExpiry(expiresAt) {
    pairingExpiresAt = expiresAt;
    pairingFallbackAt = expiresAt + PUSH_GRACE_MS;
    tickCountdown();
  }

  /**
   * A pushed code (on subscribe, on every rotation, and when the override changes).
   *
   * @param {{ pairingCode: string, expiresAt: number, installCommand: string,
   *   installCommandWindows: string }} frame
   */
  function applyPushedPairingCode(frame) {
    pairingLoading = false;
    pairingUnavailable = false;
    code = frame.pairingCode;
    installCommand = frame.installCommand;
    installCommandWindows = frame.installCommandWindows;
    setPairingExpiry(frame.expiresAt);
  }

  /** The HTTP fallback: one request, only when nothing was pushed in time. */
  async function fetchPairingCodeFallback() {
    pairingFallbackInFlight = true;
    // A failed request is not retried every second: the next try is a whole period away.
    pairingFallbackAt = Date.now() + PAIRING_CODE_SECONDS * 1000;

    try {
      await loadPairingCode();
    } finally {
      pairingFallbackInFlight = false;
    }
  }

  /** The override the install commands should carry right now, or null for the website URL. */
  function currentPanoUrl() {
    return panoUrlTrimmed && panoUrlValid ? panoUrlTrimmed : null;
  }

  /**
   * The endpoint may hand back an absolute expiry, a duration, or the moment the code was
   * minted (as `platformAuth/refreshKey` does); all three end up as seconds.
   *
   * @param {Record<string, unknown>} body
   * @returns {number}
   */
  function remainingSeconds(body) {
    const expiresAt = Number(body.expiresAt);

    if (Number.isFinite(expiresAt) && expiresAt > 0) {
      return Math.max(0, Math.round((expiresAt - Date.now()) / 1000));
    }

    const expiresIn = Number(body.expiresIn);

    if (Number.isFinite(expiresIn) && expiresIn > 0) {
      return Math.round(expiresIn);
    }

    const started = Number(body.timeStarted);

    if (Number.isFinite(started) && started > 0) {
      return Math.max(0, PAIRING_CODE_SECONDS - Math.round((Date.now() - started) / 1000));
    }

    return PAIRING_CODE_SECONDS;
  }

  function tickCountdown() {
    const now = Date.now();
    const left = Math.ceil((pairingExpiresAt - now) / 1000);

    // At zero the next code is on its way over the panel socket; there is nothing to fetch.
    secondsLeft = left > 0 ? Math.min(left, PAIRING_CODE_SECONDS) : '...';

    if (now >= pairingFallbackAt && !pairingFallbackInFlight && !pairingUnavailable) {
      void fetchPairingCodeFallback();
    }
  }

  function startCountdown() {
    stopCountdown();

    countdownTimer = setInterval(tickCountdown, 1000);
  }

  /** The dialog opened: subscribe to the pushed code; the hub sends the current one at once. */
  function startPairingFeed() {
    stopPairingFeed();

    pairingLoading = true;
    pairingExpiresAt = 0;
    pairingFallbackAt = Date.now() + PUSH_GRACE_MS;
    pairingPanoUrl = currentPanoUrl();
    pairingSubscription = subscribeNodePairingCode(pairingPanoUrl);

    startCountdown();
  }

  function stopPairingFeed() {
    stopCountdown();
    pairingSubscription?.release();
    pairingSubscription = null;
  }

  function stopCountdown() {
    if (countdownTimer) {
      clearInterval(countdownTimer);
      countdownTimer = null;
    }
  }

  /** A changed override means the install command on screen is stale, so it is fetched again. */
  function onPanoUrlOverrideCommitted() {
    if (tab === 'manual') {
      refreshPairingCode();
    }
  }

  function refreshPairingCode() {
    if (pairingUnavailable || !panoUrlValid) {
      return;
    }

    const panoUrl = currentPanoUrl();

    if (!pairingSubscription) {
      void loadPairingCode();

      return;
    }

    if (panoUrl === pairingPanoUrl) {
      return;
    }

    // The hub answers a new override with a frame of its own; the fallback covers it if not.
    pairingPanoUrl = panoUrl;
    pairingSubscription.update(panoUrl);
    pairingFallbackAt = Math.min(pairingFallbackAt, Date.now() + PUSH_GRACE_MS);
  }

  function copyCommand() {
    copy(commandText);
    copied = true;

    if (copiedTimer) {
      clearTimeout(copiedTimer);
    }

    copiedTimer = setTimeout(() => {
      copied = false;
    }, 1500);
  }

  /**
   * @param {SubmitEvent} event
   */
  function onSubmitSsh(event) {
    event.preventDefault();

    void startSshBootstrap();
  }

  /**
   * @param {SubmitEvent} event
   */
  function onSubmitCoolify(event) {
    event.preventDefault();

    void startCoolifyBootstrap();
  }

  /**
   * `POST /api/v1/panel/nodes/ssh-bootstrap` (§2.4.10). Pano opens the session, reads the host key
   * and answers `{ taskId, fingerprint }` — nothing is installed until the fingerprint is
   * confirmed, which is the whole point of the extra round-trip.
   */
  async function startSshBootstrap() {
    if (submitting || !sshValid) {
      return;
    }

    submitting = true;

    await beginBootstrap();

    const body = await postBootstrap('/panel/nodes/ssh-bootstrap', {
      host: sshHost.trim(),
      port: Number(sshPort) || 22,
      username: sshUsername.trim(),
      auth:
        sshAuthType === 'password'
          ? { type: 'password', password: sshPassword }
          : {
              type: 'key',
              privateKey: sshPrivateKey,
              ...(sshPassphrase ? { passphrase: sshPassphrase } : {}),
            },
      sudo: !!sshSudo,
      name: sshName.trim(),
      ...(panoUrlTrimmed ? { panoUrl: panoUrlTrimmed } : {}),
      currentPassword,
    });

    // The credentials did their job; the form must not keep them around (§2.7).
    clearSecrets();

    if (!body) {
      return;
    }

    rememberTaskIds(body);

    const fingerprint = String(body.fingerprint ?? '');

    if (fingerprint) {
      bootstrapFingerprint = fingerprint;
      phase = Phases.FINGERPRINT;

      return;
    }

    // A backend that trusts a known host key skips the confirmation and starts right away.
    phase = Phases.PROGRESS;
  }

  /** `POST /api/v1/panel/nodes/ssh-bootstrap/:taskId/confirm` — "yes, that is my server". */
  async function confirmFingerprint() {
    const taskId = bootstrapTaskIds[0];

    if (submitting || !taskId) {
      return;
    }

    submitting = true;

    const body = await ApiUtil.post({
      path: `/panel/nodes/ssh-bootstrap/${encodeURIComponent(taskId)}/confirm`,
      handler: (response) => response,
    });

    submitting = false;

    if (!body) {
      return;
    }

    if (isEndpointUnavailable(body)) {
      await showError('components.modals.add-node.unavailable');

      return;
    }

    if (body.error) {
      await showServerActionError(body.error);

      return;
    }

    phase = Phases.PROGRESS;
  }

  /** `POST /api/v1/panel/nodes/coolify-bootstrap` (§2.4.10) — no confirmation step. */
  async function startCoolifyBootstrap() {
    if (submitting || !coolifyValid) {
      return;
    }

    submitting = true;

    await beginBootstrap();

    const body = await postBootstrap('/panel/nodes/coolify-bootstrap', {
      coolifyUrl: coolifyUrl.trim().replace(/\/+$/, ''),
      apiToken: coolifyToken,
      serverUuid: coolifyServerUuid.trim(),
      ...(coolifyProjectUuid.trim() ? { projectUuid: coolifyProjectUuid.trim() } : {}),
      environmentName: coolifyEnvironment.trim(),
      name: coolifyName.trim(),
      dataVolume: coolifyDataVolume.trim(),
      portRange: coolifyPortRange.trim(),
      ...(coolifyImage.trim() ? { image: coolifyImage.trim() } : {}),
      ...(coolifyImageTag.trim() ? { imageTag: coolifyImageTag.trim() } : {}),
      ...(panoUrlTrimmed ? { panoUrl: panoUrlTrimmed } : {}),
      currentPassword,
    });

    clearSecrets();

    if (!body) {
      return;
    }

    rememberTaskIds(body);
    phase = Phases.PROGRESS;
  }

  /** Resets the progress state and makes sure the node feed is open before anything starts. */
  async function beginBootstrap() {
    bootstrapLines = [];
    bootstrapStatus = 'PENDING';
    bootstrapPercent = 0;
    bootstrapError = '';
    bootstrapRefusal = '';
    bootstrapFingerprint = '';
    bootstrapTaskIds = [];
    matchedTaskById = false;

    releaseNodes = releaseNodes || subscribeNodes();

    // Whatever arrives on the `node` feed that is not in here is the machine being provisioned.
    const result = await fetchNodes();

    knownNodeIds = new Set(result.nodes.map((node) => Number(node.id)));
  }

  /**
   * @param {string} path
   * @param {Record<string, unknown>} body
   * @returns {Promise<Record<string, any> | null>} null when the caller should stop.
   */
  async function postBootstrap(path, body) {
    const response = await ApiUtil.post({ path, body, handler: (result) => result });

    submitting = false;

    // `undefined` is the network-error path; ApiUtil already raised the offline splash.
    if (!response) {
      return null;
    }

    if (isEndpointUnavailable(response)) {
      await showError('components.modals.add-node.unavailable');

      return null;
    }

    // §2.4.10 — Coolify refused, and repeated why. That sentence is the whole value of the
    // answer (a rejected port range, a project that does not exist), so it belongs on the
    // progress screen next to the form that produced it, not in a splash that would only say
    // the error code back. The task id comes along so its frames keep arriving.
    if (response.error?.code === 'COOLIFY_BOOTSTRAP_FAILED') {
      rememberTaskIds(errorDetails(response));

      bootstrapRefusal = String(response.error.message || '').trim();
      bootstrapRefusalLabel = 'components.modals.add-node.coolify-refused';
      // Without a message there is nothing to read, so the log's own failure line stays.
      bootstrapError = bootstrapRefusal ? '' : errorCode(response);
      bootstrapStatus = 'FAILED';
      phase = Phases.PROGRESS;

      return null;
    }

    if (response.error) {
      await showServerActionError(response.error);

      return null;
    }

    return response;
  }

  /**
   * @param {Record<string, any>} body
   */
  function rememberTaskIds(body) {
    bootstrapTaskIds = [body.taskId, body.taskUuid, body.id]
      .filter((value) => value != null && value !== '')
      .map((value) => String(value));
  }

  function clearSecrets() {
    sshPassword = '';
    sshPrivateKey = '';
    sshPassphrase = '';
    coolifyToken = '';
    currentPassword = '';
  }

  function backToForm() {
    stopLocalPoll();
    phase = Phases.FORM;
    bootstrapLines = [];
    bootstrapStatus = 'PENDING';
    bootstrapPercent = 0;
    bootstrapError = '';
    bootstrapRefusal = '';
    bootstrapFingerprint = '';
    bootstrapTaskIds = [];
    matchedTaskById = false;
  }

  /**
   * Whether a `taskProgress` frame belongs to the bootstrap this modal started. Ids are matched
   * first; a frame that matches none is still taken while no frame ever has, because a backend
   * may identify the task by something the create response did not return — and an empty log is
   * worse than one extra line.
   *
   * @param {{ kind: string, taskId: string }} frame
   * @returns {boolean}
   */
  function isOurBootstrapFrame(frame) {
    if (frame.kind !== 'NODE_BOOTSTRAP') {
      return false;
    }

    if (bootstrapTaskIds.includes(String(frame.taskId))) {
      matchedTaskById = true;

      return true;
    }

    return !matchedTaskById;
  }

  /**
   * @param {(() => void) | undefined} [next]
   */
  function hide(next) {
    if (next && modalElement) {
      modalElement.addEventListener('hidden.bs.modal', next, { once: true });
    }

    modalInstance?.hide();
  }

  function resetAll() {
    tab = 'manual';
    phase = Phases.FORM;
    platform = 'linux';
    submitting = false;
    backToForm();
    clearSecrets();
    sshHost = '';
    sshPort = 22;
    sshUsername = 'root';
    sshAuthType = 'password';
    sshSudo = true;
    sshName = '';
    coolifyUrl = '';
    coolifyServerUuid = '';
    coolifyProjectUuid = '';
    coolifyEnvironment = 'production';
    coolifyName = '';
    coolifyDataVolume = 'pano-node-data';
    coolifyPortRange = '25565-25600';
    coolifyImage = '';
    coolifyImageTag = '';
    panoUrlOverride = '';
    advancedOpen = false;
  }

  onMount(() => {
    modalInstance = window.bootstrap?.Modal
      ? window.bootstrap.Modal.getOrCreateInstance(modalElement, {
          backdrop: 'static',
          keyboard: false,
        })
      : null;

    openModal = async () => {
      resetAll();

      // The local tab opens first while there is no local node yet; with one it is closed and the
      // manual tab opens instead. Asked before showing, so the dialog does not jump between tabs.
      const status = canManageNodes ? await fetchLocalNodeStatus() : null;

      localNodeExists = status?.status === 'ok' && status.local?.nodeId != null;
      localNodeHosted = status?.status === 'ok' && status.local?.hosted === true;
      tab = canManageNodes && !localNodeExists && !localNodeHosted ? 'local' : 'manual';

      modalInstance?.show();
    };

    const unregister = setAddNodeOpener(show);

    const onShown = () => {
      startPairingFeed();
    };

    const onHidden = () => {
      stopPairingFeed();
      stopLocalPoll();
      releaseNodes?.();
      releaseNodes = null;
    };

    modalElement?.addEventListener('shown.bs.modal', onShown);
    modalElement?.addEventListener('hidden.bs.modal', onHidden);

    const offTaskProgress = onTaskProgress((frame) => {
      if (phase !== Phases.PROGRESS || !isOurBootstrapFrame(frame)) {
        return;
      }

      if (frame.message) {
        bootstrapLines = [...bootstrapLines, frame.message].slice(-MAX_LOG_LINES);
      }

      bootstrapPercent = frame.percent;
      bootstrapStatus = frame.status || 'RUNNING';

      if (frame.status === 'FAILED') {
        bootstrapError = frame.error || 'UNKNOWN';
      }
    });

    const offPairingCode = onNodePairingCode((frame) => {
      if (!pairingSubscription) {
        return;
      }

      applyPushedPairingCode(frame);
    });

    const offNode = onNode(({ node }) => {
      const cached = cacheNode(node);

      if (phase !== Phases.PROGRESS || !cached || knownNodeIds.has(Number(cached.id))) {
        return;
      }

      // The daemon paired itself: the bootstrap is over, whatever the last frame said.
      knownNodeIds.add(Number(cached.id));
      bootstrapStatus = 'DONE';
      bootstrapPercent = 100;

      void showSuccess('components.modals.add-node.node-ready', {
        name: getNodeDisplayName(cached),
      });

      hide();
    });

    return () => {
      unregister();
      offTaskProgress();
      offNode();
      offPairingCode();
      stopPairingFeed();
      stopLocalPoll();

      if (copiedTimer) {
        clearTimeout(copiedTimer);
      }

      modalElement?.removeEventListener('shown.bs.modal', onShown);
      modalElement?.removeEventListener('hidden.bs.modal', onHidden);
      releaseNodes?.();
      releaseNodes = null;
      openModal = null;
      modalInstance = null;
    };
  });
</script>
