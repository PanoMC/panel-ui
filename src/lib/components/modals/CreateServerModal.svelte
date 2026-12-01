<style>
  /* Bootstrap's floating label pins a field to a single row's height, so the arguments box has
     to be told that it may grow with its rows. */
  .form-floating > textarea.form-control {
    height: auto;
  }

  .choice-icon {
    width: 2.25rem;
    height: 2.25rem;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: var(--bs-border-radius);
    flex-shrink: 0;
  }

  .review-key {
    width: 40%;
  }

  .modpack-results {
    max-height: 18rem;
    overflow-y: auto;
  }
</style>

<!--
  Create-server wizard (SM-24b + SM-28/SM-37): Source → Node → Software-or-import → Settings →
  Review. The third step is what the chosen source needs — the software catalogue for a fresh
  install, a node path, an uploaded archive or a Modrinth pack for an import (§2.4.8). An import
  never asks for software or version: the node detects them and Pano fills the row in from the
  `IMPORT_RESULT` it reports back.
-->
<div
  aria-hidden="true"
  aria-labelledby="createServerTitle"
  class="modal fade"
  id="createServer"
  role="dialog"
  tabindex="-1"
  bind:this={modalElement}>
  <div class="modal-dialog modal-lg modal-dialog-centered modal-dialog-scrollable">
    <div class="modal-content">
      <div class="modal-header">
        <h5 class="modal-title" id="createServerTitle">
          {$_('components.modals.create-server.title')}
        </h5>
        <button
          class="btn-close"
          aria-label={$_('buttons.close')}
          data-bs-dismiss="modal"
          type="button"
          disabled={submitting}>
        </button>
      </div>

      <div class="modal-body">
        <div
          class="progress mb-3"
          style="height: 4px;"
          role="progressbar"
          aria-label={$_('components.modals.create-server.title')}
          aria-valuenow={step + 1}
          aria-valuemin="1"
          aria-valuemax={STEP_COUNT}>
          <div class="progress-bar" style="width: {((step + 1) / STEP_COUNT) * 100}%;"></div>
        </div>

        <p class="mb-3 text-body-secondary">
          {$_('components.modals.create-server.step-of', {
            values: { current: step + 1, total: STEP_COUNT, name: $_(stepLabel) },
          })}
        </p>

        {#if step === STEP_SOURCE}
          <div class="list-group">
            {#each SOURCES as option (option.id)}
              {#if option.enabled}
                <button
                  type="button"
                  class="list-group-item list-group-item-action text-start"
                  class:active={source === option.id}
                  aria-pressed={source === option.id}
                  onclick={() => (source = option.id)}>
                  <span class="fw-semibold d-block">{$_(option.title)}</span>
                  <span class="text-body-secondary">{$_(option.description)}</span>
                </button>
              {:else}
                <!-- A disabled button swallows pointer events, so the tooltip needs a real
                     element to sit on: the row stays in the list, it just is not a button. -->
                <div
                  class="list-group-item opacity-50"
                  aria-disabled="true"
                  use:tooltip={[
                    $_('components.modals.create-server.coming-later'),
                    { placement: 'top' },
                  ]}>
                  <span class="fw-semibold d-block">{$_(option.title)}</span>
                  <span class="text-body-secondary">{$_(option.description)}</span>
                </div>
              {/if}
            {/each}
          </div>
        {:else if step === STEP_NODE}
          {#if nodesHosted && !nodesLoading}
            <!-- Pano Host never runs a local node: servers are added from the Pano Host account. -->
            <HostedLocalNodeNotice />
          {/if}
          {#if nodesLoading}
            <div class="text-center py-4">
              <span class="spinner-border" role="status" aria-hidden="true"></span>
            </div>
          {:else if usableNodes.length === 0}
            <NoContent
              icon="fa-solid fa-circle-nodes fa-3x"
              text={nodesUnavailable
                ? $_('components.modals.create-server.nodes-unavailable')
                : $_('components.modals.create-server.node-empty-description')}>
              <div class="d-flex flex-wrap justify-content-center gap-2 pb-3">
                <button
                  type="button"
                  class="btn btn-primary btn-sm text-capitalize"
                  onclick={addNode}>
                  <i class="fa-solid fa-plus me-1" aria-hidden="true"></i>
                  {$_('components.modals.create-server.add-node')}
                </button>
              </div>
            </NoContent>
          {:else}
            <div class="list-group">
              {#each usableNodes as node (node.id)}
                <button
                  type="button"
                  class="list-group-item list-group-item-action text-start"
                  class:active={Number(nodeId) === Number(node.id)}
                  aria-pressed={Number(nodeId) === Number(node.id)}
                  onclick={() => selectNode(node)}>
                  <span class="d-flex flex-wrap align-items-center gap-2">
                    <span class="fw-semibold text-break">{getNodeDisplayName(node)}</span>
                    <span class="badge text-bg-secondary">{node.kind || NodeKinds.REMOTE}</span>
                    <span class="badge text-bg-success">{$_(nodeStatusLabel(node))}</span>
                  </span>
                  <span class="text-body-secondary d-block">{nodeSummary(node)}</span>
                </button>
              {/each}
            </div>

            <button
              type="button"
              class="btn btn-link text-primary text-decoration-none btn-sm text-capitalize px-0 mt-2"
              onclick={addNode}>
              <i class="fa-solid fa-plus me-1" aria-hidden="true"></i>
              {$_('components.modals.create-server.add-node')}
            </button>
          {/if}
        {:else if step === STEP_SOFTWARE}
          {#if isFolderSource(source)}
            <div>
              <input
                id="createServerFolder"
                type="text"
                class="form-control font-monospace"
                class:is-invalid={folderPath.trim() !== '' && !folderPathValid}
                placeholder={$_('components.modals.create-server.folder-label')}
                aria-label={$_('components.modals.create-server.folder-label')}
                bind:value={folderPath} />
              <div class="invalid-feedback">
                {$_('components.modals.create-server.import.folder-invalid')}
              </div>
            </div>
            <div class="form-text">{$_('components.modals.create-server.folder-hint')}</div>
            {#if source === Sources.IN_PLACE}
              <div class="alert alert-warning mt-3 mb-0 d-flex align-items-start" role="alert">
                <i class="fa-solid fa-triangle-exclamation me-3 mt-1" aria-hidden="true"></i>
                <div>{$_('components.modals.create-server.in-place-stop-note')}</div>
              </div>
            {:else}
              <div class="alert alert-info mt-3 mb-0 d-flex align-items-start" role="alert">
                <i class="fa-solid fa-circle-info me-3 mt-1" aria-hidden="true"></i>
                <div>{$_('components.modals.create-server.import.folder-copy-note')}</div>
              </div>
            {/if}
          {:else if source === Sources.UPLOAD}
            {#if uploadFile}
              <div class="alert alert-success d-flex align-items-center gap-3 mb-0" role="alert">
                <i class="fa-solid fa-file-zipper fa-2x" aria-hidden="true"></i>
                <div class="min-w-0 flex-grow-1">
                  <b class="text-break">{uploadFilename}</b>
                  <div>
                    {formatBytes(uploadSize, uploadSize < 1024 ? 0 : 1)}
                    &middot; <span class="font-monospace">{uploadFormat}</span>
                    &middot; {$_('components.modals.create-server.import.upload-on-create')}
                  </div>
                </div>
                <button
                  type="button"
                  class="btn alert-btn"
                  disabled={submitting}
                  onclick={clearUpload}>
                  {$_('buttons.change')}
                </button>
              </div>
            {:else if uploadDetecting}
              <div class="text-center py-4">
                <span class="spinner-border" role="status" aria-hidden="true"></span>
              </div>
            {:else}
              <DragAndDropZone
                id="createServerUpload"
                accept={[...ARCHIVE_ACCEPT]}
                style="min-height: 9rem;"
                icon="fa-solid fa-file-zipper fa-2x"
                title={$_('components.modals.create-server.import.upload-drop')}
                subtitle={$_('components.modals.create-server.import.upload-hint')}
                on:drop={(event) => void selectArchive(event.detail)}
                on:error={onUploadRejected} />
            {/if}
          {:else if source === Sources.MODPACK}
            <!-- The wizard's only field on this screen, so it is the default size rather than
                 the small search box the pages use in a card header. -->
            <SearchInput
              placeholderKey="components.modals.create-server.import.modpack-search-placeholder"
              ariaLabelKey="components.modals.create-server.import.modpack-search-placeholder"
              small={false}
              searching={modpackSearching}
              initialValue={modpackQuery}
              onchange={(value) => searchModpacks(value)} />

            {#if modpackSearching}
              <div class="text-center py-4">
                <span class="spinner-border" role="status" aria-hidden="true"></span>
              </div>
            {:else if modpackError}
              <div class="alert alert-warning mt-3 mb-0 d-flex align-items-start" role="alert">
                <i class="fa-solid fa-triangle-exclamation me-3 mt-1" aria-hidden="true"></i>
                <div>{$_(modpackError)}</div>
              </div>
            {:else if modpackResults.length > 0}
              <!-- Nothing under the search box until there is something to show: no empty-state
                   card, no icon, no line of text. -->
              <div class="modpack-results mt-3">
                <div class="list-group">
                  {#each modpackResults as item (item.key)}
                    <button
                      type="button"
                      class="list-group-item list-group-item-action text-start"
                      class:active={modpackProject?.key === item.key}
                      aria-pressed={modpackProject?.key === item.key}
                      onclick={() => selectModpack(item)}>
                      <span class="d-flex align-items-center gap-2">
                        {#if item.iconUrl}
                          <img
                            src={sanitizeImageSrc(item.iconUrl, '')}
                            alt=""
                            width="32"
                            height="32"
                            class="rounded flex-shrink-0" />
                        {:else}
                          <span class="choice-icon bg-body-secondary">
                            <i class="fa-solid fa-cubes" aria-hidden="true"></i>
                          </span>
                        {/if}
                        <span class="min-w-0">
                          <span class="fw-semibold d-block text-break">{item.name}</span>
                          <span class="text-body-secondary d-block text-break">
                            {item.summary || item.author}
                          </span>
                        </span>
                      </span>
                    </button>
                  {/each}
                </div>
              </div>
            {/if}

            {#if modpackProject}
              <div class="mt-3">
                <div class="form-floating">
                  <select
                    id="createServerModpackVersion"
                    class="form-select"
                    bind:value={modpackVersionId}>
                    {#each modpackVersions as option (option.id)}
                      <option value={option.id}>{option.label}</option>
                    {/each}
                  </select>
                  <label for="createServerModpackVersion">
                    {$_('components.modals.create-server.import.modpack-version-label')}
                  </label>
                </div>
                {#if modpackVersionsLoading}
                  <div class="text-center py-2">
                    <span class="spinner-border spinner-border-sm" role="status" aria-hidden="true"
                    ></span>
                  </div>
                {:else if modpackVersions.length === 0}
                  <div class="alert alert-warning mb-0 d-flex align-items-start" role="alert">
                    <i class="fa-solid fa-triangle-exclamation me-3 mt-1" aria-hidden="true"></i>
                    <div>{$_('components.modals.create-server.import.modpack-no-versions')}</div>
                  </div>
                {/if}
              </div>
            {/if}
          {:else if softwareLoading}
            <div class="text-center py-4">
              <span class="spinner-border" role="status" aria-hidden="true"></span>
            </div>
          {:else if softwareList.length === 0}
            <NoContent
              icon="fa-solid fa-box-open fa-3x"
              text={softwareUnavailable
                ? $_('components.modals.create-server.software-unavailable')
                : $_('components.modals.create-server.software-empty')} />
          {:else}
            <div class="list-group">
              {#each softwareList as item (item.id)}
                {@const noteBadge = softwareNoteBadge(item)}
                <button
                  type="button"
                  class="list-group-item list-group-item-action text-start"
                  class:active={softwareId === item.id}
                  aria-pressed={softwareId === item.id}
                  onclick={() => selectSoftware(item)}>
                  <span class="d-flex flex-wrap align-items-center gap-2">
                    <SoftwareLogo id={item.id} />
                    <span class="fw-semibold">{item.name || item.id}</span>
                    {#if item.recommended}
                      <span class="badge text-bg-primary">
                        {$_('components.modals.create-server.software-recommended')}
                      </span>
                    {/if}
                    {#if noteBadge}
                      <!-- Why this software is special: compiled on the node, straight off a
                           CI, or end of life. A note the badge cannot say in two words is in
                           its tooltip. -->
                      <span
                        class="badge {noteBadge.className}"
                        use:tooltip={[
                          noteBadge.hint ? $_(noteBadge.hint) : '',
                          { placement: 'top' },
                        ]}>
                        {$_(noteBadge.label)}
                      </span>
                    {/if}
                  </span>
                  <span class="text-body-secondary d-block">
                    {$_('components.modals.create-server.software-versions', {
                      values: { count: versionsOf(item).length },
                    })}
                  </span>
                </button>
              {/each}
            </div>

            {#if selectedSoftware}
              <div class="mt-3">
                <div class="form-floating">
                  <select id="createServerVersion" class="form-select" bind:value={version}>
                    {#each versionsOf(selectedSoftware) as option (option)}
                      {@const versionLabel = softwareVersionLabelKey(selectedSoftware, option)}
                      <option value={option}>{versionLabel ? $_(versionLabel) : option}</option>
                    {/each}
                  </select>
                  <label for="createServerVersion">
                    {$_('components.modals.create-server.version-label')}
                  </label>
                </div>
              </div>

              {#if BUILD_TOOLS_SOFTWARE.includes(String(selectedSoftware.id).toUpperCase())}
                <div class="alert alert-warning mt-3 mb-0 d-flex align-items-start" role="alert">
                  <i class="fa-solid fa-triangle-exclamation me-3 mt-1" aria-hidden="true"></i>
                  <div>{$_('components.modals.create-server.spigot-hint')}</div>
                </div>
              {/if}
            {/if}
          {/if}
        {:else if step === STEP_SETTINGS}
          <!-- §2.4.8: an import has no software step — the node reads the jar, the loader and
               the port out of what it just took over, and the review table below is where Pano
               says so (IMPORT_RESULT). -->
          <div class="row g-3">
            <div class="col-12">
              <input
                id="createServerName"
                type="text"
                class="form-control"
                maxlength="64"
                placeholder={$_('components.modals.create-server.name-label')}
                aria-label={$_('components.modals.create-server.name-label')}
                bind:value={name} />
            </div>

            <div class="col-md-6">
              <div class="form-floating">
                <input
                  id="createServerMemory"
                  type="number"
                  class="form-control"
                  min="512"
                  step="512"
                  placeholder=" "
                  bind:value={memoryMb}
                  oninput={() => (memoryEdited = true)} />
                <label for="createServerMemory">
                  {$_('pages.servers.create.memory-label')} (MB)
                </label>
              </div>
              <div class="btn-group btn-group-sm mt-2" role="group">
                {#each MEMORY_PRESETS as preset (preset)}
                  <button
                    type="button"
                    class="btn btn-outline-primary"
                    class:active={Number(memoryMb) === preset}
                    onclick={() => {
                      memoryMb = preset;
                      memoryEdited = true;
                    }}>
                    {preset / 1024} GB
                  </button>
                {/each}
              </div>
            </div>

            <div class="col-md-6">
              <div class="form-floating">
                <input
                  id="createServerPort"
                  type="number"
                  class="form-control"
                  min="1"
                  max="65535"
                  placeholder=" "
                  oninput={() => (portEdited = true)}
                  bind:value={port} />
                <label for="createServerPort">{$_('pages.servers.create.port-label')}</label>
              </div>
              {#if portOwner}
                <div class="form-text text-warning">
                  {$_('pages.servers.create.port-in-use', {
                    values: { port: String(port), name: getServerDisplayName(portOwner) },
                  })}
                </div>
              {/if}
            </div>

            <div class="col-md-6">
              <div class="form-floating">
                <select id="createServerJava" class="form-select" bind:value={javaMajor}>
                  <option value="">{javaAutoLabel(automaticJava)}</option>
                  {#each javaChoices.installed as major (major)}
                    <option value={String(major)}>Java {major}</option>
                  {/each}
                  {#each javaChoices.downloadable as entry (entry.major)}
                    <option value={String(entry.major)}>{javaDownloadLabel(entry)}</option>
                  {/each}
                </select>
                <label for="createServerJava">{$_('pages.servers.create.java-label')}</label>
              </div>
              {#if javaDownloadNote}
                <div class="form-text">
                  <i class="fa-solid fa-download me-1" aria-hidden="true"></i>
                  {javaDownloadNote}
                </div>
              {/if}
            </div>

            <div class="col-12">
              <textarea
                id="createServerJvmArgs"
                class="form-control font-monospace"
                rows="3"
                spellcheck="false"
                placeholder={$_('pages.servers.create.jvm-args-label')}
                aria-label={$_('pages.servers.create.jvm-args-label')}
                bind:value={jvmArgs}></textarea>
              <button
                type="button"
                class="btn btn-outline-secondary btn-sm mt-2"
                onclick={useAikar}>
                <i class="fa-solid fa-wand-magic-sparkles me-1" aria-hidden="true"></i>
                {$_('pages.servers.create.aikar-preset')}
              </button>
            </div>

            <div class="col-md-6">
              <div class="form-check form-switch">
                <input
                  class="form-check-input"
                  type="checkbox"
                  role="switch"
                  id="createServerAutoStart"
                  bind:checked={autoStart} />
                <label class="form-check-label" for="createServerAutoStart">
                  {$_('pages.servers.create.auto-start-label')}
                </label>
              </div>
            </div>

            <div class="col-md-6">
              <div class="form-check form-switch">
                <input
                  class="form-check-input"
                  type="checkbox"
                  role="switch"
                  id="createServerCrashRestart"
                  bind:checked={crashRestart} />
                <label class="form-check-label" for="createServerCrashRestart">
                  {$_('pages.servers.create.crash-restart-label')}
                </label>
              </div>
            </div>

            {#if whitelistApplies}
              <div class="col-md-6">
                <div class="form-check form-switch">
                  <input
                    class="form-check-input"
                    type="checkbox"
                    role="switch"
                    id="createServerWhitelist"
                    bind:checked={whitelist} />
                  <label class="form-check-label" for="createServerWhitelist">
                    {$_('pages.servers.create.whitelist-label')}
                  </label>
                </div>
              </div>
            {/if}

            <div class="col-md-6">
              <div class="form-check form-switch">
                <input
                  class="form-check-input"
                  type="checkbox"
                  role="switch"
                  id="createServerAutoUpdateCheck"
                  bind:checked={autoUpdateCheck} />
                <label class="form-check-label" for="createServerAutoUpdateCheck">
                  {$_('pages.servers.create.auto-update-check-label')}
                </label>
                <div class="form-text">
                  {$_('pages.servers.create.auto-update-check-hint')}
                </div>
              </div>
            </div>

            <div class="col-12">
              <div class="form-check">
                <input
                  class="form-check-input"
                  type="checkbox"
                  id="createServerEula"
                  bind:checked={acceptEula} />
                <label class="form-check-label" for="createServerEula">
                  {$_('components.modals.create-server.eula-label')}
                  <a href={EULA_URL} target="_blank" rel="noreferrer noopener">
                    {$_('components.modals.create-server.eula-link')}
                    <i class="fa-solid fa-arrow-up-right-from-square ms-1 small" aria-hidden="true"
                    ></i>
                  </a>
                </label>
              </div>
            </div>
          </div>
        {:else}
          <table class="table table-sm mb-0">
            <tbody>
              {#each reviewRows as row (row.label)}
                <tr>
                  <th scope="row" class="review-key fw-normal text-body-secondary">
                    {$_(row.label)}
                  </th>
                  <td class="text-break">{row.value}</td>
                </tr>
              {/each}
            </tbody>
          </table>

          {#if uploadStats}
            <div class="mt-3">
              <UploadProgress
                stats={uploadStats}
                name={uploadFilename}
                phase={uploadStats.sent && EXTRACT_AFTER_UPLOAD.includes(uploadFormat)
                  ? $_('components.modals.create-server.import.phase-extract')
                  : $_('components.modals.create-server.import.phase-upload-extract')}
                oncancel={cancelUpload}
                cancelDisabled={!uploadHandle} />
            </div>
          {/if}

          {#if uploadError}
            <div class="alert alert-danger mt-3 mb-0 d-flex align-items-start" role="alert">
              <i class="fa-solid fa-circle-exclamation me-3 mt-1" aria-hidden="true"></i>
              <div>
                <div>{$_(uploadError.key, { values: uploadError.values })}</div>
                {#if uploadErrorRemoved}
                  <div class="mt-1">
                    {$_('components.modals.create-server.import.upload-failed-removed')}
                  </div>
                {/if}
              </div>
            </div>
          {/if}
        {/if}
      </div>

      <!-- Cancel is gone (the × and Escape still leave): the two buttons are the wizard's
           back and forward, so they split the footer in half. -->
      <div class="modal-footer">
        <div class="row g-2 w-100">
          <div class="col-6">
            <button
              type="button"
              class="btn btn-link w-100 text-decoration-none"
              disabled={step === STEP_SOURCE || submitting}
              onclick={back}>
              {$_('buttons.back')}
            </button>
          </div>

          <div class="col-6">
            {#if step === STEP_REVIEW}
              <button
                type="button"
                class="btn btn-primary w-100"
                disabled={!canContinue || submitting}
                onclick={submit}>
                {#if submitting}
                  <span class="spinner-border spinner-border-sm me-1" aria-hidden="true"></span>
                {/if}
                {$_('components.modals.create-server.create-button')}
              </button>
            {:else}
              <button
                type="button"
                class="btn btn-primary w-100"
                disabled={!canContinue}
                onclick={next}>
                {$_('buttons.next')}
              </button>
            {/if}
          </div>
        </div>
      </div>
    </div>
  </div>
</div>

<script context="module">
  /** Sources the wizard can create a server from (§2.4.8). */
  export const Sources = Object.freeze({
    FRESH: 'FRESH',
    EXISTING_FOLDER: 'EXISTING_FOLDER',
    /** The same folder, run where it is by the Pano Agent (the node) — nothing is copied. */
    IN_PLACE: 'IN_PLACE',
    UPLOAD: 'UPLOAD',
    MODPACK: 'MODPACK',
  });

  /**
   * An absolute path the node can resolve. POSIX paths start at the root; Windows nodes take a
   * drive letter or a UNC share. Everything else is a relative path, which the node would
   * resolve against its own working directory — never what the admin meant.
   *
   * @param {string} value
   * @returns {boolean}
   */
  export function isAbsoluteNodePath(value) {
    const path = String(value || '').trim();

    if (path.length < 2) {
      return false;
    }

    return path.startsWith('/') || /^[A-Za-z]:[\\/]/.test(path) || path.startsWith('\\\\');
  }

  /** Proxies: no `server.properties`, so no whitelist switch to offer. */
  const PROXY_SOFTWARE = ['VELOCITY', 'BUNGEECORD', 'WATERFALL'];

  /** The suggested memory: a proxy holds no world and does well with 1 GB, a game server gets 2 GB. */
  const DEFAULT_MEMORY_MB = 2048;
  const PROXY_MEMORY_MB = 1024;

  /** Software ids Pano can only build through BuildTools, so Paper is promoted instead (§2.3). */
  const BUILD_TOOLS_SOFTWARE = ['SPIGOT', 'CRAFTBUKKIT', 'BUKKIT'];

  const EULA_URL = 'https://aka.ms/MinecraftEULA';

  /** Sources that start from a folder already on the node's machine. */
  export function isFolderSource(source) {
    return source === Sources.EXISTING_FOLDER || source === Sources.IN_PLACE;
  }

  /** @type {((options?: { nodeId?: number | string | null, source?: string }) => void) | null} */
  let openModal = null;

  /**
   * Open the wizard. Registered with the chooser by the mounted instance.
   *
   * @param {{ nodeId?: number | string | null, source?: string }} [options] `nodeId` preselects
   *   that node (the node page's "Create server"); the admin can still pick another one on the
   *   node step. `source` preselects where the server comes from and skips straight to the node
   *   step — the chooser's "Link with the Pano Agent" opens it on `IN_PLACE`.
   */
  export function show(options = {}) {
    openModal?.(options);
  }
</script>

<script>
  import { onMount, untrack } from 'svelte';
  import { _ } from 'svelte-i18n';

  import { base } from '@panomc/sdk/core/js/basePath.js';
  import { goto } from '$app/navigation';

  import ApiUtil from '$lib/api.util.js';
  import tooltip from '$lib/tooltip.util';
  import {
    cacheNode,
    fetchNodes,
    getNodeDisplayName,
    fetchNodeJava,
    fetchSoftwareJavaRequirement,
    isNodeUsable,
    javaChoicesFor,
    javaDownloadSize,
    resolveAutomaticJava,
    NodeKinds,
    nodeStatusLabel,
    openAddNodeModal,
    requestLocalNodeSetup,
  } from '$lib/nodes.util.js';
  import {
    aikarFlags,
    DEFAULT_GAME_PORT,
    fetchServersList,
    firstFreeGamePort,
    gamePortOwner,
    getServerDisplayName,
    isEndpointUnavailable,
    jvmArgsToList,
    showServerActionError,
    softwareNoteBadge,
    softwareVersionLabelKey,
  } from '$lib/servers.util.js';
  import { onNode, onNodeRemoved, onTaskProgress, subscribeNodes } from '$lib/panelRealtime.js';
  import { sanitizeImageSrc } from '$lib/security.util.js';
  import { formatBytes } from '$lib/string.util.js';
  import { errorCode } from '$lib/apiError.util.js';
  import { newUploadId, sendUpload, UPLOAD_CANCELLED } from '$lib/upload.util.js';
  import {
    ARCHIVE_ACCEPT,
    checkTransferSpace,
    describeUploadFailure,
    detectArchiveFormat,
    EXTRACT_AFTER_UPLOAD,
    stripArchiveExtension,
    taskErrorCode,
    uploadErrorMessage,
  } from '$lib/transfers.util.js';

  import DragAndDropZone from '$lib/components/DragAndDropZone.svelte';
  import NoContent from '$lib/components/NoContent.svelte';
  import HostedLocalNodeNotice from '$lib/components/servers/HostedLocalNodeNotice.svelte';
  import UploadProgress from '$lib/components/UploadProgress.svelte';
  import SearchInput from '$lib/components/SearchInput.svelte';
  import SoftwareLogo from '$lib/components/servers/SoftwareLogo.svelte';
  import { showError, showSuccess } from '$lib/components/ToastContainer.svelte';
  import { setCreateServerOpener } from './AddServerModal.svelte';

  const STEP_SOURCE = 0;
  const STEP_NODE = 1;
  const STEP_SOFTWARE = 2;
  const STEP_SETTINGS = 3;
  const STEP_REVIEW = 4;
  const STEP_COUNT = 5;

  const MEMORY_PRESETS = [1024, 2048, 4096, 8192];

  const SOURCES = [
    {
      id: Sources.FRESH,
      title: 'components.modals.create-server.source-fresh-title',
      description: 'components.modals.create-server.source-fresh-description',
      enabled: true,
    },
    {
      id: Sources.EXISTING_FOLDER,
      title: 'components.modals.create-server.source-folder-title',
      description: 'components.modals.create-server.source-folder-description',
      enabled: true,
    },
    {
      id: Sources.IN_PLACE,
      title: 'components.modals.create-server.source-in-place-title',
      description: 'components.modals.create-server.source-in-place-description',
      enabled: true,
    },
    {
      id: Sources.UPLOAD,
      title: 'components.modals.create-server.source-upload-title',
      description: 'components.modals.create-server.source-upload-description',
      enabled: true,
    },
    {
      id: Sources.MODPACK,
      title: 'components.modals.create-server.source-modpack-title',
      description: 'components.modals.create-server.source-modpack-description',
      enabled: true,
    },
  ];

  /** Modpacks only come from Modrinth for now — `.mrpack` is the format the node understands. */
  const MODPACK_SOURCE = 'modrinth';

  /** The label of each source, reused by the review table. */
  const SOURCE_TITLES = Object.freeze({
    [Sources.FRESH]: 'components.modals.create-server.source-fresh-title',
    [Sources.EXISTING_FOLDER]: 'components.modals.create-server.source-folder-title',
    [Sources.IN_PLACE]: 'components.modals.create-server.source-in-place-title',
    [Sources.UPLOAD]: 'components.modals.create-server.source-upload-title',
    [Sources.MODPACK]: 'components.modals.create-server.source-modpack-title',
  });

  /** What the third step is called, which depends on what the server is coming from. */
  const SOURCE_STEP_LABELS = Object.freeze({
    [Sources.EXISTING_FOLDER]: 'components.modals.create-server.step-folder',
    [Sources.IN_PLACE]: 'components.modals.create-server.step-folder',
    [Sources.UPLOAD]: 'components.modals.create-server.import.step-upload',
    [Sources.MODPACK]: 'components.modals.create-server.import.step-modpack',
    [Sources.FRESH]: 'components.modals.create-server.step-software',
  });

  let modalElement = $state();
  let modalInstance;

  let step = $state(STEP_SOURCE);
  let source = $state(Sources.FRESH);
  let submitting = $state(false);

  let nodes = $state([]);
  let nodesLoading = $state(false);
  let nodesUnavailable = $state(false);
  /** This Pano runs on Pano Host: no local node, servers come from the Pano Host account. */
  let nodesHosted = $state(false);
  let nodeId = $state(null);
  let localSetupBusy = $state(false);

  let softwareList = $state([]);
  let softwareLoading = $state(false);
  let softwareUnavailable = $state(false);
  let softwareId = $state('');
  let version = $state('');

  let folderPath = $state('');

  /** UPLOAD — the archive is only picked on its step; it goes up after Create (§2.4.8). */
  /** @type {File | null} */
  let uploadFile = $state.raw(null);
  let uploadFilename = $state('');
  let uploadSize = $state(0);
  /** `zip`, `tar.gz`, … from the first bytes of the file. */
  let uploadFormat = $state('');
  let uploadDetecting = $state(false);
  /** @type {import('$lib/upload.util.js').UploadStats | null} */
  let uploadStats = $state(null);
  /** @type {{ abort: () => void } | null} */
  let uploadHandle = $state.raw(null);
  /** @type {import('$lib/transfers.util.js').UploadMessage | null} */
  let uploadError = $state(null);
  /** The server was created and removed again because its upload failed. */
  let uploadErrorRemoved = $state(false);

  /** MODPACK — the Modrinth project and the pack version the node will resolve. */
  let modpackQuery = $state('');
  let modpackResults = $state([]);
  let modpackSearching = $state(false);
  let modpackError = $state('');
  let modpackProject = $state(null);
  let modpackVersions = $state([]);
  let modpackVersionsLoading = $state(false);
  let modpackVersionId = $state('');
  let modpackSearchSeq = 0;
  let modpackVersionsSeq = 0;

  let name = $state('');
  let memoryMb = $state(DEFAULT_MEMORY_MB);
  /** Chosen by hand: picking another software no longer changes it. */
  let memoryEdited = $state(false);
  let port = $state(DEFAULT_GAME_PORT);
  /** Whether the admin typed a port; one Pano suggested follows the node, a typed one stays. */
  let portEdited = $state(false);
  /** L1 — the servers that already exist, for the ports their nodes have in use. */
  let existingServers = $state([]);
  let javaMajor = $state('');
  let jvmArgs = $state('');
  let autoStart = $state(true);
  let crashRestart = $state(true);
  /** SM-69 (§2.4.34): the daily plugin update sweep, on by default like on the settings page. */
  let autoUpdateCheck = $state(true);
  // Off by default: Minecraft 26 turns the whitelist on in a fresh server.properties, and a new
  // server nobody can join is not what anybody means by "create".
  let whitelist = $state(false);
  let acceptEula = $state(false);

  /** @type {(() => void) | null} */
  let releaseNodes = null;

  /** The other server on the chosen node that already listens on the typed port, if any. */
  const portOwner = $derived(gamePortOwner(existingServers, nodeId, port));

  // L1 — the suggested port is the first one free on the chosen node, not a 25565 that is taken.
  $effect(() => {
    const suggestion = firstFreeGamePort(existingServers, nodeId);

    if (!untrack(() => portEdited)) {
      port = suggestion;
    }
  });

  const usableNodes = $derived(nodes.filter((node) => isNodeUsable(node)));
  const selectedNode = $derived(
    usableNodes.find((node) => Number(node.id) === Number(nodeId)) ?? null,
  );
  /**
   * SM-63 — the selected node's Java catalogue (installed + downloadable majors), or null while
   * it loads or when the node / backend cannot answer: the select then offers what the node row
   * reported, exactly as before.
   *
   * @type {import('$lib/nodes.util.js').JavaCatalog | null}
   */
  let javaCatalog = $state(null);
  /** What the chosen software version needs (`java: { minimum, maximum }`), null when unknown. */
  let javaRequirement = $state(null);
  let javaCatalogSeq = 0;
  let javaRequirementSeq = 0;

  const javaChoices = $derived(javaChoicesFor(selectedNode, javaCatalog));
  /** An import's version is only known once the node has looked, so it has no automatic pick. */
  const automaticJava = $derived(
    source === Sources.FRESH ? resolveAutomaticJava(javaRequirement, javaChoices) : null,
  );
  const pinnedDownload = $derived(
    javaChoices.downloadable.find((entry) => String(entry.major) === javaMajor) ?? null,
  );
  /** The sentence under the select (and in the review) when a Java will be downloaded first. */
  const javaDownloadNote = $derived(
    pinnedDownload
      ? $_('pages.servers.create.java-download-note', {
          values: { major: pinnedDownload.major, size: javaSizeText(pinnedDownload.size) },
        })
      : javaMajor === '' && automaticJava?.download
        ? $_('pages.servers.create.java-download-note', {
            values: { major: automaticJava.major, size: javaSizeText(automaticJava.size) },
          })
        : '',
  );

  /** A primitive, so a node frame that only refreshes metrics does not re-read the catalogue. */
  const selectedNodeId = $derived(selectedNode?.id ?? null);

  // The catalogue belongs to one node; switching nodes starts over.
  $effect(() => {
    const id = selectedNodeId;
    const seq = ++javaCatalogSeq;

    javaCatalog = null;

    if (id == null) {
      return;
    }

    void fetchNodeJava(id).then((result) => {
      if (seq === javaCatalogSeq && result.status === 'ok') {
        javaCatalog = result.catalog ?? null;
      }
    });
  });

  $effect(() => {
    const id = source === Sources.FRESH ? softwareId : '';
    const name = source === Sources.FRESH ? version : '';
    const seq = ++javaRequirementSeq;

    javaRequirement = null;

    if (!id || !name) {
      return;
    }

    void fetchSoftwareJavaRequirement(id, name).then((requirement) => {
      if (seq === javaRequirementSeq) {
        javaRequirement = requirement;
      }
    });
  });

  // A pinned major the new node neither has nor can download is not a choice any more.
  $effect(() => {
    const major = Number(javaMajor);

    if (
      javaMajor !== '' &&
      !javaChoices.installed.includes(major) &&
      !javaChoices.downloadable.some((entry) => entry.major === major)
    ) {
      javaMajor = '';
    }
  });
  const selectedSoftware = $derived(softwareList.find((item) => item.id === softwareId) ?? null);

  /**
   * Whether the whitelist switch means anything: only for a server Pano builds (from scratch or
   * from a modpack) -- an imported one keeps its own server.properties -- and never for a proxy,
   * which has no whitelist of this kind.
   */
  const whitelistApplies = $derived(
    source === Sources.MODPACK ||
      (source === Sources.FRESH &&
        !PROXY_SOFTWARE.includes(String(softwareId || '').toUpperCase())),
  );

  const folderPathValid = $derived(isAbsoluteNodePath(folderPath));
  const selectedModpackVersion = $derived(
    modpackVersions.find((entry) => entry.id === modpackVersionId) ?? null,
  );

  const stepLabel = $derived(
    [
      'components.modals.create-server.step-source',
      'components.modals.create-server.step-node',
      SOURCE_STEP_LABELS[source] || 'components.modals.create-server.step-software',
      'components.modals.create-server.step-settings',
      'components.modals.create-server.step-review',
    ][step],
  );

  const canContinue = $derived(isStepValid(step));

  const reviewRows = $derived([
    {
      label: 'components.modals.create-server.review-source',
      value: $_(SOURCE_TITLES[source] || 'components.modals.create-server.source-fresh-title'),
    },
    {
      label: 'components.modals.create-server.review-node',
      value: selectedNode ? getNodeDisplayName(selectedNode) : '—',
    },
    ...sourceReviewRows(),
    { label: 'components.modals.create-server.review-name', value: name.trim() },
    { label: 'components.modals.create-server.review-memory', value: `${memoryMb} MB` },
    { label: 'components.modals.create-server.review-port', value: String(port) },
    {
      label: 'components.modals.create-server.review-java',
      value: [javaMajor ? `Java ${javaMajor}` : javaAutoLabel(automaticJava), javaDownloadNote]
        .filter(Boolean)
        .join(' — '),
    },
    {
      label: 'components.modals.create-server.review-jvm-args',
      value: jvmArgs.trim() || $_('components.modals.create-server.review-none'),
    },
    {
      label: 'components.modals.create-server.review-auto-start',
      value: $_(autoStart ? 'buttons.yes' : 'buttons.no'),
    },
    {
      label: 'components.modals.create-server.review-crash-restart',
      value: $_(crashRestart ? 'buttons.yes' : 'buttons.no'),
    },
    {
      label: 'components.modals.create-server.review-auto-update-check',
      value: $_(autoUpdateCheck ? 'buttons.yes' : 'buttons.no'),
    },
    ...(whitelistApplies
      ? [
          {
            label: 'components.modals.create-server.review-whitelist',
            value: $_(whitelist ? 'buttons.yes' : 'buttons.no'),
          },
        ]
      : []),
  ]);

  /**
   * @param {number|null|undefined} size
   * @returns {string}
   */
  function javaSizeText(size) {
    return javaDownloadSize(size) || $_('pages.servers.create.java-size-unknown');
  }

  /**
   * "Automatic (Java 21)" once the version's requirement is known, plain "Automatic" before.
   *
   * @param {{ major: number } | null} automatic
   * @returns {string}
   */
  function javaAutoLabel(automatic) {
    return automatic
      ? $_('pages.servers.create.java-auto-resolved', { values: { major: automatic.major } })
      : $_('pages.servers.create.java-auto');
  }

  /**
   * @param {{ major: number, size: number|null }} entry
   * @returns {string}
   */
  function javaDownloadLabel(entry) {
    const size = javaDownloadSize(entry.size);

    return size
      ? $_('pages.servers.create.java-will-download', {
          values: { major: entry.major, size },
        })
      : $_('pages.servers.create.java-will-download-unsized', {
          values: { major: entry.major },
        });
  }

  /**
   * The rows the review table shows for the chosen source: an import reviews where it is coming
   * from and says the software will be detected, a fresh install reviews what it will install.
   *
   * @returns {Array<{ label: string, value: string }>}
   */
  function sourceReviewRows() {
    if (isFolderSource(source)) {
      return [{ label: 'components.modals.create-server.review-folder', value: folderPath.trim() }];
    }

    if (source === Sources.UPLOAD) {
      return [
        {
          label: 'components.modals.create-server.import.review-archive',
          value: uploadFilename || '—',
        },
        {
          label: 'components.modals.create-server.review-software',
          value: $_('components.modals.create-server.import.will-be-detected'),
        },
      ];
    }

    if (source === Sources.MODPACK) {
      return [
        {
          label: 'components.modals.create-server.import.review-modpack',
          value: modpackProject?.name || '—',
        },
        {
          label: 'components.modals.create-server.import.modpack-version-label',
          value: selectedModpackVersion?.label || '—',
        },
      ];
    }

    return [
      {
        label: 'components.modals.create-server.review-software',
        value: `${selectedSoftware?.name || softwareId} ${version}`.trim(),
      },
    ];
  }

  /**
   * @param {number} index
   * @returns {boolean}
   */
  function isStepValid(index) {
    if (index === STEP_SOURCE) {
      return !!SOURCE_TITLES[source];
    }

    if (index === STEP_NODE) {
      return !!selectedNode;
    }

    if (index === STEP_SOFTWARE) {
      if (isFolderSource(source)) {
        return folderPathValid;
      }

      if (source === Sources.UPLOAD) {
        return !!uploadFile && !!uploadFormat;
      }

      if (source === Sources.MODPACK) {
        return !!modpackProject && !!modpackVersionId;
      }

      return !!softwareId && !!version;
    }

    const memory = Number(memoryMb);
    const gamePort = Number(port);

    return (
      name.trim().length >= 2 &&
      Number.isFinite(memory) &&
      memory >= 512 &&
      Number.isFinite(gamePort) &&
      gamePort >= 1 &&
      gamePort <= 65535 &&
      acceptEula
    );
  }

  /**
   * @param {object} node
   * @returns {string}
   */
  function nodeSummary(node) {
    const resources = node?.resources || {};
    const parts = [
      [resources.os, resources.arch].filter(Boolean).join('/'),
      node.runtime,
      node.version,
    ].filter(Boolean);

    return parts.join(' · ');
  }

  /**
   * @param {object} item
   * @returns {string[]}
   */
  function versionsOf(item) {
    return Array.isArray(item?.versions) ? item.versions.map((entry) => String(entry)) : [];
  }

  /**
   * @param {object} node
   */
  function selectNode(node) {
    nodeId = node.id;
  }

  /**
   * @param {object} item
   */
  function selectSoftware(item) {
    softwareId = item.id;

    if (!memoryEdited) {
      memoryMb = PROXY_SOFTWARE.includes(String(item.id || '').toUpperCase())
        ? PROXY_MEMORY_MB
        : DEFAULT_MEMORY_MB;
    }

    // Prefer the backend's recommended (newest stable) version over the raw list head, which may be a snapshot.
    version = item.recommendedVersion || versionsOf(item)[0] || '';
  }

  function useAikar() {
    jvmArgs = aikarFlags(memoryMb);
  }

  /** Drops the picked archive so another one can be picked. */
  function clearUpload() {
    uploadFile = null;
    uploadFilename = '';
    uploadSize = 0;
    uploadFormat = '';
    uploadDetecting = false;
    uploadStats = null;
    uploadHandle = null;
    uploadError = null;
    uploadErrorRemoved = false;
  }

  /** The drop zone refused the file by its name, before it was read. */
  function onUploadRejected() {
    void showError('components.modals.create-server.import.upload-wrong-type');
  }

  /**
   * Keeps the picked archive and tells its format from the first bytes. Nothing is uploaded yet:
   * that happens after Create, into the server the create call made (§2.4.8).
   *
   * @param {File} file
   */
  async function selectArchive(file) {
    if (!file || submitting) {
      return;
    }

    clearUpload();
    uploadDetecting = true;

    const format = await detectArchiveFormat(file).catch(() => '');

    uploadDetecting = false;

    if (!format) {
      await showError('components.modals.create-server.import.upload-unknown-format', {
        name: file.name,
      });

      return;
    }

    uploadFile = file;
    uploadFilename = file.name;
    uploadSize = file.size;
    uploadFormat = format;
  }

  function cancelUpload() {
    uploadHandle?.abort();
  }

  /**
   * Sends the picked archive to the server the create call just made, over the ticket it answered
   * with. The node unpacks it as it arrives.
   *
   * @param {any} created the answer of `POST /panel/servers/create`.
   * @returns {Promise<boolean>} whether it went through.
   */
  async function uploadCreatedArchive(created) {
    const ticket = String(created?.uploadTicket ?? '');
    const file = uploadFile;

    if (!ticket || !file) {
      uploadError = { key: 'components.modals.create-server.import.upload-unavailable' };

      return false;
    }

    const uploadId = newUploadId();
    const taskIds = [created.taskId, created.taskUuid]
      .filter((id) => id != null && id !== '')
      .map(String);
    /** The `error` of the import task when it failed while the upload ran. */
    let taskError = '';

    const offTask = onTaskProgress((frame) => {
      if (frame?.status === 'FAILED' && taskIds.includes(String(frame.taskId))) {
        taskError = String(frame.error || '');
      }
    });

    const form = new FormData();

    form.append('file', file, file.name);

    const handle = sendUpload({
      path: `/panel/transfers/upload?ticket=${encodeURIComponent(ticket)}&uploadId=${encodeURIComponent(uploadId)}`,
      body: form,
      size: file.size,
      onprogress: (stats) => (uploadStats = stats),
    });

    uploadHandle = handle;

    const result = await handle.promise;

    uploadHandle = null;

    if (!result?.error) {
      offTask();

      return true;
    }

    let message = await describeUploadFailure(result, uploadId);

    // The import task's error names the cause when the request itself could not (the node
    // refused the archive while it was arriving).
    if (errorCode(result) !== UPLOAD_CANCELLED && message.key.endsWith('.interrupted')) {
      await new Promise((resolve) => setTimeout(resolve, 500));

      const taskCode = taskErrorCode(taskError);

      if (taskCode) {
        message = uploadErrorMessage(taskCode);
      }
    }

    offTask();
    uploadStats = null;
    uploadError = message;
    uploadErrorRemoved = true;

    return false;
  }

  function clearModpack() {
    modpackProject = null;
    modpackVersions = [];
    modpackVersionsLoading = false;
    modpackVersionId = '';
  }

  /**
   * `GET /api/v1/panel/addons/search?source=modrinth&type=modpack` — the same catalogue the plugin
   * browser uses, asked for packs instead of plugins. A build without the endpoint answers with
   * the proxy's HTML, which becomes an explanatory line rather than an exception.
   *
   * @param {string} value
   */
  async function searchModpacks(value) {
    modpackQuery = String(value || '');

    const term = modpackQuery.trim();
    const sequence = ++modpackSearchSeq;

    clearModpack();
    modpackError = '';

    if (!term) {
      modpackResults = [];
      modpackSearching = false;

      return;
    }

    modpackSearching = true;

    const params = new URLSearchParams({
      source: MODPACK_SOURCE,
      q: term,
      type: 'modpack',
      limit: '20',
    });

    const body = await ApiUtil.get({
      path: `/panel/addons/search?${params.toString()}`,
      handler: (/** @type {object} */ response) => response,
    });

    if (sequence !== modpackSearchSeq) {
      return;
    }

    modpackSearching = false;

    if (!body) {
      modpackError = 'components.modals.create-server.import.modpack-search-failed';

      return;
    }

    if (isEndpointUnavailable(body)) {
      modpackResults = [];
      modpackError = 'components.modals.create-server.import.modpack-unavailable';

      return;
    }

    if (body.error) {
      modpackResults = [];
      modpackError = 'components.modals.create-server.import.modpack-search-failed';

      return;
    }

    modpackResults = (Array.isArray(body.results) ? body.results : []).map(
      (/** @type {object} */ result) => {
        const projectId = String(result?.projectId ?? result?.slug ?? '');

        return {
          key: `${MODPACK_SOURCE}:${projectId}`,
          projectId,
          name: String(result?.name ?? projectId),
          author: result?.author == null ? '' : String(result.author),
          summary: result?.summary == null ? '' : String(result.summary),
          iconUrl: result?.iconUrl == null ? '' : String(result.iconUrl),
        };
      },
    );
  }

  /**
   * @param {{ key: string, projectId: string, name: string }} item
   */
  async function selectModpack(item) {
    clearModpack();

    modpackProject = item;
    modpackVersionsLoading = true;

    const sequence = ++modpackVersionsSeq;

    const body = await ApiUtil.get({
      path: `/panel/addons/search/${encodeURIComponent(MODPACK_SOURCE)}/${encodeURIComponent(item.projectId)}/versions?type=modpack`,
      handler: (/** @type {object} */ response) => response,
    });

    if (sequence !== modpackVersionsSeq) {
      return;
    }

    modpackVersionsLoading = false;

    if (!body || isEndpointUnavailable(body) || body.error) {
      modpackVersions = [];

      if (body?.error) {
        await showServerActionError(body.error);
      }

      return;
    }

    modpackVersions = (Array.isArray(body.versions) ? body.versions : []).map(
      (/** @type {object} */ entry) => {
        const id = String(entry?.id ?? '');
        const versionNumber = String(entry?.versionNumber ?? entry?.name ?? id);
        const gameVersions = Array.isArray(entry?.gameVersions)
          ? entry.gameVersions.map((/** @type {unknown} */ game) => String(game))
          : [];

        return {
          id,
          label: gameVersions.length
            ? `${versionNumber} · ${gameVersions.join(', ')}`
            : versionNumber,
        };
      },
    );

    modpackVersionId = modpackVersions[0]?.id || '';
  }

  function back() {
    if (step > STEP_SOURCE) {
      step -= 1;
    }
  }

  function next() {
    if (!canContinue || step >= STEP_REVIEW) {
      return;
    }

    step += 1;

    if (step === STEP_NODE && !nodes.length) {
      void loadNodes();
    }

    if (step === STEP_SOFTWARE && source === Sources.FRESH && !softwareList.length) {
      void loadSoftware();
    }

    if (step === STEP_SETTINGS && !name.trim()) {
      name = defaultName();
    }
  }

  /** @returns {string} */
  function defaultName() {
    const suggestion = isFolderSource(source)
      ? folderPath
          .trim()
          .replace(/[\\/]+$/, '')
          .split(/[\\/]/)
          .pop()
      : source === Sources.UPLOAD
        ? stripArchiveExtension(uploadFilename)
        : source === Sources.MODPACK
          ? modpackProject?.name
          : selectedSoftware?.name || selectedSoftware?.id;

    return String(suggestion || 'server')
      .toLowerCase()
      .replace(/[^a-z0-9-]+/g, '-')
      .replace(/^-+|-+$/g, '')
      .slice(0, 64);
  }

  function reset() {
    step = STEP_SOURCE;
    source = Sources.FRESH;
    nodeId = usableNodes.length === 1 ? usableNodes[0].id : null;
    softwareId = '';
    version = '';
    folderPath = '';
    clearUpload();
    clearModpack();
    modpackQuery = '';
    modpackResults = [];
    modpackError = '';
    name = '';
    memoryMb = DEFAULT_MEMORY_MB;
    memoryEdited = false;
    port = DEFAULT_GAME_PORT;
    portEdited = false;
    javaMajor = '';
    jvmArgs = '';
    autoStart = true;
    crashRestart = true;
    autoUpdateCheck = true;
    whitelist = false;
    acceptEula = false;
    submitting = false;
  }

  async function loadNodes() {
    nodesLoading = true;

    const result = await fetchNodes();

    nodesLoading = false;

    if (result.status === 'network') {
      // ApiUtil already raised the offline splash; a second toast would be noise.
      return;
    }

    if (result.status === 'unavailable') {
      nodesUnavailable = true;
      nodes = [];

      return;
    }

    if (result.status === 'error') {
      await showServerActionError(result.error);

      return;
    }

    nodesUnavailable = false;
    nodesHosted = result.hosted === true;
    nodes = result.nodes;

    if (nodeId == null && usableNodes.length === 1) {
      nodeId = usableNodes[0].id;
    }
  }

  async function loadSoftware() {
    softwareLoading = true;

    const body = await ApiUtil.get({
      path: '/panel/software',
      handler: (response) => response,
    });

    softwareLoading = false;

    if (body === undefined || body === null) {
      return;
    }

    if (isEndpointUnavailable(body)) {
      softwareUnavailable = true;
      softwareList = [];

      return;
    }

    if (body.error) {
      await showServerActionError(body.error);

      return;
    }

    softwareUnavailable = false;
    softwareList = Array.isArray(body.items) ? body.items : Array.isArray(body) ? body : [];

    const recommended = softwareList.find((item) => item.recommended) || softwareList[0];

    if (recommended && !softwareId) {
      selectSoftware(recommended);
    }
  }

  async function setupLocalNode() {
    localSetupBusy = true;

    const result = await requestLocalNodeSetup();

    localSetupBusy = false;

    if (result.status === 'network') {
      return;
    }

    if (result.status === 'unavailable') {
      await showError('pages.servers.nodes.local-setup-unavailable');

      return;
    }

    if (result.status === 'error') {
      await showServerActionError(result.error);

      return;
    }

    await showSuccess('pages.servers.nodes.local-setup-started');
    await loadNodes();
  }

  function addNode() {
    hide(() => {
      if (!openAddNodeModal()) {
        void showError('pages.servers.nodes.add-unavailable');
      }
    });
  }

  /**
   * @param {(() => void) | undefined} [next]
   */
  function hide(next) {
    if (!modalElement) {
      next?.();

      return;
    }

    if (next) {
      modalElement.addEventListener('hidden.bs.modal', next, { once: true });
    }

    modalInstance?.hide();
  }

  async function submit() {
    if (!canContinue || submitting) {
      return;
    }

    submitting = true;

    if (source === Sources.UPLOAD) {
      uploadError = null;
      uploadErrorRemoved = false;

      // Nothing is created when the archive cannot fit on the node.
      const space = await checkTransferSpace({
        nodeId: Number(nodeId),
        size: uploadSize,
        format: uploadFormat,
      });

      if (space) {
        uploadError = space;
        submitting = false;

        return;
      }
    }

    /** @type {Record<string, unknown>} */
    const payload = {
      nodeId: Number(nodeId),
      name: name.trim(),
      javaMajor: javaMajor === '' ? null : Number(javaMajor),
      memoryMb: Number(memoryMb),
      port: Number(port),
      jvmArgs: jvmArgsToList(jvmArgs),
      autoStart: !!autoStart,
      crashRestart: !!crashRestart,
      autoUpdateCheck: !!autoUpdateCheck,
      acceptEula: !!acceptEula,
      // Only for a server Pano builds; an imported one keeps its own server.properties.
      ...(whitelistApplies ? { whitelist: !!whitelist } : {}),
      source,
    };

    // §2.4.8 — one field per source; `software`/`version` are omitted for an import because the
    // node detects them from what it took over and Pano fills the row from IMPORT_RESULT.
    if (isFolderSource(source)) {
      payload.folderPath = folderPath.trim();
    } else if (source === Sources.UPLOAD) {
      payload.upload = { filename: uploadFilename, size: uploadSize };
    } else if (source === Sources.MODPACK) {
      payload.modpack = {
        source: MODPACK_SOURCE,
        projectId: modpackProject?.projectId ?? '',
        versionId: modpackVersionId,
      };
    } else {
      payload.software = softwareId;
      payload.version = version;
    }

    const body = await ApiUtil.post({
      path: '/panel/servers/create',
      body: payload,
      handler: (response) => response,
    });

    if (body === undefined || body === null) {
      submitting = false;

      return;
    }

    if (isEndpointUnavailable(body)) {
      submitting = false;
      await showError('components.modals.create-server.create-unavailable');

      return;
    }

    if (body.error) {
      submitting = false;

      if (errorCode(body) === 'NOT_ENOUGH_SPACE') {
        uploadError = uploadErrorMessage('NOT_ENOUGH_SPACE', body);

        return;
      }

      await showServerActionError(body.error);

      return;
    }

    // The server exists now; its archive goes up while the modal stays open. When that fails,
    // Pano fails the import and removes the server again, so there is nothing to open.
    if (source === Sources.UPLOAD && !(await uploadCreatedArchive(body))) {
      submitting = false;

      return;
    }

    submitting = false;

    const createdId = body.server?.id ?? body.serverId ?? body.id ?? null;

    await showSuccess('components.modals.create-server.created', { name: payload.name });

    hide(() => {
      void goto(createdId == null ? `${base}/` : `${base}/servers/${createdId}`, {
        refreshAll: true,
      });
    });
  }

  onMount(() => {
    modalInstance = window.bootstrap?.Modal
      ? window.bootstrap.Modal.getOrCreateInstance(modalElement, {
          backdrop: 'static',
          keyboard: false,
        })
      : null;

    openModal = (options = {}) => {
      reset();

      if (options?.nodeId != null) {
        nodeId = options.nodeId;
      }

      if (options?.source && SOURCE_TITLES[options.source]) {
        source = options.source;
        step = STEP_NODE;
      }

      modalInstance?.show();
    };

    const unregister = setCreateServerOpener(show);

    const onShow = () => {
      releaseNodes = releaseNodes || subscribeNodes();
      void loadNodes();
      void loadSoftware();
      void fetchServersList().then((list) => (existingServers = list));
    };

    const onHidden = () => {
      releaseNodes?.();
      releaseNodes = null;
    };

    modalElement?.addEventListener('show.bs.modal', onShow);
    modalElement?.addEventListener('hidden.bs.modal', onHidden);

    const offNode = onNode(({ node }) => {
      const cached = cacheNode(node);

      if (!cached) {
        return;
      }

      const index = nodes.findIndex((entry) => Number(entry.id) === Number(cached.id));

      nodes =
        index === -1
          ? [...nodes, cached]
          : nodes.map((entry, position) => (position === index ? cached : entry));
    });

    const offNodeRemoved = onNodeRemoved(({ nodeId: removedId }) => {
      nodes = nodes.filter((entry) => Number(entry.id) !== Number(removedId));

      if (Number(nodeId) === Number(removedId)) {
        nodeId = null;
      }
    });

    return () => {
      offNode();
      offNodeRemoved();
      unregister();
      modalElement?.removeEventListener('show.bs.modal', onShow);
      modalElement?.removeEventListener('hidden.bs.modal', onHidden);
      releaseNodes?.();
      releaseNodes = null;
      openModal = null;
      modalInstance = null;
    };
  });
</script>
