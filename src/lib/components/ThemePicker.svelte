<script lang="ts">
  import { onMount } from 'svelte';

  const themes = [
    {
      id: 'light',
      label: 'Light',
      path: 'M16 12a4 4 0 1 1-8 0 4 4 0 0 1 8 0ZM12 2v2m0 16v2M2 12h2m16 0h2M5 5l1.5 1.5m11 11L19 19M5 19l1.5-1.5m11-11L19 5',
    },
    {
      id: 'system',
      label: 'Use device theme',
      path: 'M4 4h16a2 2 0 0 1 2 2v9a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2ZM12 17v4m-4 0h8',
    },
    { id: 'dark', label: 'Dark', path: 'M20.8 13.8A9 9 0 0 1 10.2 3.2 9 9 0 1 0 20.8 13.8Z' },
  ];

  let selected = $state('system');
  onMount(() => {
    selected = document.documentElement.dataset.theme ?? 'system';
  });

  function select(theme: string) {
    selected = theme;
    const root = document.documentElement;
    if (theme === 'system') delete root.dataset.theme;
    else root.dataset.theme = theme;
    try {
      if (theme === 'system') localStorage.removeItem('theme');
      else localStorage.setItem('theme', theme);
    } catch {
      // The choice still applies to this page when storage is blocked.
    }
  }
</script>

<fieldset>
  <legend class="sr-only">Colour theme</legend>
  {#each themes as theme (theme.id)}
    <label title={theme.label}>
      <input
        type="radio"
        name="theme"
        value={theme.id}
        checked={selected === theme.id}
        onchange={() => select(theme.id)}
      />
      <span class="sr-only">{theme.label}</span>
      <svg class="line-icon" viewBox="0 0 24 24" aria-hidden="true"><path d={theme.path} /></svg>
    </label>
  {/each}
</fieldset>

<style>
  fieldset {
    display: flex;
    height: var(--spacing-control);
    padding: 2px;
    border: 1px solid var(--color-outline-subtle);
    border-radius: var(--radius-control);
    background: var(--color-surface);
  }

  label {
    position: relative;
    display: grid;
    place-items: center;
    width: calc(var(--spacing-control) - 6px);
    color: var(--color-muted);
    cursor: pointer;
    border-radius: var(--radius-inset);
    transition:
      color 150ms,
      background-color 150ms;
  }

  input {
    position: absolute;
    width: 100%;
    height: var(--spacing-control);
    opacity: 0;
    cursor: pointer;
  }

  @media (pointer: coarse) {
    label {
      width: var(--spacing-control);
    }
  }

  label:hover,
  label:has(:checked) {
    color: var(--color-primary);
  }

  label:has(:checked) {
    background: var(--color-surface-high);
  }

  label:has(:focus-visible) {
    outline: 2px solid var(--color-primary);
    outline-offset: 1px;
  }

  svg {
    width: 1rem;
  }
</style>
