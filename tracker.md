---
layout: page
title: Roster Tracker
share-description: Track Oregon transfer portal entries, additions, NFL Draft declarations, and roster movement.
---

<style>

:root {
    --oregon-green: #154733;
    --oregon-yellow: #FEE123;
    --card-bg: #111111;
}

.tracker-container {
    max-width: 1400px;
    margin: auto;
}

.tracker-header {
    background: var(--oregon-green);
    color: white;
    padding: 1.5rem;
    border-radius: 10px;
    margin-bottom: 1rem;
}

.tracker-header h1 {
    margin: 0;
}

.summary {
    display: flex;
    gap: 1rem;
    flex-wrap: wrap;
    margin-top: 1rem;
}

.summary-card {
    background: rgba(255,255,255,.1);
    padding: .75rem 1rem;
    border-radius: 6px;
}

.filters {
    display: flex;
    gap: 10px;
    margin-bottom: 1rem;
    flex-wrap: wrap;
}

.filter-btn {
    border: none;
    background: #ddd;
    padding: .75rem 1rem;
    border-radius: 6px;
    cursor: pointer;
}

.filter-btn.active {
    background: var(--oregon-green);
    color: white;
}

.entry {
    display: grid;
    grid-template-columns: 180px 1fr 180px;
    gap: 1rem;
    background: var(--card-bg);
    color: white;
    margin-bottom: 1rem;
    border-radius: 10px;
    overflow: hidden;
    cursor: pointer;
}

.entry img {
    width: 180px;
    height: 140px;
    object-fit: cover;
    object-position: center top;
}

.entry-main {
    padding: 1rem;
}

.entry-name {
    font-size: 1.5rem;
    font-weight: bold;
}

.entry-meta {
    color: #ccc;
}

.entry-status {
    display: flex;
    flex-direction: column;
    justify-content: center;
    text-align: center;
    background: #1a1a1a;
    padding: 1rem;
}

.status-tag {
    font-weight: bold;
    color: var(--oregon-yellow);
}

.modal {
    display: none;
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,.85);
    z-index: 9999;
    padding: 2rem;
}

.modal-content {
    width: min(95vw, 1000px);
    max-height: 90vh;
    margin: auto;
    background: #111;
    color: white;
    border-radius: 10px;
    overflow-y: auto;
}

.modal-content img {
    display: block;
    max-width: 100%;
    max-height: 70vh;
    width: auto;
    height: auto;
    margin: 0 auto;
    object-fit: contain;
}
    
.modal-body {
    padding: 1.5rem;
}
    
#modalMeta {
    color: #ccc;
    margin-bottom: 1rem;
}
    
.close-modal {
    float: right;
    cursor: pointer;
    font-size: 1.5rem;
}

    .entry-image {
    width: 180px;
    height: 140px;
    object-fit: cover;
    object-position: center top;
}

@media (max-width: 768px) {

    .entry {
        grid-template-columns: 110px 1fr;
        grid-template-areas:
            "image info"
            "status status";
        gap: 0;
    }

  .entry-image {
 grid-area: image;
 width: 110px;
 height: 110px;
 object-fit: cover;
 object-position: center top;
}


    .entry-main {
        grid-area: info;
        padding: 12px;
    }

    .entry-status {
        grid-area: status;
        text-align: left;
        padding: 10px 12px;
        border-top: 1px solid rgba(255,255,255,.1);
    }

    .entry-name {
        font-size: 1.25rem;
    }
}

</style>

<div class="tracker-container">

    <div class="tracker-header">

        <h1>Oregon Roster Tracker</h1>

        <div class="summary">
 <div class="summary-card">
 Incoming:
 <span id="incomingCount">0</span>
 </div>

 <div class="summary-card">
 Outgoing:
 <span id="outgoingCount">0</span>
 </div>

 <div class="summary-card">
 NFL:
 <span id="nflCount">0</span>
 </div>

 <div class="summary-card">
 Graduated:
 <span id="graduatedCount">0</span>
 </div>
</div>

    </div>

    <div class="filters">

        <button class="filter-btn active" data-filter="all">
            All
        </button>

        <button class="filter-btn" data-filter="portal-in">
            Portal In
        </button>

        <button class="filter-btn" data-filter="portal-out">
            Portal Out
        </button>

        <button class="filter-btn" data-filter="nfl-draft">
            NFL Draft
        </button>

<button class="filter-btn" data-filter="graduated">
 Graduated
</button>

    </div>

    <div id="trackerFeed"></div>

