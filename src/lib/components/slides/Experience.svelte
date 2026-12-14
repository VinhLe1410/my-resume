<script lang="ts">
  import type { ExperienceEntry } from '$lib/data/resume';
  import SlideLayout from '$lib/components/SlideLayout.svelte';
  import { emphasis } from '$lib/emphasis';
  import { anchor } from '$lib/search';
  import { MediaQuery } from 'svelte/reactivity';

  let { data }: { data: ExperienceEntry[] } = $props();
  const mobile = new MediaQuery('screen and (max-width: 760px)');
</script>

<SlideLayout id="experience" title="Experience">
  {#snippet body()}
    <div class="roles">
      {#each data as entry, role (entry.company)}
        {@const current = entry.period.includes('Present')}
        {#snippet overview()}
          <h3 id={anchor.roleTitle(role)}>{entry.role}</h3>
          <p class="company">{entry.company}</p>
          <p class="description" id={anchor.roleSummary(role)}>{entry.summary}</p>
        {/snippet}
        {#snippet contributions()}
          {#each entry.groups as group, g (group.label ?? g)}
            <div class="group">
              {#if group.label}<h4>{group.label}</h4>{/if}
              <ul>
                {#each group.bullets as bullet, line (bullet)}
                  <li id={anchor.bullet(role, g, line)}>
                    {#each emphasis(bullet) as part, i (i)}{#if part.strong}<strong>{part.text}</strong
                        >{:else}{part.text}{/if}{/each}
                  </li>
                {/each}
              </ul>
            </div>
          {/each}
        {/snippet}

        {#if mobile.current}
          <details>
            <summary>
              <span class="role-meta" class:current>
                <span class="period">{entry.period}</span>
                <svg class="line-icon" viewBox="0 0 24 24" aria-hidden="true"><path d="m5 9 7 7 7-7" /></svg>
              </span>
              {@render overview()}
            </summary>
            <p class="location">{entry.location}</p>
            {@render contributions()}
          </details>
        {:else}
          <article class="role-entry">
            <div class="role-meta" class:current>
              <span class="period">{entry.period}</span>
              <span>{entry.location}</span>
            </div>
            <div class="role-content">
              {@render overview()}
              {@render contributions()}
            </div>
          </article>
        {/if}
      {/each}
    </div>
  {/snippet}
</SlideLayout>

<style>
  /* A rail runs down the date column through every role, like a commit graph. */
  .roles {
    --rail-x: 0.3rem;
    --node: 0.6rem;
    position: relative;
  }

  .roles::before {
    content: '';
    position: absolute;
    top: 0.75rem;
    bottom: 0;
    left: calc(var(--rail-x) - 0.5px);
    width: 1px;
    background: linear-gradient(var(--color-outline) 70%, transparent);
  }

  .role-entry {
    display: grid;
    grid-template-columns: minmax(10rem, 0.3fr) minmax(0, 1fr);
    gap: clamp(2rem, 6vw, 7rem);
    padding: 2.5rem 0 4.5rem;
  }

  .role-entry:first-child {
    padding-top: 0;
  }

  /* Hollow for past roles, solid for the current one. */
  .role-meta::before {
    content: '';
    position: absolute;
    top: 0.5rem;
    left: calc(var(--rail-x) - var(--node) / 2);
    width: var(--node);
    height: var(--node);
    border: 1px solid var(--color-primary);
    border-radius: 50%;
    background: var(--color-base);
  }

  .role-meta.current::before {
    background: var(--color-primary);
    box-shadow: 0 0 0 4px var(--color-surface-high);
  }

  .role-entry:last-child {
    padding-bottom: 0;
  }

  .role-meta {
    position: sticky;
    top: calc(var(--resume-header-height) + var(--section-bar-height) + 2rem);
    align-self: start;
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
    padding-top: 0.4rem;
    padding-left: 1.75rem;
    color: var(--color-muted);
    font: 400 0.75rem/1.5 var(--font-mono);
    letter-spacing: 0.03em;
  }

  .period {
    color: var(--color-primary);
  }

  h3 {
    scroll-margin-top: calc(var(--section-bar-height) + 2rem);
    color: var(--color-primary);
    font: 700 clamp(1.6rem, 2.8vw, 2.5rem)/1.13 var(--font-headline);
    letter-spacing: -0.045em;
  }

  .company {
    margin-top: 0.45rem;
    color: var(--color-secondary);
    font: 500 1.125rem/1.5 var(--font-headline);
  }

  .description {
    max-width: 65ch;
    margin-top: 1.25rem;
    color: var(--color-secondary);
    font: 400 1.05rem/1.6 var(--font-headline);
  }

  .group {
    max-width: 72ch;
    margin-top: 2.25rem;
  }

  h4 {
    padding-bottom: 0.75rem;
    border-bottom: 1px solid var(--color-outline);
    color: var(--color-primary);
    font: 400 0.72rem/1.5 var(--font-mono);
    letter-spacing: 0.1em;
    text-transform: uppercase;
  }

  .group ul {
    display: grid;
    gap: 0.9rem;
    margin-top: 1.25rem;
    padding-left: 1.2rem;
    color: var(--color-secondary);
    font: 400 0.98rem/1.6 var(--font-headline);
    list-style: disc;
  }

  .group li::marker {
    color: var(--color-muted);
  }

  .group:not(:has(h4)) ul {
    padding-top: 1.25rem;
    border-top: 1px solid var(--color-outline);
  }

  strong {
    color: var(--color-primary);
    font-weight: 700;
  }

  @media screen and (max-width: 760px) {
    .roles::before {
      display: none;
    }

    /* The prerendered résumé still needs to fit before hydration or without JS. */
    .role-entry {
      display: block;
      padding-block: 1rem;
    }

    details {
      border-top: 1px solid var(--color-outline-subtle);
    }

    details[open] {
      padding-bottom: 1.5rem;
    }

    summary {
      display: block;
      margin-inline: -0.5rem;
      padding: 1rem 0.5rem;
      cursor: pointer;
    }

    summary::-webkit-details-marker {
      display: none;
    }

    summary:focus-visible {
      outline-offset: -3px;
      border-radius: var(--radius-control);
    }

    .role-meta {
      position: relative;
      top: auto;
      flex-direction: row;
      align-items: center;
      justify-content: space-between;
      padding: 0 0 0 1.25rem;
      margin-bottom: 0.5rem;
    }

    .role-meta::before {
      top: 50%;
      translate: 0 -50%;
    }

    details[open] svg {
      rotate: 180deg;
    }

    @media (prefers-reduced-motion: no-preference) {
      summary svg {
        transition: rotate 160ms ease-out;
      }
    }

    h3 {
      font-size: clamp(1.4rem, 6.5vw, 1.6rem);
      scroll-margin-top: calc(var(--section-bar-height) + 4rem);
    }

    .company {
      margin-top: 0.3rem;
      font-size: 1rem;
    }

    .description {
      margin-top: 0.625rem;
      font-size: 0.9375rem;
      line-height: 1.5;
    }

    .location {
      color: var(--color-muted);
      font: 400 0.75rem/1.5 var(--font-mono);
    }

    .location + .group {
      margin-top: 0.75rem;
    }

    .group {
      margin-top: 1.75rem;
    }

    .group ul {
      margin-top: 1rem;
      padding-left: 1rem;
    }
  }
</style>
