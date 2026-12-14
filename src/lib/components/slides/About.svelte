<script lang="ts">
  import { brandIcons } from '$lib/brand-icons';
  import ActivityHeatmap from '$lib/components/ActivityHeatmap.svelte';
  import ShaderCanvas from '$lib/components/ShaderCanvas.svelte';
  import type { About } from '$lib/data/resume';
  import { ribbon } from '$lib/shaders';
  import { onMount } from 'svelte';

  let { data }: { data: About } = $props();

  const contacts = $derived(
    data.contact.map((row) => {
      if (row.kind === 'email') return { ...row, href: `mailto:${row.address}` };
      const icon = brandIcons[row.label];
      if (!icon) throw new Error(`No icon for the ${row.label} profile link`);
      return { ...row, icon };
    }),
  );

  // Victoria observes AEST/AEDT; rendered after mount so the prerendered page carries no build-time clock.
  let localTime = $state('');

  onMount(() => {
    const format = new Intl.DateTimeFormat('en-AU', {
      timeZone: 'Australia/Melbourne',
      hour: 'numeric',
      minute: '2-digit',
      timeZoneName: 'short',
    });
    const tick = () => (localTime = format.format(new Date()));
    tick();
    const timer = setInterval(tick, 15_000);
    return () => clearInterval(timer);
  });
</script>

