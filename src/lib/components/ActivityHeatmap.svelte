<script lang="ts">
  import activity from '$lib/data/activity.json';

  const start = Date.parse(`${activity.start}T00:00:00Z`);
  const weeks = Math.ceil(activity.days.length / 7);
  const dayFormat = new Intl.DateTimeFormat('en-AU', { dateStyle: 'medium', timeZone: 'UTC' });
  const monthFormat = new Intl.DateTimeFormat('en-AU', { month: 'short', timeZone: 'UTC' });
  const cells = activity.days.map(([count, level], index) => {
    const date = new Date(start + index * 86_400_000);
    return { count, level, date, index };
  });
  const columns = Array.from({ length: weeks }, (_, i) => {
    const days = cells.slice(i * 7, (i + 1) * 7);
    const date = days[0].date;
    const month = date.getUTCDate() <= 7 && i <= weeks - 3 ? monthFormat.format(date) : '';
    return { days, month };
  });
  const split = Math.ceil(weeks / 2);

  const roundDown = (value: number, step: number) => (Math.floor(value / step) * step).toLocaleString('en-AU');
  const total = roundDown(activity.total, 100);
  const merged = roundDown(activity.mergedPullRequests, 10);

  let selected = $state(cells.length - 1);
  let inspecting = $state(false);
  const cell = $derived(cells[selected]);
  const description = $derived(
    `${cell.count} contribution${cell.count === 1 ? '' : 's'} · ${dayFormat.format(cell.date)}`,
  );

  function inspect(event: PointerEvent) {
    // Touch captures the original target even when a finger slides across weeks.
    const day = document.elementFromPoint(event.clientX, event.clientY)?.getAttribute('data-day');
    inspecting = day != null;
    if (inspecting) selected = Number(day);
  }

  function navigate(event: KeyboardEvent) {
    if (event.altKey || event.ctrlKey || event.metaKey || event.shiftKey) return;
    const targets: Record<string, number> = {
      ArrowLeft: selected - 7,
      ArrowRight: selected + 7,
      ArrowUp: selected - 1,
      ArrowDown: selected + 1,
      Home: 0,
      End: cells.length - 1,
    };
    if (event.key === 'Escape') {
      inspecting = false;
    } else if (Object.hasOwn(targets, event.key)) {
      event.preventDefault();
      selected = Math.max(0, Math.min(targets[event.key], cells.length - 1));
      inspecting = true;
    }
  }
</script>

