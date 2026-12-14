<script lang="ts">
  import ThemePicker from '$lib/components/ThemePicker.svelte';
  import { slides, type SlideId } from '$lib/slides';

  let { active }: { active: SlideId } = $props();

  const icons = {
    about: 'M16 7a4 4 0 1 1-8 0 4 4 0 1 1 8 0ZM4 21v-1a6 6 0 0 1 6-6h4a6 6 0 0 1 6 6v1',
    experience:
      'M9 6V4a1 1 0 0 1 1-1h4a1 1 0 0 1 1 1v2M4 6h16a2 2 0 0 1 2 2v11a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2ZM2 11q10 5 20 0M12 12v3',
    projects: 'M2 6a2 2 0 0 1 2-2h5l3 3h8a2 2 0 0 1 2 2v9a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2ZM2 10h20',
    skills: 'M12 2 2 7l10 5 10-5ZM2 12l10 5 10-5M2 17l10 5 10-5',
    education: 'M12 3 1 9l11 6 11-6ZM5 12v5q7 6 14 0v-5M22 10v7',
  };
</script>

<header class="site-header">
  <div class="header-inner">
    <a class="brand" href="#about" aria-label="Vinh Le, About section">
      <svg viewBox="4 12 39 24" aria-hidden="true">
        <path fill="currentColor" d="M4 12h6l5 16 8-16h6L17 36h-6zm28 0h6l-9 19h14v5H20z" />
      </svg>
    </a>
    <nav aria-label="Resume sections">
      {#each slides as slide (slide.id)}
        <a href="#{slide.id}" aria-current={slide.id === active ? 'page' : undefined}>
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d={icons[slide.id]} /></svg>
          {#if slide.id === 'projects'}<span class="prefix">Side&nbsp;</span>Projects{:else}{slide.label}{/if}
        </a>
      {/each}
    </nav>
    <ThemePicker />
  </div>
</header>

<style>
  .site-header {
    /* A sticky header scrolls the page when the browser focuses a theme radio. */
    position: fixed;
    inset: 0 0 auto;
    z-index: 10;
    background: color-mix(in srgb, var(--color-base) 94%, transparent);
    box-shadow: 0 1px var(--color-outline-subtle);
    backdrop-filter: blur(16px);
  }

  .header-inner {
    max-width: 90rem;
    margin: auto;
    padding: 0 var(--page-gutter);
    display: flex;
    align-items: center;
    gap: clamp(1.5rem, 5vw, 5rem);
  }

  .brand {
    display: grid;
    place-items: center;
    width: 2.75rem;
    height: 2.75rem;
    color: var(--color-primary);
  }

  nav {
    display: flex;
    align-items: center;
    margin-right: auto;
    gap: clamp(1rem, 2.5vw, 2.75rem);
  }

  nav a {
    position: relative;
    display: inline-flex;
    align-items: center;
    min-height: var(--resume-header-height);
    color: var(--color-muted);
    font: 500 0.925rem/1.3 var(--font-headline);
    white-space: nowrap;
    transition: color 180ms;
  }

  nav svg {
    display: none;
  }

  nav a::after {
    content: '';
    position: absolute;
    inset: auto 0 -1px;
    height: 2px;
    background: currentColor;
    scale: 0 1;
  }

  nav a[aria-current] {
    color: var(--color-primary);
  }

  nav a[aria-current]::after {
    scale: 1;
  }

  @media (hover: hover) {
    nav a:hover {
      color: var(--color-primary);
    }

    nav a:hover::after {
      scale: 1;
    }
  }

  @media (prefers-reduced-motion: no-preference) {
    nav a::after {
      transition: scale 200ms ease;
    }
  }

  @media (max-width: 900px) {
    .site-header {
      /* Keep the fixed tabs anchored to the viewport rather than the blurred header. */
      backdrop-filter: none;
      background: var(--color-base);
    }

    .header-inner {
      justify-content: space-between;
      min-height: var(--resume-header-height);
      padding-right: calc(var(--page-gutter) + 3.25rem);
    }

    .brand {
      justify-items: start;
    }

    .brand svg {
      width: 2.2rem;
    }

    nav {
      position: fixed;
      inset: auto 0 0;
      height: var(--controls-height);
      padding: 0 0.25rem env(safe-area-inset-bottom);
      border-top: 1px solid var(--color-outline-subtle);
      background: var(--color-base);
      gap: 0;
    }

    nav a {
      flex: 1;
      height: 100%;
      min-height: 2.75rem;
      flex-direction: column;
      justify-content: center;
      gap: 0.3rem;
      font-size: clamp(0.65rem, 3vw, 0.8rem);
    }

    nav a::after {
      inset: -1px 25% auto;
    }

    nav a:focus-visible {
      outline-offset: -3px;
    }

    .prefix {
      display: none;
    }

    nav svg {
      display: block;
      width: 1.3rem;
      fill: none;
      stroke: currentColor;
      stroke-width: 1.7;
      stroke-linecap: round;
      stroke-linejoin: round;
    }
  }

  @media (min-width: 540px) and (max-width: 900px) and (max-height: 500px) {
    nav a {
      flex-direction: row;
    }
  }
</style>
