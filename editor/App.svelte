<script>
    import { tick, untrack } from "svelte";

    const STORAGE_KEY = "svg-path-editor";
    const COLORS = ["#2563eb", "#dc2626", "#16a34a", "#9333ea", "#ea580c", "#0891b2"];
    const CONTROL_COUNT = { L: 0, Q: 1, C: 2 };

    // ---------- model ----------
    // path = { id, name, color, closed, start: {x,y} | null, segments: [{ type, controls: [{x,y}], end: {x,y} }] }

    let nextId = 1;

    function makePath(name, start = null, segments = []) {
        const id = nextId++;
        return { id, name: name ?? `Path ${id}`, color: COLORS[(id - 1) % COLORS.length], closed: false, start, segments };
    }

    function samplePath() {
        const p = (x, y) => ({ x, y });
        return makePath("Wave", p(40, 148), [
            { type: "C", controls: [p(119, 14), p(404, 370)], end: p(656, 254) },
            { type: "C", controls: [p(940, 125), p(745, 443)], end: p(1084, 284) },
            { type: "C", controls: [p(1272, 195), p(1500, 326)], end: p(1444, 470) },
        ]);
    }

    function loadSaved() {
        try {
            const saved = JSON.parse(localStorage.getItem(STORAGE_KEY));
            if (Array.isArray(saved) && saved.length) {
                nextId = Math.max(...saved.map(p => p.id)) + 1;
                return saved;
            }
        } catch {
            // ignore broken storage
        }
        return [samplePath()];
    }

    const initialPaths = loadSaved();
    let paths = $state(initialPaths);
    let selectedId = $state(initialPaths[0]?.id ?? null);
    let tool = $state("C");
    let snap = $state(false);
    let gridSize = $state(10);
    let moveHandles = $state(true);
    let showGrid = $state(true);
    let message = $state("");
    let dError = $state("");

    // ---------- page & zoom ----------
    const PAGE_KEY = "svg-path-editor:page";
    const PAGE_PRESETS = [
        { id: "banner", label: "Wide banner", w: 1600, h: 600 },
        { id: "hd", label: "HD", w: 1280, h: 720 },
        { id: "fhd", label: "Full HD", w: 1920, h: 1080 },
        { id: "4k", label: "4K UHD", w: 3840, h: 2160 },
        { id: "square", label: "Square post", w: 1080, h: 1080 },
        { id: "story", label: "Story", w: 1080, h: 1920 },
        { id: "og", label: "Open Graph", w: 1200, h: 630 },
        { id: "a4", label: "A4 (96 dpi)", w: 794, h: 1123 },
        { id: "a5", label: "A5 (96 dpi)", w: 559, h: 794 },
        { id: "letter", label: "US Letter (96 dpi)", w: 816, h: 1056 },
        { id: "icon24", label: "Icon", w: 24, h: 24 },
        { id: "icon512", label: "App icon", w: 512, h: 512 },
    ];
    const ZOOM_MIN = 0.05;
    const ZOOM_MAX = 32;
    const STAGE_PAD = 40;

    const savedPage = (() => {
        try { return JSON.parse(localStorage.getItem(PAGE_KEY)) ?? {}; } catch { return {}; }
    })();
    let W = $state(savedPage.w > 0 ? savedPage.w : 1600);
    let H = $state(savedPage.h > 0 ? savedPage.h : 600);
    let zoom = $state(savedPage.zoom > 0 ? savedPage.zoom : 1);

    $effect(() => {
        localStorage.setItem(PAGE_KEY, JSON.stringify({ w: W, h: H, zoom }));
    });

    const presetId = $derived(
        PAGE_PRESETS.find(p => (p.w === W && p.h === H) || (p.w === H && p.h === W))?.id ?? "custom",
    );

    let stage;
    let pan = $state(null);
    let spaceDown = $state(false);

    const clampSize = v => Math.min(20000, Math.max(1, Math.round(Number(v) || 1)));

    function setPage(w, h) {
        W = clampSize(w);
        H = clampSize(h);
        tick().then(fitZoom);
    }

    function pickPreset(id) {
        const p = PAGE_PRESETS.find(p => p.id === id);
        if (!p) return;
        // keep the current orientation
        const portrait = H > W;
        setPage(portrait ? Math.min(p.w, p.h) : Math.max(p.w, p.h), portrait ? Math.max(p.w, p.h) : Math.min(p.w, p.h));
    }

    // change zoom while keeping the page point under (cx, cy) fixed on screen
    async function setZoom(z, cx, cy) {
        z = Math.min(ZOOM_MAX, Math.max(ZOOM_MIN, z));
        if (z === zoom || !svg) return;
        const sr = stage.getBoundingClientRect();
        cx ??= sr.left + sr.width / 2;
        cy ??= sr.top + sr.height / 2;
        const before = svg.getBoundingClientRect();
        const u = (cx - before.left) / zoom;
        const v = (cy - before.top) / zoom;
        zoom = z;
        await tick();
        const after = svg.getBoundingClientRect();
        stage.scrollLeft += after.left + u * z - cx;
        stage.scrollTop += after.top + v * z - cy;
    }

    const zoomBy = factor => setZoom(zoom * factor);

    function fitZoom() {
        if (!stage) return;
        const z = Math.min((stage.clientWidth - STAGE_PAD * 2) / W, (stage.clientHeight - STAGE_PAD * 2) / H);
        zoom = Math.min(ZOOM_MAX, Math.max(ZOOM_MIN, z));
        tick().then(() => {
            stage.scrollLeft = (stage.scrollWidth - stage.clientWidth) / 2;
            stage.scrollTop = (stage.scrollHeight - stage.clientHeight) / 2;
        });
    }

    // first visit: fit the page once, after that the size stays fixed
    $effect(() => {
        if (!(savedPage.zoom > 0)) untrack(fitZoom);
    });

    // wheel needs a non-passive listener so Ctrl/⌘ + wheel (and pinch) does not zoom the browser
    $effect(() => {
        const onWheel = e => {
            if (!e.ctrlKey && !e.metaKey) return;
            e.preventDefault();
            const delta = Math.max(-30, Math.min(30, e.deltaY));
            setZoom(zoom * Math.exp(-delta * 0.01), e.clientX, e.clientY);
        };
        stage.addEventListener("wheel", onWheel, { passive: false });
        return () => stage.removeEventListener("wheel", onWheel);
    });

    function onStagePointerDown(e) {
        if (!(e.button === 1 || (e.button === 0 && spaceDown))) return;
        e.preventDefault();
        e.stopPropagation();
        stage.setPointerCapture(e.pointerId);
        pan = { x: e.clientX, y: e.clientY };
    }

    function onStagePointerMove(e) {
        if (!pan) return;
        stage.scrollLeft -= e.clientX - pan.x;
        stage.scrollTop -= e.clientY - pan.y;
        pan = { x: e.clientX, y: e.clientY };
    }

    function onStagePointerUp() {
        pan = null;
    }

    let svg;
    let drag = null;
    let lastPress = null;
    let history = [];

    const selected = $derived(paths.find(p => p.id === selectedId) ?? null);
    const refs = $derived(selected ? pointRefs(selected) : []);

    $effect(() => {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(paths));
    });

    // ---------- helpers ----------
    const fmt = p => `${p.x},${p.y}`;
    const lerp = (a, b, t) => ({ x: Math.round(a.x + (b.x - a.x) * t), y: Math.round(a.y + (b.y - a.y) * t) });

    function toD(path) {
        if (!path.start) return "";
        let d = `M ${fmt(path.start)}`;
        for (const s of path.segments) {
            d += ` ${s.type} ${[...s.controls, s.end].map(fmt).join(" ")}`;
        }
        return path.closed ? d + " Z" : d;
    }

    // every point of a path in drawing order, with a reference describing where it lives
    function pointRefs(path) {
        if (!path.start) return [];
        const refs = [{ kind: "vertex", si: -1, point: path.start }];
        path.segments.forEach((s, si) => {
            s.controls.forEach((c, ci) => refs.push({ kind: "control", si, ci, point: c }));
            refs.push({ kind: "vertex", si, point: s.end });
        });
        return refs;
    }

    function prevVertex(path, si) {
        return si === 0 ? path.start : path.segments[si - 1].end;
    }

    function parseD(d) {
        const tokens = d.match(/[A-Za-z]|-?\d*\.?\d+(?:e[-+]?\d+)?/g) ?? [];
        let i = 0;
        let cmd = null;
        let start = null;
        let closed = false;
        const segments = [];
        const num = () => {
            const n = Number(tokens[i++]);
            if (!Number.isFinite(n)) throw new Error("expected a number");
            return Math.round(n);
        };
        const pt = () => ({ x: num(), y: num() });

        while (i < tokens.length) {
            if (/[A-Za-z]/.test(tokens[i])) {
                cmd = tokens[i++];
                if (!"MLQCZ".includes(cmd)) throw new Error(`"${cmd}" not supported, use absolute M L Q C Z`);
                if (cmd === "Z") { closed = true; continue; }
            }
            if (!cmd) throw new Error("path must start with M");
            if (cmd === "M") {
                if (start) throw new Error("only one M per path");
                start = pt();
                cmd = "L";
                continue;
            }
            const controls = Array.from({ length: CONTROL_COUNT[cmd] }, pt);
            segments.push({ type: cmd, controls, end: pt() });
        }
        if (!start) throw new Error("path must start with M");
        return { start, segments, closed };
    }

    function svgPoint(e) {
        const pt = svg.createSVGPoint();
        pt.x = e.clientX;
        pt.y = e.clientY;
        const p = pt.matrixTransform(svg.getScreenCTM().inverse());
        const step = snap ? Math.max(1, gridSize) : 1;
        return { x: Math.round(p.x / step) * step, y: Math.round(p.y / step) * step };
    }

    function flash(text) {
        message = text;
        setTimeout(() => { if (message === text) message = ""; }, 1800);
    }

    // ---------- history ----------
    function remember() {
        history.push(JSON.stringify(paths));
        if (history.length > 100) history.shift();
    }

    function undo() {
        const last = history.pop();
        if (!last) return;
        paths = JSON.parse(last);
        if (!paths.some(p => p.id === selectedId)) selectedId = paths[0]?.id ?? null;
    }

    // ---------- path actions ----------
    function addPath() {
        remember();
        const p = makePath();
        paths.push(p);
        selectedId = p.id;
        flash("Click on the canvas to place points");
    }

    function removePath(id) {
        remember();
        paths = paths.filter(p => p.id !== id);
        if (selectedId === id) selectedId = paths[0]?.id ?? null;
    }

    function duplicatePath(path) {
        remember();
        const copy = JSON.parse(JSON.stringify(path));
        const p = makePath(`${path.name} copy`, copy.start, copy.segments);
        p.closed = copy.closed;
        paths.push(p);
        selectedId = p.id;
    }

    function addPoint(path, at) {
        remember();
        if (!path.start) {
            path.start = at;
            return;
        }
        const from = path.segments.length ? path.segments.at(-1).end : path.start;
        path.segments.push({ type: tool, controls: defaultControls(tool, from, at), end: at });
    }

    function defaultControls(type, from, to, existing = []) {
        if (type === "L") return [];
        if (type === "Q") return [existing[0] ?? lerp(from, to, 0.5)];
        return [existing[0] ?? lerp(from, to, 1 / 3), existing[1] ?? lerp(from, to, 2 / 3)];
    }

    function setSegmentType(path, si, type) {
        remember();
        const s = path.segments[si];
        s.controls = defaultControls(type, prevVertex(path, si), s.end, s.controls);
        s.type = type;
    }

    function removeVertex(path, si) {
        remember();
        if (si === -1) {
            const first = path.segments.shift();
            path.start = first ? first.end : null;
        } else {
            path.segments.splice(si, 1);
        }
    }

    // your original "automove": put a vertex on the line between its neighbours,
    // which makes the curve pass smoothly through it
    function straighten(path, ref) {
        const refs = pointRefs(path);
        const i = refs.findIndex(r => r.point === ref.point);
        if (i <= 0 || i >= refs.length - 1) return;

        const a = refs[i - 1].point;
        const b = refs[i + 1].point;
        const p = ref.point;
        const vx = b.x - a.x;
        const vy = b.y - a.y;
        const len = vx * vx + vy * vy;
        if (len === 0) return;

        remember();
        const t = ((p.x - a.x) * vx + (p.y - a.y) * vy) / len;
        p.x = Math.round(a.x + t * vx);
        p.y = Math.round(a.y + t * vy);
    }

    // controls attached to a vertex (the handles on either side of it)
    function attachedControls(path, si) {
        const list = [];
        const before = path.segments[si];
        const after = path.segments[si + 1];
        if (si >= 0 && before?.controls.length) list.push(before.controls.at(-1));
        if (after?.controls.length) list.push(after.controls[0]);
        return list;
    }

    // ---------- pointer handling ----------
    function onPointPointerDown(e, path, ref) {
        e.stopPropagation();
        if (e.button !== 0) return;
        selectedId = path.id;
        // double-click is detected here because pointer capture swallows dblclick
        const now = performance.now();
        if (lastPress && lastPress.point === ref.point && now - lastPress.time < 350) {
            lastPress = null;
            if (ref.kind === "vertex") straighten(path, ref);
            return;
        }
        lastPress = { point: ref.point, time: now };
        remember();
        const start = svgPoint(e);
        const extra = ref.kind === "vertex" && moveHandles && !e.altKey ? attachedControls(path, ref.si) : [];
        drag = {
            last: start,
            points: [ref.point, ...extra],
        };
        svg.setPointerCapture(e.pointerId);
    }

    function onCanvasPointerDown(e) {
        if (e.button !== 0) return;
        if (!selected) {
            addPath();
        }
        addPoint(selected, svgPoint(e));
    }

    function onPointerMove(e) {
        if (!drag) return;
        const p = svgPoint(e);
        const dx = p.x - drag.last.x;
        const dy = p.y - drag.last.y;
        if (!dx && !dy) return;
        for (const point of drag.points) {
            point.x += dx;
            point.y += dy;
        }
        drag.last = p;
    }

    function onPointerUp() {
        drag = null;
    }

    function onKeyDown(e) {
        if (e.target.closest("input, textarea, select")) return;
        const mod = e.metaKey || e.ctrlKey;
        if (e.code === "Space") {
            e.preventDefault();
            spaceDown = true;
        } else if (mod && (e.key === "=" || e.key === "+")) {
            e.preventDefault();
            zoomBy(1.25);
        } else if (mod && e.key === "-") {
            e.preventDefault();
            zoomBy(1 / 1.25);
        } else if (mod && e.key === "0") {
            e.preventDefault();
            setZoom(1);
        } else if (mod && e.key === "z") {
            e.preventDefault();
            undo();
        } else if (selected && (e.key === "Backspace" || e.key === "Delete")) {
            e.preventDefault();
            if (selected.segments.length) removeVertex(selected, selected.segments.length - 1);
            else if (selected.start) removeVertex(selected, -1);
        } else if ("lqc".includes(e.key.toLowerCase()) && e.key.length === 1) {
            tool = e.key.toUpperCase();
        }
    }

    // ---------- output ----------
    function applyD(path, value) {
        try {
            const parsed = parseD(value);
            remember();
            Object.assign(path, parsed);
            dError = "";
        } catch (err) {
            dError = err.message;
        }
    }

    function exportSvg() {
        const body = paths
            .filter(p => p.start)
            .map(p => `  <path d="${toD(p)}" fill="none" stroke="${p.color}" stroke-width="2"/>`)
            .join("\n");
        return `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 ${W} ${H}">\n${body}\n</svg>`;
    }

    async function copy(text, what) {
        try {
            await navigator.clipboard.writeText(text);
            flash(`${what} copied`);
        } catch {
            flash("Clipboard not available");
        }
    }

    function clearAll() {
        if (!confirm("Delete all paths?")) return;
        remember();
        paths = [];
        selectedId = null;
    }

    // ---------- panel docking ----------
    const PANEL_KEY = "svg-path-editor:panel";
    let side = $state(localStorage.getItem(PANEL_KEY) === "left" ? "left" : "right");
    let panelDrag = $state(null);
    let colorMenu = $state(null);

    $effect(() => {
        localStorage.setItem(PANEL_KEY, side);
    });

    const dropSide = $derived(panelDrag ? (panelDrag.x < window.innerWidth / 2 ? "left" : "right") : side);

    function onGripDown(e) {
        if (e.button !== 0) return;
        e.currentTarget.setPointerCapture(e.pointerId);
        panelDrag = { startX: e.clientX, x: e.clientX };
    }

    function onGripMove(e) {
        if (panelDrag) panelDrag.x = e.clientX;
    }

    function onGripUp() {
        if (!panelDrag) return;
        side = dropSide;
        panelDrag = null;
    }

    const TYPE_LABEL = { L: "Line", Q: "Quadratic", C: "Cubic" };
