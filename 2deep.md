---
layout: page
title: Build Your 3-Deep
share-description: Build your own Oregon Ducks three-deep depth chart and save it as a shareable image for the FEBU community!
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
 
[hidden] {
    display: none !important;
}
 
/* ---------- Page layout ---------- */
 
.deep-container {
    width: 100%;
    max-width: 1400px;
    margin: 0 auto;
    font-family: 'Oswald', sans-serif;
}
 
.deep-top {
    display: flex;
    flex-wrap: wrap;
    gap: 1rem;
    align-items: flex-end;
    margin-bottom: 1.25rem;
}
 
.deep-field {
    display: flex;
    flex-direction: column;
}
 
.deep-field label {
    font-weight: 700;
    margin-bottom: 6px;
}
 
.deep-field input {
    padding: 12px;
    font-size: 1rem;
    min-width: 250px;
    font-family: inherit;
}
 
.deep-btn {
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
 
.deep-btn.secondary {
    background: #555;
}
 
.deep-btn:hover:not(:disabled) {
    filter: brightness(115%);
}
 
.deep-btn:disabled {
    opacity: 0.45;
    cursor: not-allowed;
}
 
.deep-btn:focus-visible,
.deep-tab:focus-visible,
.deep-field input:focus-visible,
.deep-pos input:focus-visible {
    outline: 3px solid var(--oregon-yellow);
    outline-offset: 2px;
}
 
/* ---------- Editor ---------- */
 
.deep-tabs {
    display: flex;
    gap: 10px;
    flex-wrap: wrap;
    margin-bottom: 1rem;
}
 
.deep-tab {
    border: none;
    background: #ddd;
    color: #111;
    padding: .75rem 1rem;
    border-radius: 6px;
    cursor: pointer;
    font-family: inherit;
    font-size: 1rem;
}
 
.deep-tab.active {
    background: var(--oregon-green);
    color: white;
}
 
.deep-count {
    margin-left: auto;
    align-self: center;
    color: #666;
}
 
.deep-status {
    color: #666;
    font-size: .95rem;
    margin: -.25rem 0 1rem;
}
 
.deep-panel {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    gap: 12px;
    margin-bottom: 2rem;
}
 
.deep-pos {
    background: #f1f1f1;
    border-left: 5px solid var(--oregon-green);
    border-radius: 6px;
    padding: 10px;
    display: flex;
    flex-direction: column;
    gap: 6px;
}
 
.deep-pos-label {
    font-weight: 700;
    color: var(--oregon-green);
}
 
.deep-pos input {
    padding: 8px;
    font-size: 1rem;
    width: 100%;
    box-sizing: border-box;
    font-family: inherit;
}
 
/* ---------- Preview card ---------- */
 
.deep-card {
    width: 100%;
    background: var(--dark-bg);
    color: white;
    border: 4px solid var(--oregon-green);
    border-radius: 10px;
    overflow: hidden;
    font-family: 'Oswald', sans-serif;
}
 
.deep-card-header {
    background: var(--oregon-green);
    padding: 1rem 1.5rem;
    display: flex;
    justify-content: space-between;
    align-items: baseline;
    flex-wrap: wrap;
    gap: .5rem;
}
 
.deep-title {
    font-size: clamp(1.6rem, 4vw, 2.6rem);
    font-weight: 700;
}
 
.deep-by {
    font-size: clamp(1rem, 2vw, 1.5rem);
    color: var(--oregon-yellow);
}
 
.deep-sections {
    display: grid;
    grid-template-columns: 1fr;
    gap: 1.25rem;
    padding: 1.25rem 1.5rem;
}
 
.deep-section-title {
    margin: 0 0 .6rem;
    color: var(--oregon-yellow);
    font-size: 1.4rem;
    letter-spacing: .08em;
    border-bottom: 2px solid var(--oregon-green);
    padding-bottom: 4px;
}
 
.deep-row {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
    gap: 8px;
    margin-bottom: 8px;
}
 
.deep-cell {
    background: #1a1a1a;
    border-left: 4px solid var(--oregon-yellow);
    border-radius: 4px;
    padding: 6px 10px;
    min-width: 0;
}
 
.deep-cell-label {
    color: var(--oregon-yellow);
    font-size: .85rem;
    font-weight: 700;
    letter-spacing: .05em;
    margin-bottom: 2px;
}
 
.deep-line {
    display: flex;
    gap: 6px;
    font-size: 1.05rem;
    line-height: 1.25;
    overflow-wrap: anywhere;
}
 
.deep-line b {
    color: var(--oregon-yellow);
    flex-shrink: 0;
    width: 1em;
    font-weight: 500;
}
 
.deep-line span.empty {
    color: #666;
}
 
/* Jersey number shown before a player's name */
.deep-jersey {
    color: #ddd;
    font-weight: 700;
    flex-shrink: 0;
}
 
.deep-jersey:empty {
    display: none;
}
 
.deep-card-footer {
    background: var(--oregon-green);
    text-align: center;
    padding: .75rem;
    font-size: clamp(1rem, 1.5vw, 1.3rem);
}
 
/* ---------- Export mode (applied only to an offscreen clone) ---------- */
 
.deep-card.export-mode {
    width: 1400px !important;
    max-width: none !important;
}
 
.export-mode .deep-sections {
    grid-template-columns: 1fr 1fr;
}
 
.export-mode .deep-section-st {
    grid-column: 1 / -1;
}
 
.export-mode .deep-row {
    grid-template-columns: repeat(var(--cols), 1fr);
}
 
.export-mode .deep-title {
    font-size: 2.4rem;
}
 
.export-mode .deep-by {
    font-size: 1.4rem;
}
 
.export-stage {
    position: fixed;
    top: 0;
    left: -10000px;
    pointer-events: none;
}
 
/* ---------- Mobile ---------- */
 
@media (max-width: 768px) {
 
    .deep-top {
        flex-direction: column;
        align-items: stretch;
    }
 
    .deep-field input,
    .deep-btn {
        width: 100%;
        box-sizing: border-box;
    }
 
    .deep-count {
        width: 100%;
        margin-left: 0;
    }
 
    .deep-panel {
        grid-template-columns: 1fr 1fr;
    }
 
    .deep-sections {
        padding: 1rem;
    }
}
 
</style>
 
<div class="deep-container">
 
    <h1>🦆 Build Your 3-Deep</h1>
 
    <p>Fill in your starter (1), backup (2), and third-string player (3) at every position, then download or share your depth chart.</p>
 
    <div class="deep-top">
 
        <div class="deep-field">
            <label for="deepUser">Username</label>
            <input type="text" id="deepUser" placeholder="Enter your username" maxlength="30">
        </div>
 
        <button type="button" class="deep-btn" id="deepDownload" disabled>
            📥 Download 3-Deep
        </button>
 
        <button type="button" class="deep-btn" id="deepShare" disabled>
            📤 Share 3-Deep
        </button>
 
        <button type="button" class="deep-btn secondary" id="deepReset">
            Reset
        </button>
 
    </div>
 
    <div class="deep-tabs" role="group" aria-label="Position group">
        <button type="button" class="deep-tab active" data-panel="off" aria-pressed="true">Offense</button>
        <button type="button" class="deep-tab" data-panel="def" aria-pressed="false">Defense</button>
        <button type="button" class="deep-tab" data-panel="st" aria-pressed="false">Special Teams</button>
        <span class="deep-count" id="deepCount" aria-live="polite">0 / 0 filled</span>
    </div>
 
    <div class="deep-status" id="rosterStatus" aria-live="polite">Loading roster suggestions...</div>
 
    <div id="deepEditor"></div>
 
    <div id="rosterLists" hidden></div>
 
    <h2>Preview</h2>
 
    <div id="deepCard" class="deep-card">
 
        <div class="deep-card-header">
            <span class="deep-title">FEBU 3-DEEP</span>
            <span class="deep-by" id="deepBy" hidden></span>
        </div>
 
        <div class="deep-sections" id="deepSections"></div>
 
        <div class="deep-card-footer">
            FEBUDucks.com • #GoDucks
        </div>
 
    </div>
 
</div>
 
<script>
 
/* ---------- Formation ---------- */
 
// Each row of the formation. `k` is the unique key, `l` is the label.
// This is a generic base-defense / spread-offense look; edit freely.
const SECTIONS = [
    {
        id: 'off',
        title: 'OFFENSE',
        rows: [
            [ {k:'wrx', l:'WR (X)'}, {k:'wrs', l:'WR (Slot)'}, {k:'wrz', l:'WR (Z)'}, {k:'te', l:'TE'} ],
            [ {k:'lt', l:'LT'}, {k:'lg', l:'LG'}, {k:'c', l:'C'}, {k:'rg', l:'RG'}, {k:'rt', l:'RT'} ],
            [ {k:'qb', l:'QB'}, {k:'rb', l:'RB'} ]
        ]
    },
    {
        id: 'def',
        title: 'DEFENSE',
        rows: [
            [ {k:'edl', l:'EDGE (L)'}, {k:'dt1', l:'DT 1'}, {k:'dt2', l:'DT 2'}, {k:'edr', l:'EDGE (R)'} ],
            [ {k:'lb1', l:'LB 1'}, {k:'lb2', l:'LB 2'} ],
            [ {k:'cbl', l:'CB (L)'}, {k:'cbr', l:'CB (R)'}, {k:'nb', l:'NICKEL'}, {k:'fs', l:'FS'}, {k:'ss', l:'SS'} ]
        ]
    },
    {
        id: 'st',
        title: 'SPECIAL TEAMS',
        rows: [
            [ {k:'k', l:'K'}, {k:'p', l:'P'}, {k:'ls', l:'LS'}, {k:'ret', l:'KR / PR'} ]
        ]
    }
];
 
// Which roster.json position groups each spot suggests (ESPN uses DL / LB / DB / PK).
// Suggestions only: any name can still be typed in.
const POS_GROUPS = {
    wrx: ['WR'], wrs: ['WR'], wrz: ['WR'], te: ['TE'],
    lt: ['OL'], lg: ['OL'], c: ['OL'], rg: ['OL'], rt: ['OL'],
    qb: ['QB'], rb: ['RB'],
    edl: ['DL', 'LB'], dt1: ['DL'], dt2: ['DL'], edr: ['DL', 'LB'],
    lb1: ['LB'], lb2: ['LB'],
    cbl: ['DB'], cbr: ['DB'], nb: ['DB'], fs: ['DB'], ss: ['DB'],
    k: ['PK'], p: ['P'], ls: ['LS'],
    ret: ['WR', 'RB', 'DB']
};
 
const STORAGE_KEY = 'febuTwoDeep';
 
const picks = {};          // { 'qb-1': 'Name', 'qb-2': 'Name', ... }
const previewEls = {};     // key -> preview <span>
const jerseyEls = {};      // key -> preview jersey number <span>
const inputEls = {};       // key -> editor <input>
const numbers = {};        // lowercase player name -> jersey number
 
const allSlots = [];
 
SECTIONS.forEach(s =>
    s.rows.forEach(row =>
        row.forEach(pos => {
            allSlots.push(pos.k + '-1', pos.k + '-2', pos.k + '-3');
        })));
 
const userInput   = document.getElementById('deepUser');
const downloadBtn = document.getElementById('deepDownload');
const shareBtn    = document.getElementById('deepShare');
const resetBtn    = document.getElementById('deepReset');
const countEl     = document.getElementById('deepCount');
const byEl        = document.getElementById('deepBy');
const cardEl      = document.getElementById('deepCard');
 
/* ---------- Helpers ---------- */
 
function el(tag, className, text) {
 
    const node = document.createElement(tag);
 
    if (className) node.className = className;
    if (text !== undefined) node.textContent = text;
 
    return node;
}
 
function filledCount() {
    return allSlots.filter(key => (picks[key] || '').trim()).length;
}
 
function updateCount() {
 
    const filled = filledCount();
 
    countEl.textContent = filled + ' / ' + allSlots.length + ' filled';
 
    downloadBtn.disabled = filled === 0;
    shareBtn.disabled = filled === 0;
}
 
function updatePreviewSlot(key) {
 
    const span = previewEls[key];
    const value = (picks[key] || '').trim();
    const number = numbers[value.toLowerCase()];
 
    span.textContent = value || '—';
    span.classList.toggle('empty', !value);
 
    if (jerseyEls[key]) {
        jerseyEls[key].textContent =
            (value && number !== undefined) ? '#' + number : '';
    }
}
 
function updateBy() {
 
    const name = userInput.value.trim();
 
    byEl.textContent = name ? 'Built by ' + name : '';
    byEl.hidden = !name;
}
 
/* ---------- Save / load (per-browser convenience) ---------- */
 
function save() {
 
    try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify({
            user: userInput.value,
            picks: picks
        }));
    } catch (e) {
        // Storage may be unavailable (private mode); the builder still works
    }
}
 
