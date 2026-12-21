---
layout: page
title: Roster Tracker
share-description: Track Oregon transfer portal entries, additions, NFL Draft declarations, returning players, and roster movement.
---
 
<style>
 
:root {
    --oregon-green: #154733;
    --oregon-yellow: #FEE123;
    --card-bg: #111111;
}
 
/* ---------- Layout ---------- */
 
.rt-container {
    max-width: 1400px;
    margin: auto;
}
 
.rt-header {
    background: var(--oregon-green);
    color: white;
    padding: 1.5rem;
    border-radius: 10px;
    margin-bottom: 1rem;
}
 
.rt-header h1 {
    margin: 0;
}
 
.rt-title-row {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: center;
    gap: .5rem 1rem;
}
 
.rt-header a.rt-brand {
    color: var(--oregon-yellow);
    font-size: 1.25rem;
    font-weight: bold;
    text-decoration: none;
}
 
.rt-header a.rt-brand:hover {
    text-decoration: underline;
}
 
.rt-header a.rt-brand:focus-visible {
    outline: 3px solid var(--oregon-yellow);
    outline-offset: 2px;
}
 
.rt-summary {
    display: flex;
    gap: 1rem;
    flex-wrap: wrap;
    margin-top: 1rem;
}
 
.rt-summary-card {
    background: rgba(255,255,255,.1);
    padding: .75rem 1rem;
    border-radius: 6px;
}
 
.rt-filters {
    display: flex;
    gap: 10px;
    margin-bottom: 1rem;
    flex-wrap: wrap;
}
 
.rt-filter-btn {
    border: none;
    background: #ddd;
    color: #111;
    padding: .75rem 1rem;
    border-radius: 6px;
    cursor: pointer;
    font: inherit;
}
 
.rt-filter-btn.active {
    background: var(--oregon-green);
    color: white;
}
 
.rt-filter-btn:focus-visible,
.rt-entry:focus-visible,
.rt-close:focus-visible {
    outline: 3px solid var(--oregon-yellow);
    outline-offset: 2px;
}
 
.rt-message {
    padding: 2rem 1rem;
    text-align: center;
    color: #666;
}
 
/* ---------- Feed entries ---------- */
 
.rt-entry {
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
 
/* Wrapper lets the photo fill the full height of the card at any row height */
.rt-entry-photo {
    position: relative;
    min-height: 140px;
    background: #222;
}
 
.rt-entry-photo img {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: center top;
}
 
.rt-entry-main {
    padding: 1rem;
}
 
.rt-entry-name {
    font-size: 1.5rem;
    font-weight: bold;
}
 
.rt-entry-meta {
    color: #ccc;
}
 
.rt-entry-meta + .rt-entry-meta {
    margin-top: 8px;
}
 
.rt-entry-status {
    display: flex;
    flex-direction: column;
    justify-content: center;
    text-align: center;
    background: #1a1a1a;
    padding: 1rem;
}
 
.rt-status-tag {
    font-weight: bold;
    color: var(--oregon-yellow);
}
 
.rt-card-brand {
    margin-top: .5rem;
    font-size: .8rem;
    color: #999;
}
 
/* Returning + Portal In: green */
.rt-entry-green {
    background: var(--oregon-green);
}
 
.rt-entry-green .rt-entry-status {
    background: rgba(0,0,0,.2);
}
 
.rt-entry-green .rt-card-brand {
    color: #ccc;
}
 
/* NFL Draft: Oregon yellow, dark text */
.rt-entry-gold {
    background: var(--oregon-yellow);
    color: #111;
}
 
.rt-entry-gold .rt-entry-meta {
    color: #2b2b2b;
}
 
.rt-entry-gold .rt-entry-status {
    background: rgba(0,0,0,.12);
    font-weight: bold;
}
 
.rt-entry-gold .rt-status-tag {
    color: var(--oregon-green);
}
 
.rt-entry-gold .rt-card-brand {
    color: #333;
}
 
/* ---------- Modal ---------- */
 
.rt-modal {
    display: none;
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,.85);
    z-index: 9999;
    padding: 2rem;
    overflow-y: auto;
}
 
.rt-modal.open {
    display: block;
}
 
.rt-modal-content {
    width: min(95vw, 1000px);
    max-height: 90vh;
    margin: auto;
    background: #111;
    color: white;
    border-radius: 10px;
    overflow-y: auto;
}
 
