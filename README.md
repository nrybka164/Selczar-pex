[index (8).html](https://github.com/user-attachments/files/36288051/index.8.html)
<!doctype html>
<html lang="pl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>selczar pex</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&family=Press+Start+2P&display=swap">
<style>
:root{--panel:#1d222d;--line:#2c3342;--fg:#e8eaf0;--muted:#98a1b3;--accent:#f2b84b;--ink:#1b1405;--danger:#e0685c;color-scheme:dark}
*{box-sizing:border-box}
html,body{margin:0;height:100%;background:#000;color:var(--fg);font:15px Inter,system-ui,sans-serif;overflow:hidden}
canvas{display:block;width:100%;height:100%}
#hud{position:fixed;inset:0;pointer-events:none}
#cross{position:absolute;left:50%;top:50%;width:18px;height:18px;margin:-9px 0 0 -9px}
#cross:before,#cross:after{content:"";position:absolute;background:#fff;box-shadow:0 0 2px #000}
#cross:before{left:8px;top:0;width:2px;height:18px;clip-path:polygon(0 0,100% 0,100% 35%,0 35%,0 65%,100% 65%,100% 100%,0 100%)}
#cross:after{top:8px;left:0;height:2px;width:18px;clip-path:polygon(0 0,35% 0,35% 100%,0 100%,65% 0,100% 0,100% 100%,65% 100%)}
#hm{position:absolute;left:50%;top:calc(50% + 28px);transform:translateX(-50%);font:12px "Press Start 2P",monospace;color:var(--accent);text-shadow:0 2px 0 #000;opacity:0}
#flash{position:absolute;inset:0;box-shadow:inset 0 0 120px 30px rgba(224,104,92,.85);opacity:0;transition:opacity .35s}
#me{position:absolute;left:16px;bottom:16px;display:flex;gap:12px;align-items:center;background:rgba(16,19,26,.8);border:1px solid var(--line);border-radius:10px;padding:10px 14px}
#me .av{width:52px;height:52px;border-radius:50%;border:3px solid var(--accent);background:#444 center/cover;display:grid;place-items:center;font-weight:700;font-size:22px}
#hpbar{width:200px;height:14px;background:var(--line);border-radius:7px;overflow:hidden;margin-top:4px}
#hpfill{height:100%;width:100%;background:#6fcf6f;transition:width .15s}
#score{position:absolute;right:16px;top:16px;font:12px "Press Start 2P",monospace;background:rgba(16,19,26,.8);padding:10px 12px;border-radius:8px;border:1px solid var(--line)}
#feed{position:absolute;left:16px;top:16px;display:flex;flex-direction:column;gap:4px;font-size:13px}
#feed div{background:rgba(16,19,26,.8);padding:3px 10px;border-radius:6px;width:fit-content}
#lobby{position:fixed;inset:0;display:flex;justify-content:center;background:radial-gradient(circle at 50% 35%,#252c3a,#0e1117 70%);padding:16px}
#lobby[hidden]{display:none}
.box{width:min(460px,100%);display:flex;flex-direction:column;gap:14px;background:var(--panel);border:1px solid var(--line);border-radius:10px;padding:22px}
h1{font:400 clamp(20px,6vw,30px)/1.3 "Press Start 2P",monospace;margin:0;color:var(--accent);text-align:center}
#softhint{position:absolute;left:50%;bottom:16px;transform:translateX(-50%);background:rgba(16,19,26,.85);border:1px solid var(--line);border-radius:8px;padding:6px 12px;font-size:12px;color:var(--muted);text-align:center;max-width:90vw}
#softhint[hidden]{display:none}
.sub{margin:0;text-align:center;color:var(--muted);font-size:13px}
.me{display:flex;gap:14px;align-items:center}
#prev{flex:1;min-height:0;width:100%;border-radius:14px;border:1px solid var(--line);background:radial-gradient(circle at 50% 40%,#2c3342,#14171f)}
#pc{display:block;width:100%;height:100%;border-radius:14px}
.stage{width:min(440px,100%);height:100%;display:flex;flex-direction:column;gap:12px}
#nick{text-align:center;font-size:18px;padding:10px}
#opt{position:absolute;top:16px;right:16px;z-index:2}
#panel{position:absolute;top:60px;right:16px;z-index:2;width:min(330px,calc(100% - 32px));display:flex;flex-direction:column;gap:10px;align-items:flex-start;background:var(--panel);border:1px solid var(--line);border-radius:10px;padding:14px}
#panel[hidden]{display:none}
.col{display:flex;flex-direction:column;gap:8px;flex:1;min-width:0}
input[type=text]{width:100%;background:var(--bg,#14171f);color:var(--fg);border:1px solid var(--line);border-radius:6px;padding:8px 10px;font:inherit}
.btn{display:inline-block;background:var(--accent);color:var(--ink);border:0;border-radius:6px;padding:8px 12px;font:600 14px Inter,sans-serif;cursor:pointer;text-align:center}
.btn.ghost{background:transparent;color:var(--muted);border:1px solid var(--line)}
.btn.big{font:400 16px "Press Start 2P",monospace;padding:16px}
.btn input{position:absolute;width:1px;height:1px;opacity:0}
.btn:focus-visible,input:focus-visible,label.btn:focus-within{outline:2px solid #fff;outline-offset:2px}
.row{display:flex;gap:8px;flex-wrap:wrap}
.help{margin:0;font-size:13px;color:var(--muted);line-height:1.6}
kbd{background:#14171f;border:1px solid var(--line);border-bottom-width:2px;border-radius:4px;padding:0 6px;font:12px Inter,sans-serif;color:var(--fg)}
.consent{margin:0;font-size:12px;color:var(--muted);border-left:3px solid var(--accent);padding-left:10px}
#lmsg{margin:0;text-align:center;font:400 15px/1.5 'Press Start 2P',monospace;color:var(--danger)}
#lmsg.win{color:var(--accent);font-size:20px}
#lmsg[hidden]{display:none}
#prev{position:relative}
#prev.crown:after,#hudav.crown:after{content:'👑';position:absolute;left:50%;top:-30px;transform:translateX(-50%) rotate(-8deg);font-size:44px;line-height:1}
#hudav{position:relative}
#hudav.crown:after{font-size:30px;top:-22px}
</style>
</head>
<body>
<div id="hud">
  <div id="cross"></div><div id="hm"></div><div id="flash"></div>
  <div id="feed"></div>
  <div id="score">TRAFIENIA <span id="kills">0</span></div>
  <div id="softhint" hidden>Rozglądanie: trzymaj prawy przycisk myszy albo użyj strzałek. Esc – pauza.</div>
  <div id="me"><div class="av" id="hudav"></div><div><b id="hudname"></b><div id="hpbar"><div id="hpfill"></div></div></div></div>
</div>

<div id="lobby">
  <button class="btn ghost" id="opt" type="button" aria-expanded="false" aria-controls="panel">Opcje</button>
  <div id="panel" hidden>
    <label class="btn">Wstaw zdjęcie twarzy<input type="file" id="file" accept="image/*"></label>
    <button class="btn ghost" id="rmface" type="button" hidden>Usuń zdjęcie</button>
    <p class="consent">Zdjęcie widać na głowie Twojej postaci. Wgrywaj tylko swoje albo takie, na które ktoś się zgodził.</p>
    <p class="help">Strzelanka z pistoletu na kulki. Arena przy fontannie.</p>
    <p class="help"><kbd>W</kbd><kbd>A</kbd><kbd>S</kbd><kbd>D</kbd> ruch, <kbd>Spacja</kbd> skok, <b>lewy przycisk myszy</b> strzał, <kbd>Esc</kbd> pauza. Rozglądanie: mysz albo strzałki (w podglądzie: prawy przycisk myszy).</p>
    <p class="help">Masz 100 HP. Trafienie w głowę zabiera 50, w ciało 25. Twarze botów widać na ich głowach.</p>
  </div>
  <div class="stage">
    <h1>selczar pex</h1>
    <p id="lmsg" hidden></p>
    <div id="prev"><canvas id="pc" aria-label="Podgląd Twojej postaci"></canvas></div>
    <input type="text" id="nick" maxlength="14" placeholder="Twój nick" aria-label="Twój nick">
    <button class="btn big" id="play" type="button">GRAJ</button>
  </div>
</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
(function () {
  const $ = id => document.getElementById(id);
  const KEY = 'selczarpex.v1';
  let save = {};
  try { save = JSON.parse(localStorage.getItem(KEY) || '{}') || {}; } catch (e) { save = {}; }
  const persist = () => { try { localStorage.setItem(KEY, JSON.stringify(save)); } catch (e) {} };

  /* ---------- Scena ---------- */
  const R = new THREE.WebGLRenderer({ antialias: true });
  R.setPixelRatio(Math.min(devicePixelRatio, 2)); R.setSize(innerWidth, innerHeight);
  document.body.prepend(R.domElement);
  const scene = new THREE.Scene();
  scene.background = new THREE.Color(0x9ec3e6); scene.fog = new THREE.Fog(0x9ec3e6, 28, 80);
  const cam = new THREE.PerspectiveCamera(75, innerWidth / innerHeight, .05, 120);
  cam.rotation.order = 'YXZ'; scene.add(cam);
  scene.add(new THREE.HemisphereLight(0xffffff, 0x667788, .95));
  const sun = new THREE.DirectionalLight(0xfff2d0, .7); sun.position.set(15, 30, 10); scene.add(sun);
  addEventListener('resize', () => { R.setSize(innerWidth, innerHeight); cam.aspect = innerWidth / innerHeight; cam.updateProjectionMatrix(); });

  function tex(w, h, draw, rx, ry) {
    const c = document.createElement('canvas'); c.width = w; c.height = h; draw(c.getContext('2d'), w, h);
    const t = new THREE.CanvasTexture(c); t.wrapS = t.wrapT = THREE.RepeatWrapping; t.repeat.set(rx || 1, ry || 1); return t;
  }
  const M = (c, o) => new THREE.MeshLambertMaterial(Object.assign({ color: c }, o || {}));
  const box = (w, h, d, mat, x, y, z) => { const m = new THREE.Mesh(new THREE.BoxGeometry(w, h, d), mat); m.position.set(x, y, z); scene.add(m); return m; };
  const cyl = (rt, rb, h, mat, x, y, z) => { const m = new THREE.Mesh(new THREE.CylinderGeometry(rt, rb, h, 24), mat); m.position.set(x, y, z); scene.add(m); return m; };

  const B = 19.2; // granica areny
  const obs = [{ x: 0, z: 0, r: 4.4, h: 0 }]; // przeszkody: x, z, promień, wysokość (0 = tylko ruch)

  // bruk
  const ground = new THREE.Mesh(new THREE.PlaneGeometry(44, 44), M(0xffffff, { map: tex(128, 128, (g, w, h) => {
    g.fillStyle = '#7d786c'; g.fillRect(0, 0, w, h);
    for (let y = 0; y < 8; y++) for (let x = 0; x < 8; x++) { const v = 105 + Math.random() * 55 | 0; g.fillStyle = 'rgb(' + v + ',' + (v - 6) + ',' + (v - 14) + ')'; g.fillRect(x * 16 + (y % 2 ? 8 : 0) + 1, y * 16 + 1, 14, 14); }
  }, 11, 11) }));
  ground.rotation.x = -Math.PI / 2; scene.add(ground);

  // budynki dookoła
  const winTex = tex(64, 96, (g, w, h) => {
    g.fillStyle = '#fff'; g.fillRect(0, 0, w, h);
    for (let y = 0; y < 4; y++) for (let x = 0; x < 3; x++) { g.fillStyle = Math.random() < .3 ? '#ffd98a' : '#3a4a66'; g.fillRect(6 + x * 20, 8 + y * 23, 12, 15); }
  }, 3, 3);
  const wall = [0xc9a98a, 0xb86f5a, 0xd8d0b8, 0x8fa3b8, 0xc4b27a];
  function bld(x, z, w, d, h, i) { box(w, h, d, M(wall[i % wall.length], { map: winTex }), x, h / 2, z); }
  for (let i = 0; i < 5; i++) { const x = -20 + i * 10, h = 9 + (i * 7 % 5) * 1.6; bld(x, 25, 10, 10, h, i); bld(x, -25, 10, 10, h + 1, i + 2); }
  for (let i = 0; i < 4; i++) { const z = -15 + i * 10, h = 10 + (i * 3 % 4) * 1.5; bld(25, z, 10, 10, h, i + 1); bld(-25, z, 10, 10, h, i + 3); }

  // fontanna
  const stone = M(0xb9b4a6), water = M(0x4aa8e0, { transparent: true, opacity: .85 });
  cyl(4.2, 4.4, .7, stone, 0, .35, 0);
  const wt = cyl(3.8, 3.8, .1, water, 0, .62, 0);
  cyl(.5, .7, 2, stone, 0, 1, 0); cyl(1.5, .9, .3, stone, 0, 2.1, 0);
  const jet = cyl(.12, .12, 1.2, M(0xbfe6ff, { transparent: true, opacity: .7 }), 0, 2.9, 0);

  // ławki, latarnie, drzewa
  [[0, 11], [0, -11], [11, 0], [-11, 0]].forEach(p => {
    const g = new THREE.Group(), wood = M(0x7a5232);
    const seat = new THREE.Mesh(new THREE.BoxGeometry(1.8, .1, .5), wood); seat.position.y = .5;
    const back = new THREE.Mesh(new THREE.BoxGeometry(1.8, .5, .08), wood); back.position.set(0, .85, -.25);
    g.add(seat, back); g.position.set(p[0], 0, p[1]); g.rotation.y = Math.atan2(-p[0], -p[1]); scene.add(g);
    obs.push({ x: p[0], z: p[1], r: .9, h: 1 });
  });
  [[-9, -9], [9, -9], [-9, 9], [9, 9]].forEach(p => {
    cyl(.08, .1, 4, M(0x2a2f3d), p[0], 2, p[1]);
    const l = new THREE.Mesh(new THREE.SphereGeometry(.3, 12, 12), new THREE.MeshBasicMaterial({ color: 0xffe08a })); l.position.set(p[0], 4.1, p[1]); scene.add(l);
    obs.push({ x: p[0], z: p[1], r: .2, h: 4 });
  });
  [[-14, -14], [14, -14], [-14, 14], [14, 14]].forEach(p => {
    cyl(.25, .3, 3, M(0x5a3d22), p[0], 1.5, p[1]);
    const f = new THREE.Mesh(new THREE.SphereGeometry(1.8, 14, 14), M(0x3f8a45)); f.position.set(p[0], 4.2, p[1]); scene.add(f);
    obs.push({ x: p[0], z: p[1], r: .5, h: 6 });
  });

  /* ---------- Twarze i postacie ---------- */
  function cropFace(im) {
    const s = Math.min(im.width, im.height), c = document.createElement('canvas'); c.width = c.height = 128;
    c.getContext('2d').drawImage(im, (im.width - s) / 2, (im.height - s) / 2, s, s, 0, 0, 128, 128); return c;
  }
  const defFace = col => tex(128, 128, (g, w, h) => {
    g.fillStyle = col; g.fillRect(0, 0, w, h); g.fillStyle = '#1b1b22';
    g.fillRect(34, 46, 16, 16); g.fillRect(78, 46, 16, 16); g.fillRect(40, 88, 48, 8);
  });
  function loadTexFrom(src, done) {
    const im = new Image();
    im.onload = () => done(new THREE.CanvasTexture(cropFace(im)));
    im.src = src;
  }
  function makeAvatar(name, color, faceMat, sc) {
    const g = new THREE.Group(), cm = M(color), skin = M(0xf0c9a0);
    const add = (w, h, d, m, x, y) => { const o = new THREE.Mesh(new THREE.BoxGeometry(w, h, d), m); o.position.set(x, y, 0); g.add(o); return o; };
    add(.6, .7, .3, cm, 0, 1.05); add(.25, .7, .25, M(0x2a2f3d), -.16, .35); add(.25, .7, .25, M(0x2a2f3d), .16, .35);
    add(.15, .6, .15, cm, -.38, 1.05); add(.15, .6, .15, cm, .38, 1.05);
    const head = new THREE.Mesh(new THREE.BoxGeometry(.4, .4, .4), [skin, skin, skin, skin, faceMat, skin]);
    head.position.y = 1.6; g.add(head);
    if (sc) { sc.add(g); return { g }; }
    const lc = document.createElement('canvas'); lc.width = 256; lc.height = 64;
    const lt = new THREE.CanvasTexture(lc), sp = new THREE.Sprite(new THREE.SpriteMaterial({ map: lt, depthTest: false }));
    sp.scale.set(1.6, .4, 1); sp.position.y = 2.15; sp.renderOrder = 5; g.add(sp);
    scene.add(g); return { g, lc, lt, name };
  }
  function label(b) {
    const g = b.lc.getContext('2d'); g.clearRect(0, 0, 256, 64);
    g.fillStyle = 'rgba(16,19,26,.8)'; g.fillRect(8, 6, 240, 52);
    g.fillStyle = '#fff'; g.font = '600 24px Inter,sans-serif'; g.textAlign = 'center'; g.fillText(b.name, 128, 30);
    g.fillStyle = '#2c3342'; g.fillRect(24, 40, 208, 10);
    g.fillStyle = b.hp > 50 ? '#6fcf6f' : '#e0685c'; g.fillRect(24, 40, 208 * Math.max(0, b.hp) / 100, 10);
    b.lt.needsUpdate = true;
  }

  const bots = [
    ['Kasia', 0xd98fb1, '#f3d2b0', 'kasia.jpg'], ['Zenek', 0x6f8f6a, '#e8bf95', 'zenek.jpg'],
    ['Olek', 0x5b86b8, '#d9a47a', 'olek.jpg'], ['Ola', 0xe0a53c, '#f0c9a0', 'ola.jpg']
  ].map(d => {
    const fm = new THREE.MeshBasicMaterial({ map: defFace(d[2]) });
    const b = makeAvatar(d[0], d[1], fm);
    Object.assign(b, { x: 0, z: 0, hp: 100, dead: false, rt: 0, tx: 0, tz: 0, cd: 2 + Math.random() * 2, stuck: 0 });
    loadTexFrom(d[3], t => { fm.map = t; fm.needsUpdate = true; }); // zdjęcia obok index.html (opcjonalne)
    return b;
  });

  /* ---------- Gracz ---------- */
  const P = { x: 0, z: 15, y: 0, vy: 0, yaw: 0, pitch: 0, hp: 100, dead: false, cd: 0, kills: 0, rt: 0 };
  const keys = {}; let down = false, started = false, locked = false, soft = false, rmb = false;
  const gun = new THREE.Group();
  [[.07, .07, .34, 0x2a2f3d, 0, 0, 0], [.06, .15, .08, 0x3a3f4d, 0, -.1, .1], [.05, .05, .04, 0xf2b84b, 0, 0, -.19]].forEach(p => {
    const m = new THREE.Mesh(new THREE.BoxGeometry(p[0], p[1], p[2]), M(p[3])); m.position.set(p[4], p[5], p[6]); gun.add(m);
  });
  gun.position.set(.22, -.2, -.45); cam.add(gun);

  function respawnPlayer() { P.hp = 100; P.dead = false; P.x = (Math.random() - .5) * 20; P.z = 14; P.y = 0; hpUI(); }
  function hpUI() { const f = $('hpfill'); f.style.width = Math.max(0, P.hp) + '%'; f.style.background = P.hp > 50 ? '#6fcf6f' : P.hp > 25 ? '#f2b84b' : '#e0685c'; }
  function pickTarget(b) {
    let x, z, n = 0; do { x = (Math.random() - .5) * 36; z = (Math.random() - .5) * 36; n++; } while (blocked(x, z, .5) && n < 30);
    b.tx = x; b.tz = z; b.stuck = 0;
  }
  function respawnBot(b) {
    let n = 0; do { b.x = (Math.random() - .5) * 36; b.z = (Math.random() - .5) * 36; n++; } while ((blocked(b.x, b.z, .5) || Math.hypot(b.x - P.x, b.z - P.z) < 10) && n < 40);
    b.hp = 100; b.dead = false; b.g.visible = true; pickTarget(b); label(b);
  }
  bots.forEach(respawnBot);

  /* ---------- Ruch i kolizje ---------- */
  function blocked(x, z, r) {
    if (Math.abs(x) > B - r || Math.abs(z) > B - r) return true;
    for (const o of obs) { const dx = x - o.x, dz = z - o.z, rr = r + o.r; if (dx * dx + dz * dz < rr * rr) return true; }
    return false;
  }
  function move(e, dx, dz, r) { if (!blocked(e.x + dx, e.z, r)) e.x += dx; if (!blocked(e.x, e.z + dz, r)) e.z += dz; }

  /* ---------- Kulki ---------- */
  const balls = [], bg = new THREE.SphereGeometry(.05, 8, 8);
  const bm = { p: new THREE.MeshBasicMaterial({ color: 0xff9a1f }), b: new THREE.MeshBasicMaterial({ color: 0x4fd1ff }) };
  function fire(owner, from, dir, speed) {
    const m = new THREE.Mesh(bg, bm[owner]); m.position.copy(from); scene.add(m);
    balls.push({ owner, m, v: dir.clone().multiplyScalar(speed), life: 3 });
  }
  function zone(ex, ez, ey, p) { // 'head' | 'body' | null
    const dy = p.y - ey, h = Math.hypot(p.x - ex, p.z - ez);
    if (dy < 0 || dy > 1.85) return null;
    if (dy > 1.4) return h < .3 ? 'head' : null;
    return h < .42 ? 'body' : null;
  }
  function solid(p) {
    const r2 = p.x * p.x + p.z * p.z;
    if (r2 < 4.4 * 4.4 && p.y < .7) return true;
    if (r2 < .7 * .7 && p.y < 2.4) return true;
    for (let i = 1; i < obs.length; i++) { const o = obs[i], dx = p.x - o.x, dz = p.z - o.z; if (dx * dx + dz * dz < (o.r + .05) * (o.r + .05) && p.y < o.h) return true; }
    return false;
  }
  function stepBalls(dt) {
    for (let i = balls.length - 1; i >= 0; i--) {
      const b = balls[i]; let dead = false; b.life -= dt; b.v.y -= 3 * dt;
      for (let s = 0; s < 4 && !dead; s++) {
        b.m.position.addScaledVector(b.v, dt / 4); const p = b.m.position;
        if (p.y < 0 || Math.abs(p.x) > 19.8 || Math.abs(p.z) > 19.8 || solid(p)) { dead = true; break; }
        if (b.owner === 'p') {
          for (const t of bots) { if (t.dead) continue; const z = zone(t.x, t.z, 0, p); if (z) { hurt(t, z === 'head' ? 50 : 25, z === 'head'); dead = true; break; } }
        } else if (!P.dead) {
          const z = zone(P.x, P.z, P.y, p); if (z) { hurt(P, z === 'head' ? 50 : 25, z === 'head', b.by); dead = true; }
        }
      }
      if (dead || b.life <= 0) { scene.remove(b.m); balls.splice(i, 1); }
    }
  }
  function feed(t) { const d = document.createElement('div'); d.textContent = t; $('feed').prepend(d); setTimeout(() => d.remove(), 4000); }
  function hurt(t, amt, head, by) {
    t.hp -= amt;
    if (t === P) {
      hpUI(); $('flash').style.opacity = 1; setTimeout(() => $('flash').style.opacity = 0, 150);
      if (P.hp <= 0) { P.dead = true; P.rt = 1.2; P.by = by || 'Bot'; feed((by || 'Bot') + ' trafił Cię'); }
    } else {
      const h = $('hm'); h.textContent = head ? 'GŁOWA −50' : '−25'; h.style.opacity = 1; clearTimeout(hurt.t); hurt.t = setTimeout(() => h.style.opacity = 0, 450);
      label(t);
      if (t.hp <= 0) { t.dead = true; t.rt = 4; t.g.visible = false; P.kills++; $('kills').textContent = P.kills; feed('Trafiłeś ' + t.name + (head ? ' w głowę' : ''));
        if (bots.every(x => x.dead) && !ended) { ended = true; setTimeout(() => toLobby('win'), 900); } }
    }
  }

  /* ---------- Koniec rundy ---------- */
  function toLobby(why) {
    locked = false; soft = false; rmb = false; down = false; needReset = true;
    try { if (document.pointerLockElement) document.exitPointerLock(); } catch (e) {}
    $('softhint').hidden = true; $('lobby').hidden = false;
    const m = $('lmsg'); m.hidden = false; m.className = why === 'win' ? 'win' : '';
    m.textContent = why === 'win' ? 'WYGRAŁEŚ! Pokonałeś wszystkich.' : 'Zostałeś zabity przez: ' + (P.by || 'bota');
    $('prev').classList.toggle('crown', why === 'win'); $('hudav').classList.toggle('crown', why === 'win');
    $('play').textContent = 'ZAGRAJ JESZCZE RAZ';
  }
  function newRound() {
    P.kills = 0; $('kills').textContent = 0; P.yaw = 0; P.pitch = 0; respawnPlayer();
    balls.forEach(b => scene.remove(b.m)); balls.length = 0;
    bots.forEach(respawnBot); ended = false; needReset = false;
    $('lmsg').hidden = true; $('prev').classList.remove('crown'); $('hudav').classList.remove('crown');
  }

  /* ---------- Pętla ---------- */
  const fwd = new THREE.Vector3();
  let T = 0, kick = 0, ended = false, needReset = false;
  function step(dt) {
    T += dt;
    P.yaw += ((keys.ArrowLeft ? 1 : 0) - (keys.ArrowRight ? 1 : 0)) * 2.2 * dt;
    P.pitch = Math.max(-1.5, Math.min(1.5, P.pitch + ((keys.ArrowUp ? 1 : 0) - (keys.ArrowDown ? 1 : 0)) * 1.6 * dt));
    const f = (keys.KeyW ? 1 : 0) - (keys.KeyS ? 1 : 0), s = (keys.KeyD ? 1 : 0) - (keys.KeyA ? 1 : 0);
    if (!P.dead) {
      const dx = -Math.sin(P.yaw) * f + Math.cos(P.yaw) * s, dz = -Math.cos(P.yaw) * f - Math.sin(P.yaw) * s, l = Math.hypot(dx, dz) || 1;
      if (f || s) move(P, dx / l * 5.5 * dt, dz / l * 5.5 * dt, .35);
      if (keys.Space && P.y === 0) P.vy = 6;
    } else if ((P.rt -= dt) <= 0 && !ended) { ended = true; toLobby('dead'); }
    P.vy -= 18 * dt; P.y += P.vy * dt; if (P.y <= 0) { P.y = 0; P.vy = 0; }
    P.cd -= dt;
    if (down && !P.dead && P.cd <= 0) {
      P.cd = .28; kick = 1;
      cam.getWorldDirection(fwd);
      fire('p', cam.position.clone().addScaledVector(fwd, .6), fwd, 70);
    }
    kick = Math.max(0, kick - dt * 6);
    gun.position.z = -.45 + kick * .07; gun.rotation.x = kick * .15;
    cam.position.set(P.x, P.y + (P.dead ? .5 : 1.65), P.z); cam.rotation.set(P.pitch, P.yaw, 0);

    bots.forEach(b => {
      if (b.dead) return;
      const dx = b.tx - b.x, dz = b.tz - b.z, d = Math.hypot(dx, dz);
      if (d < .5 || (b.stuck += dt) > 4) pickTarget(b); else move(b, dx / d * 2.3 * dt, dz / d * 2.3 * dt, .35);
      b.g.position.set(b.x, 0, b.z); b.g.rotation.y = Math.atan2(P.x - b.x, P.z - b.z);
      if (!P.dead && !ended && (b.cd -= dt) <= 0) {
        b.cd = 1.4 + Math.random() * 1.6;
        const from = new THREE.Vector3(b.x, 1.4, b.z), to = new THREE.Vector3(P.x + (Math.random() - .5) * .9, P.y + 1.2 + (Math.random() - .5) * .8, P.z + (Math.random() - .5) * .9);
        fire('b', from, to.sub(from).normalize(), 40); balls[balls.length - 1].by = b.name;
      }
    });
    stepBalls(dt);
    wt.position.y = .62 + Math.sin(T * 3) * .02; jet.scale.y = 1 + Math.sin(T * 6) * .15;
  }
  let last = performance.now(), fitW = 0, fitH = 0;
  function loop(now) {
    const dt = Math.min(.05, (now - last) / 1000); last = now;
    if (locked) { step(dt); R.render(scene, cam); }
    else {
      const pc = $('pc'), w = pc.clientWidth, h = pc.clientHeight;
      if (w && h && (w !== fitW || h !== fitH)) {
        fitW = w; fitH = h; pr.setSize(w, h, false); pcam.aspect = w / h;
        pcam.position.z = 4 * Math.max(1, .75 / pcam.aspect); pcam.lookAt(0, 1.05, 0); pcam.updateProjectionMatrix();
      }
      pav.g.rotation.y = Math.sin(now / 1200) * .55; pr.render(ps, pcam);
    } requestAnimationFrame(loop);
  }

  /* ---------- Podgląd postaci w lobby ---------- */
  const pr = new THREE.WebGLRenderer({ canvas: $('pc'), antialias: true, alpha: true });
  pr.setPixelRatio(2); pr.setSize(150, 200, false);
  const ps = new THREE.Scene(), pcam = new THREE.PerspectiveCamera(32, 150 / 200, .1, 20);
  pcam.position.set(0, 1.15, 4); pcam.lookAt(0, 1.05, 0);
  ps.add(new THREE.HemisphereLight(0xffffff, 0x556677, 1.1));
  const pl = new THREE.DirectionalLight(0xffffff, .6); pl.position.set(2, 4, 4); ps.add(pl);
  const pfm = new THREE.MeshBasicMaterial({ map: defFace('#f0c9a0') });
  const pav = makeAvatar('', 0xe0685c, pfm, ps);
  function previewFace() {
    if (save.face) loadTexFrom(save.face, t => { pfm.map = t; pfm.needsUpdate = true; });
    else { pfm.map = defFace('#f0c9a0'); pfm.needsUpdate = true; }
  }

  /* ---------- Sterowanie ---------- */
  addEventListener('keydown', e => {
    if (e.code === 'Escape' && soft && locked) { locked = false; soft = false; rmb = false; $('lobby').hidden = false; $('softhint').hidden = true; }
    if (e.code.startsWith('Arrow') && locked) e.preventDefault();
    keys[e.code] = true; if (e.code === 'Space' && locked) e.preventDefault(); });
  addEventListener('keyup', e => { keys[e.code] = false; });
  addEventListener('mousedown', e => { if (e.button === 0) down = true; if (e.button === 2) rmb = true; });
  addEventListener('mouseup', e => { if (e.button === 0) down = false; if (e.button === 2) rmb = false; });
  addEventListener('contextmenu', e => { if (locked) e.preventDefault(); });
  addEventListener('mousemove', e => {
    if (!locked || (soft && !rmb)) return;
    P.yaw -= e.movementX * .0022; P.pitch = Math.max(-1.5, Math.min(1.5, P.pitch - e.movementY * .0022));
  });
  document.addEventListener('pointerlockchange', () => {
    locked = document.pointerLockElement === R.domElement;
    $('lobby').hidden = locked; if (!locked) { down = false; for (const k in keys) keys[k] = false; }
  });

  /* ---------- Lobby: nick i twarz ---------- */
  const prev = $('prev'), hudav = $('hudav');
  function paintFace() {
    const nm = (save.name || 'Ty').trim() || 'Ty';
    $('hudname').textContent = nm;
    [hudav].forEach(el => {
      if (save.face) { el.style.backgroundImage = 'url(' + save.face + ')'; el.textContent = ''; }
      else { el.style.backgroundImage = 'none'; el.textContent = nm.charAt(0).toUpperCase(); }
    });
    $('rmface').hidden = !save.face; previewFace();
  }
  $('nick').value = save.name || '';
  $('nick').addEventListener('input', e => { save.name = e.target.value; persist(); paintFace(); });
  $('file').addEventListener('change', e => {
    const f = e.target.files[0]; if (!f) return;
    const url = URL.createObjectURL(f), im = new Image();
    im.onload = () => { save.face = cropFace(im).toDataURL('image/jpeg', .85); URL.revokeObjectURL(url); persist(); paintFace(); };
    im.onerror = () => { URL.revokeObjectURL(url); alert('Nie udało się otworzyć pliku. Wybierz zdjęcie JPG albo PNG.'); };
    im.src = url;
  });
  $('rmface').addEventListener('click', () => { delete save.face; persist(); paintFace(); });
  $('opt').addEventListener('click', () => {
    const p = $('panel'); p.hidden = !p.hidden; $('opt').setAttribute('aria-expanded', String(!p.hidden));
  });
  $('play').addEventListener('click', () => {
    $('panel').hidden = true; $('opt').setAttribute('aria-expanded', 'false');
    if (needReset) newRound();
    started = true; if (!ended) $('play').textContent = 'WRÓĆ DO GRY';
    try { const r = R.domElement.requestPointerLock(); if (r && r.catch) r.catch(() => {}); } catch (e) {}
    setTimeout(() => { if (!locked) { soft = true; locked = true; $('lobby').hidden = true; $('softhint').hidden = false; } }, 300);
  });
  paintFace();
  requestAnimationFrame(loop);
})();
</script>
</body>
</html>
