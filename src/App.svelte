<script>
  const APPS_SCRIPT_URL = 'https://script.google.com/macros/s/AKfycbz_xD1JAEFsdUhno8ksILWIQt5jyua9AixFYr_fmo68uPqVbgTJKzM-gepw1XXRcV-3Zg/exec'

  let files = $state([])
  let isDragging = $state(false)

  function toBase64(file) {
    return new Promise((res, rej) => {
      const r = new FileReader()
      r.onload = () => {
        const result = /** @type {string} */ (r.result)
        res(result.split(',')[1])
      }
      r.onerror = rej
      r.readAsDataURL(file)
    })
  }

  async function uploadFile(file) {
    const id = crypto.randomUUID()
    files.push({ id, name: file.name, size: file.size, status: 'uploading', url: null, error: null })

    try {
      const base64 = await toBase64(file)
      const res = await fetch(APPS_SCRIPT_URL, {
        method: 'POST',
        body: JSON.stringify({
          name: file.name,
          mimeType: file.type || 'application/octet-stream',
          file: base64,
        }),
      })
      const json = await res.json()
      const idx = files.findIndex(f => f.id === id)
      if (json.ok) {
        files[idx] = { ...files[idx], status: 'done', url: json.url }
      } else {
        files[idx] = { ...files[idx], status: 'error', error: json.error }
      }
    } catch (err) {
      const idx = files.findIndex(f => f.id === id)
      files[idx] = { ...files[idx], status: 'error', error: err.message }
    }
  }

  function handleDrop(e) {
    e.preventDefault()
    isDragging = false
    const dropped = [...e.dataTransfer.files]
    dropped.forEach(uploadFile)
  }

  function handleInput(e) {
    ;[...e.target.files].forEach(uploadFile)
    e.target.value = ''
  }

  function formatSize(bytes) {
    if (bytes < 1024) return bytes + ' B'
    if (bytes < 1024 * 1024) return (bytes / 1024).toFixed(1) + ' KB'
    return (bytes / (1024 * 1024)).toFixed(1) + ' MB'
  }
</script>

