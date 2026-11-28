<script lang="ts">
  import { featuredProjects, secondaryProjects } from '$lib/data/projects';
  import ProjectMap from '$lib/components/ui/ProjectMap.svelte';
  import ProjectRecord from '$lib/components/ui/ProjectRecord.svelte';
  import VigiaVisual from '$lib/components/ui/VigiaVisual.svelte';
  import CrediclassVisual from '$lib/components/ui/CrediclassVisual.svelte';
</script>

<section class="section container projects" id="projetos" aria-labelledby="projects-title">
  <header class="section-heading">
    <h2 id="projects-title">Projetos selecionados.</h2>
    <p>Backend, dados geoespaciais e automação financeira, em três estudos de caso.</p>
  </header>

  <div class="featured-list">
    {#each featuredProjects as project (project.id)}
      <details class="featured-project" aria-labelledby={`${project.id}-title`}>
        <summary class="project-summary">
          <span class="project-name-block">
            <span class="project-meta">
              {#if project.freelance}<span>Freelancer</span>{/if}
              {#if project.achievement}<span>{project.achievement}</span>{:else}<span>{project.context}</span>{/if}
            </span>
            <span class="project-title-row">
              <span class="project-name" id={`${project.id}-title`}>{project.name}</span>
              <span class="project-thesis">{project.title}</span>
            </span>
          </span>
          <span class="project-toggle" aria-hidden="true">+</span>
        </summary>
        <div class="project-expanded">
          <p class="project-description">{project.summary}</p>
          <ul class="decisions">
            {#each project.decisions as decision (decision)}<li>{decision}</li>{/each}
          </ul>
          <div class="project-visual">
            {#if project.id === 'wtc'}
              <ProjectMap />
            {:else if project.id === 'vigia'}
              <VigiaVisual />
            {:else}
              <CrediclassVisual />
            {/if}
          </div>
          <p class="stack">{project.stack.join(' · ')}</p>
        </div>
      </details>
    {/each}
  </div>

  <details class="secondary-projects">
    <summary>Outros projetos <span>Mais três trabalhos <b aria-hidden="true">+</b></span></summary>
    <div class="projects-list">
      {#each secondaryProjects as project (project.id)}
        <ProjectRecord {project} />
      {/each}
    </div>
  </details>
</section>

<style>
  .section-heading h2 { font-size: clamp(2rem, 3vw, 2.7rem); }
  .featured-project, .secondary-projects { border-block-start: 1px solid var(--border-subtle); }
  .featured-project:last-child, .secondary-projects { border-block-end: 1px solid var(--border-subtle); }
  .project-summary {
    display: grid;
    grid-template-columns: minmax(0, 1fr) 2rem;
    gap: var(--space-4);
    align-items: center;
    min-height: 86px;
    padding-block: var(--space-3);
    cursor: pointer;
    list-style: none;
  }
  .project-summary::-webkit-details-marker { display: none; }
  .project-name-block { display: grid; gap: var(--space-2); min-width: 0; }
  .project-meta { display: flex; flex-wrap: wrap; gap: .3rem var(--space-4); color: var(--text-muted); font: var(--text-xs) / 1.4 var(--font-mono); }
  .project-meta span:first-child { color: var(--accent-primary); }
  .project-title-row { display: flex; align-items: baseline; gap: var(--space-4) clamp(var(--space-4), 4vw, var(--space-10)); }
  .project-name { flex: 0 0 min(35%, 17rem); color: var(--text-primary); font: 400 clamp(1.3rem, 2.1vw, 1.8rem) / 1.15 var(--font-display); letter-spacing: -.02em; }
  .project-thesis { color: var(--text-secondary); font-size: var(--text-sm); }
  .project-toggle { display: grid; place-items: center; width: 2rem; aspect-ratio: 1; border: 1px solid var(--border-subtle); color: var(--accent-primary); font: 300 1.35rem / 1 var(--font-display); transition: rotate var(--motion-fast) var(--ease-enter), border-color var(--motion-fast); }
  .featured-project[open] .project-toggle, .secondary-projects[open] summary b { rotate: 45deg; }
  .project-expanded { display: grid; grid-template-columns: minmax(0, .9fr) minmax(0, 1.1fr); gap: var(--space-5) var(--space-8); padding: 0 0 var(--space-6); animation: expand-in var(--motion-base) var(--ease-enter) both; }
  .project-description { grid-column: 1; max-width: 54ch; color: var(--text-secondary); font-size: var(--text-sm); line-height: 1.6; }
  .decisions { grid-column: 1; display: grid; gap: var(--space-2); margin: 0; padding-inline-start: 1.1rem; color: var(--text-secondary); font-size: var(--text-sm); line-height: 1.5; }
  .project-visual { grid-column: 2; grid-row: 1 / span 2; align-self: center; min-width: 0; }
  .stack { grid-column: 1 / -1; color: var(--text-muted); font: var(--text-meta) / 1.6 var(--font-mono); }
  .secondary-projects { margin-top: var(--space-5); }
  .secondary-projects > summary { display: flex; justify-content: space-between; align-items: center; min-height: 54px; gap: var(--space-4); color: var(--text-primary); cursor: pointer; list-style: none; }
  .secondary-projects > summary::-webkit-details-marker { display: none; }
  .secondary-projects > summary span { display: flex; align-items: center; gap: var(--space-4); color: var(--text-muted); font-size: var(--text-xs); }
  .secondary-projects > summary b { color: var(--accent-primary); font: 300 1.35rem / 1 var(--font-display); }
  .projects-list { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: var(--space-5); padding-block: var(--space-3) var(--space-6); }
  @keyframes expand-in { from { opacity: 0; translate: 0 -4px; } to { opacity: 1; translate: 0; } }
  @media (hover: hover) and (pointer: fine) {
    .project-summary:hover .project-name, .secondary-projects > summary:hover { color: var(--accent-primary); }
    .project-summary:hover .project-toggle { border-color: var(--accent-primary); }
  }
  @media (max-width: 62.5rem) {
    .project-title-row { align-items: flex-start; flex-direction: column; gap: var(--space-1); }
    .project-name { flex-basis: auto; }
    .project-expanded { grid-template-columns: 1fr; }
    .project-description, .decisions, .project-visual, .stack { grid-column: 1; grid-row: auto; }
    .project-visual { max-width: 46rem; }
  }
  @media (max-width: 42.5rem) {
    .project-summary { grid-template-columns: minmax(0, 1fr) 1.75rem; min-height: 78px; }
    .project-toggle { width: 1.75rem; }
    .project-meta { gap: .25rem .6rem; }
    .project-thesis { font-size: var(--text-xs); }
    .projects-list { grid-template-columns: 1fr; gap: var(--space-3); }
    .secondary-projects > summary span { gap: var(--space-2); }
  }
  @media (prefers-reduced-motion: reduce) {
    .project-toggle, .secondary-projects > summary b { transition: none; }
    .project-expanded { animation: none; }
  }
</style>
