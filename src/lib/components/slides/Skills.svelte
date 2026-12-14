<script lang="ts">
  import SlideLayout from '$lib/components/SlideLayout.svelte';
  import type { SkillCategory } from '$lib/data/resume';
  import { anchor } from '$lib/search';

  let { data }: { data: SkillCategory[] } = $props();
</script>

<SlideLayout id="skills" title="Skills">
  {#snippet body()}
    <div class="skill-grid">
      {#each data as category, group (category.label)}
        <div class="category" id={anchor.skillGroup(group)}>
          <h3>{category.label}</h3>
          <ul class="tags">
            {#each category.items as item, index (item)}
              <li id={anchor.skill(group, index)}>{item}</li>
            {/each}
          </ul>
        </div>
      {/each}
    </div>
  {/snippet}
</SlideLayout>

<style>
  .skill-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 2rem 5rem;
  }

  .category {
    padding-top: 1rem;
    border-top: 1px solid var(--color-outline-subtle);
  }

  h3 {
    margin-bottom: 1rem;
    color: var(--color-primary);
    font: 500 1.25rem/1.3 var(--font-headline);
    letter-spacing: -0.03em;
  }

  ul {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
  }

  @media (max-width: 760px) {
    .skill-grid {
      grid-template-columns: 1fr;
      gap: 1.75rem;
    }

    .category:first-child {
      padding-top: 0;
      border-top: 0;
    }

    h3 {
      margin-bottom: 0.75rem;
    }
  }
</style>
