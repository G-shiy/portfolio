<script lang="ts">
  import OrbitalInstrument from '$lib/components/motion/OrbitalInstrument.svelte';
  import CompassRose from '$lib/components/motion/CompassRose.svelte';
  import { interests } from '$lib/data/interests';

  let { enabled }: { enabled: boolean } = $props();
</script>

<section class="section container interests" id="interesses" aria-labelledby="interests-title">
  <header class="section-heading">
    <h2 id="interests-title">Fora do editor.</h2>
    <div class="interests-intro">
      <p>Outras coisas que gosto de explorar, configurar, ler e ouvir.</p>
      <CompassRose />
    </div>
  </header>

  <div class="interests-composition">
    <div class="orbit-stage">
      <OrbitalInstrument {enabled} />
      <p class="orbit-caption"><span>Instrumento orbital</span><span>Estudo de direção e movimento</span></p>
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
  .interests-composition {
    display: grid;
    grid-template-columns: minmax(150px, .32fr) minmax(0, 1.68fr);
    align-items: start;
    gap: clamp(var(--space-6), 4vw, var(--space-10));
  }

  .interests-intro {
    display: grid;
    grid-template-columns: minmax(0, 1fr) auto;
    align-items: center;
    gap: clamp(var(--space-3), 2vw, var(--space-6));
  }

  .interests-intro p {
    max-width: 34ch;
  }

  .interests-intro :global(.compass-rose) {
    width: clamp(4rem, 6vw, 5rem);
  }

  .orbit-stage {
    position: relative;
    isolation: isolate;
    display: grid;
    justify-items: center;
    align-content: center;
    min-width: 0;
    padding: 0;
  }

  .orbit-stage::before {
    content: '';
    position: absolute;
    z-index: -1;
    inset: 7%;
    border-radius: 50%;
    background: radial-gradient(circle, color-mix(in srgb, var(--accent-subtle) 13%, transparent), transparent 69%);
    pointer-events: none;
  }

  .orbit-stage :global(.instrument) {
    width: min(100%, 190px);
    justify-self: center;
  }

  .orbit-caption {
    display: flex;
    justify-content: space-between;
    gap: var(--space-3);
    width: min(100%, 190px);
    flex-direction: column;
    text-align: center;
    font-size: .65rem;
    margin-top: var(--space-2);
    color: var(--text-muted);
    font: var(--text-meta) / 1.6 var(--font-mono);
  }

  .interests-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    align-content: center;
    gap: var(--space-6);
  }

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

  @media (max-width: 62.5rem) {
    .interests-composition {
      grid-template-columns: minmax(120px, .28fr) minmax(0, 1.72fr);
      gap: var(--space-6);
    }

    .interests-grid {
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: var(--space-6);
    }

    .interests-intro {
      max-width: 45rem;
    }

    .interest-category.narratives,
    .interest-category.computing,
    .interest-category.creativity { grid-column: auto; }
  }

  @media (max-width: 42.5rem) {
    .interests-composition {
      grid-template-columns: 1fr;
      gap: var(--space-5);
    }

    .interests-intro :global(.compass-rose) {
      width: 5rem;
    }

    .orbit-stage {
      padding: 0;
    }

    .orbit-stage :global(.instrument),
    .orbit-caption {
      width: min(35vw, 140px);
      min-width: 112px;
      margin-inline: auto;
    }

    .interests-grid { grid-template-columns: 1fr; gap: 0; }

    .interest-category.narratives,
    .interest-category.computing,
    .interest-category.creativity {
      grid-column: 1;
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .interest-toggle, .interest-item { transition: none; animation: none; }
  }
</style>