.rt-modal-content img {
    display: block;
    max-width: 100%;
    max-height: 70vh;
    width: auto;
    height: auto;
    margin: 0 auto;
    object-fit: contain;
}
 
.rt-modal-body {
    padding: 1.5rem;
}
 
.rt-modal-top {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    gap: 1rem;
}
 
.rt-modal-top h2 {
    margin: 0 0 .25rem;
    color: white;
}
 
.rt-close {
    flex-shrink: 0;
    background: none;
    border: none;
    color: white;
    cursor: pointer;
    font-size: 2rem;
    line-height: 1;
    padding: 0 .25rem;
}
 
#rtModalMeta {
    color: #ccc;
    margin-bottom: 1rem;
}
 
.rt-modal-details {
    margin-top: 1rem;
}
 
.rt-modal-details p {
    margin: 0 0 .5rem;
}
 
#rtModalSource {
    color: var(--oregon-yellow);
    font-weight: bold;
    text-decoration: none;
}
 
#rtModalSource:hover {
    text-decoration: underline;
}
 
#rtModalSource:focus-visible {
    outline: 2px solid var(--oregon-yellow);
    outline-offset: 3px;
}
 
/* ---------- Mobile ---------- */
 
@media (max-width: 768px) {
 
    .rt-entry {
        grid-template-columns: 110px 1fr;
        grid-template-areas:
            "image info"
            "status status";
        gap: 0;
    }
 
    .rt-entry-photo {
        grid-area: image;
        min-height: 110px;
    }
 
    .rt-entry-main {
        grid-area: info;
        padding: 12px;
    }
 
    .rt-entry-status {
        grid-area: status;
        text-align: left;
        padding: 10px 12px;
        border-top: 1px solid rgba(255,255,255,.1);
    }
 
    .rt-entry-name {
        font-size: 1.25rem;
    }
 
    .rt-modal {
        padding: 1rem;
    }
}
 
</style>
 
<div class="rt-container">
 
    <div class="rt-header">
 
        <div class="rt-title-row">
            <h1>Oregon Roster Tracker</h1>
            <a class="rt-brand" href="https://febuducks.com">FEBUDucks.com</a>
        </div>
 
        <div class="rt-summary">
            <div class="rt-summary-card">
                Incoming: <span id="incomingCount">0</span>
            </div>
 
            <div class="rt-summary-card">
                Outgoing: <span id="outgoingCount">0</span>
            </div>
 
            <div class="rt-summary-card">
                NFL: <span id="nflCount">0</span>
            </div>
 
            <div class="rt-summary-card">
                Graduated: <span id="graduatedCount">0</span>
            </div>
 
            <div class="rt-summary-card">
                Returning: <span id="returningCount">0</span>
            </div>
        </div>
 
    </div>
 
    <div class="rt-filters" role="group" aria-label="Filter roster moves">
        <button type="button" class="rt-filter-btn active" data-filter="all" aria-pressed="true">All</button>
        <button type="button" class="rt-filter-btn" data-filter="portal-in" aria-pressed="false">Portal In</button>
        <button type="button" class="rt-filter-btn" data-filter="portal-out" aria-pressed="false">Portal Out</button>
        <button type="button" class="rt-filter-btn" data-filter="nfl-draft" aria-pressed="false">NFL Draft</button>
        <button type="button" class="rt-filter-btn" data-filter="graduated" aria-pressed="false">Graduated</button>
        <button type="button" class="rt-filter-btn" data-filter="returning" aria-pressed="false">Returning</button>
    </div>
 
    <div id="trackerFeed" aria-live="polite">
        <div class="rt-message">Loading roster moves...</div>
    </div>
 
</div>
 
<div id="playerModal" class="rt-modal" role="dialog" aria-modal="true" aria-labelledby="rtModalName">
 
    <div class="rt-modal-content">
 
        <div class="rt-modal-body">
 
            <div class="rt-modal-top">
                <div>
                    <h2 id="rtModalName"></h2>
                    <div id="rtModalMeta"></div>
                </div>
 
                <button type="button" class="rt-close" id="rtModalClose" aria-label="Close">&times;</button>
            </div>
 
            <img id="rtModalImage" alt="">
 
            <div class="rt-modal-details">
 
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
 
                <p id="rtSourceRow" hidden>
                    <strong>Source:</strong>
                    <a id="rtModalSource" href="#" target="_blank" rel="noopener noreferrer">View Original Report ↗</a>
                </p>
 
            </div>
 
        </div>
 
    </div>
 
</div>
 
<script>
 