</div>

<div id="playerModal" class="modal">

    <div class="modal-content">

        <div class="modal-body">

            <span class="close-modal">&times;</span>

            <h2 id="modalName"></h2>
<div id="modalMeta"></div>

            <img id="modalImage">

            <div style="margin-top:1rem;">

                <p>
                    <strong>Position:</strong>
                    <span id="modalPosition"></span>
                </p>

                <p>
                    <strong>Years Remaining:</strong>
                    <span id="modalYears"></span>
                </p>

                <p>
                    <strong>Date:</strong>
                    <span id="modalDate"></span>
                </p>

                <p>
                    <strong>From:</strong>
                    <span id="modalFrom"></span>
                </p>

                <p>
                    <strong>To:</strong>
                    <span id="modalTo"></span>
                </p>

            </div>

        </div>

    </div>

</div>

<script>

let trackerData = [];
let currentFilter = 'all';

    function formatType(type) {

    const labels = {
        'portal-in': 'Portal Addition',
        'portal-out': 'Portal Departure',
        'nfl-draft': 'NFL Draft Declaration',
        'graduated': 'Graduated'
    };

    return labels[type] || type;
}

function formatDate(dateString) {

    return new Date(dateString)
        .toLocaleDateString('en-US', {
            year: 'numeric',
            month: 'long',
            day: 'numeric'
        });
}
    
const feed =
document.getElementById('trackerFeed');

fetch('{{ "/assets/data/tracker.json" | relative_url }}')
.then(res => res.json())
.then(data => {

    trackerData = data.sort((a,b) =>
        new Date(b.date) - new Date(a.date));

    updateSummary();
    renderFeed();

});

function updateSummary() {

    document.getElementById('incomingCount')
        .textContent =
        trackerData.filter(x =>
            x.type === 'portal-in').length;

    document.getElementById('outgoingCount')
        .textContent =
        trackerData.filter(x =>
            x.type === 'portal-out').length;

    document.getElementById('nflCount')
        .textContent =
        trackerData.filter(x =>
            x.type === 'nfl-draft').length;

    document.getElementById('graduatedCount')
 .textContent =
 trackerData.filter(x =>
 x.type === 'graduated').length;
}

function renderFeed() {

    feed.innerHTML = '';

    let data = trackerData;

    if(currentFilter !== 'all') {

        data =
        trackerData.filter(x =>
            x.type === currentFilter);
    }

    data.forEach(player => {

        const card =
        document.createElement('div');

        card.className = 'entry';

        card.innerHTML = `
    <img class="entry-image" src="${player.image}">

            <div class="entry-main">

    <div class="entry-name">
        ${player.name}
    </div>

    <div class="entry-meta">
        ${player.position} •
        ${player.yearsRemaining} Years Remaining
    </div>

    <div class="entry-meta" style="margin-top:8px;">
        ${player.from} → ${player.to}
    </div>

</div>

            <div class="entry-status">

               <div class="status-tag">
    ${formatType(player.type)}
</div>

<div>
    ${formatDate(player.date)}
</div>

            </div>
        `;

        card.addEventListener('click', () =>
            openModal(player));

        feed.appendChild(card);
    });
}

document
.querySelectorAll('.filter-btn')
.forEach(btn => {

    btn.addEventListener('click', () => {

        document
        .querySelectorAll('.filter-btn')
        .forEach(b =>
            b.classList.remove('active'));

        btn.classList.add('active');

        currentFilter =
        btn.dataset.filter;

        renderFeed();
    });

});

function openModal(player) {

    document.getElementById('modalName')
        .textContent = player.name;

    document.getElementById('modalMeta')
    .textContent =
    `${player.position} • ${player.yearsRemaining} Years Remaining`;

    document.getElementById('modalImage')
        .src = player.image;

    document.getElementById('modalPosition')
        .textContent = player.position;

    document.getElementById('modalYears')
        .textContent =
        player.yearsRemaining;

  document.getElementById('modalDate')
    .textContent = formatDate(player.date);

    document.getElementById('modalFrom')
        .textContent = player.from;

    document.getElementById('modalTo')
        .textContent = player.to;

    document.getElementById('playerModal')
        .style.display = 'block';
}

document
.querySelector('.close-modal')
.addEventListener('click', () => {

    document.getElementById('playerModal')
        .style.display = 'none';
});

window.addEventListener('click', e => {

    if(e.target.id === 'playerModal') {

        document.getElementById('playerModal')
            .style.display = 'none';
    }
});

</script>
