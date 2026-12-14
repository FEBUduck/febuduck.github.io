---
layout: page
title: Adopt a Recruit
share-description: Pick your favorite Oregon football recruit, create a personalized FEBU Adopt-A-Recruit card, and share your pick with the Ducks community!
---

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Oswald:wght@400;500;700&display=swap" rel="stylesheet">

<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>

<style>

:root {
    --oregon-green: #154733;
    --oregon-yellow: #FEE123;
    --dark-bg: #0A0A0A;
}

/* ---------- Layout ---------- */

.febu-container {
    width: 100%;
    max-width: 1400px;
    margin: 0 auto;
    font-family: 'Oswald', sans-serif;
}

.febu-controls {
    display: flex;
    flex-wrap: wrap;
    gap: 1rem;
    margin-bottom: 2rem;
}

.febu-controls-group {
    display: flex;
    flex-direction: column;
}

.febu-controls label {
    font-weight: 700;
    margin-bottom: 6px;
}

.febu-controls select,
.febu-controls input {
    padding: 12px;
    font-size: 1rem;
    min-width: 250px;
}

#downloadCardBtn {
    padding: 12px 20px;
    border: none;
    border-radius: 6px;
    cursor: pointer;
    font-family: inherit;
    font-size: 1rem;
    font-weight: 700;
    color: white;
    background: var(--oregon-green);
    transition: 0.2s;
}

#downloadCardBtn:hover:not(:disabled) {
    filter: brightness(115%);
}

#downloadCardBtn:disabled {
    opacity: 0.45;
    cursor: not-allowed;
}

/* ---------- Card ---------- */

.febu-card {
    width: 100%;
    background: var(--dark-bg);
    color: white;
    border: 4px solid var(--oregon-green);
    overflow: hidden;
    border-radius: 10px;
    font-family: 'Oswald', sans-serif;
}

.febu-card .card-header {
    background: var(--oregon-green);
    padding: 1.25rem 2rem;
    font-size: clamp(2rem, 4vw, 3.5rem);
    font-weight: 700;
}

.febu-card .card-main {
    display: flex;
    flex-direction: row;
    align-items: stretch;
}

/* Fix #1: widths now agree (40 / 60), matching export mode */
.febu-card .photo-section {
    width: 40%;
    min-width: 40%;
    flex-shrink: 0;
    min-height: 320px;
    background-color: #222;
    background-size: cover;
    background-position: center top;
    background-repeat: no-repeat;
}

.febu-card .info-section {
    width: 60%;
    padding: 2rem;
}

.febu-card .info-section h2 {
    margin: 0;
    font-size: clamp(2.5rem, 6vw, 5rem);
    line-height: .95;
    color: white;
}

.febu-card .stars {
    color: var(--oregon-yellow);
    font-size: clamp(1.8rem, 3vw, 3rem);
    margin-top: .75rem;
    margin-bottom: 2rem;
}

.febu-card .field {
    margin-bottom: 1.25rem;
}

.febu-card .field strong {
    display: block;
    color: var(--oregon-yellow);
    font-size: clamp(1rem, 1.5vw, 1.5rem);
    margin-bottom: 4px;
}

.febu-card .field span {
    display: block;
    font-size: clamp(1.25rem, 2vw, 2.5rem);
}

.febu-card .card-footer {
    background: var(--oregon-green);
    text-align: center;
    padding: 1rem;
    font-size: clamp(1rem, 1.5vw, 1.5rem);
}

/* ---------- Export mode (applied only to an offscreen clone) ---------- */

.febu-card.export-mode {
    width: 1200px !important;
    height: 675px !important;
    max-width: none !important;
    display: flex;
    flex-direction: column;
}

.export-mode .card-main {
    flex: 1 1 auto;
    min-height: 0;
}

.export-mode .photo-section {
    width: 40%;
    min-width: 40%;
    min-height: 0;
}

.export-mode .info-section {
    width: 60%;
    padding: 1.5rem;
}

.export-mode .info-section h2 {
    font-size: 3rem;
    line-height: .95;
    margin-bottom: .75rem;
}

.export-mode .stars {
    font-size: 2rem;
    margin-top: .5rem;
    margin-bottom: 1.25rem;
}

.export-mode .field {
    margin-bottom: .75rem;
}

.export-mode .field strong {
    font-size: 1rem;
}

.export-mode .field span {
    font-size: 1.35rem;
    line-height: 1.2;
}

.export-mode .card-header {
    font-size: 2rem;
    padding: 1rem 2rem;
}