function load() {
 
    try {
 
        const saved = JSON.parse(localStorage.getItem(STORAGE_KEY) || 'null');
 
        if (!saved) return;
 
        userInput.value = saved.user || '';
 
        allSlots.forEach(key => {
            if (saved.picks && typeof saved.picks[key] === 'string') {
                picks[key] = saved.picks[key];
            }
        });
 
    } catch (e) {
        // Ignore corrupt or unavailable saved data
    }
}
 
/* ---------- Build the editor and the preview from SECTIONS ---------- */
 
function buildEditor() {
 
    const editor = document.getElementById('deepEditor');
 
    SECTIONS.forEach((section, index) => {
 
        const panel = el('div', 'deep-panel');
 
        panel.dataset.panel = section.id;
        panel.hidden = index !== 0;
 
        section.rows.forEach(row => {
            row.forEach(pos => {
 
                const box = el('div', 'deep-pos');
 
                box.appendChild(el('div', 'deep-pos-label', pos.l));
 
                [1, 2, 3].forEach(n => {
 
                    const key = pos.k + '-' + n;
 
                    const input = document.createElement('input');
 
                    input.type = 'text';
                    input.maxLength = 30;
                    input.placeholder = n === 1 ? 'Starter' : n === 2 ? 'Backup' : '3rd String';
                    input.setAttribute('list', 'roster-' + pos.k);
                    input.setAttribute('aria-label', pos.l + (n === 1 ? ' starter' : n === 2 ? ' backup' : ' third string'));
                    input.autocomplete = 'off';
 
                    input.addEventListener('input', () => {
                        picks[key] = input.value;
                        updatePreviewSlot(key);
                        updateCount();
                        save();
                    });
 
                    inputEls[key] = input;
 
                    box.appendChild(input);
                });
 
                panel.appendChild(box);
            });
        });
 
        editor.appendChild(panel);
    });
}
 
