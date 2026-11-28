<script lang="ts">
  import { featuredProjects, secondaryProjects } from '$lib/data/projects';
  import ProjectMap from '$lib/components/ui/ProjectMap.svelte';
  import ProjectRecord from '$lib/components/ui/ProjectRecord.svelte';
  import VigiaVisual from '$lib/components/ui/VigiaVisual.svelte';
  import CrediclassVisual from '$lib/components/ui/CrediclassVisual.svelte';
</script>

<section class="section container projects" id="projetos" aria-labelledby="projects-title">
  <header class="projects-heading">
    <h2 id="projects-title">Projetos selecionados</h2>
    <p>Três trabalhos em backend, dados geoespaciais e automação financeira.</p>
  </header>

  <div class="project-index">
    <div class="featured-list">
      {#each featuredProjects as project (project.id)}
        <details class="featured-project" aria-labelledby={`${project.id}-title`}>
          <summary class="project-summary">
            <span class="project-name-block">
              <span class="project-name" id={`${project.id}-title`}>{project.name}</span>
              <span class="project-meta">
                {#if project.freelance}<span>Freelancer</span>{/if}
                {#if project.achievement}<span>{project.achievement}</span>{:else}<span>{project.context}</span>{/if}
              </span>
            </span>
            <span class="project-toggle" aria-hidden="true">+</span>
          </summary>
          <div class="project-expanded">
            <div class="project-description"><h3>{project.title}</h3><p>{project.summary}</p></div>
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
      <summary>Outros projetos <span>{secondaryProjects.length} trabalhos <b aria-hidden="true">+</b></span></summary>
      <div class="projects-list">
        {#each secondaryProjects as project (project.id)}
          <ProjectRecord {project} />
        {/each}
      </div>
    </details>
  </div>
</section>

<style>
  .projects {
    display: grid;
    grid-template-columns: minmax(14rem, .8fr) minmax(0, 1.65fr);
    align-items: start;
    gap: var(--column-gap);
  }
  .projects-heading h2 {
    font: 400 clamp(2rem, 3.6vw, 3.1rem) / 1.04 var(--font-display);
    letter-spacing: -.035em;
    text-wrap: balance;
  }
  .projects-heading p { margin-top: var(--space-3); max-width: 30ch; color: var(--text-secondary); line-height: 1.55; }
  .project-index { min-width: 0; }
  .featured-project, .secondary-projects { border-block-start: 1px solid var(--border-strong); }
  summary {
    display: flex;
    justify-content: space-between;
    align-items: center;
    min-height: 48px;
    gap: var(--space-4);
    list-style: none;
    cursor: pointer;
  }
  summary::-webkit-details-marker { display: none; }
  .project-summary { padding-block: var(--space-4); }
  .project-name-block { display: grid; gap: .3rem; }
  .project-name { color: var(--text-primary); font: 400 clamp(1.45rem, 2.3vw, 2rem) / 1.1 var(--font-display); }
  .project-meta { display: flex; flex-wrap: wrap; gap: .25rem .75rem; color: var(--text-secondary); font: var(--text-meta) / 1.5 var(--font-body); }
  .project-toggle, .secondary-projects b { color: var(--accent-primary); font: 300 1.5rem / 1 var(--font-display); transition: rotate var(--motion-base) var(--ease-enter); }
  details[open] > summary .project-toggle, details[open] > summary b { rotate: 45deg; }
  .project-expanded { display: grid; gap: var(--space-4); padding-bottom: var(--space-6); }
  .project-description h3 { margin-bottom: var(--space-2); color: var(--text-primary); font: 400 1.125rem / 1.35 var(--font-body); }
  .project-description p, .decisions { color: var(--text-secondary); font-size: var(--text-sm); line-height: 1.55; }
  .decisions { display: grid; gap: var(--space-2); margin: 0; padding-inline-start: 1.2rem; }
  .project-visual { min-width: 0; }
  .stack { color: var(--text-muted); font: var(--text-meta) / 1.6 var(--font-mono); }
  .secondary-projects > summary { color: var(--text-secondary); font-size: var(--text-label); }
  .secondary-projects > summary span { display: flex; align-items: center; gap: var(--space-4); color: var(--text-muted); font-size: var(--text-meta); }
  .projects-list { display: grid; gap: var(--space-4); padding-block: var(--space-2) var(--space-4); }
  summary:focus-visible { outline-offset: 2px; }
  @media (hover: hover) and (pointer: fine) {
    summary:hover .project-name, .secondary-projects > summary:hover { color: var(--accent-primary); }
  }
  @media (max-width: 50rem) {
    .projects { grid-template-columns: 1fr; gap: var(--space-5); }
    .projects-heading p { max-width: 45ch; }
  }
  @media (prefers-reduced-motion: reduce) {
    .project-toggle, .secondary-projects b { transition: none; }
  }
</style>
