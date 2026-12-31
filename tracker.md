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

.rt-container { max-width: 1400px; margin: auto; }

.rt-header {
    background: var(--oregon-green);
    color: white;
    padding: 1.5rem;
    border-radius: 10px;
    margin-bottom: 1rem;
}

.rt-header h1 { margin: 0; }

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

.rt-header a.rt-brand:hover { text-decoration: underline; }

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
    color: inherit;
    border: none;
    font: inherit;
    cursor: pointer;
    padding: .75rem 1rem;
    border-radius: 6px;
}

.rt-summary-card:hover { background: rgba(255,255,255,.2); }

.rt-summary-card.active {
    background: var(--oregon-yellow);
    color: #111;
    font-weight: bold;
}

.rt-summary-card:focus-visible {
    outline: 3px solid var(--oregon-yellow);
    outline-offset: 2px;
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

.rt-sr-only {
    position: absolute;
    width: 1px;
    height: 1px;
    overflow: hidden;
    clip: rect(0,0,0,0);
    white-space: nowrap;
}

.rt-search-row {
    display: flex;
    gap: 10px;
    margin-bottom: 1rem;
    flex-wrap: wrap;
}

.rt-search,
.rt-select {
    background: #fff;
    color: #111;
    border: 1px solid #bbb;
    border-radius: 6px;
    padding: .65rem .9rem;
    font: inherit;
}

.rt-search { flex: 1 1 220px; min-width: 0; }

.rt-search:focus-visible,
.rt-select:focus-visible {
    outline: 3px solid var(--oregon-yellow);
    outline-offset: 2px;
    border-color: var(--oregon-green);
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

.rt-entry-main { padding: 1rem; }

.rt-entry-name { font-size: 1.5rem; font-weight: bold; }

.rt-entry-meta { color: #ccc; }

.rt-entry-meta + .rt-entry-meta { margin-top: 8px; }

.rt-entry-status {
    display: flex;
    flex-direction: column;
    justify-content: center;
    text-align: center;
    background: #1a1a1a;
    padding: 1rem;
}

.rt-status-tag { font-weight: bold; color: var(--oregon-yellow); }

.rt-card-brand {
    margin-top: .5rem;
    font-size: .8rem;
    color: #999;
}

/* Returning + Portal In: green */
.rt-entry-green { background: var(--oregon-green); }
.rt-entry-green .rt-entry-status { background: rgba(0,0,0,.2); }
.rt-entry-green .rt-card-brand { color: #ccc; }

/* NFL Draft: Oregon yellow, dark text */
.rt-entry-gold { background: var(--oregon-yellow); color: #111; }
.rt-entry-gold .rt-entry-meta { color: #2b2b2b; }
.rt-entry-gold .rt-entry-status { background: rgba(0,0,0,.12); font-weight: bold; }
.rt-entry-gold .rt-status-tag { color: var(--oregon-green); }
.rt-entry-gold .rt-card-brand { color: #333; }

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

.rt-modal.open { display: block; }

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

.rt-modal-body { padding: 1.5rem; }

.rt-modal-top {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    gap: 1rem;
}

.rt-modal-top h2 { margin: 0 0 .25rem; color: white; }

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

#rtModalMeta { color: #ccc; margin-bottom: .75rem; }

.rt-copy {
    background: var(--oregon-yellow);
    color: #111;
    border: none;
    border-radius: 6px;
    padding: .4rem .9rem;
    font: inherit;
    font-weight: bold;
    cursor: pointer;
}

.rt-copy:hover { background: #fff; }

.rt-copy:focus-visible {
    outline: 3px solid var(--oregon-yellow);
    outline-offset: 2px;
}

.rt-copy-note { margin-left: .75rem; color: #ccc; font-size: .9rem; }

.rt-modal-details { margin-top: 1rem; }

.rt-modal-details p { margin: 0 0 .5rem; }

#rtModalSource {
    color: var(--oregon-yellow);
    font-weight: bold;
    text-decoration: none;
}

#rtModalSource:hover { text-decoration: underline; }

#rtModalSource:focus-visible {
    outline: 2px solid var(--oregon-yellow);
    outline-offset: 3px;
}

/* ---------- Watermark ---------- */

.rt-entry-photo img.rt-watermark,
.rt-modal-content img.rt-watermark {
    position: absolute;
    inset: auto 8px 8px auto;
    width: 30%;
    height: auto;
    margin: 0;
    opacity: .6;
    pointer-events: none;
}

.rt-photo-wrap {
    position: relative;
    width: fit-content;
    max-width: 100%;
    margin: 0 auto;
}

.rt-photo-wrap:has(#rtModalImage[hidden]),
.rt-modal-content img[hidden] {
    display: none;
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

    .rt-entry-photo { grid-area: image; min-height: 110px; }

    .rt-entry-main { grid-area: info; padding: 12px; }

    .rt-entry-status {
        grid-area: status;
        text-align: left;
        padding: 10px 12px;
        border-top: 1px solid rgba(255,255,255,.1);
    }

    .rt-entry-name { font-size: 1.25rem; }

    .rt-modal { padding: 1rem; }
}

</style>

<div class="rt-container">

    <div class="rt-header">

        <div class="rt-title-row">
            <h1>Oregon Roster Tracker</h1>
            <a class="rt-brand" href="https://febuducks.com">FEBUDucks.com</a>
        </div>

        <div class="rt-summary">
            <button type="button" class="rt-summary-card" data-filter="portal-in" aria-pressed="false">
                Incoming: <span id="incomingCount">0</span>
            </button>
            <button type="button" class="rt-summary-card" data-filter="portal-out" aria-pressed="false">
                Outgoing: <span id="outgoingCount">0</span>
            </button>
            <button type="button" class="rt-summary-card" data-filter="nfl-draft" aria-pressed="false">
                NFL: <span id="nflCount">0</span>
            </button>
            <button type="button" class="rt-summary-card" data-filter="graduated" aria-pressed="false">
                Graduated: <span id="graduatedCount">0</span>
            </button>
            <button type="button" class="rt-summary-card" data-filter="returning" aria-pressed="false">
                Returning: <span id="returningCount">0</span>
            </button>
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

    <div class="rt-search-row">
        <label class="rt-sr-only" for="rtSearch">Search players</label>
        <input type="search" id="rtSearch" class="rt-search" placeholder="Search players or schools" autocomplete="off">

        <label class="rt-sr-only" for="rtPosition">Filter by position</label>
        <select id="rtPosition" class="rt-select">
            <option value="">All positions</option>
        </select>
    </div>

<style>
.rc-wrap { margin-bottom: 1rem; overflow-x: auto; }
.rc-wrap summary { background: #154733; color: #FEE123; font-weight: bold; padding: .75rem 1rem; border-radius: 6px; cursor: pointer; }
.rc-wrap summary:focus-visible { outline: 3px solid #FEE123; outline-offset: 2px; }
.rc-wrap table { width: 100%; border-collapse: collapse; text-align: center; }
.rc-wrap th, .rc-wrap td { padding: .5rem; border-bottom: 1px solid #bbb; }
.rc-wrap thead th { background: #154733; color: #fff; }
.rc-wrap tbody tr:last-child { font-weight: bold; }
.rc-wrap table { display: table; margin: 0; }
.rc-wrap table th, .rc-wrap table td { text-align: center !important; }
@media (max-width: 480px) {
    .rc-wrap table { font-size: .8rem; }
    .rc-wrap table th, .rc-wrap table td { padding: .4rem .2rem; }
}
</style>

<details class="rc-wrap">
    <summary>Roster Count by Position</summary>
    <table>
        <thead>
            <tr><th>Group</th><th>2026</th><th>Out</th><th>Signees</th><th>In</th><th>Projected</th></tr>
        </thead>
        <tbody id="rcBody"><tr><td colspan="6">Loading...</td></tr></tbody>
    </table>
</details>

<script>
(function () {
    const GROUPS = ['QB', 'RB', 'WR', 'TE', 'OL', 'DL', 'LB', 'DB', 'ST'];
    const ALIASES = {
        OT: 'OL', OG: 'OL', C: 'OL', IOL: 'OL', DT: 'DL',
        EDGE: 'LB', OLB: 'LB', ILB: 'LB', CB: 'DB', S: 'DB',
        K: 'ST', PK: 'ST', P: 'ST', LS: 'ST'
    };
    const OUT = ['portal-out', 'nfl-draft', 'graduated'];

    // Ignores capitals, spaces and punctuation
    const key = name => String(name || '').toLowerCase().replace(/[^a-z0-9]/g, '');

    const group = position => {
        const first = String(position || '').split('/')[0].trim().toUpperCase();
        return ALIASES[first] || first;
    };

    const load = url => fetch(url).then(r => {
        if (!r.ok) throw new Error(url + ' ' + r.status);
        return r.json();
    });

    Promise.all([
        load('{{ "/assets/data/2026roster.json" | relative_url }}'),
        load('{{ "/assets/data/tracker.json" | relative_url }}'),
        load('{{ "/assets/data/recruits.json" | relative_url }}')
    ]).then(([roster, tracker, recruits]) => {

        // Latest entry per player wins
        const latest = new Map();
        tracker.slice()
            .sort((a, b) => String(a.date).localeCompare(String(b.date)))
            .forEach(p => latest.set(key(p.rosterName || p.name), p));

        const signees = new Set(recruits.map(p => key(p.name)));
        const onRoster = new Set(roster.map(p => key(p.name)));

        const rows = {};
        GROUPS.forEach(g => rows[g] = [0, 0, 0, 0]);   // roster, signees, out, in

        // Returners: 2026 roster, minus anyone who left (signees are counted below)
        roster.forEach(p => {
            const row = rows[group(p.position)];
            const move = latest.get(key(p.name));
            if (!row || signees.has(key(p.name)) || (move && OUT.includes(move.type))) return;
            row[0]++;
        });

        // Signees come from recruits.json
        recruits.forEach(p => {
            const row = rows[group(p.position)];
            const move = latest.get(key(p.name));
            if (!row || (move && OUT.includes(move.type))) return;
            row[1]++;
        });

        // Out and Transfers in come from tracker.json
        const rosterPosition = new Map(roster.map(p => [key(p.name), p.position]));

        latest.forEach((p, k) => {
            const row = rows[group(rosterPosition.get(k) || p.position)];
            if (!row) return;
            if (OUT.includes(p.type)) row[2]++;
            if (p.type === 'portal-in' && !onRoster.has(k) && !signees.has(k)) row[3]++;
        });

        const body = document.getElementById('rcBody');
        body.textContent = '';
        const total = [0, 0, 0, 0];

        const addRow = (label, v) => {
            const tr = body.insertRow();
            [label, v[0] + v[2], v[2], v[1], v[3], v[0] + v[1] + v[3]]
                .forEach(value => tr.insertCell().textContent = value);
        };

        GROUPS.forEach(g => {
            rows[g].forEach((n, i) => total[i] += n);
            addRow(g, rows[g]);
        });
        addRow('Total', total);

    }).catch(error => {
        console.error(error);
        document.getElementById('rcBody').innerHTML =
            '<tr><td colspan="6">Unable to load position counts.</td></tr>';
    });
})();
</script>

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
                    <button type="button" class="rt-copy" id="rtCopyLink">Copy link</button>
                    <span class="rt-copy-note" id="rtCopyNote" role="status" aria-live="polite"></span>
                </div>

                <button type="button" class="rt-close" id="rtModalClose" aria-label="Close">&times;</button>
            </div>

            <div class="rt-photo-wrap">
                <img id="rtModalImage" alt="">
                <img class="rt-watermark" src="{{ '/assets/img/water.png' | relative_url }}" alt="">
            </div>

            <div class="rt-modal-details">
                <p><strong>Position:</strong> <span id="modalPosition"></span></p>
                <p><strong>Years Remaining:</strong> <span id="modalYears"></span></p>
                <p><strong>Date:</strong> <span id="modalDate"></span></p>
                <p><strong>From:</strong> <span id="modalFrom"></span></p>
                <p><strong>To:</strong> <span id="modalTo"></span></p>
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
let searchTerm = '';
let positionFilter = '';

const feed        = document.getElementById('trackerFeed');
const modal       = document.getElementById('playerModal');
const modalClose  = document.getElementById('rtModalClose');
const modalImage  = document.getElementById('rtModalImage');
const copyBtn     = document.getElementById('rtCopyLink');
const copyNote    = document.getElementById('rtCopyNote');
const searchInput = document.getElementById('rtSearch');
const positionSelect = document.getElementById('rtPosition');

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

        const mark = el('img', 'rt-watermark');
        mark.src = '{{ "/assets/img/water.png" | relative_url }}';
        mark.alt = '';

        // If the photo fails, fall back to the dark placeholder background
        img.addEventListener('error', () => { img.remove(); mark.remove(); });

        wrap.append(img, mark);
    }

    return wrap;
}

/* ---------- Search + position ---------- */

// "DL/OLB" counts as both DL and OLB
function positionsOf(player) {

    return String(player.position || '')
        .split('/')
        .map(t => t.trim().toUpperCase())
        .filter(Boolean);
}

function buildPositionOptions() {

    const set = new Set();

    trackerData.forEach(p => positionsOf(p).forEach(pos => set.add(pos)));

    Array.from(set).sort().forEach(pos => {
        const opt = document.createElement('option');
        opt.value = pos;
        opt.textContent = pos;
        positionSelect.appendChild(opt);
    });
}

function matchesSearch(player) {

    const term = searchTerm.trim().toLowerCase();

    if (!term) return true;

    return [player.name, player.position, player.from, player.to]
        .filter(Boolean)
        .join(' ')
        .toLowerCase()
        .includes(term);
}

/* ---------- Shareable links ---------- */

function slugify(text) {

    return String(text || '')
        .toLowerCase()
        .normalize('NFD')
        .replace(/[\u0300-\u036f]/g, '')
        .replace(/[^a-z0-9]+/g, '-')
        .replace(/^-+|-+$/g, '');
}

// The oldest entry for a name keeps the plain link; later ones add the date.
// Dated links also work as aliases, so previously shared links still open.
function assignSlugs() {

    const used = new Set();

    // trackerData is newest first, so walk it oldest first
    trackerData.slice().reverse().forEach(p => {

        const base = slugify(p.name) || 'player';
        const dated = base + '-' + (p.date || 'entry');
        let slug = used.has(base) ? dated : base;
        let n = 2;

        while (used.has(slug)) slug = dated + '-' + n++;

        used.add(slug);
        p._slug = slug;
        p._alias = dated;
    });
}

function findBySlug(slug) {

    return trackerData.find(x => x._slug === slug) ||
           trackerData.find(x => x._alias === slug);
}

function hashSlug() {

    try {
        return decodeURIComponent(location.hash.slice(1));
    } catch (e) {
        return '';
    }
}

function openFromHash() {

    const slug = hashSlug();

    if (!slug) return;

    const player = findBySlug(slug);

    if (player) openModal(player);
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

        assignSlugs();
        buildPositionOptions();
        updateSummary();
        renderFeed();
        openFromHash();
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

    const data = trackerData.filter(x =>
        (currentFilter === 'all' || x.type === currentFilter) &&
        (!positionFilter || positionsOf(x).includes(positionFilter)) &&
        matchesSearch(x)
    );

    if (!data.length) {
        feed.appendChild(el('div', 'rt-message', 'No entries match those filters.'));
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

// Filter buttons and the summary counters share one filter
function setFilter(filter) {

    currentFilter = filter;

    document.querySelectorAll('.rt-filter-btn, .rt-summary-card').forEach(b => {

        const on = b.dataset.filter === filter;

        b.classList.toggle('active', on);
        b.setAttribute('aria-pressed', on ? 'true' : 'false');
    });

    renderFeed();
}

document.querySelectorAll('.rt-filter-btn, .rt-summary-card').forEach(btn => {

    btn.addEventListener('click', () => {

        // Clicking the active counter again goes back to All
        const isCounter = btn.classList.contains('rt-summary-card');

        if (isCounter && btn.dataset.filter === currentFilter) {
            setFilter('all');
            return;
        }

        setFilter(btn.dataset.filter);
    });
});

searchInput.addEventListener('input', () => {

    searchTerm = searchInput.value;
    renderFeed();
});

positionSelect.addEventListener('change', () => {

    positionFilter = positionSelect.value;
    renderFeed();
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

    copyNote.textContent = '';

    if (player._slug) {
        history.replaceState(null, '', '#' + player._slug);
    }

    modalClose.focus();
}

function closeModal() {

    modal.classList.remove('open');
    document.body.style.overflow = '';

    if (location.hash) {
        history.replaceState(null, '', location.pathname + location.search);
    }

    if (lastFocused && typeof lastFocused.focus === 'function') {
        lastFocused.focus();
    }
}

modalClose.addEventListener('click', closeModal);

// Click on the dark backdrop closes the modal
modal.addEventListener('click', e => {

    if (e.target === modal) closeModal();
});

copyBtn.addEventListener('click', async () => {

    const url = location.href;
    let ok = false;

    try {
        await navigator.clipboard.writeText(url);
        ok = true;
    } catch (e) {
        const box = document.createElement('textarea');
        box.value = url;
        box.style.position = 'fixed';
        box.style.opacity = '0';
        document.body.appendChild(box);
        box.select();
        try { ok = document.execCommand('copy'); } catch (e2) {}
        box.remove();
    }

    copyBtn.focus();
    copyNote.textContent = ok ? 'Link copied!' : 'Could not copy. Copy the address bar instead.';

    setTimeout(() => { copyNote.textContent = ''; }, 2500);
});

// Back/forward or a pasted link while the page is already open
window.addEventListener('hashchange', () => {

    const slug = hashSlug();

    if (!slug) {
        if (modal.classList.contains('open')) closeModal();
        return;
    }

    const player = findBySlug(slug);

    if (player) openModal(player);
});

document.addEventListener('keydown', e => {

    if (!modal.classList.contains('open')) return;

    if (e.key === 'Escape') {
        closeModal();
        return;
    }

    // Keep Tab cycling inside the popup: copy button, close button, source link
    if (e.key === 'Tab') {

        const items = Array.from(modal.querySelectorAll('button, a[href]'))
            .filter(n => !n.closest('[hidden]'));

        if (!items.length) return;

        const first = items[0];
        const last  = items[items.length - 1];
        const active = document.activeElement;

        if (!modal.contains(active)) {
            e.preventDefault();
            first.focus();
        } else if (e.shiftKey && active === first) {
            e.preventDefault();
            last.focus();
        } else if (!e.shiftKey && active === last) {
            e.preventDefault();
            first.focus();
        }
    }
});

</script>
