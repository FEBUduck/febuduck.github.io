---
layout: page
title: Adopt a Recruit
share-description: Pick your favorite Oregon football recruit, create a personalized FEBU Adopt-A-Recruit card, and share your pick with the Ducks community!
---

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Oswald:wght@400;500;700&display=swap" rel="stylesheet">

<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>

<style>

:root {
    --oregon-green: #154733;
    --oregon-yellow: #FEE123;
    --dark-bg: #0A0A0A;
}

.container {
    width: 100%;
    max-width: 1400px;
    margin: 0 auto;
    font-family: 'Oswald', sans-serif;
}

.controls {
    display: flex;
    flex-wrap: wrap;
    gap: 1rem;
    margin-bottom: 2rem;
}

.controls-group {
    display: flex;
    flex-direction: column;
}

.controls label {
    font-weight: 700;
    margin-bottom: 6px;
}

.controls select,
.controls input {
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

#downloadCardBtn:hover {
    filter: brightness(115%);
}

#card {
    width: 100%;
    background: var(--dark-bg);
    color: white;
    border: 4px solid var(--oregon-green);
    overflow: hidden;
    border-radius: 10px;
}

.card-header {
    background: var(--oregon-green);
    padding: 1.25rem 2rem;
    font-size: clamp(2rem, 4vw, 3.5rem);
    font-weight: 700;
}

.card-main {
    display: flex;
    flex-direction: row;
    align-items: stretch;
}

.photo-section {
    width: 35%;
    min-width: 40%;
    background: #222;
}

.photo-section img {
 width: 100%;
 height: 100%;
 object-fit: cover;
 object-position: center top;
 display: block;
}

.info-section {
    width: 65%;
    padding: 2rem;
}

.info-section h2 {
    margin: 0;
    font-size: clamp(2.5rem, 6vw, 5rem);
    line-height: .95;
}

.stars {
    color: var(--oregon-yellow);
    font-size: clamp(1.8rem, 3vw, 3rem);
    margin-top: .75rem;
    margin-bottom: 2rem;
}

.field {
    margin-bottom: 1.25rem;
}

.field strong {
    display: block;
    color: var(--oregon-yellow);
    font-size: clamp(1rem, 1.5vw, 1.5rem);
    margin-bottom: 4px;
}

.field span {
    display: block;
    font-size: clamp(1.25rem, 2vw, 2.5rem);
}

.card-footer {
    background: var(--oregon-green);
    text-align: center;
    padding: 1rem;
    font-size: clamp(1rem, 1.5vw, 1.5rem);
}

.export-mode {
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
 height: auto;
 position: relative;
 overflow: hidden;
 flex-shrink: 0;
}

.export-mode .photo-section img {
 position: absolute;
 top: 0;
 left: 0;
 width: 100%;
 height: 100%;
 object-fit: cover;
 object-position: center top;
 display: block;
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
@media (max-width: 768px) {

    .controls {
        flex-direction: column;
    }

    .controls select,
    .controls input,
    #downloadCardBtn {
        width: 100%;
    }

    .info-section {
        padding: 1rem;
    }

    .field span {
        font-size: 1.2rem;
    }
}

</style>

<div class="container">

    <h1>🦆 FEBU Adopt-A-Recruit</h1>

    <div class="controls">

        <div class="controls-group">
            <label for="recruitSelect">Select Recruit</label>

            <select id="recruitSelect">
                <option value="">Choose a Recruit</option>
            </select>
        </div>

        <div class="controls-group">
            <label for="usernameInput">Username</label>

            <input
                type="text"
                id="usernameInput"
                placeholder="Enter your username">
        </div>

        <div class="controls-group">
            <label>&nbsp;</label>
            <button id="downloadCardBtn">
                📥 Download Card
            </button>
        </div>

    </div>

    <div id="card">

        <div class="card-header">
            FEBU ADOPT-A-RECRUIT
        </div>

        <div class="card-main">

            <div class="photo-section">
                <img
                    id="playerImage"
  crossorigin="anonymous"
  src="https://placehold.co/600x800/222222/ffffff?text=Recruit+Photo"
  alt="Recruit Photo">
            </div>

            <div class="info-section">

                <h2 id="playerName">
                    Select a Recruit
                </h2>

                <div class="stars" id="playerStars">
                    ★★★★★
                </div>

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

let recruits = [];

const recruitSelect =
document.getElementById('recruitSelect');

const usernameInput =
document.getElementById('usernameInput');

fetch('{{ "/assets/data/recruits.json" | relative_url }}')
.then(response => response.json())
.then(data => {

  recruits = data;

  data.forEach((recruit, index) => {

    const option =
    document.createElement('option');

    option.value = index;
    option.textContent = recruit.name;

    recruitSelect.appendChild(option);

  });

})
.catch(error => {
  console.error('Error loading recruits:', error);
});

recruitSelect.addEventListener('change', () => {

  const recruit =
  recruits[recruitSelect.value];

  if (!recruit) return;

  document.getElementById('playerName').textContent =
  recruit.name;

  document.getElementById('playerPosition').textContent =
  recruit.position;

  document.getElementById('playerSchool').textContent =
  recruit.highSchool;

  document.getElementById('playerLocation').textContent =
  recruit.location;

  document.getElementById('playerImage').src =
  recruit.image;

  document.getElementById('playerStars').textContent =
  '★'.repeat(recruit.stars);

});

usernameInput.addEventListener('input', () => {

  document.getElementById('playerOwner').textContent =
  usernameInput.value || 'Your Username';

});

document
.getElementById('downloadCardBtn')
.addEventListener('click', async () => {

  try {

    const card =
    document.getElementById('card');

    card.classList.add('export-mode');

    let canvas;

    try {

      canvas = await html2canvas(
        card,
        {
          scale: 2,
          useCORS: true,
          allowTaint: false,
          backgroundColor: '#0A0A0A',
          logging: false
        }
      );

    } finally {

      card.classList.remove('export-mode');

    }

    const recruitName =
    document.getElementById('playerName')
    .textContent
    .replace(/\s+/g, '-')
    .toLowerCase();

    canvas.toBlob(async (blob) => {

      if (!blob) {
        alert('Unable to generate image.');
        return;
      }

      const file = new File(
        [blob],
        recruitName + '-adopt-a-recruit.png',
        {
          type: 'image/png'
        }
      );

      const isIOS =
      /iPad|iPhone|iPod/.test(navigator.userAgent);

      if (
        isIOS &&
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

          console.log('Share cancelled');

        }

      }

      // Desktop / Android download

      const url =
      URL.createObjectURL(blob);

      const link =
      document.createElement('a');

      link.href = url;
      link.download = file.name;
      link.style.display = 'none';

      document.body.appendChild(link);

      link.click();

      setTimeout(() => {

        document.body.removeChild(link);
        URL.revokeObjectURL(url);

      }, 100);

    }, 'image/png');

  } catch (error) {

    console.error(error);

    alert(
      'Unable to generate image. Check that recruit images allow cross-origin access.'
    );

  }

});

</script>
