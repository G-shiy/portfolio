<script lang="ts">
  import OrbitalInstrument from '$lib/components/motion/OrbitalInstrument.svelte';
  import { interests } from '$lib/data/interests';

  let { enabled }: { enabled: boolean } = $props();
</script>

<section class="interests" id="interesses" aria-labelledby="interests-title">
  <header><h2 id="interests-title">Fora do editor.</h2></header>

  <div class="interests-composition">
    <div class="orbit-stage">
      <OrbitalInstrument {enabled} />
    </div>

    <div class="interests-grid">
      {#each interests as category (category.id)}
        <details
          class="interest-category"
          class:narratives={category.id === 'narrativas'}
          class:computing={category.id === 'computacao'}
          class:creativity={category.id === 'criatividade'}
        >
          <summary>
            <span class="interest-heading">
              <h3>{category.label}</h3>
              {#each category.items as item (item.title)}<span class="interest-title">{item.title}</span>{/each}
            </span>
            <span class="interest-toggle" aria-hidden="true">+</span>
          </summary>
          {#each category.items as item (item.title)}
            <div class="interest-item">
              <p>{item.description}</p>
              <ul class="highlights" aria-label={`Referências de ${category.label}`}>
                {#each item.highlights as highlight (highlight)}
                  <li>{highlight}</li>
                {/each}
              </ul>
            </div>
          {/each}
        </details>
      {/each}
    </div>
  </div>
</section>

<style>
  h2 { font: 400 var(--text-subheading)/1.1 var(--font-display); margin-bottom: var(--space-5); }
  .interests-composition {
    display: grid;
    grid-template-columns: minmax(7rem, .8fr) minmax(0, 1.2fr);
    align-items: start;
    gap: var(--space-5);
  }
  .orbit-stage { align-self: start; }
  .orbit-stage :global(.instrument) { width: min(100%, 230px); margin-inline: auto; }
  .interests-grid { min-width: 0; }
  .interest-category {
    min-width: 0;
    border-block-start: 1px solid var(--border-subtle);
  }

  .interest-category.narratives,
  .interest-category.computing,
  .interest-category.creativity { grid-column: auto; }

  .interest-category > summary {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: var(--space-3);
    min-height: 70px;
    cursor: pointer;
    list-style: none;
  }

  .interest-category > summary::-webkit-details-marker { display: none; }

  .interest-category h3 {
    margin: 0;
    color: var(--text-primary);
    font: 400 clamp(1.25rem, 1.8vw, 1.55rem) / 1.12 var(--font-display);
    letter-spacing: -.02em;
    transition: color var(--motion-base) var(--ease-precise);
  }

  .interest-title { display: block; margin-top: var(--space-1); color: var(--text-muted); font-size: var(--text-xs); line-height: 1.4; }
  .interest-toggle { color: var(--accent-primary); font: 300 1.4rem / 1 var(--font-display); transition: rotate var(--motion-fast) var(--ease-enter); }
  .interest-category[open] .interest-toggle { rotate: 45deg; }
  .interest-item { padding: 0 1.65rem var(--space-4) 0; animation: interest-open var(--motion-base) var(--ease-enter) both; }
  @keyframes interest-open { from { opacity: 0; translate: 0 -3px; } to { opacity: 1; translate: 0; } }

  .interest-item p {
    color: var(--text-secondary);
    font-size: var(--text-md);
    line-height: var(--leading-body);
  }

  .highlights {
    display: flex;
    flex-wrap: wrap;
    gap: var(--space-2) var(--space-3);
    margin: var(--space-4) 0 0;
    padding: 0;
    list-style: none;
  }

  .highlights li {
    color: var(--text-secondary);
    font-size: var(--text-sm);
    line-height: 1.55;
    transition: color var(--motion-fast) var(--ease-precise);
  }

  .highlights li + li::before {
    content: '·';
    margin-right: var(--space-3);
    color: var(--accent-primary);
  }

  @media (hover: hover) and (pointer: fine) {
    .interest-category:hover h3 { color: var(--accent-primary); }
    .interest-category > summary:hover .interest-toggle { translate: 0 -1px; }

    .highlights li:hover {
      color: var(--text-primary);
    }
  }

  @media (max-width: 27rem) {
    .interests-composition { grid-template-columns: 1fr; gap: var(--space-2); }
    .orbit-stage :global(.instrument) { width: 9rem; }
  }
  @media (prefers-reduced-motion: reduce) {
    .interest-toggle, .interest-item { transition: none; animation: none; }
  }
</style>