.export-mode .card-footer {
    font-size: 1rem;
    padding: .75rem;
}

/* Fix #2: the export clone lives offscreen so the visible card never jumps */
.febu-export-stage {
    position: fixed;
    top: 0;
    left: -10000px;
    pointer-events: none;
}

/* ---------- Mobile ---------- */

@media (max-width: 768px) {

    .febu-controls {
        flex-direction: column;
    }

    .febu-controls select,
    .febu-controls input,
    #downloadCardBtn {
        width: 100%;
    }

    .febu-card .info-section {
        padding: 1rem;
    }

    .febu-card .field span {
        font-size: 1.2rem;
    }
}

</style>

<div class="febu-container">

    <h1>🦆 FEBU Adopt-A-Recruit</h1>

    <div class="febu-controls">

        <div class="febu-controls-group">
            <label for="recruitSelect">Select Recruit</label>
            <select id="recruitSelect">
                <option value="">Choose a Recruit</option>
            </select>
        </div>

        <div class="febu-controls-group">
            <label for="usernameInput">Username</label>
            <input
                type="text"
                id="usernameInput"
                placeholder="Enter your username">
        </div>

        <div class="febu-controls-group">
            <label>&nbsp;</label>
            <!-- Fix #4: disabled until a recruit is chosen -->
            <button id="downloadCardBtn" disabled>
                📥 Download Card
            </button>
        </div>

    </div>

    <div id="card" class="febu-card">

        <div class="card-header">
            FEBU ADOPT-A-RECRUIT
        </div>

        <div class="card-main">

            <!-- Fix #8: background-image instead of <img object-fit>, which html2canvas renders more reliably -->
            <div
                class="photo-section"
                id="playerImage"
                role="img"
                aria-label="Recruit photo"></div>

            <div class="info-section">

                <h2 id="playerName">Select a Recruit</h2>

                <div class="stars" id="playerStars">★★★★★</div>

                <div class="field">
                    <strong>Position</strong>
                    <span id="playerPosition">-</span>
                </div>

                <div class="field">
                    <strong>High School</strong>
                    <span id="playerSchool">-</span>
                </div>

                <div class="field">
                    <strong>Location</strong>
                    <span id="playerLocation">-</span>
                </div>

                <div class="field">
                    <strong>Adopted By</strong>
                    <span id="playerOwner">Your Username</span>
                </div>

            </div>

        </div>

        <div class="card-footer">
            FEBUDucks.com • #GoDucks
        </div>

    </div>

</div>

<script>

const PLACEHOLDER_IMAGE =
  'https://placehold.co/600x800/222222/ffffff?text=Recruit+Photo';

const DEFAULTS = {
  name: 'Select a Recruit',
  stars: '★★★★★',
  position: '-',
  school: '-',
  location: '-',
  owner: 'Your Username'
};

let recruits = [];

const recruitSelect  = document.getElementById('recruitSelect');
const usernameInput  = document.getElementById('usernameInput');
const downloadBtn    = document.getElementById('downloadCardBtn');
const cardEl         = document.getElementById('card');
const playerImageEl  = document.getElementById('playerImage');

function setImage(url) {
  playerImageEl.style.backgroundImage = 'url(' + JSON.stringify(url) + ')';
}

// Fix #5: one place to put the card back to its default state
function resetCard() {
  document.getElementById('playerName').textContent     = DEFAULTS.name;
  document.getElementById('playerStars').textContent    = DEFAULTS.stars;
  document.getElementById('playerPosition').textContent = DEFAULTS.position;
  document.getElementById('playerSchool').textContent   = DEFAULTS.school;
  document.getElementById('playerLocation').textContent = DEFAULTS.location;
  setImage(PLACEHOLDER_IMAGE);
}

resetCard();

fetch('{{ "/assets/data/recruits.json" | relative_url }}')
  .then(response => response.json())
  .then(data => {

    recruits = data;

    data.forEach((recruit, index) => {
      const option = document.createElement('option');
      option.value = index;
      option.textContent = recruit.name;
      recruitSelect.appendChild(option);
    });

  })
  .catch(error => {
    console.error('Error loading recruits:', error);
  });