function buildPreview() {
 
    const container = document.getElementById('deepSections');
 
    SECTIONS.forEach(section => {
 
        const wrap = el('section', 'deep-section deep-section-' + section.id);
 
        wrap.appendChild(el('h3', 'deep-section-title', section.title));
 
        section.rows.forEach(row => {
 
            const rowEl = el('div', 'deep-row');
 
            rowEl.style.setProperty('--cols', row.length);
 
            row.forEach(pos => {
 
                const cell = el('div', 'deep-cell');
 
                cell.appendChild(el('div', 'deep-cell-label', pos.l));
 
                [1, 2, 3].forEach(n => {
 
                    const key = pos.k + '-' + n;
 
                    const line = el('div', 'deep-line');
 
                    line.appendChild(el('b', '', String(n)));
 
                    const jersey = el('span', 'deep-jersey');
 
                    jerseyEls[key] = jersey;
 
                    line.appendChild(jersey);
 
                    const span = el('span', 'empty', '—');
 
                    previewEls[key] = span;
 
                    line.appendChild(span);
                    cell.appendChild(line);
                });
 
                rowEl.appendChild(cell);
            });
 
            wrap.appendChild(rowEl);
        });
 
        container.appendChild(wrap);
    });
}
 
buildEditor();
buildPreview();
load();
 
