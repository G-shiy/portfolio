<script lang="ts">
  import { base } from '$app/paths';
  import { profile } from '$lib/data/profile';
</script>

<section class="section container about" id="sobre" aria-labelledby="about-title">
  <header class="about-intro">
    <h2 id="about-title">Entender antes de implementar.</h2>
    <div class="about-copy">
      <p>{profile.about[0]}</p>
      <p>{profile.about[2]}</p>
    </div>
  </header>

  <details class="about-details">
    <summary>Conheça minha trajetória <span aria-hidden="true">+</span></summary>
    <div class="details-content">
      <div class="narrative-text">
        <p>{profile.about[1]}</p>
        <p>{profile.about[3]}</p>
      </div>

      <section class="about-trajectory" aria-labelledby="trajectory-title">
        <h3 id="trajectory-title">Trajetória</h3>
        <div class="trajectory-content">{@html profile.trajectory}</div>
      </section>

      <div class="about-footer-details">
        <section class="about-education" aria-labelledby="education-title">
          <h3 id="education-title">Formação</h3>
          <ul>
            {#each profile.education as item}
              <li>
                <strong>{item.institution}</strong>
                <span class="education-course">{item.course}</span>
                <span class="education-meta">{item.period} · {item.status}</span>
              </li>
            {/each}
          </ul>
        </section>

        <section class="about-languages" aria-labelledby="languages-title">
          <h3 id="languages-title">Idiomas</h3>
          <ul class="languages-list">
            {#each profile.languages as language (language)}
              <li>{language}</li>
            {/each}
          </ul>
        </section>
      </div>
    </div>
  </details>

  <p class="resume-hint">Detalhes completos no <a href={`${base}${profile.resume}`} download>currículo em PDF</a>.</p>
</section>

<style>
  .about { display: grid; gap: var(--space-5); }
  .about-intro {
    display: grid;
    grid-template-columns: minmax(0, .9fr) minmax(0, 1.1fr);
    gap: clamp(var(--space-6), 5vw, var(--space-12));
    align-items: end;
  }
  h2 {
    max-width: 12ch;
    font: 300 clamp(2.1rem, 3.2vw, 3rem) / 1.04 var(--font-display);
    letter-spacing: -.025em;
  }
  .about-copy {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: var(--space-5);
  }
  .about-copy p, .narrative-text p, .trajectory-content {
    color: var(--text-secondary);
    font-size: var(--text-sm);
    line-height: 1.6;
  }
  .about-details { border-top: 1px solid var(--border-subtle); }
  .about-details > summary {
    display: flex;
    justify-content: space-between;
    align-items: center;
    min-height: 48px;
    color: var(--text-secondary);
    cursor: pointer;
    list-style: none;
    font-size: var(--text-sm);
  }
  .about-details > summary::-webkit-details-marker { display: none; }
  .about-details > summary span {
    color: var(--accent-primary);
    font-size: 1.3rem;
    transition: rotate var(--motion-fast) var(--ease-enter);
  }
  .about-details[open] > summary span { rotate: 45deg; }
  .details-content { display: grid; gap: var(--space-8); padding-block: var(--space-3) var(--space-5); }
  .narrative-text { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: var(--space-5) var(--space-10); }
  .about-trajectory { display: grid; grid-template-columns: 10rem minmax(0, 1fr); gap: var(--space-5) var(--space-8); padding-top: var(--space-6); border-top: 1px solid var(--border-subtle); }
  h3 { font: 400 1.45rem / 1.2 var(--font-display); color: var(--text-primary); }
  .trajectory-content { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: var(--space-4) var(--space-8); }
  :global(.trajectory-content strong) { color: var(--text-primary); font-weight: 500; }
  :global(.trajectory-content p) { margin: 0; }
  :global(.trajectory-content p:first-child) { grid-column: 1 / -1; color: var(--text-muted); }
  .about-footer-details { display: grid; grid-template-columns: 1fr 1fr; gap: var(--space-8); }
  .about-education, .about-languages { display: grid; grid-template-columns: 9rem 1fr; gap: var(--space-5); align-items: start; padding-top: var(--space-5); border-top: 1px solid var(--border-subtle); }
  .about-education ul, .languages-list { display: grid; gap: var(--space-4); padding: 0; margin: 0; list-style: none; color: var(--text-secondary); font-size: var(--text-sm); }
  .about-education strong, .education-course, .education-meta { display: block; }
  .about-education strong { color: var(--text-primary); font-weight: 500; }
  .education-meta { margin-top: var(--space-1); color: var(--text-muted); font: var(--text-xs) / 1.5 var(--font-mono); }
  .resume-hint { color: var(--text-muted); font: var(--text-meta) / 1.6 var(--font-mono); }
  .resume-hint a { color: var(--accent-primary); text-decoration: underline; text-underline-offset: 3px; }
  @media (hover: hover) and (pointer: fine) {
    .about-details > summary:hover { color: var(--text-primary); }
    .about-details > summary:hover span { translate: 0 -1px; }
  }
  @media (max-width: 62.5rem) {
    .about-intro { grid-template-columns: minmax(0, .85fr) minmax(0, 1.15fr); gap: var(--space-6); }
    .about-copy { grid-template-columns: 1fr; gap: var(--space-3); }
    .about-trajectory { grid-template-columns: 8rem 1fr; gap: var(--space-4); }
    .about-education, .about-languages { grid-template-columns: 1fr; gap: var(--space-3); }
  }
  @media (max-width: 42.5rem) {
    .about-intro, .about-footer-details, .trajectory-content, .narrative-text { grid-template-columns: 1fr; }
    h2 { max-width: 16ch; }
    .about-trajectory { grid-template-columns: 1fr; }
    :global(.trajectory-content p:first-child) { grid-column: 1; }
  }
</style>