let trackerData = [];
let currentFilter = 'all';
let lastFocused = null;
 
const feed        = document.getElementById('trackerFeed');
const modal       = document.getElementById('playerModal');
const modalClose  = document.getElementById('rtModalClose');
const modalImage  = document.getElementById('rtModalImage');
 
/* ---------- Helpers ---------- */
 
function formatType(type) {
 
    const labels = {
        'portal-in': 'Portal Addition',
        'portal-out': 'Portal Departure',
        'nfl-draft': 'NFL Draft Declaration',
        'graduated': 'Graduated',
        'returning': 'Returning'
    };
 
    return labels[type] || type;
}
 
// Date-only strings like "2025-01-05" are parsed as UTC by `new Date()`,
// which displays as the previous day in US time zones. Parse them as local dates instead.
function parseDate(value) {
 
    if (!value) return null;
 
    const match = /^(\d{4})-(\d{2})-(\d{2})$/.exec(value);
 
    const date = match
        ? new Date(+match[1], +match[2] - 1, +match[3])
        : new Date(value);
 
    return isNaN(date) ? null : date;
}
 
function formatDate(value) {
 
    const date = parseDate(value);
 
    if (!date) return '';
 
    return date.toLocaleDateString('en-US', {
        year: 'numeric',
        month: 'long',
        day: 'numeric'
    });
}
 
function formatYears(years) {
 
    if (years === undefined || years === null || years === '') return '';
 
    return years + ' Year' + (Number(years) === 1 ? '' : 's') + ' Remaining';
}
 
function formatMove(player) {
 
    if (player.from && player.to) return player.from + ' → ' + player.to;
    if (player.from) return 'From ' + player.from;
    if (player.to) return 'To ' + player.to;
 
    return '';
}
 
// Builds an element and sets text safely (no innerHTML, so data can't inject markup)
function el(tag, className, text) {
 
    const node = document.createElement(tag);
 
    if (className) node.className = className;
    if (text !== undefined && text !== '') node.textContent = text;
 
    return node;
}
 
function makePhoto(player) {
 
    const wrap = el('div', 'rt-entry-photo');
 
    if (player.image) {
 
        const img = document.createElement('img');
 
        img.src = player.image;
        img.alt = player.name || '';
        img.loading = 'lazy';
 
        // If the photo fails, fall back to the dark placeholder background
        img.addEventListener('error', () => img.remove());
 
        wrap.appendChild(img);
    }
 
    return wrap;
}
 
/* ---------- Data ---------- */
 
fetch('{{ "/assets/data/tracker.json" | relative_url }}')
    .then(res => {
 
        if (!res.ok) throw new Error('HTTP ' + res.status);
 
        return res.json();
    })
    .then(data => {
 
        trackerData = data.slice().sort((a, b) => {
 
            const da = parseDate(a.date);
            const db = parseDate(b.date);
 
            return (db ? db.getTime() : 0) - (da ? da.getTime() : 0);
        });
 
        updateSummary();
        renderFeed();
    })
    .catch(error => {
 
        console.error('Error loading tracker data:', error);
 
        feed.innerHTML = '';
        feed.appendChild(
            el('div', 'rt-message', 'Unable to load roster moves right now. Please try again later.')
        );
    });
 
function updateSummary() {
 
    const count = type =>
        trackerData.filter(x => x.type === type).length;
 
    document.getElementById('incomingCount').textContent  = count('portal-in');
    document.getElementById('outgoingCount').textContent  = count('portal-out');
    document.getElementById('nflCount').textContent       = count('nfl-draft');
    document.getElementById('graduatedCount').textContent = count('graduated');
    document.getElementById('returningCount').textContent = count('returning');
}
 
/* ---------- Feed ---------- */
 
