<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="Eine süße interaktive Date-Einladung für Hannah mit Treffpunkt Am Dreiecksplatz." />
  <meta property="og:title" content="Hannah, eine kleine Frage an dich" />
  <meta property="og:description" content="Heute um 16 Uhr Am Dreiecksplatz: Käse-Corndogs, Eiskaffee und ein süßer Hund mit einer wichtigen Frage." />
  <meta property="og:type" content="website" />
  <title>date-invite-hannah-final</title>
  <link href="https://api.fontshare.com/v2/css?f[]=satoshi@400,500,700&f[]=boska@400,500,700&display=swap" rel="stylesheet">
  <style>
    :root, [data-theme="light"] {
      --text-xs: clamp(0.75rem, 0.7rem + 0.25vw, 0.875rem);
      --text-sm: clamp(0.875rem, 0.8rem + 0.35vw, 1rem);
      --text-base: clamp(1rem, 0.95rem + 0.25vw, 1.125rem);
      --text-lg: clamp(1.125rem, 1rem + 0.75vw, 1.5rem);
      --text-xl: clamp(1.5rem, 1.2rem + 1.25vw, 2.25rem);
      --text-2xl: clamp(2rem, 1.2rem + 2.5vw, 3.5rem);
      --text-hero: clamp(3rem, 0.5rem + 7vw, 6.2rem);
      --space-1: 0.25rem; --space-2: 0.5rem; --space-3: 0.75rem; --space-4: 1rem; --space-5: 1.25rem; --space-6: 1.5rem; --space-8: 2rem; --space-10: 2.5rem; --space-12: 3rem; --space-16: 4rem; --space-20: 5rem;
      --color-bg: #fff8f3; --color-surface: #fffdfb; --color-surface-2: #fff6ef; --color-surface-offset: #f8ece4; --color-border: #ebd7c9;
      --color-text: #35241f; --color-text-muted: #7f655c; --color-text-faint: #b5968c; --color-text-inverse: #fff8f2;
      --color-primary: #d26a8a; --color-primary-hover: #b95372; --color-primary-highlight: #f9dfe8; --color-accent: #8a5a44;
      --radius-sm: 0.375rem; --radius-lg: 1.25rem; --radius-xl: 1.75rem; --radius-full: 9999px;
      --shadow-sm: 0 4px 14px rgba(119, 76, 60, 0.08); --shadow-md: 0 18px 40px rgba(119, 76, 60, 0.14);
      --transition-interactive: 180ms cubic-bezier(0.16, 1, 0.3, 1);
      --font-body: 'Satoshi', 'Inter', sans-serif; --font-display: 'Boska', Georgia, serif; --content-default: 1120px;
    }
    [data-theme="dark"] {
      --color-bg: #1e1718; --color-surface: #271f20; --color-surface-2: #312729; --color-surface-offset: #392d30; --color-border: #4e3f42;
      --color-text: #f9ece7; --color-text-muted: #d2b6ad; --color-text-faint: #9c7f77; --color-text-inverse: #21191b;
      --color-primary: #f19bbb; --color-primary-hover: #f5adc8; --color-primary-highlight: #4d3640; --color-accent: #d4a58a;
      --shadow-sm: 0 4px 14px rgba(0,0,0,0.22); --shadow-md: 0 18px 40px rgba(0,0,0,0.34);
    }
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; -webkit-font-smoothing: antialiased; text-size-adjust: none; }
    body {
      min-height: 100dvh; font-family: var(--font-body); font-size: var(--text-base); line-height: 1.6; color: var(--color-text);
      background: radial-gradient(circle at 12% 10%, color-mix(in srgb, var(--color-primary) 13%, transparent), transparent 26%), radial-gradient(circle at 88% 18%, color-mix(in srgb, var(--color-accent) 12%, transparent), transparent 24%), radial-gradient(circle at 82% 82%, color-mix(in srgb, var(--color-primary) 10%, transparent), transparent 24%), var(--color-bg);
    }
    img, svg { display: block; max-width: 100%; height: auto; }
    a, button { transition: all var(--transition-interactive); }
    button { cursor: pointer; border: none; background: none; font: inherit; color: inherit; }
    :focus-visible { outline: 2px solid var(--color-primary); outline-offset: 3px; border-radius: var(--radius-sm); }
    .skip-link { position: absolute; left: var(--space-4); top: -3rem; background: var(--color-primary); color: var(--color-text-inverse); padding: var(--space-2) var(--space-4); border-radius: var(--radius-full); z-index: 100; }
    .skip-link:focus { top: var(--space-4); }
    .container { width: min(calc(100% - 2rem), var(--content-default)); margin-inline: auto; }
    .header { position: sticky; top: 0; z-index: 20; backdrop-filter: blur(14px); background: color-mix(in srgb, var(--color-bg) 84%, transparent); border-bottom: 1px solid color-mix(in srgb, var(--color-text) 10%, transparent); }
    .header-inner { display: flex; align-items: center; justify-content: space-between; gap: var(--space-4); padding: var(--space-4) 0; }
    .brand { display: inline-flex; align-items: center; gap: var(--space-3); text-decoration: none; color: var(--color-text); }
    .brand-mark { width: 2.85rem; height: 2.85rem; padding: 0.55rem; border-radius: 50%; background: var(--color-surface); border: 1px solid color-mix(in srgb, var(--color-text) 10%, transparent); box-shadow: var(--shadow-sm); }
    .brand-text { font-size: var(--text-sm); letter-spacing: 0.08em; text-transform: uppercase; color: var(--color-text-muted); }
    .theme-toggle { min-width: 44px; min-height: 44px; display: inline-grid; place-items: center; border-radius: 50%; background: var(--color-surface); border: 1px solid color-mix(in srgb, var(--color-text) 10%, transparent); box-shadow: var(--shadow-sm); }
    main { padding: clamp(var(--space-8), 6vw, var(--space-16)) 0 var(--space-16); }
    .hero { display: grid; gap: var(--space-8); align-items: center; min-height: calc(100dvh - 6rem); }
    .eyebrow { display: inline-flex; align-items: center; gap: var(--space-2); width: fit-content; padding: var(--space-2) var(--space-4); border-radius: var(--radius-full); background: var(--color-primary-highlight); color: var(--color-primary); font-size: var(--text-xs); letter-spacing: 0.08em; text-transform: uppercase; }
    .hero-copy h1 { margin-top: var(--space-5); font-family: var(--font-display); font-size: var(--text-hero); line-height: 0.94; max-width: 10ch; }
    .hero-copy p { margin-top: var(--space-5); max-width: 56ch; color: var(--color-text-muted); }
    .hero-actions, .pet-row, .answer-row { display: flex; flex-wrap: wrap; gap: var(--space-3); }
    .hero-actions { margin-top: var(--space-6); }
    .btn { min-height: 44px; padding: 0.9rem 1.25rem; border-radius: var(--radius-full); font-size: var(--text-sm); text-decoration: none; display: inline-flex; align-items: center; justify-content: center; gap: var(--space-2); }
    .btn-primary { background: var(--color-primary); color: var(--color-text-inverse); box-shadow: var(--shadow-md); }
    .btn-primary:hover { background: var(--color-primary-hover); transform: translateY(-1px); }
    .btn-secondary { background: var(--color-surface); color: var(--color-text); border: 1px solid color-mix(in srgb, var(--color-text) 10%, transparent); }
    .hero-card, .panel { background: linear-gradient(180deg, color-mix(in srgb, var(--color-surface) 94%, white), var(--color-surface-offset)); border: 1px solid color-mix(in srgb, var(--color-text) 10%, transparent); border-radius: var(--radius-xl); }
    .hero-card { padding: clamp(var(--space-6), 4vw, var(--space-10)); position: relative; overflow: hidden; box-shadow: var(--shadow-md); }
    .hero-card::after { content: ""; position: absolute; width: 12rem; height: 12rem; right: -3rem; bottom: -3rem; border-radius: 50%; background: color-mix(in srgb, var(--color-primary) 12%, transparent); filter: blur(10px); }
    .mini-note { color: var(--color-text-muted); font-size: var(--text-sm); margin-bottom: var(--space-4); }
    .schedule, .moments { display: grid; gap: var(--space-4); margin-top: var(--space-6); }
    .schedule-item, .moment { padding: var(--space-4); border-radius: var(--radius-lg); }
    .schedule-item { background: color-mix(in srgb, var(--color-surface-2) 90%, transparent); border: 1px solid color-mix(in srgb, var(--color-text) 10%, transparent); }
    .schedule-item strong { display: block; font-size: var(--text-lg); }
    .schedule-item span, .panel p, .moment p, .pet-meter { color: var(--color-text-muted); }
    .dog-card { margin-top: var(--space-6); padding: var(--space-5); border-radius: var(--radius-lg); background: color-mix(in srgb, var(--color-primary) 6%, var(--color-surface)); border: 1px dashed color-mix(in srgb, var(--color-primary) 45%, transparent); }
    .dog-stage { display: grid; place-items: center; min-height: 250px; margin-top: var(--space-4); padding: var(--space-4); border-radius: var(--radius-lg); background: color-mix(in srgb, var(--color-surface-2) 92%, transparent); overflow: hidden; }
    .dog-wrap { position: relative; width: min(320px, 100%); }
    .dog { width: 100%; transform-origin: center bottom; animation: floaty 4.5s ease-in-out infinite; }
    .dog.is-petting .ear-left, .dog.is-petting .ear-right { animation: earWiggle 0.5s ease-in-out infinite alternate; }
    .dog.is-petting .tail { animation: wag 0.24s ease-in-out infinite alternate; }
    .dog.is-excited { animation-duration: 1.8s; }
    .bubble { position: absolute; top: -1rem; right: 0.2rem; max-width: 14rem; padding: var(--space-3) var(--space-4); border-radius: 1rem 1rem 0.3rem 1rem; background: var(--color-surface); color: var(--color-text); border: 1px solid color-mix(in srgb, var(--color-text) 10%, transparent); box-shadow: var(--shadow-sm); font-size: var(--text-sm); }
    .pet-meter { font-size: var(--text-sm); margin-top: var(--space-3); }
    .section { padding: clamp(var(--space-12), 8vw, var(--space-20)) 0; }
    .story-layout { display: grid; gap: var(--space-6); }
    .panel { padding: clamp(var(--space-6), 4vw, var(--space-8)); box-shadow: var(--shadow-sm); }
    .panel h2, .panel h3 { font-family: var(--font-display); line-height: 1.05; }
    .panel h2 { font-size: var(--text-2xl); margin-bottom: var(--space-4); }
    .panel h3 { font-size: var(--text-xl); margin-bottom: var(--space-3); }
    .moment { background: var(--color-surface-offset); }
    .moment-title { display: block; margin-bottom: var(--space-2); font-size: var(--text-sm); letter-spacing: 0.08em; text-transform: uppercase; color: var(--color-primary); }
    .question-box { text-align: center; }
    .question-box p { margin-inline: auto; max-width: 36ch; }
    .answer-row { justify-content: center; margin-top: var(--space-6); }
    .response { margin-top: var(--space-5); min-height: 3rem; color: var(--color-primary); font-size: var(--text-lg); font-weight: 700; }
    .footer { padding: 0 0 var(--space-10); color: var(--color-text-faint); text-align: center; font-size: var(--text-sm); }
    @keyframes floaty { 0%,100% { transform: translateY(0) rotate(-1deg); } 50% { transform: translateY(-8px) rotate(1deg); } }
    @keyframes wag { from { transform: rotate(12deg); } to { transform: rotate(-18deg); } }
    @keyframes earWiggle { from { transform: rotate(0deg); } to { transform: rotate(6deg); } }
    @media (min-width: 940px) { .hero { grid-template-columns: 1.05fr 0.95fr; } .story-layout { grid-template-columns: 1.1fr 0.9fr; } .moments { grid-template-columns: repeat(2, 1fr); } }
    @media (prefers-reduced-motion: reduce) { *, *::before, *::after { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; } html { scroll-behavior: auto; } }
  </style>