// Apply any saved values to the editor and preview
allSlots.forEach(key => {
    inputEls[key].value = picks[key] || '';
    updatePreviewSlot(key);
});
 
updateBy();
updateCount();
 
/* ---------- Tabs ---------- */
 
document.querySelectorAll('.deep-tab').forEach(tab => {
 
    tab.addEventListener('click', () => {
 
        document.querySelectorAll('.deep-tab').forEach(t => {
            t.classList.remove('active');
            t.setAttribute('aria-pressed', 'false');
        });
 
        tab.classList.add('active');
        tab.setAttribute('aria-pressed', 'true');
 
        document.querySelectorAll('.deep-panel').forEach(panel => {
            panel.hidden = panel.dataset.panel !== tab.dataset.panel;
        });
    });
 
});
 
/* ---------- Username / reset ---------- */
 
userInput.addEventListener('input', () => {
    updateBy();
    save();
});
 
resetBtn.addEventListener('click', () => {
 
    if (!confirm('Clear your whole depth chart?')) return;
 
    allSlots.forEach(key => {
        picks[key] = '';
        inputEls[key].value = '';
        updatePreviewSlot(key);
    });
 
    updateCount();
    save();
});
 
/* ---------- Optional roster suggestions ---------- */
 
// If /assets/data/roster.json exists, its players appear as autocomplete suggestions,
// filtered by position group for each spot (see POS_GROUPS).
// Format: [{ "name": "Dante Moore", "number": 5, "position": "QB", "class": "SR" }, ...]
// A player's number shows in the preview when the typed name matches a roster name.
// Typing any name still works, and a plain ["Name", ...] list is also accepted.
fetch('{{ "/assets/data/roster.json" | relative_url }}')
    .then(res => {
 
        if (!res.ok) throw new Error('No roster file');
 
        return res.json();
    })
    .then(data => {
 
        const players = data
            .map(item => typeof item === 'string' ? { name: item } : item)
            .filter(p => p && p.name)
            .sort((a, b) => a.name.localeCompare(b.name));
 
        // Remember jersey numbers by name
        players.forEach(p => {
            if (p.number !== undefined && p.number !== null && p.number !== '') {
                numbers[String(p.name).trim().toLowerCase()] = p.number;
            }
        });
 
        // Refresh any names already saved in the browser
        allSlots.forEach(updatePreviewSlot);
 
        const holder = document.getElementById('rosterLists');
 
        SECTIONS.forEach(section =>
            section.rows.forEach(row =>
                row.forEach(pos => {
 
                    const groups = POS_GROUPS[pos.k];
 
                    const list = document.createElement('datalist');
 
                    list.id = 'roster-' + pos.k;
 
                    players
                        // Entries with no position info show up everywhere
                        .filter(p => !p.position || !groups || groups.includes(p.position))
                        .forEach(p => {
 
                            const option = document.createElement('option');
 
                            // Value only: some browsers show a label *instead of* the value,
                            // which hides the player's name
                            option.value = p.name;
 
                            list.appendChild(option);
                        });
 
                    holder.appendChild(list);
                })));
 
        document.getElementById('rosterStatus').textContent =
            '✅ Roster loaded (' + players.length + ' players). Start typing a name to see suggestions.';
    })
    .catch(error => {
 
        // No roster file: free-text entry only
        console.warn('Could not load roster.json:', error);
 
        document.getElementById('rosterStatus').textContent =
            '⚠️ Roster suggestions are unavailable right now. You can still type any name.';
    });
 