<figure class="heatmap" style:--weeks={weeks}>
  <div class="heading">
    <h2>GitHub activity</h2>
    <div class="legend" aria-hidden="true">
      Less
      {#each [0, 1, 2, 3, 4] as level (level)}
        <span class="level-{level}"></span>
      {/each}
      More
    </div>
  </div>
  <div
    class="calendar"
    class:inspecting
    style:--split={split}
    role="slider"
    aria-label="Daily GitHub contributions. Left and right move by week, up and down by day."
    aria-valuemin="0"
    aria-valuemax={cells.length - 1}
    aria-valuenow={selected}
    aria-valuetext={description}
    tabindex="0"
    onpointermove={inspect}
    onpointerdown={inspect}
    onpointerleave={(event) => {
      if (event.pointerType === 'mouse') inspecting = false;
    }}
    onfocus={(event) => {
      if (event.currentTarget.matches(':focus-visible')) inspecting = true;
    }}
    onblur={() => (inspecting = false)}
    onkeydown={navigate}
  >
    {#each columns as week, i (week.days[0].index)}
      <span class="week" class:edge={i === split - 1} class:second={i >= split}>
        {#if week.month}<span class="month" aria-hidden="true">{week.month}</span>{/if}
        {#each week.days as day (day.index)}
          <span class="day level-{day.level}" data-day={day.index} class:active={inspecting && day.index === selected}
          ></span>
        {/each}
      </span>
    {/each}
    {#if inspecting}
      <span class="readout" class:second={selected >= split * 7} style:--column={Math.floor(selected / 7)}
        >{description}</span
      >
    {/if}
  </div>
  <figcaption>
    <span><strong>{total}+</strong> contributions in the last year</span>
    <span><strong>{merged}+</strong> merged pull requests</span>
  </figcaption>
</figure>

<style>
  .heatmap {
    container-type: inline-size;
    color: var(--color-muted);
    font: 400 0.7rem/1.5 var(--font-mono);
  }

  .heading,
  .legend {
    display: flex;
    align-items: center;
  }

  .heading {
    justify-content: space-between;
    padding-bottom: 0.8rem;
    border-bottom: 1px solid var(--color-outline-subtle);
  }

  h2 {
    font-size: 0.75rem;
    letter-spacing: 0.11em;
    text-transform: uppercase;
    color: var(--color-secondary);
  }

  .legend {
    gap: 3px;
  }

  .legend span {
    width: 0.6rem;
    aspect-ratio: 1;
    border-radius: 2px;
  }

  .legend span:first-child {
    margin-left: 0.25rem;
  }
  .legend span:last-child {
    margin-right: 0.25rem;
  }

  .calendar {
    position: relative;
    display: grid;
    grid-template-columns: repeat(var(--weeks), minmax(0, 1fr));
    margin-top: 2.4rem;
    cursor: crosshair;
    touch-action: pan-y pinch-zoom;
  }

  .week {
    position: relative;
    display: grid;
    grid-template-rows: repeat(7, 1fr);
    aspect-ratio: 1 / 7;
  }

  .month {
    position: absolute;
    bottom: calc(100% + 0.35rem);
  }

  .inspecting .month {
    visibility: hidden;
  }

  .calendar .day {
    padding: 10%;
    background-clip: content-box;
    border-radius: 25%;
  }

  .level-0 {
    background: light-dark(#e5e5e3, #2b2b2b);
  }
  .level-1 {
    background: light-dark(#bcbcbc, #606060);
  }
  .level-2 {
    background: light-dark(#898989, #989898);
  }
  .level-3 {
    background: light-dark(#535353, #c7c7c7);
  }
  .level-4 {
    background: var(--color-primary);
  }

  .active {
    outline: 1px solid var(--color-primary);
  }

  .readout {
    position: absolute;
    bottom: calc(100% + 0.4rem);
    left: clamp(0%, (var(--column) + 0.5) * 100% / var(--weeks) - 7.5rem, 100% - 15rem);
    width: min(15rem, 100%);
    padding: 0.35rem;
    border-radius: 0.4rem;
    text-align: center;
    background: var(--color-primary);
    color: var(--color-base);
    pointer-events: none;
  }

  figcaption {
    display: flex;
    gap: 1rem;
    margin-top: 1.25rem;
    font: 400 0.875rem/1.4 var(--font-headline);
  }

  figcaption span {
    flex: 1;
  }

  figcaption span + span {
    border-left: 1px solid var(--color-outline-subtle);
    padding-left: 5cqi;
  }

  strong {
    display: block;
    color: var(--color-primary);
    font: 500 1.625rem/1.25 var(--font-headline);
    letter-spacing: -0.045em;
  }

  @media (max-width: 500px) {
    .calendar {
      grid-template-columns: repeat(var(--split), minmax(0, 1fr));
      row-gap: 2.5rem;
    }

    .calendar:has(.readout.second) .week:not(.second) .month,
    .calendar:has(.readout:not(.second)) .week.second .month {
      visibility: visible;
    }

    .edge .month {
      right: 0;
    }

    .readout {
      left: 50%;
      translate: -50% 0;
    }

    .readout.second {
      grid-row: 2;
    }
  }

  @container (max-width: 27rem) {
    figcaption {
      font-size: 0.8rem;
    }
  }
</style>