<main>
  <div class="header">
    <div class="logo">
      <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <path d="M22 19a2 2 0 01-2 2H4a2 2 0 01-2-2V5a2 2 0 012-2h5l2 3h9a2 2 0 012 2z"/>
      </svg>
    </div>
    <span class="title">drive<span class="accent">drop</span></span>
  </div>

  
  <div
    class="dropzone"
    class:active={isDragging}
    ondragover={(e) => { e.preventDefault(); isDragging = true }}
    ondragleave={() => isDragging = false}
    ondrop={handleDrop}
    onclick={() => document.getElementById('file-input').click()}
    onkeydown={(e) => e.key === 'Enter' && document.getElementById('file-input').click()}
    role="button"
    tabindex="0"
  >
    <input
      id="file-input"
      type="file"
      multiple
      style="display:none"
      onchange={handleInput}
    />

    <div class="drop-icon" class:bounce={isDragging}>
      <svg width="36" height="36" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round">
        <path d="M21 15v4a2 2 0 01-2 2H5a2 2 0 01-2-2v-4"/>
        <polyline points="17 8 12 3 7 8"/>
        <line x1="12" y1="3" x2="12" y2="15"/>
      </svg>
    </div>
    <p class="drop-label">
      {isDragging ? 'Suelta aquí' : 'Arrastra archivos'}
    </p>
    <p class="drop-sub">o haz clic para seleccionar</p>
  </div>

  {#if files.length > 0}
    <ul class="file-list">
      {#each files as f (f.id)}
        <li class="file-item" class:done={f.status === 'done'} class:error={f.status === 'error'}>
          <div class="file-icon">
            {#if f.status === 'uploading'}
              <div class="spinner"></div>
            {:else if f.status === 'done'}
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="20 6 9 17 4 12"/></svg>
            {:else}
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg>
            {/if}
          </div>
          <div class="file-info">
            <span class="file-name">{f.name}</span>
            <span class="file-meta">
              {#if f.status === 'uploading'}subiendo…
              {:else if f.status === 'error'}{f.error}
              {:else}{formatSize(f.size)}{/if}
            </span>
          </div>
          {#if f.status === 'done'}
            <a class="file-link" href={f.url} target="_blank" rel="noreferrer">
              ver
              <svg width="11" height="11" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M18 13v6a2 2 0 01-2 2H5a2 2 0 01-2-2V8a2 2 0 012-2h6"/><polyline points="15 3 21 3 21 9"/><line x1="10" y1="14" x2="21" y2="3"/></svg>
            </a>
          {/if}
        </li>
      {/each}
    </ul>
  {/if}
</main>

<style>
  :global(*, *::before, *::after) { box-sizing: border-box; margin: 0; padding: 0; }

  :global(body) {
    font-family: 'DM Sans', sans-serif;
    background: #0c0c0d;
    min-height: 100svh;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  main {
    width: 100%;
    max-width: 420px;
    padding: 24px 20px;
    display: flex;
    flex-direction: column;
    gap: 20px;
  }

  .header {
    display: flex;
    align-items: center;
    gap: 10px;
  }

  .logo {
    width: 36px;
    height: 36px;
    background: #1a1a1e;
    border: 1px solid #2a2a30;
    border-radius: 10px;
    display: flex;
    align-items: center;
    justify-content: center;
    color: #888;
  }

  .title {
    font-family: 'Space Mono', monospace;
    font-size: 1.1rem;
    color: #888;
    letter-spacing: -0.5px;
  }

  .accent { color: #e8f542; }

  .dropzone {
    border: 1.5px dashed #2a2a30;
    border-radius: 16px;
    padding: 48px 24px;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 10px;
    cursor: pointer;
    transition: border-color 0.2s, background 0.2s;
    background: #0f0f11;
    user-select: none;
    outline: none;
  }

  .dropzone:hover,
  .dropzone:focus-visible {
    border-color: #3a3a44;
    background: #121214;
  }

  .dropzone.active {
    border-color: #e8f542;
    background: rgba(232, 245, 66, 0.04);
  }

  .drop-icon {
    color: #444;
    transition: color 0.2s, transform 0.2s;
  }

  .dropzone:hover .drop-icon { color: #666; }
  .dropzone.active .drop-icon { color: #e8f542; }

  .drop-icon.bounce {
    animation: bounce 0.5s ease infinite alternate;
  }

  @keyframes bounce {
    from { transform: translateY(0); }
    to   { transform: translateY(-6px); }
  }

  .drop-label {
    font-size: 1rem;
    font-weight: 500;
    color: #666;
    transition: color 0.2s;
  }

  .dropzone.active .drop-label { color: #e8f542; }

  .drop-sub {
    font-size: 0.8rem;
    color: #333;
  }

  .file-list {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 8px;
  }

  .file-item {
    display: flex;
    align-items: center;
    gap: 12px;
    background: #0f0f11;
    border: 1px solid #1e1e24;
    border-radius: 10px;
    padding: 12px 14px;
    transition: border-color 0.3s;
  }

  .file-item.done  { border-color: #1e2e12; }
  .file-item.error { border-color: #2e1212; }

  .file-icon {
    width: 28px;
    height: 28px;
    border-radius: 8px;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    background: #1a1a1e;
  }

  .file-item.done  .file-icon { color: #8bc34a; background: #1a2412; }
  .file-item.error .file-icon { color: #e57373; background: #2a1212; }

  .file-info {
    flex: 1;
    min-width: 0;
    display: flex;
    flex-direction: column;
    gap: 2px;
  }

  .file-name {
    font-size: 0.82rem;
    color: #aaa;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .file-meta {
    font-size: 0.72rem;
    color: #444;
  }

  .file-item.error .file-meta { color: #8b4444; }

  .file-link {
    display: flex;
    align-items: center;
    gap: 4px;
    font-size: 0.75rem;
    font-family: 'Space Mono', monospace;
    color: #e8f542;
    text-decoration: none;
    padding: 4px 8px;
    border-radius: 6px;
    border: 1px solid rgba(232, 245, 66, 0.2);
    flex-shrink: 0;
    transition: background 0.15s;
  }

  .file-link:hover { background: rgba(232, 245, 66, 0.08); }

  .spinner {
    width: 14px;
    height: 14px;
    border: 2px solid #2a2a30;
    border-top-color: #666;
    border-radius: 50%;
    animation: spin 0.7s linear infinite;
  }

  @keyframes spin { to { transform: rotate(360deg); } }
</style>