/* ---------- Export ---------- */
 
// Download a generated image
function triggerDownload(blob, filename) {
 
    const url = URL.createObjectURL(blob);
 
    const link = document.createElement('a');
 
    link.href = url;
    link.download = filename;
    link.style.display = 'none';
 
    document.body.appendChild(link);
 
    link.click();
 
    setTimeout(() => {
        link.remove();
        URL.revokeObjectURL(url);
    }, 1000);
}
 
/* ---------- Generate Image ---------- */
 
async function generateImage() {
 
    let stage;
 
    try {
 
        // Wait for the Oswald font to load
        await document.fonts.ready;
 
        // Clone the preview without changing the visible card
        const clone = cardEl.cloneNode(true);
 
        clone.removeAttribute('id');
        clone.classList.add('export-mode');
 
        // Create the offscreen export area
        stage = document.createElement('div');
 
        stage.className = 'export-stage';
 
        stage.appendChild(clone);
 
        document.body.appendChild(stage);
 
        // Allow browser to finish rendering
        await new Promise(resolve =>
            requestAnimationFrame(() =>
                requestAnimationFrame(resolve)
            )
        );
 
        // Generate the image
        const canvas = await html2canvas(clone, {
            scale: 2,
            backgroundColor: '#0A0A0A',
            logging: false,
            scrollX: 0,
            scrollY: 0
        });
 
        // Convert canvas into PNG
        const blob = await new Promise(resolve =>
            canvas.toBlob(resolve, 'image/png')
        );
 
        if (!blob) {
            throw new Error('Unable to generate image.');
        }
 
        // Create a safe filename
        const safeUser = userInput.value
            .trim()
            .replace(/[^a-zA-Z0-9]+/g, '-')
            .replace(/^-+|-+$/g, '')
            .toLowerCase();
 
        const filename =
            'febu-3-deep' +
            (safeUser ? '-' + safeUser : '') +
            '.png';
 
        // Return the generated image
        return new File([blob], filename, { type: 'image/png' });
 
    } finally {
 
        // Remove temporary export elements
        if (stage && stage.parentNode) {
            stage.remove();
        }
    }
}
 