</script>

{#snippet icon(name, size = 16)}
    <svg class="ico" width={size} height={size} viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        {#if name === "plus"}<path d="M12 5v14M5 12h14" />
        {:else if name === "copy"}<rect x="9" y="9" width="11" height="11" rx="2" /><path d="M5 15V6a2 2 0 0 1 2-2h8" />
        {:else if name === "trash"}<path d="M4 7h16M10 11v6M14 11v6M6 7l1 12a2 2 0 0 0 2 2h6a2 2 0 0 0 2-2l1-12M9 7V4h6v3" />
        {:else if name === "undo"}<path d="M9 14 4 9l5-5" /><path d="M4 9h10a6 6 0 0 1 0 12h-3" />
        {:else if name === "dock-left"}<rect x="3" y="4" width="18" height="16" rx="2" /><path d="M9 4v16" />
        {:else if name === "dock-right"}<rect x="3" y="4" width="18" height="16" rx="2" /><path d="M15 4v16" />
        {:else if name === "grip"}<circle cx="9" cy="6" r="1" /><circle cx="15" cy="6" r="1" /><circle cx="9" cy="12" r="1" /><circle cx="15" cy="12" r="1" /><circle cx="9" cy="18" r="1" /><circle cx="15" cy="18" r="1" />
        {:else if name === "magnet"}<path d="M6 3v8a6 6 0 0 0 12 0V3h-4v8a2 2 0 0 1-4 0V3z" /><path d="M6 7h4M14 7h4" />
        {:else if name === "grid"}<rect x="3" y="3" width="18" height="18" rx="2" /><path d="M3 9h18M3 15h18M9 3v18M15 3v18" />
        {:else if name === "link"}<path d="M10 13a5 5 0 0 0 7 0l3-3a5 5 0 0 0-7-7l-1 1" /><path d="M14 11a5 5 0 0 0-7 0l-3 3a5 5 0 0 0 7 7l1-1" />
        {:else if name === "code"}<path d="m16 18 6-6-6-6M8 6l-6 6 6 6" />
        {:else if name === "check"}<path d="M20 6 9 17l-5-5" />
        {:else if name === "close"}<path d="M18 6 6 18M6 6l12 12" />
        {:else if name === "minus"}<path d="M5 12h14" />
        {:else if name === "fit"}<path d="M4 9V4h5M20 9V4h-5M4 15v5h5M20 15v5h-5" />
        {:else if name === "rotate"}<rect x="3" y="7" width="12" height="14" rx="2" /><path d="M14 3h3a4 4 0 0 1 4 4v3" /><path d="m18 7 3 3 3-3" />
        {/if}
    </svg>
{/snippet}

{#snippet segmentType(value, onpick, compact = false)}
    <div class={["seg", { "compact": compact }]} role="radiogroup">
        {#each ["L", "Q", "C"] as t}
            <button class={{ "on": value === t }} role="radio" aria-checked={value === t} title={TYPE_LABEL[t]} onclick={() => onpick(t)}>
                {t}{#if !compact}<span>{TYPE_LABEL[t]}</span>{/if}
            </button>
        {/each}
    </div>
{/snippet}

{#snippet toggle(label, checked, onchange, iconName)}
    <button class={["toggle", { "on": checked }]} role="switch" aria-checked={checked} onclick={() => onchange(!checked)}>
        {#if iconName}{@render icon(iconName, 15)}{/if}
        <span>{label}</span>
        <i></i>
    </button>
{/snippet}

<svelte:window onkeydown={onKeyDown} onkeyup={e => { if (e.code === "Space") spaceDown = false; }} onblur={() => (spaceDown = false)} onpointerdown={e => { if (colorMenu !== null && !e.target.closest(".swatch-wrap")) colorMenu = null; }} />

<div class={["app", { "right": side === "right" }]}>
    <aside
        class={["panel", { "dragging": panelDrag }]}
        style:transform={panelDrag ? `translateX(${panelDrag.x - panelDrag.startX}px)` : null}
    >
        <header>
            <div
                class="grip"
                title="Drag to move panel"
                role="button"
                tabindex="-1"
                onpointerdown={onGripDown}
                onpointermove={onGripMove}
                onpointerup={onGripUp}
                onpointercancel={onGripUp}
            >
                {@render icon("grip", 14)}
            </div>
            <div class="brand">
                <span class="logo">
                    <svg viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"><path d="M3 18C7 4 17 20 21 6" /></svg>
                </span>
                <h1>Path Editor</h1>
            </div>
            <button
                class="ghost icon-btn"
                title="Move panel to the {side === 'right' ? 'left' : 'right'}"
                onclick={() => (side = side === "right" ? "left" : "right")}
            >
                {@render icon(side === "right" ? "dock-left" : "dock-right")}
            </button>
        </header>

        <div class="scroll">
            <section>
                <div class="section-head">
                    <h2>Paths <span class="count">{paths.length}</span></h2>
                    <button class="ghost small" onclick={addPath}>{@render icon("plus", 14)} New</button>
                </div>

                <ul class="paths">
                    {#each paths as path (path.id)}
                        <li class={{ "active": path.id === selectedId }}>
                            <button class="row-select" aria-label="Select {path.name}" onclick={() => (selectedId = path.id)}></button>
                            <div class="swatch-wrap">
                                <button class="swatch" style:background={path.color} aria-label="Colour" onclick={() => (colorMenu = colorMenu === path.id ? null : path.id)}></button>
                                {#if colorMenu === path.id}
                                    <div class="popover">
                                        {#each COLORS as c}
                                            <button class={["swatch", { "picked": c === path.color }]} style:background={c} aria-label={c} onclick={() => { path.color = c; colorMenu = null; }}></button>
                                        {/each}
                                        <label class="swatch custom" title="Custom colour">
                                            <input type="color" bind:value={path.color} />
                                        </label>
                                    </div>
                                {/if}
                            </div>
                            <input class="name" bind:value={path.name} onfocus={() => (selectedId = path.id)} />
                            <span class="meta">{path.segments.length + (path.start ? 1 : 0)} pts</span>
                            <div class="row-actions">
                                <button class="ghost icon-btn" title="Duplicate" onclick={() => duplicatePath(path)}>{@render icon("copy", 14)}</button>
                                <button class="ghost icon-btn danger" title="Delete" onclick={() => removePath(path.id)}>{@render icon("trash", 14)}</button>
                            </div>
                        </li>
                    {:else}
                        <li class="empty">No paths yet. Click the canvas to start one.</li>
                    {/each}
                </ul>
            </section>

            {#if selected}
                <section>
                    <div class="section-head">
                        <h2><span class="dot" style:background={selected.color}></span>{selected.name}</h2>
                        {@render toggle("Closed", selected.closed, v => { remember(); selected.closed = v; })}
                    </div>

                    {#if selected.segments.length}
                        <ol class="segments">
                            {#each selected.segments as seg, si}
                                <li>
                                    <span class="index">{si + 1}</span>
                                    {@render segmentType(seg.type, t => t !== seg.type && setSegmentType(selected, si, t), true)}
                                    <span class="mono coords">{fmt(seg.end)}</span>
                                    <button class="ghost icon-btn danger" title="Remove point" onclick={() => removeVertex(selected, si)}>{@render icon("close", 13)}</button>
                                </li>
                            {/each}
                        </ol>
                    {:else}
                        <p class="hint">{selected.start ? "Click the canvas to add the next point." : "Click the canvas to place the first point."}</p>
                    {/if}
                </section>

                <section>
                    <div class="section-head">
                        <h2>{@render icon("code", 14)} Path data</h2>
                        <button class="ghost small" onclick={() => copy(toD(selected), "Path data")}>{@render icon("copy", 13)} Copy</button>
                    </div>
                    {#key selected.id}
                        <textarea class="mono code" rows="5" spellcheck="false" value={toD(selected)} onchange={e => applyD(selected, e.currentTarget.value)}></textarea>
                    {/key}
                    {#if dError}<p class="error">{dError}</p>{:else}<p class="hint">Edit or paste a <code>d</code> string, then click outside to apply.</p>{/if}
                </section>
            {/if}

            <section>
                <h2>Page</h2>
                <div class="page-settings">
                    <select class="preset" value={presetId} onchange={e => pickPreset(e.currentTarget.value)}>
                        {#each PAGE_PRESETS as p}
                            <option value={p.id}>{p.label} — {p.w} × {p.h}</option>
                        {/each}
                        <option value="custom" disabled>Custom</option>
                    </select>
                    <div class="size-row">
                        <label class="num">
                            <span>W</span>
                            <input class="mono" type="number" min="1" max="20000" value={W} onchange={e => setPage(e.currentTarget.value, H)} />
                        </label>
                        <label class="num">
                            <span>H</span>
                            <input class="mono" type="number" min="1" max="20000" value={H} onchange={e => setPage(W, e.currentTarget.value)} />
                        </label>
                        <button class="ghost icon-btn" title="Swap orientation" onclick={() => setPage(H, W)}>{@render icon("rotate", 15)}</button>
                    </div>
                </div>
            </section>

            <section>
                <h2>Settings</h2>
                <div class="settings">
                    {@render toggle("Move handles with vertex", moveHandles, v => (moveHandles = v), "link")}
                    {@render toggle("Snap to grid", snap, v => (snap = v), "magnet")}
                    {@render toggle("Show grid", showGrid, v => (showGrid = v), "grid")}
                    <div class="stepper-row">
                        <span>Grid size</span>
                        <div class="stepper">
                            <button onclick={() => (gridSize = Math.max(5, gridSize - 5))} aria-label="Smaller">−</button>
                            <span class="mono">{gridSize}</span>
                            <button onclick={() => (gridSize = Math.min(100, gridSize + 5))} aria-label="Larger">+</button>
                        </div>
                    </div>
                </div>
            </section>
        </div>

        <footer>
            <button class="primary" onclick={() => copy(exportSvg(), "SVG")}>{@render icon("copy", 14)} Copy SVG</button>
            <button class="ghost danger small" onclick={clearAll}>{@render icon("trash", 14)} Clear</button>
        </footer>
    </aside>

    {#if panelDrag}
        <div class="drop-hint {dropSide}"></div>
    {/if}

    <main>
        <div class="toolbar">
            {@render segmentType(tool, t => (tool = t))}
            <span class="divider"></span>
            <button class={["ghost icon-btn", { "on": snap }]} title="Snap to grid" onclick={() => (snap = !snap)}>{@render icon("magnet")}</button>
            <button class={["ghost icon-btn", { "on": showGrid }]} title="Show grid" onclick={() => (showGrid = !showGrid)}>{@render icon("grid")}</button>
            <span class="divider"></span>
            <span class="divider"></span>
            <button class="ghost icon-btn" title="Zoom out (Ctrl/⌘ −)" onclick={() => zoomBy(1 / 1.25)}>{@render icon("minus")}</button>
            <button class="ghost zoom-label mono" title="Reset to 100% (Ctrl/⌘ 0)" onclick={() => setZoom(1)}>{Math.round(zoom * 100)}%</button>
            <button class="ghost icon-btn" title="Zoom in (Ctrl/⌘ +)" onclick={() => zoomBy(1.25)}>{@render icon("plus")}</button>
            <button class="ghost icon-btn" title="Fit page" onclick={fitZoom}>{@render icon("fit")}</button>
            <span class="divider"></span>
            <button class="ghost icon-btn" title="Undo (Ctrl/⌘+Z)" onclick={undo}>{@render icon("undo")}</button>
        </div>

        <!-- svelte-ignore a11y_no_static_element_interactions -->
        <div
            class={["stage", { "can-pan": spaceDown, "panning": pan }]}
            bind:this={stage}
            onpointerdowncapture={onStagePointerDown}
            onpointermove={onStagePointerMove}
            onpointerup={onStagePointerUp}
            onpointercancel={onStagePointerUp}
            onmousedown={e => { if (e.button === 1) e.preventDefault(); }}
            onauxclick={e => e.preventDefault()}
        >
          <div class="page-wrap" style:padding="{STAGE_PAD}px">
            <svg
                bind:this={svg}
                width={W * zoom}
                height={H * zoom}
                viewBox="0 0 {W} {H}"
                onpointerdown={onCanvasPointerDown}
                onpointermove={onPointerMove}
                onpointerup={onPointerUp}
                onpointercancel={onPointerUp}
                oncontextmenu={e => e.preventDefault()}
                role="application"
            >
                <defs>
                    <pattern id="grid" width={gridSize} height={gridSize} patternUnits="userSpaceOnUse">
                        <circle cx="0" cy="0" r={1.1 / zoom} fill="#cbd5e1" />
                    </pattern>
                </defs>
                <rect width={W} height={H} fill="white" />
                {#if showGrid && gridSize * zoom >= 4}<rect width={W} height={H} fill="url(#grid)" />{/if}

                {#each paths as path (path.id)}
                    {#if path.start}
                        <!-- svelte-ignore a11y_no_static_element_interactions -->
                        <path
                            class={["shape", { "dim": selected && path.id !== selectedId }]}
                            d={toD(path)}
                            stroke={path.color}
                            onpointerdown={e => { e.stopPropagation(); selectedId = path.id; }}
                        />
                    {/if}
                {/each}

                {#if selected?.start}
                    <polyline class="guide" points={refs.map(r => fmt(r.point)).join(" ")} />
                    {#each refs as ref (ref.point)}
                        <!-- svelte-ignore a11y_no_static_element_interactions -->
                        <circle
                            class="point {ref.kind}"
                            style:--c={selected.color}
                            cx={ref.point.x}
                            cy={ref.point.y}
                            r={(ref.kind === "vertex" ? 7 : 5.5) / zoom}
                            onpointerdown={e => onPointPointerDown(e, selected, ref)}
                            oncontextmenu={e => { e.preventDefault(); e.stopPropagation(); if (ref.kind === "vertex") removeVertex(selected, ref.si); }}
                        />
                    {/each}
                {/if}
            </svg>
          </div>
        </div>

        <div class="shortcuts">
            <span><kbd>Click</kbd> add point</span>
            <span><kbd>Drag</kbd> move</span>
            <span><kbd>Alt</kbd> move vertex alone</span>
            <span><kbd>Double-click</kbd> smooth</span>
            <span><kbd>Right-click</kbd> delete</span>
            <span><kbd>L</kbd><kbd>Q</kbd><kbd>C</kbd> type</span>
            <span><kbd>⌫</kbd> remove last</span>
            <span><kbd>⌘</kbd><kbd>Scroll</kbd> zoom</span>
            <span><kbd>Space</kbd><kbd>Drag</kbd> pan</span>
        </div>

        {#if message}
            <div class="toast">{@render icon("check", 14)} {message}</div>
        {/if}
    </main>
</div>

<style>
    :global(*) { box-sizing: border-box; }
    :global(body) {
        margin: 0;
        font: 13px/1.45 ui-sans-serif, system-ui, -apple-system, "Segoe UI", sans-serif;
        color: var(--text);
        background: var(--bg);
        -webkit-font-smoothing: antialiased;
    }
    :global(:root) {
        --bg: #eef0f4;
        --panel: #ffffff;
        --surface: #f6f7f9;
        --border: #e4e7ec;
        --text: #101828;
        --muted: #667085;
        --accent: #4f46e5;
        --accent-soft: #eef2ff;
        --danger: #e5484d;
        --radius: 10px;
        --shadow: 0 1px 2px rgba(16, 24, 40, .06), 0 8px 24px rgba(16, 24, 40, .08);
    }

    .app { display: flex; height: 100vh; overflow: hidden; }
    .app.right { flex-direction: row-reverse; }

    /* ---------- panel ---------- */
    .panel {
        width: 340px;
        flex-shrink: 0;
        display: flex;
        flex-direction: column;
        margin: 12px;
        background: var(--panel);
        border: 1px solid var(--border);
        border-radius: 14px;
        box-shadow: var(--shadow);
        z-index: 2;
        transition: transform .2s ease, box-shadow .2s;
    }
    .panel.dragging { transition: none; box-shadow: 0 20px 50px rgba(16, 24, 40, .25); opacity: .95; }
    .app.right .panel { margin-left: 0; }
    .app:not(.right) .panel { margin-right: 0; }

    header { display: flex; align-items: center; gap: 8px; padding: 12px 12px 12px 8px; border-bottom: 1px solid var(--border); }
    .grip { display: grid; place-items: center; width: 22px; height: 28px; border-radius: 6px; color: var(--muted); cursor: grab; touch-action: none; }
    .grip:hover { background: var(--surface); color: var(--text); }
    .grip:active { cursor: grabbing; }
    .brand { display: flex; align-items: center; gap: 8px; flex: 1; }
    .logo { display: grid; place-items: center; width: 26px; height: 26px; border-radius: 8px; background: var(--accent); color: white; }
    h1 { font-size: 14px; font-weight: 650; margin: 0; letter-spacing: -.01em; }

    .scroll { flex: 1; overflow-y: auto; }
    section { padding: 14px 16px; border-bottom: 1px solid var(--border); }
    section:last-child { border-bottom: none; }
    .section-head { display: flex; align-items: center; justify-content: space-between; gap: 8px; margin-bottom: 10px; }
    .section-head h2 { margin: 0; }
    h2 {
        display: flex; align-items: center; gap: 6px;
        font-size: 11px; font-weight: 600; text-transform: uppercase; letter-spacing: .06em;
        color: var(--muted); margin: 0 0 10px;
        overflow: hidden; white-space: nowrap; text-overflow: ellipsis;
    }
    .count { background: var(--surface); border: 1px solid var(--border); border-radius: 99px; padding: 0 6px; font-size: 10px; }
    .dot { width: 8px; height: 8px; border-radius: 50%; flex-shrink: 0; }
    .hint { color: var(--muted); margin: 6px 0 0; font-size: 12px; }
    .error { color: var(--danger); margin: 6px 0 0; font-size: 12px; }
    code { background: var(--surface); padding: 0 4px; border-radius: 4px; }

    footer { display: flex; gap: 8px; padding: 12px; border-top: 1px solid var(--border); }
    footer .primary { flex: 1; }

    /* ---------- buttons ---------- */
    button {
        font: inherit; color: inherit; cursor: pointer;
        display: inline-flex; align-items: center; justify-content: center; gap: 6px;
        border: 1px solid var(--border); background: var(--panel); border-radius: 8px;
        padding: 6px 10px; transition: background .12s, border-color .12s, color .12s;
    }
    button:hover { background: var(--surface); }
    button:focus-visible { outline: 2px solid var(--accent); outline-offset: 1px; }
    .ghost { border-color: transparent; background: transparent; }
    .small { padding: 4px 8px; font-size: 12px; }
    .icon-btn { padding: 6px; color: var(--muted); }
    .icon-btn:hover { color: var(--text); }
    .icon-btn.on { color: var(--accent); background: var(--accent-soft); }
    .danger:hover { color: var(--danger); background: #fff0f0; }
    .primary { background: var(--accent); border-color: var(--accent); color: white; font-weight: 550; }
    .primary:hover { background: #4338ca; }
    .ico { flex-shrink: 0; }

    /* segmented control (replaces <select>) */
    .seg { display: inline-flex; padding: 3px; gap: 2px; background: var(--surface); border: 1px solid var(--border); border-radius: 9px; }
    .seg button { border: none; background: transparent; padding: 5px 10px; border-radius: 6px; font-weight: 600; color: var(--muted); }
    .seg button span { font-weight: 450; }
    .seg button:hover { color: var(--text); background: transparent; }
    .seg button.on { background: var(--panel); color: var(--accent); box-shadow: 0 1px 2px rgba(16, 24, 40, .12); }
    .seg.compact { padding: 2px; border-radius: 7px; }
    .seg.compact button { padding: 2px 7px; font-size: 11px; border-radius: 5px; }

    /* toggle switch */
    .toggle { border: none; background: transparent; padding: 4px 0; gap: 8px; justify-content: flex-start; color: var(--text); }
    .toggle:hover { background: transparent; }
    .toggle .ico { color: var(--muted); }
    .toggle span { flex: 1; text-align: left; }
    .toggle i { position: relative; width: 30px; height: 18px; border-radius: 99px; background: #d0d5dd; transition: background .15s; flex-shrink: 0; }
    .toggle i::after { content: ""; position: absolute; top: 2px; left: 2px; width: 14px; height: 14px; border-radius: 50%; background: white; box-shadow: 0 1px 2px rgba(0, 0, 0, .2); transition: transform .15s; }
    .toggle.on i { background: var(--accent); }
    .toggle.on i::after { transform: translateX(12px); }
    .section-head .toggle { font-size: 12px; color: var(--muted); }

    .page-settings { display: flex; flex-direction: column; gap: 8px; }
    .preset {
        width: 100%; font: inherit; color: var(--text); padding: 6px 8px;
        border: 1px solid var(--border); border-radius: 8px; background: var(--panel); cursor: pointer;
    }
    .preset:focus-visible { outline: 2px solid var(--accent); outline-offset: 1px; }
    .size-row { display: flex; align-items: center; gap: 8px; }
    .num { flex: 1; display: flex; align-items: center; gap: 6px; padding: 0 0 0 8px; border: 1px solid var(--border); border-radius: 8px; }
    .num:focus-within { border-color: var(--accent); }
    .num span { font-size: 11px; font-weight: 600; color: var(--muted); }
    .num input { width: 100%; min-width: 0; font-size: 12px; border: none; background: transparent; padding: 6px 8px 6px 0; color: var(--text); }
    .num input:focus { outline: none; }
    .settings { display: flex; flex-direction: column; gap: 4px; }
    .settings .toggle { width: 100%; }
    .stepper-row { display: flex; align-items: center; justify-content: space-between; padding: 4px 0 4px 23px; }
    .stepper { display: inline-flex; align-items: center; border: 1px solid var(--border); border-radius: 8px; overflow: hidden; }
    .stepper button { border: none; border-radius: 0; padding: 3px 9px; }
    .stepper span { min-width: 30px; text-align: center; font-size: 12px; }

    /* ---------- paths list ---------- */
    .paths { list-style: none; margin: 0; padding: 0; display: flex; flex-direction: column; gap: 2px; }
    .paths li { position: relative; display: flex; align-items: center; gap: 8px; padding: 6px 6px 6px 8px; border-radius: 8px; border: 1px solid transparent; }
    .paths li:hover { background: var(--surface); }
    .paths li.active { background: var(--accent-soft); border-color: #c7d2fe; }
    .paths li.empty { color: var(--muted); padding: 10px; justify-content: center; border: 1px dashed var(--border); }
    .row-select { position: absolute; inset: 0; border: none; background: transparent; border-radius: 8px; padding: 0; }
    .row-select:hover { background: transparent; }
    .paths .name { position: relative; flex: 1; min-width: 0; font: inherit; font-weight: 500; color: var(--text); border: 1px solid transparent; background: transparent; border-radius: 6px; padding: 3px 6px; }
    .paths .name:hover { border-color: var(--border); background: var(--panel); }
    .paths .name:focus { outline: none; border-color: var(--accent); background: var(--panel); }
    .meta { position: relative; color: var(--muted); font-size: 11px; white-space: nowrap; pointer-events: none; }
    .row-actions { position: relative; display: flex; opacity: 0; transition: opacity .12s; }
    .paths li:hover .row-actions, .paths li.active .row-actions { opacity: 1; }

    .swatch-wrap { position: relative; }
    .swatch { width: 18px; height: 18px; padding: 0; border-radius: 6px; border: 2px solid white; box-shadow: 0 0 0 1px var(--border); }
    .swatch:hover { transform: scale(1.1); background-image: none; }
    .swatch.picked { box-shadow: 0 0 0 2px var(--text); }
    .popover {
        position: absolute; top: 26px; left: -6px; z-index: 10;
        display: grid; grid-template-columns: repeat(4, 18px); gap: 8px;
        padding: 10px; background: var(--panel); border: 1px solid var(--border); border-radius: 10px; box-shadow: var(--shadow);
    }
    .swatch.custom { position: relative; display: block; overflow: hidden; cursor: pointer; background: conic-gradient(red, yellow, lime, cyan, blue, magenta, red); }
    .swatch.custom input { position: absolute; inset: 0; opacity: 0; cursor: pointer; }

    /* ---------- segments ---------- */
    .segments { list-style: none; margin: 0; padding: 0; display: flex; flex-direction: column; gap: 4px; max-height: 240px; overflow-y: auto; }
    .segments li { display: flex; align-items: center; gap: 8px; padding: 4px 4px 4px 6px; border-radius: 8px; }
    .segments li:hover { background: var(--surface); }
    .index { width: 18px; color: var(--muted); font-size: 11px; text-align: right; }
    .coords { flex: 1; font-size: 12px; color: var(--muted); }
    .segments .icon-btn { opacity: 0; }
    .segments li:hover .icon-btn { opacity: 1; }

    .mono { font-family: ui-monospace, "SF Mono", Menlo, monospace; }
    textarea.code {
        width: 100%; resize: vertical; font-size: 12px; line-height: 1.6;
        padding: 10px; border-radius: 8px; border: 1px solid var(--border);
        background: #0f172a; color: #e2e8f0;
    }
    textarea.code:focus { outline: 2px solid var(--accent); outline-offset: 1px; }

    /* ---------- canvas ---------- */
    main { position: relative; flex: 1; min-width: 0; display: flex; flex-direction: column; align-items: center; padding: 12px; gap: 12px; }
    .toolbar {
        display: flex; align-items: center; gap: 4px; padding: 5px;
        background: var(--panel); border: 1px solid var(--border); border-radius: 12px; box-shadow: var(--shadow);
    }
    .toolbar .seg { border: none; }
    .divider { width: 1px; height: 22px; background: var(--border); margin: 0 4px; }

    /* fixed-size page: never shrinks with the window, scrolls instead (scrollbars hidden) */
    .stage {
        flex: 1; width: 100%; min-height: 0; display: flex; overflow: auto;
        scrollbar-width: none; -ms-overflow-style: none; overscroll-behavior: contain;
    }
    .stage::-webkit-scrollbar { display: none; }
    .page-wrap { margin: auto; flex-shrink: 0; }
    .stage.can-pan, .stage.can-pan svg, .stage.can-pan .point, .stage.can-pan .shape { cursor: grab; }
    .stage.panning, .stage.panning svg, .stage.panning .point, .stage.panning .shape { cursor: grabbing; }
    svg[role="application"] {
        border-radius: 3px; flex-shrink: 0;
        box-shadow: var(--shadow); touch-action: none; cursor: crosshair; display: block;
    }
    .zoom-label { min-width: 54px; padding: 5px 4px; font-size: 12px; color: var(--muted); }
    .zoom-label:hover { color: var(--text); }
    .shape, .guide, .point { vector-effect: non-scaling-stroke; }
    .shape { fill: none; stroke-width: 3; stroke-linecap: round; stroke-linejoin: round; cursor: pointer; transition: opacity .15s; }
    .shape.dim { opacity: .35; }
    .shape.dim:hover { opacity: .7; }
    .guide { fill: none; stroke: #98a2b3; stroke-width: 1.2; stroke-dasharray: 5 4; pointer-events: none; }
    .point { cursor: move; transition: r .1s; }
    .vertex { fill: white; stroke: var(--c); stroke-width: 3; }
    .vertex:hover { fill: var(--c); }
    .control { fill: #fbbf24; stroke: white; stroke-width: 2; }
    .control:hover { fill: #f59e0b; }

    .shortcuts { display: flex; flex-wrap: wrap; justify-content: center; gap: 4px 14px; color: var(--muted); font-size: 12px; }
    kbd {
        display: inline-block; font: 11px ui-monospace, monospace; padding: 1px 5px; margin-right: 3px;
        background: var(--panel); border: 1px solid var(--border); border-bottom-width: 2px; border-radius: 5px; color: var(--text);
    }

    .toast {
        position: absolute; bottom: 52px; left: 50%; transform: translateX(-50%);
        display: flex; align-items: center; gap: 6px; padding: 8px 14px;
        background: #101828; color: white; border-radius: 99px; box-shadow: var(--shadow);
        animation: pop .18s ease-out;
    }
    @keyframes pop { from { opacity: 0; transform: translate(-50%, 6px); } }

    .drop-hint { position: fixed; top: 12px; bottom: 12px; width: 340px; border: 2px dashed var(--accent); border-radius: 14px; background: rgba(79, 70, 229, .06); pointer-events: none; z-index: 1; }
    .drop-hint.left { left: 12px; }
    .drop-hint.right { right: 12px; }
</style>
