---
layout: page
title: Adopt a Recruit
---

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Oswald:wght@400;500;700&display=swap" rel="stylesheet">

<style>
/* Force page to use most of the screen width */

.main-content,
.main-content-wrap,
.page-content,
.wrapper,
.post-content {
    max-width: 1600px !important;
    width: 100% !important;
}

/* Make card wider */

#card {
    width: 1200px;
    max-width: 100%;
    margin: 0 auto;
}

    
:root {
    --oregon-green: #154733;
    --oregon-yellow: #FEE123;
    --dark-bg: #0a0a0a;
}

.container {
    max-width: 1400px;
    margin: 0 auto;
    font-family: 'Oswald', sans-serif;
}

.controls {
    display: flex;
    gap: 15px;
    flex-wrap: wrap;
    margin-bottom: 25px;
}

.controls-group {
    display: flex;
    flex-direction: column;
}

.controls label {
    margin-bottom: 5px;
    font-weight: 700;
}

.controls select,
.controls input {
    padding: 12px;
    font-size: 18px;
    min-width: 300px;
}

#card {
    background: var(--dark-bg);
    color: white;
    border: 4px solid var(--oregon-green);
    overflow: hidden;
}

.card-header {
    background: var(--oregon-green);
    padding: 20px 30px;
    font-size: 42px;
    font-weight: 700;
    letter-spacing: 1px;
}

.card-main {
    display: flex;
    min-height: 600px;
}

.photo-section {
    flex: 0 0 420px;
    background: #222;
}

.photo-section img {
    width: 100%;
    height: 100%;
    min-height: 550px;
    object-fit: cover;
    display: block;
}

.info-section {
    flex: 1;
    padding: 40px;
}

.info-section h2 {
    margin: 0;
    font-size: 72px;
    line-height: .95;
}

.stars {
    color: var(--oregon-yellow);
    font-size: 42px;
    margin-top: 15px;
    margin-bottom: 30px;
}

.field {
    margin-bottom: 22px;
}

.field strong {
    display: block;
    color: var(--oregon-yellow);
    font-size: 24px;
    margin-bottom: 6px;
}

.field span {
    font-size: 34px;
}

.card-footer {
    background: var(--oregon-green);
    text-align: center;
    padding: 15px;
    font-size: 22px;
    font-weight: 500;
}

@media (max-width: 900px) {

    .card-main {
        flex-direction: column;
    }

    .photo-section,
    .info-section {
        width: 100%;
    }

    .info-section h2 {
        font-size: 42px;
    }

    .field span {
        font-size: 24px;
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
            <label for="usernameInput">Discord Username</label>

            <input
                type="text"
                id="usernameInput"
                placeholder="Enter your Discord username">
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
            #FEBU • #GoDucks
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

    document.getElementById('playerName')
        .textContent = recruit.name;

    document.getElementById('playerPosition')
        .textContent = recruit.position;

    document.getElementById('playerSchool')
        .textContent = recruit.highSchool;

    document.getElementById('playerLocation')
        .textContent = recruit.location;

    document.getElementById('playerImage')
        .src = recruit.image;

    document.getElementById('playerStars')
        .textContent = "★".repeat(recruit.stars);

});

usernameInput.addEventListener('input', () => {

    document.getElementById('playerOwner')
        .textContent =
        usernameInput.value || "Your Username";

});

</script>