/* ---------- Download Button ---------- */
 
downloadBtn.addEventListener('click', async () => {
 
    if (filledCount() === 0) return;
 
    const originalLabel = downloadBtn.textContent;
 
    downloadBtn.disabled = true;
    shareBtn.disabled = true;
 
    downloadBtn.textContent = 'Generating...';
 
    try {
 
        // Generate the depth chart image
        const file = await generateImage();
 
        // Download PNG
        triggerDownload(file, file.name);
 
    } catch (error) {
 
        console.error(error);
 
        alert('Unable to generate image. Please try again.');
 
    } finally {
 
        downloadBtn.textContent = originalLabel;
 
        updateCount();
    }
});
 
/* ---------- Share Button ---------- */
 
shareBtn.addEventListener('click', async () => {
 
    if (filledCount() === 0) return;
 
    const originalLabel = shareBtn.textContent;
 
    shareBtn.disabled = true;
    downloadBtn.disabled = true;
 
    shareBtn.textContent = 'Preparing image...';
 
    try {
 
        // Generate the same image used by Download
        const file = await generateImage();
 
        // Check whether native file sharing is supported
        if (
            navigator.share &&
            navigator.canShare &&
            navigator.canShare({ files: [file] })
        ) {
 
            try {
 
                // Open the device's native sharing menu
                await navigator.share({
                    files: [file],
                    title: 'My FEBU 3-Deep',
                    text: 'Check out my Oregon Ducks 3-Deep! 🦆\n\nBuild yours at https://febuducks.com/2deep/'
                });
 
            } catch (error) {
 
                // User canceled sharing
                if (error.name !== 'AbortError') {
                    throw error;
                }
            }
 
        } else {
 
            // Browser doesn't support native image sharing
            triggerDownload(file, file.name);
 
            alert(
                'Your depth chart has been downloaded! ' +
                'You can now upload it to X, Discord, or anywhere else.'
            );
        }
 
    } catch (error) {
 
        console.error(error);
 
        alert('Unable to share your image. Please try downloading it instead.');
 
    } finally {
 
        shareBtn.textContent = originalLabel;
 
        updateCount();
    }
});
 
</script>
 