<section class="intro" aria-label="About">
  <div class="layout">
    <div class="identity">
      <div class="backdrop"><ShaderCanvas fragment={ribbon} /></div>
      <h1 tabindex="-1">{data.name}</h1>
      <p class="role">{data.role}</p>
      <p class="details">
        <span>
          <svg viewBox="0 0 24 24" aria-hidden="true">
            <path d="M20 10c0 6-8 12-8 12S4 16 4 10a8 8 0 1 1 16 0Z" /><circle cx="12" cy="10" r="2.75" />
          </svg>
          {data.location}
        </span>
        <span>
          <svg viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="12" r="9" /><path d="M12 6v6l4 2" /></svg>
          <span class="sr-only">Local time</span>{localTime}
        </span>
      </p>
      <ul class="profiles" aria-label="Contact and profiles">
        {#each contacts as contact (contact.label)}
          <li>
            <a
              class="action"
              href={contact.href}
              target={contact.kind === 'link' ? '_blank' : undefined}
              rel="noopener noreferrer external"
            >
              <svg viewBox="0 0 16 16" aria-hidden="true">
                {#if contact.kind === 'email'}
                  <path
                    d="M1.5 2.5h13a1.5 1.5 0 0 1 1.4 1L8 8.7.1 3.5a1.5 1.5 0 0 1 1.4-1ZM0 5l8 5.25L16 5v7a1.5 1.5 0 0 1-1.5 1.5h-13A1.5 1.5 0 0 1 0 12Z"
                  />
                {:else}
                  <path d={contact.icon} />
                {/if}
              </svg>
              {contact.label}
            </a>
          </li>
        {/each}
      </ul>
    </div>

    <div class="essay">
      <p class="headline">{data.headline}</p>
      <p class="summary">{data.intro}</p>
      <p class="now"><span>Now</span>{data.now}</p>
    </div>

    <ActivityHeatmap />

    <div class="focus">
      <h2>Currently working on</h2>
      <ul>
        {#each data.focus as item (item.title)}
          <li>
            <h3>{item.title} <span>{item.context}</span></h3>
            <p>{item.text}</p>
          </li>
        {/each}
      </ul>
    </div>
  </div>
</section>

<style>
  .intro {
    container: intro / inline-size;
    display: grid;
    align-content: center;
    padding-block: clamp(2rem, 5dvh, 4.5rem);
  }

  .layout {
    display: grid;
    grid-template-columns: minmax(0, 1fr);
    gap: 2.5rem;
  }

  .identity {
    position: relative;
    isolation: isolate;
    background: var(--color-base);
  }

  .backdrop {
    position: absolute;
    inset: 20% -5% -10% 0;
    z-index: -1;
    pointer-events: none;
    mix-blend-mode: difference;
    mask-image:
      radial-gradient(ellipse 50% 62% at 75% 60%, black, transparent 87%),
      linear-gradient(to left, transparent, black 15%);
    mask-composite: intersect;
  }

  h1 {
    width: fit-content;
    margin-left: -0.04em;
    color: var(--color-primary);
    font: 700 clamp(4rem, 23cqi, 7rem)/0.9 var(--font-headline);
    letter-spacing: -0.075em;
  }

  .role {
    margin-top: 1.4rem;
    color: var(--color-primary);
    font: 500 clamp(1.1rem, 1.8vw, 1.55rem)/1.35 var(--font-headline);
    letter-spacing: -0.035em;
  }

  .details,
  .details > span,
  .profiles {
    display: flex;
    align-items: center;
  }

  .details {
    flex-wrap: wrap;
    gap: 0.4rem 1.15rem;
    margin-top: 0.8rem;
    color: var(--color-secondary);
    font: 400 0.8rem/1.5 var(--font-mono);
  }

  .details > span {
    gap: 0.45rem;
    background: var(--color-base);
    box-shadow: 0 0 0.75rem 0.3rem var(--color-base);
  }

  .details svg {
    width: 1rem;
    fill: none;
    stroke: var(--color-muted);
    stroke-width: 1.7;
    stroke-linecap: round;
  }

  .profiles {
    container-type: inline-size;
    margin-top: 1.5rem;
    flex-wrap: wrap;
    gap: min(2cqi, 0.75rem);
  }

  .profiles svg {
    width: 1.05rem;
    fill: currentColor;
  }

  @container (max-width: 28rem) {
    .profiles li {
      flex: 1;
    }

    .profiles a {
      gap: 0.35rem;
      padding-inline: 0.25rem;
      font-size: clamp(0.8rem, 4cqi, 0.925rem);
    }

    .profiles svg {
      width: 1.1em;
    }
  }

  .headline {
    color: var(--color-primary);
    font: 500 clamp(1.65rem, 2.65vw, 2.5rem)/1.14 var(--font-headline);
    letter-spacing: -0.045em;
    text-wrap: balance;
  }

  @media (prefers-reduced-motion: no-preference) {
    .headline {
      animation: arrive 450ms ease-out;
    }
  }

  @keyframes arrive {
    from {
      opacity: 0;
      translate: 0 0.5rem;
    }
  }

  .summary {
    margin-top: 1.25rem;
    font: 400 1.05rem/1.6 var(--font-headline);
    text-wrap: pretty;
  }

  .now {
    display: flex;
    gap: 1rem;
    align-items: baseline;
    margin-top: 1.25rem;
    padding: 0.85rem 1rem;
    border-radius: var(--radius-control);
    border: 1px solid var(--color-outline-subtle);
    background: var(--color-surface);
    font: 400 0.925rem/1.5 var(--font-headline);
  }

  .now span,
  h2 {
    font: 400 0.75rem/1.5 var(--font-mono);
    letter-spacing: 0.11em;
    text-transform: uppercase;
  }

  .now span {
    color: var(--color-primary);
  }

  h2 {
    padding-bottom: 0.8rem;
    margin-bottom: 1rem;
    border-bottom: 1px solid var(--color-outline-subtle);
  }

  .focus ul {
    display: grid;
    gap: 1.15rem;
  }

  h3 {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 0.35rem 0.85rem;
    color: var(--color-primary);
    font: 500 1.125rem/1.35 var(--font-headline);
    letter-spacing: -0.025em;
  }

  h3 span {
    color: var(--color-muted);
    font: 400 0.75rem/1.5 var(--font-mono);
    letter-spacing: 0;
  }

  .focus p {
    margin-top: 0.25rem;
    font: 400 0.975rem/1.5 var(--font-headline);
    text-wrap: pretty;
  }

  @container intro (max-width: 47rem) {
    .layout {
      gap: 2rem;
    }

    .backdrop {
      inset: -1.75rem -4% auto 35%;
      height: clamp(7.5rem, 37cqi, 11rem);
      mask-image: radial-gradient(ellipse 32% 55% at 72% 50%, black, transparent);
    }

    .role {
      margin-top: 1rem;
    }

    .details {
      margin-top: 0.6rem;
      font-size: 0.75rem;
      column-gap: 0.75rem;
    }

    .profiles {
      margin-top: 1.25rem;
    }

    .headline {
      font-size: clamp(1.4rem, 7.25cqi, 2rem);
    }

    .summary {
      margin-top: 0.875rem;
      font-size: 1rem;
    }

    .now {
      display: block;
      margin-top: 1rem;
    }

    .now span {
      margin-right: 0.65rem;
    }
  }

  @container intro (max-width: 20.5rem) {
    .details {
      flex-direction: column;
      align-items: start;
    }
  }

  @container intro (min-width: 47rem) {
    .layout {
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: clamp(2.25rem, 6dvh, 5rem) 6cqi;
    }

    h1 {
      font-size: clamp(5rem, min(12cqi, 16dvh), 8.5rem);
    }
  }

  @media (min-width: 901px) and (max-height: 810px) {
    .intro {
      padding-block: 1.5rem;
    }
    .layout {
      row-gap: 2rem;
    }
    .headline {
      font-size: clamp(1.65rem, 2.5vw, 2rem);
    }
    .summary {
      margin-top: 1rem;
      font-size: 1rem;
      line-height: 1.55;
    }
    .now {
      margin-top: 1rem;
      padding-block: 0.65rem;
    }
    .focus ul {
      gap: 0.85rem;
    }
  }
</style>