function renderFeed() {
 
    feed.innerHTML = '';
 
    const data = currentFilter === 'all'
        ? trackerData
        : trackerData.filter(x => x.type === currentFilter);
 
    if (!data.length) {
        feed.appendChild(el('div', 'rt-message', 'No entries to show.'));
        return;
    }
 
    data.forEach(player => {
 
        // Keyboard-accessible clickable card
        const isGreen = player.type === 'returning' || player.type === 'portal-in';
        const isGold  = player.type === 'nfl-draft';
 
        const card = el('div',
            isGreen ? 'rt-entry rt-entry-green'
            : isGold ? 'rt-entry rt-entry-gold'
            : 'rt-entry');
 
        card.setAttribute('role', 'button');
        card.setAttribute('tabindex', '0');
        card.setAttribute('aria-label', 'View details for ' + (player.name || 'player'));
 
        card.appendChild(makePhoto(player));
 
        const main = el('div', 'rt-entry-main');
 
        main.appendChild(el('div', 'rt-entry-name', player.name));
 
        const meta = [player.position, formatYears(player.yearsRemaining)]
            .filter(Boolean)
            .join(' • ');
 
        if (meta) main.appendChild(el('div', 'rt-entry-meta', meta));
 
        const move = formatMove(player);
 
        if (move) main.appendChild(el('div', 'rt-entry-meta', move));
 
        card.appendChild(main);
 
        const status = el('div', 'rt-entry-status');
 
        status.appendChild(el('div', 'rt-status-tag', formatType(player.type)));
 
        const dateText = formatDate(player.date);
 
        if (dateText) status.appendChild(el('div', '', dateText));
 
        status.appendChild(el('div', 'rt-card-brand', 'FEBUDucks.com'));
 
        card.appendChild(status);
 
        card.addEventListener('click', () => openModal(player));
 
        card.addEventListener('keydown', e => {
 
            if (e.key === 'Enter' || e.key === ' ') {
                e.preventDefault();
                openModal(player);
            }
        });
 
        feed.appendChild(card);
    });
}
 
document.querySelectorAll('.rt-filter-btn').forEach(btn => {
 
    btn.addEventListener('click', () => {
 
        document.querySelectorAll('.rt-filter-btn').forEach(b => {
            b.classList.remove('active');
            b.setAttribute('aria-pressed', 'false');
        });
 
        btn.classList.add('active');
        btn.setAttribute('aria-pressed', 'true');
 
        currentFilter = btn.dataset.filter;
 
        renderFeed();
    });
 
});
 
/* ---------- Modal ---------- */
 
// Sets a detail row's text, and hides the whole row when there's no value
function setDetail(id, value) {
 
    const span = document.getElementById(id);
 
    span.textContent = value || '';
    span.parentElement.hidden = !value;
}
 
function openModal(player) {
 
    lastFocused = document.activeElement;
 
    document.getElementById('rtModalName').textContent = player.name || '';
 
    document.getElementById('rtModalMeta').textContent =
        [player.position, formatYears(player.yearsRemaining)]
            .filter(Boolean)
            .join(' • ');
 
    if (player.image) {
        modalImage.hidden = false;
        modalImage.alt = player.name || '';
        modalImage.onerror = () => { modalImage.hidden = true; };
        modalImage.src = player.image;
    } else {
        modalImage.hidden = true;
        modalImage.removeAttribute('src');
    }
 
    setDetail('modalPosition', player.position);
    setDetail('modalYears',
        (player.yearsRemaining !== undefined && player.yearsRemaining !== null)
            ? String(player.yearsRemaining)
            : '');
    setDetail('modalDate', formatDate(player.date));
    setDetail('modalFrom', player.from);
    setDetail('modalTo', player.to);
 
    // Player source link
    const sourceRow = document.getElementById('rtSourceRow');
    const sourceLink = document.getElementById('rtModalSource');
 
    let sourceUrl = '';
 
    try {
        const url = new URL(player.source || '');
 
        if (url.protocol === 'https:' || url.protocol === 'http:') {
            sourceUrl = url.href;
        }
    } catch (e) {
        // Missing or invalid source
    }
 
    if (sourceUrl) {
        sourceLink.href = sourceUrl;
        sourceRow.hidden = false;
    } else {
        sourceLink.removeAttribute('href');
        sourceRow.hidden = true;
    }
 
    modal.classList.add('open');
    document.body.style.overflow = 'hidden';
 
    modalClose.focus();
}
 
function closeModal() {
 
    modal.classList.remove('open');
    document.body.style.overflow = '';
 
    if (lastFocused && typeof lastFocused.focus === 'function') {
        lastFocused.focus();
    }
}
 
modalClose.addEventListener('click', closeModal);
 
// Click on the dark backdrop closes the modal
modal.addEventListener('click', e => {
 
    if (e.target === modal) closeModal();
});
 
document.addEventListener('keydown', e => {
 
    if (!modal.classList.contains('open')) return;
 
    if (e.key === 'Escape') {
        closeModal();
        return;
    }
 
    // The close button is the only focusable element, so keep focus on it
    if (e.key === 'Tab') {
        e.preventDefault();
        modalClose.focus();
    }
});
 
</script>
 