</head>
<body>
  <a class="skip-link" href="#content">Zum Inhalt springen</a>
  <header class="header">
    <div class="container header-inner">
      <a class="brand" href="#top" aria-label="Zurück zum Anfang">
        <span class="brand-mark" aria-hidden="true"><svg viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M19 15C15 15 12 18 12 22C12 29 19 32 25 38C28 41 30 44 32 48C34 44 36 41 39 38C45 32 52 29 52 22C52 18 49 15 45 15C39 15 35 19 32 23C29 19 25 15 19 15Z" fill="currentColor"/><circle cx="22" cy="17" r="4" fill="currentColor" opacity="0.18"/><circle cx="42" cy="17" r="4" fill="currentColor" opacity="0.18"/></svg></span>
        <span class="brand-text">Hannah & eine süße Frage</span>
      </a>
      <button class="theme-toggle" type="button" data-theme-toggle aria-label="Farbschema wechseln"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/></svg></button>
    </div>
  </header>
  <main id="content" class="container">
    <section class="hero" id="top">
      <div class="hero-copy">
        <span class="eyebrow">Heute · 25.06.2026 · 16:00 Uhr · Am Dreiecksplatz</span>
        <h1>Hannah, hättest du Lust auf Käse-Corndogs und einen Eiskaffee mit mir?</h1>
        <p>Nach der Arbeit würde ich dich unglaublich gern auf ein kleines, süßes Date entführen: Wir treffen uns heute um 16:00 Uhr Am Dreiecksplatz, essen zusammen Käse-Corndogs und trinken danach noch gemütlich einen Eiskaffee — mit ein bisschen Zeit nur für uns.</p>
        <div class="hero-actions">
          <a class="btn btn-primary" href="#frage">Zur Frage</a>
          <a class="btn btn-secondary" href="#plan">Unser Plan</a>
        </div>
      </div>
      <aside class="hero-card" aria-label="Interaktiver Hund mit Date-Botschaft">
        <p class="mini-note">Ganz wichtiger Überbringer dieser Nachricht</p>
        <h2 style="font-family: var(--font-display); font-size: var(--text-2xl); line-height: 1; max-width: 10ch;">Ein kleiner Hund möchte dir ebenfalls etwas sagen.</h2>
        <div class="dog-card">
          <p class="mini-note" style="margin-bottom:0;">Tipp: Streichle ihn mit dem Button.</p>
          <div class="dog-stage">
            <div class="dog-wrap">
              <div class="bubble" id="dogBubble">"Hannah, sag bitte ja."</div>
              <svg class="dog" id="dog" viewBox="0 0 320 240" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Ein süßer cartoonartiger Hund">
                <ellipse cx="160" cy="214" rx="84" ry="16" fill="rgba(0,0,0,0.08)"/>
                <path class="tail" d="M237 134C261 118 275 142 262 157" stroke="#8a5a44" stroke-width="12" stroke-linecap="round" fill="none" transform-origin="237px 134px"/>
                <ellipse cx="162" cy="144" rx="72" ry="56" fill="#c68b61"/>
                <ellipse cx="162" cy="150" rx="54" ry="42" fill="#f4dfc9"/>
                <ellipse cx="122" cy="76" rx="28" ry="34" fill="#c68b61" class="ear-left" transform-origin="122px 76px"/>
                <ellipse cx="200" cy="76" rx="28" ry="34" fill="#c68b61" class="ear-right" transform-origin="200px 76px"/>
                <circle cx="160" cy="88" r="54" fill="#d79a6f"/>
                <ellipse cx="160" cy="106" rx="34" ry="24" fill="#f7e6d5"/>
                <circle cx="140" cy="86" r="5" fill="#35241f"/>
                <circle cx="180" cy="86" r="5" fill="#35241f"/>
                <ellipse cx="160" cy="99" rx="8" ry="6" fill="#35241f"/>
                <path d="M152 110C156 116 164 116 168 110" stroke="#35241f" stroke-width="4" stroke-linecap="round" fill="none"/>
                <circle cx="126" cy="98" r="6" fill="#efa6b8" opacity="0.6"/>
                <circle cx="194" cy="98" r="6" fill="#efa6b8" opacity="0.6"/>
                <rect x="112" y="178" width="16" height="34" rx="8" fill="#8a5a44"/>
                <rect x="138" y="178" width="16" height="34" rx="8" fill="#8a5a44"/>
                <rect x="176" y="178" width="16" height="34" rx="8" fill="#8a5a44"/>
                <rect x="202" y="178" width="16" height="34" rx="8" fill="#8a5a44"/>
                <path d="M142 58C147 48 154 44 160 44C166 44 173 48 178 58" stroke="#8a5a44" stroke-width="8" stroke-linecap="round" fill="none"/>
                <path d="M126 135C135 130 144 127 160 127C176 127 185 130 194 135" stroke="#8a5a44" stroke-width="8" stroke-linecap="round" fill="none" opacity="0.7"/>
              </svg>
            </div>
          </div>
          <div class="pet-row">
            <button class="btn btn-primary" type="button" id="petBtn">Hund streicheln</button>
            <button class="btn btn-secondary" type="button" id="treatBtn">Snack geben</button>
          </div>
          <div class="pet-meter" id="petMeter">Aktueller Zustand: wartet gespannt auf Hannahs Antwort.</div>
        </div>
      </aside>
    </section>
    <section class="section" id="plan">
      <div class="story-layout">
        <article class="panel">
          <h2>Der Plan für heute</h2>
          <p>Ganz unkompliziert und genau deshalb schön: Wir treffen uns heute, am 25.06.2026 um 16 Uhr nach der Arbeit Am Dreiecksplatz, holen uns zusammen Käse-Corndogs und ziehen danach noch weiter auf einen Eiskaffee.</p>
          <div class="schedule">
            <div class="schedule-item"><strong>16:00 Uhr · Treffen Am Dreiecksplatz</strong><span>Wir treffen uns Am Dreiecksplatz und starten entspannt in unseren kleinen Nachmittagsabend.</span></div>
            <div class="schedule-item"><strong>Erster Stop · Käse-Corndogs</strong><span>Etwas Warmes, Herzhaftes und ziemlich gefährlich lecker.</span></div>
            <div class="schedule-item"><strong>Danach · Eiskaffee</strong><span>Zum Runterkommen, Quatschen und damit der Moment noch ein bisschen länger bleibt.</span></div>
          </div>
        </article>
        <aside class="panel">
          <h3>Warum ich genau dich frage</h3>
          <p>Weil sich diese Idee mit dir direkt besser anfühlt. Nicht geschniegelt, nicht kompliziert, sondern süß, entspannt und genau die Art von Date, bei der man einfach gern zusammen Zeit verbringt.</p>
        </aside>
      </div>
    </section>
    <section class="section">
      <div class="panel">
        <h2>Warum das ein gutes Date wird</h2>
        <div class="moments">
          <div class="moment"><span class="moment-title">Lecker</span><p>Käse-Corndogs sind schon mal ein sehr starkes Argument.</p></div>
          <div class="moment"><span class="moment-title">Entspannt</span><p>Kein großes Programm, kein Druck, einfach ein schöner Plan nach der Arbeit.</p></div>
          <div class="moment"><span class="moment-title">Süß</span><p>Ein Eiskaffee danach ist praktisch die offizielle Verlängerung für gute Gespräche.</p></div>
          <div class="moment"><span class="moment-title">Wichtig</span><p>Und weil ich wirklich gern genau diesen Nachmittag mit dir verbringen würde.</p></div>
        </div>
      </div>
    </section>
    <section class="section" id="frage">
      <div class="panel question-box">
        <h2>Also, Hannah … gehst du heute mit mir auf dieses Date?</h2>
        <p>Der Hund ist optimistisch. Ich übrigens auch.</p>
        <div class="answer-row">
          <button class="btn btn-primary" id="yesBtn" type="button">Ja, sehr gern 💗</button>
          <button class="btn btn-secondary" id="maybeBtn" type="button">Das ist wirklich süß</button>
        </div>
        <div class="response" id="response" aria-live="polite"></div>
      </div>
    </section>
  </main>
  <footer class="footer">Mit Herz, Käse-Corndog-Energie und einem sehr motivierten Hund gebaut.</footer>
  <script>
    (function () {
      const toggle = document.querySelector('[data-theme-toggle]');
      const root = document.documentElement;
      let theme = window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light';
      root.setAttribute('data-theme', theme);
      const renderIcon = () => {
        toggle.innerHTML = theme === 'dark'
          ? '<svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="5"/><path d="M12 1v2M12 21v2M4.22 4.22l1.42 1.42M18.36 18.36l1.42 1.42M1 12h2M21 12h2M4.22 19.78l1.42-1.42M18.36 5.64l1.42-1.42"/></svg>'
          : '<svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/></svg>';
      };
      renderIcon();
      toggle.addEventListener('click', function () { theme = theme === 'dark' ? 'light' : 'dark'; root.setAttribute('data-theme', theme); renderIcon(); });
      const dog = document.getElementById('dog');
      const bubble = document.getElementById('dogBubble');
      const petMeter = document.getElementById('petMeter');
      const response = document.getElementById('response');
      let pets = 0;
      const petLines = ['"Hannah, sag bitte ja."','"Treffen Am Dreiecksplatz klingt doch nach einem Ja."','"Ich bin nur ein Hund, aber das wirkt nach einem Top-Date."','"Bitte klicken Sie auf Ja. Wuff."'];
      document.getElementById('petBtn').addEventListener('click', function () { pets += 1; dog.classList.add('is-petting', 'is-excited'); bubble.textContent = petLines[pets % petLines.length]; petMeter.textContent = 'Streicheleinheiten gesammelt: ' + pets + ' · Der Hund wird immer überzeugter.'; setTimeout(() => dog.classList.remove('is-petting'), 900); setTimeout(() => dog.classList.remove('is-excited'), 1500); });
      document.getElementById('treatBtn').addEventListener('click', function () { dog.classList.add('is-petting', 'is-excited'); bubble.textContent = '"Snack erhalten. Urteil: Hannah sollte definitiv Am Dreiecksplatz auftauchen."'; petMeter.textContent = 'Snack-Level: maximal. Schwanzwedeln ebenfalls.'; setTimeout(() => dog.classList.remove('is-petting'), 1000); setTimeout(() => dog.classList.remove('is-excited'), 1600); });
      document.getElementById('yesBtn').addEventListener('click', function () { response.textContent = 'Perfekt. Dann freue ich mich auf heute um 16 Uhr Am Dreiecksplatz mit dir. 💗'; bubble.textContent = '"Sie hat Ja gesagt! Ich wiederhole: Sie hat Ja gesagt!"'; petMeter.textContent = 'Der Hund führt gerade einen kleinen Freudentanz auf.'; dog.classList.add('is-petting', 'is-excited'); const subject = encodeURIComponent('Zusage zum Date'); const body = encodeURIComponent('Hi Simon,\n\nja, sehr gern — ich bin heute um 16:00 Uhr dabei.\n\nLiebe Grüße'); window.location.href = `mailto:simon.halley@outlook.de?subject=${subject}&body=${body}`; });
      document.getElementById('maybeBtn').addEventListener('click', function () { response.textContent = 'Das ist schon mal ein sehr gutes Zeichen — ich hoffe auf ein süßes Ja Am Dreiecksplatz.'; bubble.textContent = '"Das zählt mindestens als flauschiges Vielleicht."'; petMeter.textContent = 'Der Hund bleibt zuversichtlich und ausgesprochen charmant.'; dog.classList.add('is-petting'); setTimeout(() => dog.classList.remove('is-petting'), 1200); });
    })();
  </script>
</body>
</html>
