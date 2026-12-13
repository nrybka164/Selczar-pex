[index (15).html](https://github.com/user-attachments/files/36293207/index.15.html)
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
.crownrow{display:flex;gap:12px;align-items:center;justify-content:center}
#ccount{font:400 14px "Press Start 2P",monospace;color:var(--accent)}
.btn:disabled{opacity:.5;cursor:not-allowed}
#panel[hidden],.stage[hidden],.screen[hidden]{display:none}
.screen{width:min(460px,100%);display:flex;flex-direction:column;gap:14px;align-self:center;max-height:100%;overflow:auto}
.screen.wide{width:min(760px,100%)}
.screen h2{margin:0;text-align:center;font:400 20px/1.3 "Press Start 2P",monospace;color:var(--accent)}
.maps{display:grid;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));gap:12px}
.card{aspect-ratio:4/3;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:6px;background:var(--panel);border:1px solid var(--line);border-radius:12px;color:var(--fg);font:inherit;padding:10px}
.card:disabled{opacity:.55;cursor:not-allowed}
.card .q{font:400 40px "Press Start 2P",monospace;color:var(--muted)}
.card.open{cursor:pointer;border:2px solid var(--accent);background:linear-gradient(160deg,#2f4a66,#1d222d)}
.card.open:hover,.card.open:focus-visible{background:linear-gradient(160deg,#3a5c80,#232a37);outline:2px solid #fff;outline-offset:2px}
.card .ico{font-size:42px;line-height:1}
.card small{color:var(--muted)}
#sres{font-size:clamp(22px,6vw,32px)}
#sres.lose{color:var(--danger)}
#sby{margin:0;text-align:center;color:var(--muted)}
#scrown{text-align:center;font-size:72px;line-height:1}
#scrown[hidden]{display:none}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:10px}
.stats div{background:var(--panel);border:1px solid var(--line);border-radius:10px;padding:12px 6px;text-align:center}
.stats b{display:block;font:400 18px "Press Start 2P",monospace;color:var(--accent)}
.stats small{color:var(--muted)}
#slist{margin:0;padding:0;list-style:none;display:flex;flex-direction:column;gap:6px}
#slist li{background:var(--panel);border:1px solid var(--line);border-radius:8px;padding:8px 12px}
#slist li.hs{border-color:var(--accent)}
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
#mpbox{display:flex;gap:8px}#mpbox[hidden]{display:none}#mpbox input{text-transform:uppercase;text-align:center;letter-spacing:3px}
#rcode{font:400 28px 'Press Start 2P',monospace;color:var(--accent);text-align:center;margin:0;letter-spacing:4px}
#rlist{margin:0;padding:0;list-style:none;display:flex;flex-direction:column;gap:6px}#rlist li{background:var(--panel);border:1px solid var(--line);border-radius:8px;padding:8px 12px}
#rhost[hidden]{display:none}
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
  <div class="stage" id="main">
    <h1>selczar pex</h1>
    <div id="prev"><canvas id="pc" aria-label="Podgląd Twojej postaci"></canvas></div>
    <div class="crownrow"><span id="ccount">👑 0</span><button class="btn ghost" id="wear" type="button" disabled>Załóż koronę</button></div>
    <input type="text" id="nick" maxlength="14" placeholder="Twój nick" aria-label="Twój nick">
    <button class="btn big" id="play" type="button">GRAJ</button>
    <div id="mpbox"><button class="btn ghost" id="mk" type="button">Stwórz pokój</button><input type="text" id="code" maxlength="5" placeholder="KOD" aria-label="Kod pokoju"><button class="btn ghost" id="jn" type="button">Dołącz</button></div>
  </div>
  <div class="screen wide" id="maps" hidden>
    <h2>Wybierz mapę</h2>
    <div class="maps">
      <button class="card open" id="map1" type="button"><span class="ico">⛲</span><b id="map1n"></b><small>Arena przy fontannie</small></button>
      <button class="card open" id="map2" type="button"><span class="ico">🚗</span><b>Rondo u Pełczara</b><small>Uważaj na auta</small></button>
      <button class="card" type="button" disabled aria-label="Mapa zablokowana"><span class="q">?</span></button>
      <button class="card" type="button" disabled aria-label="Mapa zablokowana"><span class="q">?</span></button>
      <button class="card" type="button" disabled aria-label="Mapa zablokowana"><span class="q">?</span></button>
    </div>
    <button class="btn ghost" id="mback" type="button">Wróć</button>
  </div>
  <div class="screen" id="room" hidden>
    <h2>Pokój</h2><p class="sub">Kod dla kolegów (max 5 osób, reszta to boty):</p><p id="rcode"></p>
    <ul id="rlist"></ul><p class="help" id="rmsg"></p>
    <div class="row" id="rhost"><button class="btn" id="rs1" type="button">Start: fontanna</button><button class="btn" id="rs2" type="button">Start: rondo</button></div>
    <button class="btn ghost" id="rleave" type="button">Wyjdź</button>
  </div>
  <div class="screen" id="sum" hidden>
    <div id="scrown">👑</div>
    <h1 id="sres"></h1>
    <p id="sby"></p>
    <div class="stats">
      <div><b id="sk"></b><small>Zabici</small></div>
      <div><b id="sh"></b><small>W głowę</small></div>
      <div><b id="st"></b><small>Czas</small></div>
    </div>
    <ul id="slist"></ul>
    <button class="btn big" id="sback" type="button">DALEJ</button>
  </div>
</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/peerjs@1.5.4/dist/peerjs.min.js"></script>
<script>
(function () {
  const $ = id => document.getElementById(id);
  const KEY = 'selczarpex.v1';
  let save = {};
  try { save = JSON.parse(localStorage.getItem(KEY) || '{}') || {}; } catch (e) { save = {}; }
  const persist = () => { try { localStorage.setItem(KEY, JSON.stringify(save)); } catch (e) {} };
  const net = { active: false, host: false, on: false, conns: [], hc: null, peer: null, code: '', to: 0 };
  const isAuth = () => !net.active || net.host;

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

  let curMap = 'fountain';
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

  const envFrom = scene.children.length;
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

  const fountainEnv = [ground].concat(scene.children.slice(envFrom)), fountainObs = obs.slice();

  /* ---------- Mapa: Rondo u Pełczara ---------- */
  const roundEnv = new THREE.Group(); roundEnv.visible = false; scene.add(roundEnv);
  const roundObs = [{ x: 0, z: 0, r: 4.6, h: 6 }];
  {
    const put = (geo, mat, x, y, z, rx) => { const m = new THREE.Mesh(geo, mat); m.position.set(x, y, z); if (rx) m.rotation.x = rx; roundEnv.add(m); return m; };
    put(new THREE.PlaneGeometry(44, 44), M(0x8d8a84), 0, 0, 0, -Math.PI / 2);
    put(new THREE.RingGeometry(4.8, 12, 64), M(0x2e3138), 0, .02, 0, -Math.PI / 2);
    put(new THREE.RingGeometry(8.3, 8.42, 64), M(0xe8e8e8), 0, .03, 0, -Math.PI / 2);
    put(new THREE.CylinderGeometry(4.6, 4.7, .35, 40), M(0x4c8a45), 0, .175, 0);
    put(new THREE.CylinderGeometry(.25, .3, 3, 12), M(0x5a3d22), 0, 1.7, 0);
    put(new THREE.SphereGeometry(1.8, 14, 14), M(0x3f8a45), 0, 4.2, 0);
    [[-15, -15], [15, -15], [-15, 15], [15, 15]].forEach(p => {
      put(new THREE.CylinderGeometry(.08, .1, 4, 8), M(0x2a2f3d), p[0], 2, p[1]);
      put(new THREE.SphereGeometry(.3, 12, 12), new THREE.MeshBasicMaterial({ color: 0xffe08a }), p[0], 4.1, p[1]);
      roundObs.push({ x: p[0], z: p[1], r: .2, h: 4 });
    });
  }
  const cars = [0xd94f4f, 0x4f7fd9, 0xf2c94c].map((c, i) => {
    const g = new THREE.Group(), body = new THREE.Mesh(new THREE.BoxGeometry(1.8, .7, 4), M(c)), cab = new THREE.Mesh(new THREE.BoxGeometry(1.5, .55, 2.1), M(0x2a3a4a));
    body.position.y = .55; cab.position.set(0, 1.1, -.2); g.add(body, cab); roundEnv.add(g);
    return { g, a: i * 2.094 };
  });
  function carsStep(dt) {
    cars.forEach(c => {
      c.a += 1.1 * dt;
      const sa = Math.sin(c.a), ca = Math.cos(c.a), x = 8.3 * sa, z = 8.3 * ca;
      c.g.position.set(x, 0, z); c.g.rotation.y = Math.atan2(ca, -sa);
      if (ended || !isAuth()) return;
      for (const e of [P, ...bots]) {
        if (!e.human || e.dead || (e.y || 0) > 1.3) continue;
        for (const k of [-1.1, 1.1]) if (Math.hypot(e.x - (x + ca * k), e.z - (z - sa * k)) < 1.35) { if (e === P) flash(); die(e, null); break; }
      }
    });
  }
  function setMap(id) {
    curMap = id;
    fountainEnv.forEach(o => { o.visible = id === 'fountain'; }); roundEnv.visible = id === 'round';
    obs.length = 0; (id === 'fountain' ? fountainObs : roundObs).forEach(o => obs.push(o));
  }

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
    const g = new THREE.Group(), cm = M(color), skin = M(0xf0c9a0), dark = M(0x2a2f3d);
    const part = (w, h, d, m, x, y, z, parent) => { const o = new THREE.Mesh(new THREE.BoxGeometry(w, h, d), m); o.position.set(x, y, z); (parent || g).add(o); return o; };
    const limb = (w, h, m, x, y) => { const pv = new THREE.Group(); pv.position.set(x, y, 0); pv.rotation.order = 'YXZ'; part(w, h, w, m, 0, -h / 2, 0, pv); g.add(pv); return pv; };
    part(.6, .7, .3, cm, 0, 1.05, 0);
    const legL = limb(.25, .7, dark, -.16, .7), legR = limb(.25, .7, dark, .16, .7), armL = limb(.15, .6, cm, -.38, 1.35);
    limb(.15, .6, cm, .38, 1.35).rotation.x = -1.4; // prawa ręka wyciągnięta z pistoletem
    part(.07, .07, .36, dark, .38, 1.28, .6); part(.06, .15, .08, dark, .38, 1.18, .5); part(.05, .05, .04, M(0xf2b84b), .38, 1.28, .8);
    const head = new THREE.Mesh(new THREE.BoxGeometry(.4, .4, .4), [skin, skin, skin, skin, faceMat, skin]);
    head.position.y = 1.6; g.add(head);
    if (sc) { sc.add(g); return { g, legL, legR, armL }; }
    const lc = document.createElement('canvas'); lc.width = 256; lc.height = 64;
    const lt = new THREE.CanvasTexture(lc), sp = new THREE.Sprite(new THREE.SpriteMaterial({ map: lt, depthTest: false }));
    sp.scale.set(1.6, .4, 1); sp.position.y = 2.15; sp.renderOrder = 5; g.add(sp);
    scene.add(g); return { g, lc, lt, name, legL, legR, armL };
  }
  function label(b) {
    const g = b.lc.getContext('2d'); g.clearRect(0, 0, 256, 64);
    g.fillStyle = 'rgba(16,19,26,.8)'; g.fillRect(8, 6, 240, 52);
    g.fillStyle = '#fff'; g.font = '600 24px Inter,sans-serif'; g.textAlign = 'center'; g.fillText(b.name, 128, 30);
    g.fillStyle = '#2c3342'; g.fillRect(24, 40, 208, 10);
    g.fillStyle = b.hp > 50 ? '#6fcf6f' : '#e0685c'; g.fillRect(24, 40, 208 * Math.max(0, b.hp) / 100, 10);
    b.lt.needsUpdate = true;
  }

  const wrap = a => Math.atan2(Math.sin(a), Math.cos(a));
  function walk(b, dt, mv, ma, ry) { // nogi obracają się w stronę ruchu, tułów celuje w gracza
    let diff = wrap(ma - ry), sg = 1;
    if (Math.abs(diff) > Math.PI / 2) { diff = wrap(diff - Math.PI); sg = -1; }
    if (mv) { b.ph += dt * 10; b.ly += wrap(diff - b.ly) * Math.min(1, dt * 10); b.sg = sg; }
    b.amp += ((mv ? .65 : 0) - b.amp) * Math.min(1, dt * 10);
    const sw = Math.sin(b.ph) * b.amp * b.sg;
    b.legL.rotation.y = b.legR.rotation.y = b.ly;
    b.legL.rotation.x = sw; b.legR.rotation.x = -sw; b.armL.rotation.x = -sw * .8;
    return Math.abs(Math.sin(b.ph)) * .045 * (b.amp / .65);
  }
  const bots = [
    ['Kasia', 0xd98fb1, '#f3d2b0', 'kasia.jpg'], ['Zenek', 0x6f8f6a, '#e8bf95', 'zenek.jpg'],
    ['Olek', 0x5b86b8, '#d9a47a', 'olek.jpg'], ['Ola', 0xe0a53c, '#f0c9a0', 'ola.jpg']
  ].map(d => {
    const fm = new THREE.MeshBasicMaterial({ map: defFace(d[2]) });
    const b = makeAvatar(d[0], d[1], fm);
    Object.assign(b, { ph: 0, ly: 0, amp: 0, sg: 1, x: 0, z: 0, hp: 100, dead: false, rt: 0, tx: 0, tz: 0, cd: 2 + Math.random() * 2, stuck: 0, name0: d[0], id: 0, human: false, kills: 0, hs: 0, y: 0, nx: 0, nz: 0, ny: 0, nyaw: 0, sn: false, fm, dm: fm.map });
    loadTexFrom(d[3], t => { b.dm = t; if (!b.human) { fm.map = t; fm.needsUpdate = true; } }); // zdjęcia obok index.html (opcjonalne)
    return b;
  });

  /* ---------- Gracz ---------- */
  const P = { id: 0, name: 'Ty', human: true, x: 0, z: 15, y: 0, vy: 0, yaw: 0, pitch: 0, hp: 100, dead: false, cd: 0, kills: 0, rt: 0, hs: 0, log: [], t0: 0 };
  const keys = {}; let down = false, started = false, locked = false, soft = false, rmb = false;
  const gun = new THREE.Group();
  [[.07, .07, .34, 0x2a2f3d, 0, 0, 0], [.06, .15, .08, 0x3a3f4d, 0, -.1, .1], [.05, .05, .04, 0xf2b84b, 0, 0, -.19]].forEach(p => {
    const m = new THREE.Mesh(new THREE.BoxGeometry(p[0], p[1], p[2]), M(p[3])); m.position.set(p[4], p[5], p[6]); gun.add(m);
  });
  gun.position.set(.22, -.2, -.45); cam.add(gun);

  const spawnPos = id => { const a = id * 1.2566; return { x: Math.sin(a) * 14, z: Math.cos(a) * 14 }; };
  let humanSpawns = [spawnPos(0)];
  const entById = id => id === P.id ? P : bots.find(b => b.id === id);
  function respawnPlayer() { const s = spawnPos(P.id); P.hp = 100; P.dead = false; P.x = s.x; P.z = s.z; P.y = 0; P.vy = 0; hpUI(); }
  function hpUI() { const f = $('hpfill'); f.style.width = Math.max(0, P.hp) + '%'; f.style.background = P.hp > 50 ? '#6fcf6f' : P.hp > 25 ? '#f2b84b' : '#e0685c'; }
  function pickTarget(b) {
    let x, z, n = 0; do { x = (Math.random() - .5) * 36; z = (Math.random() - .5) * 36; n++; } while ((blocked(x, z, .5) || (curMap === 'round' && Math.hypot(x, z) < 13)) && n < 30);
    b.tx = x; b.tz = z; b.stuck = 0;
  }
  function respawnBot(b) {
    let n = 0; do { b.x = (Math.random() - .5) * 36; b.z = (Math.random() - .5) * 36; n++; } while ((blocked(b.x, b.z, .5) || (curMap === 'round' && Math.hypot(b.x, b.z) < 13) || humanSpawns.some(s => Math.hypot(b.x - s.x, b.z - s.z) < 9)) && n < 40);
    b.hp = 100; b.dead = false; b.g.visible = true; b.nx = b.x; b.nz = b.z; pickTarget(b); label(b);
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
  function fire(att, from, dir, speed) {
    const m = new THREE.Mesh(bg, bm[att.human ? 'p' : 'b']); m.position.copy(from); scene.add(m);
    balls.push({ att, m, v: dir.clone().multiplyScalar(speed), life: 3 });
  }
  function zone(ex, ez, ey, p) { // 'head' | 'body' | null
    const dy = p.y - ey, h = Math.hypot(p.x - ex, p.z - ez);
    if (dy < 0 || dy > 1.85) return null;
    if (dy > 1.4) return h < .3 ? 'head' : null;
    return h < .42 ? 'body' : null;
  }
  function solid(p) {
    const r2 = p.x * p.x + p.z * p.z;
    if (curMap === 'fountain') {
      if (r2 < 4.4 * 4.4 && p.y < .7) return true;
      if (r2 < .7 * .7 && p.y < 2.4) return true;
    }
    for (let i = 0; i < obs.length; i++) { const o = obs[i], dx = p.x - o.x, dz = p.z - o.z; if (dx * dx + dz * dz < (o.r + .05) * (o.r + .05) && p.y < o.h) return true; }
    return false;
  }
  function stepBalls(dt) {
    for (let i = balls.length - 1; i >= 0; i--) {
      const b = balls[i]; let dead = false; b.life -= dt; b.v.y -= 3 * dt;
      for (let s = 0; s < 4 && !dead; s++) {
        b.m.position.addScaledVector(b.v, dt / 4); const p = b.m.position;
        if (p.y < 0 || Math.abs(p.x) > 19.8 || Math.abs(p.z) > 19.8 || solid(p)) { dead = true; break; }
        for (const t of [P, ...bots]) {
          if (t === b.att || t.dead) continue;
          const z = zone(t.x, t.z, t.y || 0, p);
          if (z) { if (isAuth()) hurt(t, z === 'head' ? 50 : 25, z === 'head', b.att); dead = true; break; }
        }
      }
      if (dead || b.life <= 0) { scene.remove(b.m); balls.splice(i, 1); }
    }
  }
  function feed(t) { const d = document.createElement('div'); d.textContent = t; $('feed').prepend(d); setTimeout(() => d.remove(), 4000); }
  function bcast(m) { net.conns.forEach(c => { try { c.send(m); } catch (e) {} }); }
  function say(t) { feed(t); bcast({ t: 'feed', x: t }); }
  function flash() { $('flash').style.opacity = 1; setTimeout(() => $('flash').style.opacity = 0, 150); }
  function hit(att, head) {
    if (!att || !att.human) return;
    if (att === P) { const h = $('hm'); h.textContent = head ? 'GŁOWA −50' : '−25'; h.style.opacity = 1; clearTimeout(hit.t); hit.t = setTimeout(() => h.style.opacity = 0, 450); }
    else if (att.conn) { try { att.conn.send({ t: 'hm', h: head }); } catch (e) {} }
  }
  function hurt(t, amt, head, att) {
    if (t.dead) return;
    t.hp -= amt; if (att) { if (head) att.hs++; hit(att, head); }
    if (t === P) { hpUI(); flash(); } else label(t);
    if (t.hp <= 0) die(t, att, head);
  }
  function die(t, att, head) {
    t.hp = 0; t.dead = true;
    if (t === P) { hpUI(); P.by = att ? att.name : 'Auto'; } else { label(t); t.g.visible = false; }
    if (att) { att.kills++; if (att === P) $('kills').textContent = P.kills; }
    say(att ? att.name + ' wyeliminował ' + t.name + (head ? ' (głowa)' : '') : t.name + ' – przejechało go auto');
    checkEnd();
  }
  function checkEnd() {
    if (ended || !isAuth()) return;
    const all = [P, ...bots], alive = all.filter(e => !e.dead), ah = alive.filter(e => e.human);
    if (ah.length && alive.length > 1) return;
    ended = true; const w = alive.length === 1 ? alive[0] : null;
    setTimeout(() => {
      const res = all.map(e => ({ id: e.id, n: e.name, k: e.kills, h: e.hs })).sort((a, b) => b.k - a.k);
      const m = { t: 'end', w: w ? w.id : -1, wn: w ? w.name : '', res };
      bcast(m); toLobby(m);
    }, ah.length ? 900 : 1200);
  }

  /* ---------- Koniec rundy ---------- */
  const MAP_NAME = 'Żydowska fontanna';
  function screen(n) { $('main').hidden = n !== 'main'; $('maps').hidden = n !== 'maps'; $('sum').hidden = n !== 'sum'; $('room').hidden = n !== 'room'; $('mpbox').hidden = net.active; }
  function toLobby(m) {
    locked = false; soft = false; rmb = false; down = false; needReset = true; net.on = false;
    try { if (document.pointerLockElement) document.exitPointerLock(); } catch (e) {}
    const win = m.w === P.id, sec = Math.round((performance.now() - P.t0) / 1000), me = m.res.find(r => r.id === P.id) || { k: 0, h: 0 };
    $('sres').textContent = win ? 'WYGRAŁEŚ!' : m.w < 0 ? 'KONIEC RUNDY' : 'PRZEGRAŁEŚ'; $('sres').className = win ? '' : 'lose';
    $('scrown').hidden = !win;
    if (win) { save.crowns = (save.crowns || 0) + 1; if (save.crowns === 1) save.wear = true; persist(); }
    $('sby').textContent = m.w < 0 ? 'Nikt nie przeżył.' : win ? 'Ostatni na nogach. Korony: ' + save.crowns + ' (+1)' : 'Wygrał: ' + m.wn;
    $('sk').textContent = me.k + ' / ' + (m.res.length - 1); $('sh').textContent = me.h;
    $('st').textContent = Math.floor(sec / 60) + ':' + String(sec % 60).padStart(2, '0');
    const ul = $('slist'); ul.textContent = '';
    m.res.forEach((r, n) => { const li = document.createElement('li'); li.textContent = (n + 1) + '. ' + r.n + ' – ' + r.k + ' zabitych, w głowę: ' + r.h; if (r.id === P.id) li.className = 'hs'; ul.appendChild(li); });
    applyCrown();
    $('play').textContent = 'ZAGRAJ JESZCZE RAZ';
    $('softhint').hidden = true; screen('sum'); $('lobby').hidden = false;
  }
  function newRound(map, id, pl) {
    setMap(map); P.id = id; P.name = (save.name || 'Ty').trim() || 'Ty';
    P.kills = 0; P.hs = 0; P.t0 = performance.now(); $('kills').textContent = 0; P.yaw = 0; P.pitch = 0;
    humanSpawns = [id].concat(pl.map(p => p.id)).map(spawnPos); respawnPlayer();
    balls.forEach(b => scene.remove(b.m)); balls.length = 0;
    const ids = [0, 1, 2, 3, 4].filter(i => i !== id);
    bots.forEach((b, j) => {
      b.id = ids[j]; const h = pl.find(p => p.id === b.id); b.human = !!h; b.conn = h && h.conn; b.name = h ? h.name : b.name0;
      if (h && h.face) loadTexFrom(h.face, t => { b.fm.map = t; b.fm.needsUpdate = true; });
      else { b.fm.map = h ? defFace('#e8bf95') : b.dm; b.fm.needsUpdate = true; }
      b.kills = 0; b.hs = 0; b.y = 0; b.ny = 0; b.nyaw = 0; b.sn = true; b.amp = 0;
      respawnBot(b);
      if (h) { const s = spawnPos(b.id); b.x = b.nx = s.x; b.z = b.nz = s.z; label(b); }
    });
    ended = false; needReset = false; net.on = net.active;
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
    }
    P.vy -= 18 * dt; P.y += P.vy * dt; if (P.y <= 0) { P.y = 0; P.vy = 0; }
    P.cd -= dt;
    if (down && !P.dead && P.cd <= 0) {
      P.cd = .28; kick = 1;
      cam.getWorldDirection(fwd);
      const fp = cam.position.clone().addScaledVector(fwd, .6); fire(P, fp, fwd, 70);
      if (net.on && !net.host) { if (net.hc) net.hc.send({ t: 'fire', f: fp.toArray(), d: fwd.toArray() }); }
      else if (net.on) bcast({ t: 'fire', o: P.id, f: fp.toArray(), d: fwd.toArray() });
    }
    kick = Math.max(0, kick - dt * 6);
    gun.position.z = -.45 + kick * .07; gun.rotation.x = kick * .15;
    cam.position.set(P.x, P.y + (P.dead ? .5 : 1.65), P.z); cam.rotation.set(P.pitch, P.yaw, 0);

    const A = isAuth(), hum = [P, ...bots].filter(e => e.human && !e.dead);
    bots.forEach(b => {
      if (b.dead) return;
      let mv = false, ma = 0, ry;
      if (b.human || !A) { // zdalny gracz albo bot gospodarza: wygładzanie pozycji z sieci
        const dx = b.nx - b.x, dz = b.nz - b.z, k = Math.min(1, dt * 14);
        if (b.sn) { b.x = b.nx; b.z = b.nz; b.y = b.ny; b.sn = false; } else { b.x += dx * k; b.z += dz * k; b.y += (b.ny - b.y) * k; }
        mv = Math.hypot(dx, dz) > .05; ma = Math.atan2(dx, dz); ry = b.nyaw + Math.PI;
      } else {
        const dx = b.tx - b.x, dz = b.tz - b.z, d = Math.hypot(dx, dz);
        if (d < .5 || (b.stuck += dt) > 4) pickTarget(b); else { move(b, dx / d * 2.3 * dt, dz / d * 2.3 * dt, .35); mv = true; }
        ma = Math.atan2(dx, dz);
        let tg = null, td = 1e9; hum.forEach(h => { const q = Math.hypot(h.x - b.x, h.z - b.z); if (q < td) { td = q; tg = h; } });
        ry = tg ? Math.atan2(tg.x - b.x, tg.z - b.z) : b.g.rotation.y;
        if (tg && !ended && (b.cd -= dt) <= 0) {
          b.cd = 1.4 + Math.random() * 1.6;
          const from = new THREE.Vector3(b.x + Math.sin(ry) * .8, 1.3, b.z + Math.cos(ry) * .8), to = new THREE.Vector3(tg.x + (Math.random() - .5) * .9, (tg.y || 0) + 1.2 + (Math.random() - .5) * .8, tg.z + (Math.random() - .5) * .9);
          const dir = to.sub(from).normalize(); fire(b, from, dir, 40);
          if (net.on) bcast({ t: 'fire', o: b.id, f: from.toArray(), d: dir.toArray() });
        }
      }
      b.g.rotation.y = ry;
      b.g.position.set(b.x, walk(b, dt, mv, ma, ry) + b.y, b.z);
    });
    stepBalls(dt);
    if (curMap === 'round') carsStep(dt);
    wt.position.y = .62 + Math.sin(T * 3) * .02; jet.scale.y = 1 + Math.sin(T * 6) * .15;
  }
  let last = performance.now(), fitW = 0, fitH = 0;
  function loop(now) {
    const dt = Math.min(.05, (now - last) / 1000); last = now;
    if (locked || net.on) { step(dt); netTick(dt); R.render(scene, cam); }
    if (!locked) {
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
  const pcrown = (() => {
    const g = new THREE.Group(), gold = new THREE.MeshLambertMaterial({ color: 0xf2c94c, emissive: 0x5a4300 });
    g.add(new THREE.Mesh(new THREE.CylinderGeometry(.23, .25, .12, 16), gold));
    for (let i = 0; i < 5; i++) { const a = i / 5 * Math.PI * 2, c = new THREE.Mesh(new THREE.ConeGeometry(.06, .16, 4), gold); c.position.set(Math.sin(a) * .2, .13, Math.cos(a) * .2); g.add(c); }
    g.position.y = 1.86; g.visible = false; pav.g.add(g); return g;
  })();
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
  const wearing = () => !!save.wear && (save.crowns || 0) > 0;
  function applyCrown() {
    const n = save.crowns || 0;
    $('ccount').textContent = '👑 ' + n; $('wear').disabled = n < 1;
    $('wear').textContent = wearing() ? 'Zdejmij koronę' : 'Załóż koronę';
    pcrown.visible = wearing(); $('hudav').classList.toggle('crown', wearing());
  }
  $('wear').addEventListener('click', () => { save.wear = !save.wear; persist(); applyCrown(); });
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
    if (started && !needReset) startGame(); else screen('maps');
  });
  $('mback').addEventListener('click', () => screen('main'));
  $('sback').addEventListener('click', () => screen(net.active ? 'room' : 'main'));
  $('map1n').textContent = MAP_NAME;
  $('map1').addEventListener('click', () => startGame('fountain'));
  $('map2').addEventListener('click', () => startGame('round'));
  function startGame(id) {
    screen('main');
    if (id || needReset) newRound(id || curMap, 0, []);
    if (!P.t0) P.t0 = performance.now();
    started = true; $('play').textContent = 'WRÓĆ DO GRY';
    lockIn();
  }
  function lockIn() {
    try { const r = R.domElement.requestPointerLock(); if (r && r.catch) r.catch(() => {}); } catch (e) {}
    setTimeout(() => { if (!locked) { soft = true; locked = true; $('lobby').hidden = true; $('softhint').hidden = false; } }, 300);
  }
  function startMP(map, id, pl) {
    $('panel').hidden = true; screen('main'); newRound(map, id, pl);
    started = true; $('play').textContent = 'WRÓĆ DO GRY'; lockIn();
  }

  /* ---------- Multiplayer (PeerJS, gospodarz liczy trafienia i boty) ---------- */
  let pls = [], nacc = 0;
  const me = () => ({ name: ((save.name || 'Ty').trim() || 'Ty').slice(0, 14), face: save.face || null });
  const okFace = f => typeof f === 'string' && /^data:image\/(jpeg|png);base64,/.test(f) && f.length < 60000 ? f : null;
  const vec = a => new THREE.Vector3(+a[0] || 0, +a[1] || 0, +a[2] || 0);
  function drawRoster(names) {
    const ul = $('rlist'); ul.textContent = '';
    names.forEach(n => { const li = document.createElement('li'); li.textContent = String(n); ul.appendChild(li); });
    $('rhost').hidden = !net.host;
    $('rmsg').textContent = net.host ? 'Wolne miejsca (do 5) zajmą boty. Wybierz mapę i startuj.' : 'Czekaj, aż gospodarz wystartuje.';
  }
  function roster() { const n = pls.map(p => p.name); drawRoster(n); bcast({ t: 'ros', n }); }
  function showRoom(code) { net.active = true; $('rcode').textContent = code; screen('room'); }
  function leave() {
    clearTimeout(net.to);
    try { if (net.peer) net.peer.destroy(); } catch (e) {}
    const was = net.active; net.peer = null; net.conns = []; net.hc = null; net.active = net.host = net.on = false; pls = [];
    if (was) { locked = false; soft = false; needReset = true; try { document.exitPointerLock(); } catch (e) {} $('lobby').hidden = false; $('softhint').hidden = true; }
    screen('main');
  }
  function noPeer() { if (typeof Peer === 'undefined') { alert('Nie załadowano PeerJS (brak internetu?).'); return true; } return false; }
  function mkRoom(tries) {
    if (noPeer()) return;
    const code = Array.from({ length: 5 }, () => 'ABCDEFGHJKLMNPQRSTUVWXYZ'[Math.random() * 24 | 0]).join('');
    const p = new Peer('selczarpex-' + code); net.peer = p;
    p.on('open', () => { net.host = true; net.code = code; const m = me(); pls = [{ id: 0, name: m.name, face: m.face, conn: null }]; showRoom(code); roster(); });
    p.on('error', e => {
      if (e.type === 'unavailable-id' && (tries || 0) < 4) { try { p.destroy(); } catch (x) {} mkRoom((tries || 0) + 1); }
      else { alert('Błąd sieci: ' + e.type); leave(); }
    });
    p.on('connection', c => hostConn(c));
  }
  function hostConn(c) {
    let pl = null;
    c.on('data', m => {
      if (!m || typeof m !== 'object') return;
      if (m.t === 'hello') {
        if (pl) return;
        const used = pls.map(p => p.id), id = [1, 2, 3, 4].find(i => !used.includes(i));
        if (net.on || id === undefined) { c.send({ t: 'full' }); setTimeout(() => c.close(), 400); return; }
        pl = { id, name: String(m.name || 'Gracz').slice(0, 14), face: okFace(m.face), conn: c };
        pls.push(pl); net.conns.push(c); c.send({ t: 'wel', id }); roster();
      } else if (!pl || !net.on) return;
      else if (m.t === 'st') { const b = entById(pl.id); if (b && !b.dead) { b.nx = +m.x || 0; b.nz = +m.z || 0; b.ny = +m.y || 0; b.nyaw = +m.yaw || 0; } }
      else if (m.t === 'fire') {
        const b = entById(pl.id); if (!b || b.dead || ended) return;
        const d = vec(m.d).normalize(); fire(b, vec(m.f), d, 70);
        net.conns.forEach(o => { if (o !== c) { try { o.send({ t: 'fire', o: pl.id, f: m.f, d: m.d }); } catch (e) {} } });
      }
    });
    c.on('close', () => {
      if (!pl) return;
      net.conns = net.conns.filter(o => o !== c); pls = pls.filter(p => p !== pl);
      if (net.on) { const b = entById(pl.id); if (b && !b.dead) { b.human = false; b.dead = true; b.hp = 0; b.g.visible = false; say(pl.name + ' wyszedł'); checkEnd(); } }
      else roster();
    });
  }
  function joinRoom(code) {
    code = code.trim().toUpperCase();
    if (code.length !== 5) { alert('Kod pokoju ma 5 znaków.'); return; }
    if (noPeer()) return;
    const p = new Peer(); net.peer = p; net.code = code;
    p.on('open', () => {
      const c = p.connect('selczarpex-' + code, { reliable: true });
      net.to = setTimeout(() => { alert('Nie udało się połączyć z pokojem ' + code + '.'); leave(); }, 10000);
      c.on('open', () => { clearTimeout(net.to); net.hc = c; const m = me(); c.send({ t: 'hello', name: m.name, face: m.face }); });
      c.on('data', guestMsg);
      c.on('close', () => { if (net.active) { alert('Rozłączono z pokojem.'); leave(); } });
    });
    p.on('error', e => { alert(e.type === 'peer-unavailable' ? 'Nie ma pokoju o kodzie ' + code + '.' : 'Błąd sieci: ' + e.type); leave(); });
  }
  function guestMsg(m) {
    if (!m || typeof m !== 'object') return;
    if (m.t === 'wel') { P.id = m.id; showRoom(net.code); }
    else if (m.t === 'full') { alert('Pokój jest pełny albo gra już trwa.'); leave(); }
    else if (m.t === 'ros' && Array.isArray(m.n) && net.active && !net.on) drawRoster(m.n);
    else if (m.t === 'start' && Array.isArray(m.pl)) {
      const pl = m.pl.map(p => ({ id: p.id | 0, name: String(p.name || 'Gracz').slice(0, 14), face: okFace(p.face) }));
      startMP(m.map === 'round' ? 'round' : 'fountain', m.you | 0, pl.filter(p => p.id !== (m.you | 0)));
    }
    else if (!net.on) return;
    else if (m.t === 's' && Array.isArray(m.e)) {
      (m.c || []).forEach((a, i) => { if (cars[i]) cars[i].a = +a || 0; });
      m.e.forEach(r => {
        if (r[0] === P.id) { if (r[5] < P.hp) flash(); P.hp = r[5]; hpUI(); P.kills = r[7]; $('kills').textContent = P.kills; if (r[6] && !P.dead) P.dead = true; return; }
        const b = entById(r[0]); if (!b) return;
        b.nx = r[1]; b.nz = r[2]; b.ny = r[3]; b.nyaw = r[4];
        if (b.hp !== r[5]) { b.hp = r[5]; label(b); }
        if (r[6] && !b.dead) { b.dead = true; b.g.visible = false; }
      });
    }
    else if (m.t === 'fire') { const a = entById(m.o | 0); if (a && !a.dead) fire(a, vec(m.f), vec(m.d).normalize(), a.human ? 70 : 40); }
    else if (m.t === 'hm') hit(P, !!m.h);
    else if (m.t === 'feed') feed(String(m.x).slice(0, 80));
    else if (m.t === 'end' && Array.isArray(m.res)) toLobby(m);
  }
  function netTick(dt) {
    if (!net.on || (nacc += dt) < .05) return; nacc = 0;
    const r2 = v => Math.round(v * 100) / 100;
    if (net.host) bcast({ t: 's', c: cars.map(c => Math.round(c.a * 1000) / 1000), e: [P, ...bots].map(e => [e.id, r2(e.x), r2(e.z), r2(e.y || 0), r2(e === P ? P.yaw : e.human ? e.nyaw : e.g.rotation.y - Math.PI), Math.max(0, e.hp), e.dead ? 1 : 0, e.kills]) });
    else if (net.hc) net.hc.send({ t: 'st', x: r2(P.x), z: r2(P.z), y: r2(P.y), yaw: r2(P.yaw) });
  }
  function hostStart(map) {
    if (!net.host) return;
    const m = me(); pls[0].name = m.name; pls[0].face = m.face;
    const pl = pls.map(p => ({ id: p.id, name: p.name, face: p.face }));
    pls.forEach(p => { if (p.conn) p.conn.send({ t: 'start', map, you: p.id, pl }); });
    startMP(map, 0, pls.filter(p => p.id !== 0));
  }
  $('mk').addEventListener('click', () => mkRoom(0));
  $('jn').addEventListener('click', () => joinRoom($('code').value));
  $('rs1').addEventListener('click', () => hostStart('fountain'));
  $('rs2').addEventListener('click', () => hostStart('round'));
  $('rleave').addEventListener('click', leave);
  paintFace(); applyCrown();
  requestAnimationFrame(loop);
})();
</script>
</body>
</html>