recruitSelect.addEventListener('change', () => {

  const recruit = recruits[recruitSelect.value];

  if (!recruit) {
    resetCard();
    downloadBtn.disabled = true;
    return;
  }

  document.getElementById('playerName').textContent     = recruit.name;
  document.getElementById('playerPosition').textContent = recruit.position;
  document.getElementById('playerSchool').textContent   = recruit.highSchool;
  document.getElementById('playerLocation').textContent = recruit.location;
  document.getElementById('playerStars').textContent    = '★'.repeat(recruit.stars);
  setImage(recruit.image || PLACEHOLDER_IMAGE);

  downloadBtn.disabled = false;

});

usernameInput.addEventListener('input', () => {
  document.getElementById('playerOwner').textContent =
    usernameInput.value.trim() || DEFAULTS.owner;
});

/* ---------- Export helpers ---------- */

// Preloads the image with CORS enabled so we can catch a blocked host
// before html2canvas silently drops it from the PNG.
function preloadImage(url) {
  return new Promise((resolve, reject) => {
    const img = new Image();
    img.crossOrigin = 'anonymous';
    img.onload = () => resolve(img);
    img.onerror = () => reject(new Error('Image failed to load: ' + url));
    img.src = url;
  });
}

// Fix #6: iPadOS 13+ reports itself as a Mac, so also check for touch support
function isIOSDevice() {
  return /iPad|iPhone|iPod/.test(navigator.userAgent) ||
    (navigator.platform === 'MacIntel' && navigator.maxTouchPoints > 1);
}

function triggerDownload(blob, filename) {
  const url  = URL.createObjectURL(blob);
  const link = document.createElement('a');

  link.href = url;
  link.download = filename;
  link.style.display = 'none';

  document.body.appendChild(link);
  link.click();

  setTimeout(() => {
    document.body.removeChild(link);
    URL.revokeObjectURL(url);
  }, 100);
}

function canvasToBlob(canvas) {
  return new Promise(resolve => canvas.toBlob(resolve, 'image/png'));
}

downloadBtn.addEventListener('click', async () => {

  const recruit = recruits[recruitSelect.value];
  if (!recruit) return;

  const originalLabel = downloadBtn.textContent;
  downloadBtn.disabled = true;
  downloadBtn.textContent = 'Generating...';

  let stage;

  try {

    // Fix #3: make sure Oswald is loaded before capturing
    await document.fonts.ready;

    // Make sure the photo is available with CORS before we render
    await preloadImage(recruit.image || PLACEHOLDER_IMAGE);

    // Fix #2: render an offscreen clone so the on-screen card never resizes
    const clone = cardEl.cloneNode(true);
    clone.removeAttribute('id');
    clone.querySelectorAll('[id]').forEach(el => el.removeAttribute('id'));
    clone.classList.add('export-mode');

    stage = document.createElement('div');
    stage.className = 'febu-export-stage';
    stage.appendChild(clone);
    document.body.appendChild(stage);

    // Let the browser lay out the clone (and fonts) before capture
    await new Promise(r => requestAnimationFrame(() => requestAnimationFrame(r)));

    const canvas = await html2canvas(clone, {
      scale: 2,
      useCORS: true,
      allowTaint: false,
      backgroundColor: '#0A0A0A',
      logging: false,
      scrollX: 0,
      scrollY: 0
    });

    const blob = await canvasToBlob(canvas);

    if (!blob) {
      alert('Unable to generate image.');
      return;
    }

    const safeName = recruit.name
      .trim()
      .replace(/[^a-zA-Z0-9]+/g, '-')
      .replace(/^-+|-+$/g, '')
      .toLowerCase();

    const file = new File(
      [blob],
      safeName + '-adopt-a-recruit.png',
      { type: 'image/png' }
    );

    // iOS / iPadOS: use the native share sheet so the image can be saved to Photos
    if (
      isIOSDevice() &&
      navigator.share &&
      navigator.canShare &&
      navigator.canShare({ files: [file] })
    ) {
      try {
        await navigator.share({
          files: [file],
          title: 'FEBU Adopt-A-Recruit Card'
        });
        return;
      } catch (err) {
        if (err && err.name === 'AbortError') {
          // User dismissed the share sheet: nothing more to do
          return;
        }
        console.log('Share failed, falling back to download', err);
      }
    }

    // Desktop / Android / fallback
    triggerDownload(blob, file.name);

  } catch (error) {

    console.error(error);

    alert(
      'Unable to generate image. Check that recruit images allow cross-origin access.'
    );

  } finally {

    if (stage && stage.parentNode) {
      stage.parentNode.removeChild(stage);
    }

    downloadBtn.textContent = originalLabel;
    downloadBtn.disabled = !recruits[recruitSelect.value];

  }

});

</script>
