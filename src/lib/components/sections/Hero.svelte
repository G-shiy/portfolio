<script lang="ts">
  import { base } from '$app/paths';
  import Arrow from '$lib/components/ui/Arrow.svelte';

  const portraitSources = {
    original: `${base}/images/gustavo-portrait.webp`,
    studyA: `${base}/images/gustavo-frame-study-a.webp`,
    studyB: `${base}/images/gustavo-frame-study-b.webp`,
  } as const;

  const duneLandscape = "                                                  .-''''-.\n                                                 /        \\\n                                                 |        |\n                                                 \\        /\n                           _                      '-.__.-'\n                        _.' '-._                                  _.._\n                    _.-'        '-._                         _.-''    '-._\n              __..-'                '--..__             _..-'             '-.\n       __..--'                             ''--..___..-'                     '._\n  _..-'              _..--''--.._                                              '.\n-'           __..--''            ''--..__           _..---.._\n      __..--'                           ''--..__.-'         ''--..__\n..--''       .   .        .       .                                  ''--..___\n       .          .   .       .          .       .     .        .             '''\n .         .                       .        .             .         .    .\n";

  let currentPortrait = $state<keyof typeof portraitSources>('original');
  let portraitSrc = $derived(portraitSources[currentPortrait]);

  function showRandomPortrait() {
    currentPortrait = Math.random() < 0.5 ? 'studyA' : 'studyB';
  }

  function handlePortraitPointerEnter(event: PointerEvent) {
    if (event.pointerType === 'mouse') showRandomPortrait();
  }

  function restoreOriginalPortrait() {
    currentPortrait = 'original';
  }
</script>
<section class="hero container" id="inicio" aria-labelledby="name">
  <div class="hero-layout">
    <p class="role-line">Engenharia de software</p>
    <h1 id="name">Gustavo <em>Siqueira</em></h1>
    <div class="intro">
      <p class="hero-tagline">Trabalho com backend, automação e infraestrutura.</p>
      <p class="hero-copy">Gosto de entender como os sistemas funcionam. Hoje estudo DevOps, SRE e Platform Engineering.</p>
      <div class="actions">
        <a class="button" href="#projetos">Ver projetos <Arrow /></a>
        <a class="text-link" href="https://github.com/G-shiy" target="_blank" rel="noopener">GitHub <Arrow diagonal /></a>
      </div>
    </div>
    <figure class="hero-photo-figure">
      <button
        type="button"
        class="hero-photo-frame"
        aria-label="Ver uma versão artística do retrato de Gustavo Siqueira"
        onpointerenter={handlePortraitPointerEnter}
        onpointerleave={restoreOriginalPortrait}
        onfocus={showRandomPortrait}
        onblur={restoreOriginalPortrait}
        onclick={showRandomPortrait}
      >
        <img src={portraitSrc} alt="Retrato de Gustavo Siqueira." class="hero-photo"
          loading="eager" decoding="async" fetchpriority="high" width="1254" height="1254" />
      </button>
    </figure>

    <div class="desert-horizon" aria-hidden="true">
      <pre class="ascii-art">{duneLandscape}</pre>
    </div>
  </div>
</section>

<style>
  .hero {
    position: relative;
    padding-block: clamp(1.5rem, 4vw, 3.25rem) 0;
  }

  .hero-layout {
    display: grid;
    grid-template-columns: minmax(0, 1.35fr) minmax(0, .9fr);
    grid-template-areas: "role portrait" "name portrait" "intro portrait";
    column-gap: clamp(2rem, 6vw, 6rem);
    align-content: center;
    position: relative;
    isolation: isolate;
    padding-bottom: 0;
  }

  .role-line {
    grid-area: role;
    align-self: end;
    margin-bottom: var(--space-4);
    color: var(--accent-primary);
    font: var(--text-meta)/1.5 var(--font-mono);
    letter-spacing: .08em;
    text-transform: uppercase;
  }

  h1 {
    grid-area: name;
    align-self: end;
    font: 300 clamp(4.25rem, 7.8vw, 7rem)/.9 var(--font-display);
    letter-spacing: -.055em;
  }

  h1 em {
    display: block;
    font-weight: inherit;
    color: var(--accent-primary);
  }

  .intro { grid-area: intro; }
  .hero-tagline {
    margin-top: var(--space-5);
    color: var(--text-primary);
    font-size: var(--text-lg);
    line-height: 1.4;
  }
  .hero-copy {
    max-width: 48ch;
    margin-top: var(--space-2);
    color: var(--text-secondary);
    font-size: var(--text-md);
    line-height: 1.55;
  }
  .actions { margin-top: var(--space-5); }

  .hero-photo-figure {
    grid-area: portrait;
    align-self: center;
    justify-self: center;
    width: min(100%, 21rem);
  }
  .hero-photo-frame {
    display: block;
    width: 100%;
    aspect-ratio: 5 / 6;
    padding: clamp(5px, .7vw, 9px);
    appearance: none;
    cursor: pointer;
    background:
      repeating-linear-gradient(92deg, transparent 0 5px, rgb(230 207 174 / .04) 5px 6px),
      linear-gradient(125deg, #48382b, #271e17 34%, #38291e 75%, #201915);
    border: 1px solid var(--border-strong);
    outline: 1px solid rgb(201 154 119 / .26);
    outline-offset: -4px;
    box-shadow: var(--shadow-panel);
  }
  .hero-photo-frame:focus-visible { outline: 2px solid var(--focus-ring); outline-offset: 4px; }
  .hero-photo {
    display: block;
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: center 30%;
    background: var(--surface-raised);
  }

  .desert-horizon {
    grid-column: 1 / -1;
    display: flex;
    justify-content: center;
    min-width: 0;
    margin-top: var(--space-5);
    overflow: hidden;
    pointer-events: none;
  }
  .ascii-art {
    margin: 0;
    font-family: "JetBrains Mono", monospace;
    font-size: clamp(5px, 1.2vw, 12px);
    line-height: 1;
    letter-spacing: 0;
    white-space: pre;
    color: #B39A70;
    opacity: 0.8;
    user-select: none;
  }

  @media (prefers-reduced-motion: no-preference) {
    h1, .hero-photo-figure { animation: settle var(--motion-reveal) var(--ease-enter) backwards; }
    .hero-photo-figure { animation-delay: var(--motion-instant); }
  }
  @keyframes settle {
    from { opacity: .8; transform: translateY(5px); }
    to { opacity: 1; transform: none; }
  }

  @media (max-width: 42.5rem) {
    .hero-layout {
      grid-template-columns: minmax(0, 1fr) minmax(5.5rem, 33%);
      grid-template-areas: "role role" "name portrait" "intro intro";
      gap: var(--space-3) var(--space-2);
      align-items: center;
    }
    .role-line { margin-bottom: 0; }
    h1 { font-size: clamp(3.15rem, 12.5vw, 5rem); align-self: center; }
    .hero-photo-figure { width: min(100%, 9.5rem); justify-self: end; }
    .hero-tagline { margin-top: var(--space-2); }
    .hero-copy { max-width: 44ch; }
    .ascii-art { font-size: clamp(5px, 1.45vw, 9px); }
  }
</style>
