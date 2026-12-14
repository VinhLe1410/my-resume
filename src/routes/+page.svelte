<script lang="ts">
  import { replaceState } from '$app/navigation';
  import CommandBar from '$lib/components/CommandBar.svelte';
  import SectionBar from '$lib/components/SectionBar.svelte';
  import Sidebar from '$lib/components/Sidebar.svelte';
  import SlideContainer from '$lib/components/SlideContainer.svelte';
  import { goToSection } from '$lib/navigation';
  import { slides, type SlideId } from '$lib/slides';
  import { onMount } from 'svelte';

  let active: SlideId = $state('about');
  const activeIndex = $derived(slides.findIndex((slide) => slide.id === active));
  const previous = $derived(slides[activeIndex - 1]);
  const next = $derived(slides[activeIndex + 1]);

  // During a smooth scroll `active` still names the section being left.
  // Rapid arrow presses count from the section the page is heading to.
  let pendingId: SlideId | null = null;

  function syncActive() {
    const midpoint = window.innerHeight / 2;
    const slide = slides.find(({ id }) => {
      const rect = document.getElementById(id)?.getBoundingClientRect();
      return rect && rect.top <= midpoint && rect.bottom > midpoint;
    });
    if (!slide) return;
    if (slide.id === pendingId) pendingId = null;
    if (slide.id === active) return;
    active = slide.id;
    if (location.hash !== `#${slide.id}`) {
      // A fragment keeps the current pathname and query string.
      // eslint-disable-next-line svelte/no-navigation-without-resolve
      replaceState(`#${slide.id}`, {});
    }
  }

  function cancelPending() {
    pendingId = null;
  }

  function handleKeydown(event: KeyboardEvent) {
    if (event.key !== 'ArrowLeft' && event.key !== 'ArrowRight') {
      cancelPending();
      return;
    }
    if (event.defaultPrevented || event.isComposing || event.altKey || event.ctrlKey || event.metaKey || event.shiftKey)
      return;
    if (window.getSelection()?.toString()) return;
    if (!(event.target instanceof HTMLElement)) return;
    if (
      event.repeat ||
      event.target.closest('a, button, summary, input, textarea, select, [contenteditable], [role="textbox"]')
    )
      return;

    const fromIndex = pendingId ? slides.findIndex(({ id }) => id === pendingId) : activeIndex;
    const target = slides[fromIndex + (event.key === 'ArrowRight' ? 1 : -1)];
    if (!target) return;
    event.preventDefault();
    pendingId = target.id;
    goToSection(target.id);
  }

  onMount(syncActive);
</script>

<svelte:window
  onkeydown={handleKeydown}
  onscroll={syncActive}
  onresize={syncActive}
  onhashchange={syncActive}
  onwheel={cancelPending}
  ontouchstart={cancelPending}
/>

<div class="resume-shell">
  <Sidebar {active} />
  <main class="reading-pane" aria-label="Resume sections"><SectionBar /><SlideContainer /></main>
  <footer class="controls" aria-label="Section navigation">
    <div class="controls-inner">
      <a
        class="icon-button previous"
        href={previous ? `#${previous.id}` : undefined}
        role={previous ? undefined : 'link'}
        aria-label={previous ? `Previous: ${previous.label}` : 'Previous section'}
        aria-disabled={!previous}
        aria-keyshortcuts="ArrowLeft"
      >
        <svg class="line-icon" viewBox="0 0 24 24" aria-hidden="true"><path d="m15 5-7 7 7 7" /></svg>
      </a>
      <CommandBar />
      <a
        class="icon-button next"
        href={next ? `#${next.id}` : undefined}
        role={next ? undefined : 'link'}
        aria-label={next ? `Next: ${next.label}` : 'Next section'}
        aria-disabled={!next}
        aria-keyshortcuts="ArrowRight"
      >
        <svg class="line-icon" viewBox="0 0 24 24" aria-hidden="true"><path d="m9 5 7 7-7 7" /></svg>
      </a>
    </div>
  </footer>
</div>

<style>
  :global(html) {
    --page-gutter: clamp(1.25rem, 4.5vw, 5rem);
    --resume-header-height: 4.75rem;
    --controls-height: 3.5rem;
    --section-bar-height: 3.5rem;
    --section-pad-top: clamp(2.5rem, 4vw, 5rem);
    /* Space between the site header and a full-size section heading once it sticks. */
    --landing-gap: clamp(1rem, 1.6vw, 1.5rem);
    scroll-padding-top: var(--resume-header-height);
    scroll-padding-bottom: var(--controls-height);
    scrollbar-gutter: stable;
  }

  @media (prefers-reduced-motion: no-preference) {
    :global(html) {
      scroll-behavior: smooth;
    }
  }

  .resume-shell {
    min-height: 100dvh;
    padding-block: var(--resume-header-height) var(--controls-height);
  }

  .reading-pane {
    width: 100%;
    max-width: 90rem;
    margin-inline: auto;
    padding-inline: var(--page-gutter);
  }

  .controls {
    position: fixed;
    z-index: 10;
    right: 0;
    bottom: 0;
    left: 0;
    border-top: 1px solid var(--color-outline-subtle);
    background: var(--color-base);
  }

  .controls-inner {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 0.5rem;
    min-height: var(--controls-height);
  }

  .controls-inner a[aria-disabled='true'] {
    opacity: 0.3;
    pointer-events: none;
  }

  @media (min-width: 901px) and (max-height: 810px) {
    :global(html) {
      --resume-header-height: 4rem;
    }
  }

  @media (max-width: 900px) {
    :global(html) {
      --resume-header-height: 3.75rem;
      --controls-height: calc(4rem + env(safe-area-inset-bottom));
      --section-bar-height: 2.5rem;
    }

    /* The section links form the bottom bar. Keep search beside the theme picker. */
    .controls {
      inset: 0 var(--page-gutter) auto auto;
      border: 0;
      background: transparent;
    }

    .controls-inner {
      min-height: var(--resume-header-height);
    }

    .controls-inner a {
      display: none;
    }
  }

  @media (max-width: 900px) and (max-height: 500px) {
    :global(html) {
      --resume-header-height: 3rem;
      --controls-height: calc(3rem + env(safe-area-inset-bottom));
    }
  }
</style>
