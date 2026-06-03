cat > /home/claude/work/planet-jipi-v2.html << 'HTMLEOF'
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0">
<title>Planet Jipi ✨</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display:ital@0;1&family=DM+Sans:opsz,wght@9..40,300;9..40,400;9..40,500;9..40,600&display=swap" rel="stylesheet">
<style>
*{margin:0;padding:0;box-sizing:border-box}
:root{
  --gold:#f2c14e;--gold-lt:#faeaa0;--gold-dk:#c08010;
  --cream:#fef9ee;--ink:#1a1208;
  --ui:#08061888;--ui-b:rgba(242,193,78,.18);
  --ui-t:#ecdba0;
}
html,body{width:100%;height:100%;overflow:hidden;font-family:'DM Sans',sans-serif;background:#080616}
#c{display:block;position:fixed;inset:0}

/* ══ INTRO ══════════════════════════════ */
#intro{
  position:fixed;inset:0;z-index:200;display:flex;flex-direction:column;
  align-items:center;justify-content:center;
  background:radial-gradient(ellipse 90% 70% at 50% 56%,#1a1048 0%,#080616 100%);
}
.sf{position:absolute;inset:0;overflow:hidden;pointer-events:none}
.st{position:absolute;border-radius:50%;background:#fff;
  animation:twinkle var(--d,3s) var(--del,0s) ease-in-out infinite alternate}
@keyframes twinkle{0%{opacity:.12;transform:scale(.7)}100%{opacity:.9;transform:scale(1.3)}}
.i-planet{
  width:176px;height:176px;border-radius:50%;
  background:radial-gradient(circle at 36% 34%,#9a7cff 0%,#4030c0 45%,#180c60 100%);
  box-shadow:0 0 50px rgba(100,70,255,.3),0 0 100px rgba(60,30,160,.15),
    inset -24px -16px 0 rgba(0,0,0,.22),inset 0 0 40px rgba(255,255,255,.06);
  margin-bottom:38px;position:relative;animation:flt 4.5s ease-in-out infinite;
}
.i-planet::after{
  content:'';position:absolute;top:50%;left:-20px;right:-20px;height:20px;
  border-radius:50%;border:2.5px solid rgba(242,193,78,.45);
  transform:translateY(-50%) rotateX(72deg);
  box-shadow:0 0 16px rgba(242,193,78,.25);
}
@keyframes flt{0%,100%{transform:translateY(0)}50%{transform:translateY(-10px)}}
.i-glow{
  position:absolute;width:320px;height:320px;border-radius:50%;
  background:radial-gradient(circle,rgba(80,50,220,.18),transparent 68%);
  top:50%;left:50%;transform:translate(-50%,-54%);pointer-events:none;
}
#intro h1{
  font-family:'DM Serif Display',serif;font-size:clamp(42px,7vw,70px);
  color:var(--gold-lt);letter-spacing:-.5px;margin-bottom:7px;
  text-shadow:0 0 48px rgba(242,193,78,.35);line-height:1;
}
#intro .tag{
  font-size:11px;color:rgba(236,219,160,.45);letter-spacing:3.5px;
  text-transform:uppercase;margin-bottom:54px;font-weight:300;
}
#sBtn{
  background:transparent;border:1.5px solid rgba(242,193,78,.7);
  color:var(--gold-lt);padding:13px 52px;font-size:13px;
  font-family:'DM Sans',sans-serif;font-weight:500;letter-spacing:2px;
  text-transform:uppercase;cursor:pointer;border-radius:50px;
  transition:all .22s;position:relative;
}
#sBtn:hover{border-color:#fff;color:#fff;transform:translateY(-2px);
  box-shadow:0 8px 28px rgba(242,193,78,.15)}
#sBtn:active{transform:scale(.97)}
.i-foot{position:absolute;bottom:26px;font-size:10px;
  color:rgba(236,219,160,.2);letter-spacing:2px;text-transform:uppercase;}

/* ══ HUD ════════════════════════════════ */
#hud{position:fixed;bottom:0;left:0;right:0;z-index:50;display:none;
  padding-bottom:28px;pointer-events:none;}
#dlg{
  margin:0 auto;width:min(600px,88vw);
  background:rgba(8,6,24,.85);border:1px solid var(--ui-b);
  border-radius:18px;padding:22px 28px 18px;
  backdrop-filter:blur(18px);-webkit-backdrop-filter:blur(18px);
  display:none;pointer-events:all;cursor:pointer;
  box-shadow:0 4px 40px rgba(0,0,0,.55),inset 0 1px 0 rgba(255,255,255,.05);
}
#dlgSpk{font-size:10px;font-weight:600;letter-spacing:2.5px;
  text-transform:uppercase;color:var(--gold);margin-bottom:8px;}
#dlgTxt{font-size:15px;color:var(--cream);line-height:1.78;min-height:44px}
#dlgNxt{display:flex;align-items:center;justify-content:flex-end;gap:5px;
  font-size:10px;color:rgba(236,219,160,.3);margin-top:8px;
  letter-spacing:1px;text-transform:uppercase;animation:bp 1.4s infinite}
@keyframes bp{0%,100%{opacity:.3}55%{opacity:.85}}

/* ══ E-PROMPT ═══════════════════════════ */
#epr{
  position:fixed;top:50%;left:50%;transform:translate(-50%,88px);
  background:rgba(8,6,24,.82);border:1px solid var(--ui-b);
  border-radius:10px;padding:7px 20px;color:var(--gold);
  font-size:11px;font-weight:500;letter-spacing:1.5px;text-transform:uppercase;
  display:none;pointer-events:none;z-index:30;backdrop-filter:blur(12px);
}

/* ══ CONTROLS HINT ══════════════════════ */
#ctrls{position:fixed;bottom:18px;left:50%;transform:translateX(-50%);
  color:rgba(236,219,160,.22);font-size:10px;letter-spacing:2px;
  text-transform:uppercase;z-index:20;pointer-events:none;display:none;}

/* ══ ACHIEVEMENT TOAST ══════════════════ */
#toast{
  position:fixed;top:24px;left:50%;transform:translateX(-50%) translateY(-120%);
  background:rgba(8,6,24,.9);border:1px solid var(--ui-b);
  border-radius:16px;padding:14px 30px;z-index:300;
  backdrop-filter:blur(18px);text-align:center;min-width:290px;max-width:88vw;
  transition:transform .5s cubic-bezier(.16,1,.3,1);pointer-events:none;
  box-shadow:0 8px 44px rgba(0,0,0,.6),inset 0 1px 0 rgba(255,255,255,.05);
}
#toast.on{transform:translateX(-50%) translateY(0)}
.t-lbl{font-size:9px;letter-spacing:2.5px;text-transform:uppercase;
  color:var(--gold);margin-bottom:5px;}
.t-msg{font-size:13px;color:var(--cream);font-weight:400;line-height:1.5}

/* ══ MINI-GAME MODAL ════════════════════ */
#mgW{position:fixed;inset:0;z-index:200;display:none;
  align-items:center;justify-content:center;
  background:rgba(4,3,12,.72);backdrop-filter:blur(8px);}
#mgB{background:#0c0b1e;border:1px solid var(--ui-b);border-radius:22px;
  padding:28px;width:min(520px,94vw);max-height:88vh;overflow-y:auto;
  box-shadow:0 16px 64px rgba(0,0,0,.75),inset 0 1px 0 rgba(255,255,255,.05);}
#mgTit{font-family:'DM Serif Display',serif;font-size:20px;
  color:var(--gold-lt);text-align:center;margin-bottom:20px;}
.mgBtn{width:100%;background:#14132a;border:1px solid rgba(255,255,255,.07);
  color:rgba(236,219,160,.8);border-radius:12px;padding:12px 16px;
  text-align:left;font-size:13px;cursor:pointer;margin-bottom:8px;
  transition:all .15s;font-family:'DM Sans',sans-serif;}
.mgBtn:hover{background:#1e1c40;border-color:rgba(242,193,78,.3);color:var(--gold-lt)}
.mgX{background:transparent;border:1px solid rgba(255,255,255,.1);
  color:rgba(255,255,255,.35);padding:8px 24px;border-radius:8px;
  cursor:pointer;display:block;margin:14px auto 0;font-size:11px;
  font-family:'DM Sans',sans-serif;letter-spacing:1px;text-transform:uppercase;
  transition:all .15s;}
.mgX:hover{border-color:rgba(255,255,255,.3);color:rgba(255,255,255,.65)}
</style>
</head>
<body>
<canvas id="c"></canvas>

<div id="intro">
  <div class="sf" id="sf"></div>
  <div class="i-glow"></div>
  <div class="i-planet"></div>
  <h1>Planet Jipi</h1>
  <p class="tag">sebuah dunia kecil untukmu</p>
  <button id="sBtn" onclick="startGame()">Mulai Petualangan</button>
  <p class="i-foot">WASD / Arrow Keys &nbsp;·&nbsp; E untuk interaksi</p>
</div>

<div id="hud">
  <div id="dlg">
    <div id="dlgSpk"></div>
    <div id="dlgTxt"></div>
    <div id="dlgNxt">Lanjut ▸</div>
  </div>
</div>

<div id="epr"></div>
<div id="ctrls">WASD — Jalan &nbsp;·&nbsp; E — Interaksi</div>

<div id="toast"><div class="t-lbl">✦ Pencapaian</div><div class="t-msg" id="tMsg"></div></div>

<div id="mgW"><div id="mgB">
  <div id="mgTit"></div>
  <div id="mgCon"></div>
</div></div>

<script>
/* ════════════════════════════════════════
   INTRO STARS
════════════════════════════════════════ */
const sfEl = document.getElementById('sf')
for (let i = 0; i < 160; i++) {
  const s = document.createElement('div'); s.className = 'st'
  const sz = 0.5 + Math.random() * 2.2
  s.style.cssText = `width:${sz}px;height:${sz}px;left:${Math.random()*100}%;top:${Math.random()*100}%;--d:${2+Math.random()*4}s;--del:${Math.random()*4}s`
  sfEl.appendChild(s)
}

/* ════════════════════════════════════════
   THREE.JS
════════════════════════════════════════ */
const canvas = document.getElementById('c')
const renderer = new THREE.WebGLRenderer({ canvas, antialias: true })
renderer.setSize(innerWidth, innerHeight)
renderer.setPixelRatio(Math.min(devicePixelRatio, 2))
renderer.shadowMap.enabled = true
renderer.shadowMap.type = THREE.PCFSoftShadowMap
renderer.toneMapping = THREE.ACESFilmicToneMapping
renderer.toneMappingExposure = 1.1
renderer.outputEncoding = THREE.sRGBEncoding

const scene = new THREE.Scene()
scene.background = new THREE.Color(0x080616)
scene.fog = new THREE.FogExp2(0x100828, 0.012)

const camera = new THREE.PerspectiveCamera(44, innerWidth / innerHeight, 0.1, 280)
camera.position.set(0, 18, 18)

window.addEventListener('resize', () => {
  camera.aspect = innerWidth / innerHeight
  camera.updateProjectionMatrix()
  renderer.setSize(innerWidth, innerHeight)
})

/* ════════════════════════════════════════
   LIGHTING
════════════════════════════════════════ */
scene.add(new THREE.AmbientLight(0xc8b4ff, 0.55))

const sun = new THREE.DirectionalLight(0xfff3cc, 2.3)
sun.position.set(14, 30, 12)
sun.castShadow = true
sun.shadow.camera.left = sun.shadow.camera.bottom = -24
sun.shadow.camera.right = sun.shadow.camera.top = 24
sun.shadow.mapSize.set(2048, 2048)
sun.shadow.bias = -0.0004
sun.shadow.radius = 2.5
scene.add(sun)

const fill = new THREE.DirectionalLight(0x7050ff, 0.42)
fill.position.set(-12, 12, -8)
scene.add(fill)

const rim = new THREE.DirectionalLight(0xffcc66, 0.28)
rim.position.set(0, 4, 22)
scene.add(rim)

/* ════════════════════════════════════════
   3D STARS
════════════════════════════════════════ */
;(function() {
  const pos = []
  for (let i = 0; i < 1400; i++) {
    const r = 75 + Math.random() * 65
    const t = Math.random() * Math.PI * 2
    const p = Math.random() * Math.PI
    pos.push(r * Math.sin(p) * Math.cos(t), r * Math.cos(p), r * Math.sin(p) * Math.sin(t))
  }
  const g = new THREE.BufferGeometry()
  g.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3))
  window.starField = new THREE.Points(g, new THREE.PointsMaterial({
    color: 0xffffff, size: 0.11, sizeAttenuation: true, transparent: true, opacity: 0.82
  }))
  scene.add(window.starField)
})()

/* ════════════════════════════════════════
   AMBIENT PARTICLES
════════════════════════════════════════ */
const partPos = [], partBase = [], partData = []
for (let i = 0; i < 70; i++) {
  const a = Math.random() * Math.PI * 2
  const r = 1.5 + Math.random() * 10
  const y = 0.3 + Math.random() * 2.5
  partPos.push(Math.cos(a) * r, y, Math.sin(a) * r)
  partBase.push(Math.cos(a) * r, y, Math.sin(a) * r)
  partData.push({ spd: 0.3 + Math.random() * 0.5, amp: 0.2 + Math.random() * 0.5, ph: Math.random() * Math.PI * 2 })
}
const pGeo = new THREE.BufferGeometry()
pGeo.setAttribute('position', new THREE.Float32BufferAttribute(new Float32Array(partPos), 3))
const partMesh = new THREE.Points(pGeo, new THREE.PointsMaterial({
  color: 0xf2c14e, size: 0.055, sizeAttenuation: true, transparent: true, opacity: 0.55
}))
scene.add(partMesh)

/* ════════════════════════════════════════
   MATERIALS
════════════════════════════════════════ */
const M = (c, r = 0.85, m = 0) => new THREE.MeshStandardMaterial({ color: c, roughness: r, metalness: m })

const MAT = {
  grass: M(0x5abb4a), grassB: M(0x68cc5c), grassC: M(0x4caa40), grassD: M(0x3d9632),
  dirt: M(0x9c7040), dirtD: M(0x7a5530), dirtRim: M(0x6a4828),
  trunk: M(0x7a5030), leaf: M(0x3c9e38, 0.9), leaf2: M(0x48b044, 0.9),
  skin: M(0xf4c09a), hair: M(0x3c1e06),
  shirtJ: M(0xf29bb8), shirtA: M(0x7ab4f0), shirtN: M(0xffa060),
  hairA: M(0x2a1000),
  pants: M(0x5a7dcc), shoe: M(0x3a2a1a),
  eye: M(0x120600), nose: M(0xe8a890), white: M(0xffffff),
  chk: new THREE.MeshStandardMaterial({ color: 0xffaaaa, roughness: 0.9, transparent: true, opacity: 0.45 }),
  flower: [M(0xff8fa0), M(0xffcc55), M(0xa8e6cf), M(0xffb3de), M(0xc9b1ff), M(0xff9955)],
  flowerC: M(0xffe055), stem: M(0x5a8c28),
  path: M(0xb09060, 0.95), water: new THREE.MeshStandardMaterial({ color: 0x4488ff, roughness: 0.06, metalness: 0.35, transparent: true, opacity: 0.72 }),
  rock: M(0x888070), rockD: M(0x706860),
  mushA: M(0xee4444), mushB: M(0xfaf8f8), mushStem: M(0xf0e0c0),
  fence: M(0xd4a870, 0.85),
}

/* ════════════════════════════════════════
   WORLD
════════════════════════════════════════ */
function buildWorld() {
  // Main planet disc
  const disc = new THREE.Mesh(new THREE.CylinderGeometry(14, 14, 0.6, 52), MAT.grass)
  disc.receiveShadow = true; scene.add(disc)

  // Tile patches — varied green shades
  const tileMats = [MAT.grass, MAT.grassB, MAT.grassC, MAT.grassD]
  for (let x = -13; x <= 13; x += 1.35) {
    for (let z = -13; z <= 13; z += 1.35) {
      if (x * x + z * z > 172) continue
      if (Math.random() < 0.28) {
        const tm = tileMats[Math.floor(Math.random() * tileMats.length)]
        const tile = new THREE.Mesh(new THREE.BoxGeometry(1.25, 0.06, 1.25), tm)
        tile.position.set(x + (Math.random() - 0.5) * 0.2, 0.33, z + (Math.random() - 0.5) * 0.2)
        tile.receiveShadow = true; scene.add(tile)
      }
    }
  }

  // Planet underside
  const body = new THREE.Mesh(
    new THREE.SphereGeometry(13, 28, 16, 0, Math.PI * 2, Math.PI * 0.42, Math.PI * 0.58),
    MAT.dirt)
  body.position.y = -1; scene.add(body)

  const rim = new THREE.Mesh(new THREE.CylinderGeometry(13.95, 13, 0.3, 52), MAT.dirtD)
  rim.position.y = -0.44; scene.add(rim)

  const rimB = new THREE.Mesh(new THREE.CylinderGeometry(13, 12, 0.18, 52), MAT.dirtRim)
  rimB.position.y = -0.72; scene.add(rimB)

  // Dirt paths
  const pathDirs = [[0, 0, 6.5, 0], [Math.PI / 2, 0, 0, 6.5], [Math.PI / 4, 3.2, 3.2, 5], [-Math.PI / 4, 3.2, -3.2, 5]]
  for (const [a, ox, oz, len] of pathDirs) {
    const p = new THREE.Mesh(new THREE.BoxGeometry(0.55, 0.07, len), MAT.path)
    p.position.set(ox * 0.5, 0.31, oz * 0.5); p.rotation.y = a
    p.receiveShadow = true; scene.add(p)
  }

  // Pond
  const pond = new THREE.Mesh(new THREE.CylinderGeometry(1.9, 1.9, 0.1, 24), MAT.water)
  pond.position.set(-5, 0.32, 4); scene.add(pond)
  const pRim = new THREE.Mesh(new THREE.TorusGeometry(1.96, 0.12, 6, 28), MAT.rock)
  pRim.rotation.x = Math.PI / 2; pRim.position.set(-5, 0.36, 4); scene.add(pRim)

  // Rocks
  const rockPositions = [[7.2, 4.2], [-8.1, 1.2], [3, -9.2], [9.2, -2.8], [-4.2, 8.1], [-9.3, -5.8], [6, -7.2], [-5, -8], [8, 6.5]]
  for (const [rx, rz] of rockPositions) {
    const rs = 0.22 + Math.random() * 0.32
    const r1 = new THREE.Mesh(new THREE.DodecahedronGeometry(rs, 0), Math.random() > 0.5 ? MAT.rock : MAT.rockD)
    r1.position.set(rx, rs * 0.5 + 0.28, rz)
    r1.rotation.set(Math.random() * 2, Math.random() * 2, Math.random() * 2)
    r1.castShadow = true; scene.add(r1)
    if (Math.random() > 0.45) {
      const r2 = new THREE.Mesh(new THREE.DodecahedronGeometry(rs * 0.62, 0), MAT.rockD)
      r2.position.set(rx + 0.3, rs * 0.28 + 0.28, rz + 0.22)
      r2.rotation.set(Math.random() * 2, Math.random() * 2, Math.random() * 2)
      r2.castShadow = true; scene.add(r2)
    }
  }

  // Small fence section near pond
  for (let i = 0; i < 6; i++) {
    const post = new THREE.Mesh(new THREE.CylinderGeometry(0.04, 0.04, 0.45, 5), MAT.fence)
    post.position.set(-5 + i * 0.55, 0.5, 5.8); post.castShadow = true; scene.add(post)
  }
  const rail = new THREE.Mesh(new THREE.BoxGeometry(2.8, 0.04, 0.04), MAT.fence)
  rail.position.set(-3.75, 0.6, 5.8); scene.add(rail)
  const rail2 = rail.clone(); rail2.position.y = 0.42; scene.add(rail2)
}

function makeTree(x, z, sc = 1) {
  const g = new THREE.Group(); g.position.set(x, 0.28, z); g.scale.setScalar(sc)
  const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.1, 0.18, 0.92, 8), MAT.trunk)
  trunk.position.y = 0.46; trunk.castShadow = true; g.add(trunk)
  const lm = Math.random() > 0.5 ? MAT.leaf : MAT.leaf2
  const ab = (r, bx, by, bz) => { const m = new THREE.Mesh(new THREE.SphereGeometry(r, 10, 7), lm); m.position.set(bx, by, bz); m.castShadow = true; g.add(m) }
  ab(0.64, 0, 1.34, 0); ab(0.48, 0.3, 1.54, 0.16); ab(0.42, -0.28, 1.56, -0.1)
  ab(0.34, 0.08, 1.84, 0.07); ab(0.28, -0.14, 1.74, 0.22); ab(0.22, 0.18, 1.96, -0.05)
  scene.add(g)
}

function makeMushroom(x, z) {
  const g = new THREE.Group(); g.position.set(x, 0.28, z)
  const stem = new THREE.Mesh(new THREE.CylinderGeometry(0.075, 0.095, 0.28, 7), MAT.mushStem)
  stem.position.y = 0.14; g.add(stem)
  const cap = new THREE.Mesh(new THREE.SphereGeometry(0.22, 9, 6, 0, Math.PI * 2, 0, Math.PI * 0.6), MAT.mushA)
  cap.position.y = 0.3; g.add(cap)
  for (let i = 0; i < 4; i++) {
    const d = new THREE.Mesh(new THREE.CircleGeometry(0.028 + Math.random() * 0.038, 5), MAT.mushB)
    d.position.set((Math.random() - 0.5) * 0.18, 0.34 + Math.random() * 0.09, (Math.random() - 0.5) * 0.18)
    d.rotation.x = -Math.PI / 2 + Math.random() * 0.4; g.add(d)
  }
  scene.add(g)
}

/* ════════════════════════════════════════
   CHARACTER FACTORY
════════════════════════════════════════ */
function makeChar(shirtMat, hairMat) {
  const g = new THREE.Group()

  // HEAD
  const head = new THREE.Mesh(new THREE.SphereGeometry(0.42, 12, 10), MAT.skin)
  head.position.y = 1.22; head.castShadow = true; g.add(head)

  // Hair cap
  const hc = new THREE.Mesh(
    new THREE.SphereGeometry(0.445, 12, 10, 0, Math.PI * 2, 0, Math.PI * 0.54), hairMat)
  hc.position.y = 1.22; hc.rotation.x = -0.1; g.add(hc)

  // Side hair
  for (const sx of [-0.26, 0.26]) {
    const sh = new THREE.Mesh(new THREE.SphereGeometry(0.15, 7, 6), hairMat)
    sh.position.set(sx, 1.12, 0.3); sh.scale.set(0.7, 0.85, 0.55); g.add(sh)
  }

  // Eyes + shine
  for (const ex of [-0.14, 0.14]) {
    const eye = new THREE.Mesh(new THREE.SphereGeometry(0.06, 6, 5), MAT.eye)
    eye.position.set(ex, 1.22, 0.38); g.add(eye)
    const sh = new THREE.Mesh(new THREE.SphereGeometry(0.019, 4, 3), MAT.white)
    sh.position.set(ex + 0.03, 1.255, 0.43); g.add(sh)
  }

  // Nose
  const nose = new THREE.Mesh(new THREE.SphereGeometry(0.033, 5, 4), MAT.nose)
  nose.position.set(0, 1.12, 0.42); g.add(nose)

  // Cheeks
  for (const cx of [-0.22, 0.22]) {
    const ck = new THREE.Mesh(new THREE.SphereGeometry(0.058, 5, 4), MAT.chk)
    ck.position.set(cx, 1.11, 0.38); g.add(ck)
  }

  // Body
  const body = new THREE.Mesh(new THREE.BoxGeometry(0.45, 0.5, 0.3), shirtMat)
  body.position.y = 0.68; body.castShadow = true; g.add(body)

  // Arms
  const mkArm = side => {
    const piv = new THREE.Group(); piv.position.set(side * 0.3, 0.88, 0)
    const arm = new THREE.Mesh(new THREE.CylinderGeometry(0.072, 0.072, 0.36, 6), shirtMat)
    arm.position.y = -0.18; piv.add(arm)
    const hand = new THREE.Mesh(new THREE.SphereGeometry(0.078, 6, 5), MAT.skin)
    hand.position.y = -0.36; piv.add(hand)
    g.add(piv); return piv
  }
  const armL = mkArm(-1), armR = mkArm(1)

  // Legs
  const mkLeg = side => {
    const piv = new THREE.Group(); piv.position.set(side * 0.12, 0.42, 0)
    const leg = new THREE.Mesh(new THREE.CylinderGeometry(0.088, 0.08, 0.38, 6), MAT.pants)
    leg.position.y = -0.19; piv.add(leg)
    const shoe = new THREE.Mesh(new THREE.SphereGeometry(0.11, 6, 5), MAT.shoe)
    shoe.position.set(side * 0.025, 0.04, 0.06); shoe.scale.set(1, 0.6, 1.28); g.add(shoe)
    g.add(piv); return piv
  }
  const legL = mkLeg(-1), legR = mkLeg(1)

  scene.add(g)
  return { mesh: g, armL, armR, legL, legR, head, walkT: 0, baseY: 0.28 }
}

function animChar(rig, moving, dt) {
  if (moving) {
    rig.walkT += dt * 6.5
    const s = Math.sin(rig.walkT) * 0.36
    rig.armL.rotation.x = s; rig.armR.rotation.x = -s
    rig.legL.rotation.x = -s * 0.5; rig.legR.rotation.x = s * 0.5
    rig.mesh.position.y = rig.baseY + Math.abs(Math.sin(rig.walkT)) * 0.04
  } else {
    rig.armL.rotation.x *= 0.78; rig.armR.rotation.x *= 0.78
    rig.legL.rotation.x *= 0.78; rig.legR.rotation.x *= 0.78
    rig.mesh.position.y = rig.baseY
  }
}

/* ════════════════════════════════════════
   PORTALS
════════════════════════════════════════ */
function makePortal(x, z, col, label, game) {
  const g = new THREE.Group(); g.position.set(x, 0.5, z)

  // Base glowing platform
  const base = new THREE.Mesh(new THREE.CylinderGeometry(1.15, 1.15, 0.065, 28),
    new THREE.MeshStandardMaterial({ color: col, roughness: 0.4, metalness: 0.55, transparent: true, opacity: 0.28 }))
  base.receiveShadow = true; g.add(base)

  // Ground ring
  const gRing = new THREE.Mesh(new THREE.TorusGeometry(1.1, 0.035, 6, 28),
    new THREE.MeshStandardMaterial({ color: col, emissive: col, emissiveIntensity: 0.6, roughness: 0.2, metalness: 0.8 }))
  gRing.rotation.x = Math.PI / 2; g.add(gRing)

  // Vertical ring
  const vRing = new THREE.Mesh(new THREE.TorusGeometry(0.7, 0.055, 10, 34),
    new THREE.MeshStandardMaterial({ color: col, emissive: col, emissiveIntensity: 0.4, roughness: 0.2, metalness: 0.8 }))
  vRing.rotation.x = Math.PI / 2; vRing.castShadow = true; g.add(vRing)

  // Inner veil
  const inner = new THREE.Mesh(new THREE.CircleGeometry(0.62, 28),
    new THREE.MeshStandardMaterial({ color: col, transparent: true, opacity: 0.10, side: THREE.DoubleSide }))
  inner.rotation.x = -Math.PI / 2; inner.position.y = 0.02; g.add(inner)

  // Orbiting orbs
  const orbs = []
  for (let i = 0; i < 7; i++) {
    const orb = new THREE.Mesh(new THREE.SphereGeometry(0.036, 5, 4),
      new THREE.MeshStandardMaterial({ color: col, emissive: col, emissiveIntensity: 1.0, roughness: 0.1 }))
    g.add(orb)
    orbs.push({ mesh: orb, angle: (i / 7) * Math.PI * 2, r: 0.96, spd: 0.9 + Math.random() * 0.3 })
  }

  // Point light
  const light = new THREE.PointLight(col, 0.65, 3.8)
  light.position.y = 0.3; g.add(light)

  scene.add(g)
  return { mesh: g, vRing, gRing, inner, orbs, light, label, game }
}

/* ════════════════════════════════════════
   CATS
════════════════════════════════════════ */
function makeCat(x, z, col, name) {
  const g = new THREE.Group(); g.position.set(x, 0.28, z)
  const bm = new THREE.MeshStandardMaterial({ color: col, roughness: 0.9 })
  const em = new THREE.MeshStandardMaterial({ color: 0x120600, roughness: 0.8 })

  const body = new THREE.Mesh(new THREE.SphereGeometry(0.25, 8, 6), bm)
  body.scale.set(1, 0.72, 1); body.position.y = 0.18; body.castShadow = true; g.add(body)

  const head = new THREE.Mesh(new THREE.SphereGeometry(0.2, 8, 7), bm)
  head.position.set(0, 0.44, 0.14); g.add(head)

  for (const s of [-1, 1]) {
    const ear = new THREE.Mesh(new THREE.ConeGeometry(0.068, 0.14, 4), bm)
    ear.position.set(s * 0.11, 0.62, 0.1); ear.rotation.z = s * -0.22; g.add(ear)
  }
  for (const ex of [-0.08, 0.08]) {
    const eye = new THREE.Mesh(new THREE.SphereGeometry(0.034, 5, 4), em)
    eye.position.set(ex, 0.46, 0.32); g.add(eye)
  }
  const nz = new THREE.Mesh(new THREE.SphereGeometry(0.022, 4, 3),
    new THREE.MeshStandardMaterial({ color: 0xffaaaa, roughness: 0.9 }))
  nz.position.set(0, 0.42, 0.36); g.add(nz)

  const tail = new THREE.Mesh(new THREE.CylinderGeometry(0.036, 0.056, 0.4, 7), bm)
  tail.position.set(-0.17, 0.22, -0.22); tail.rotation.set(0.4, 0, 0.6); g.add(tail)

  scene.add(g)
  return { mesh: g, name, petted: false, petT: 0, onHead: false, wA: Math.random() * Math.PI * 2, wT: 80 + Math.random() * 120 }
}

/* ════════════════════════════════════════
   FLOWERS
════════════════════════════════════════ */
const flowers = []; let lastFX = 999, lastFZ = 999

function spawnFlower(x, z) {
  const g = new THREE.Group()
  g.position.set(x + (Math.random() - 0.5) * 0.8, 0.28, z + (Math.random() - 0.5) * 0.8)
  g.scale.setScalar(0.01)
  const stm = new THREE.Mesh(new THREE.CylinderGeometry(0.015, 0.015, 0.22, 5), MAT.stem)
  stm.position.y = 0.11; g.add(stm)
  const pm = MAT.flower[Math.floor(Math.random() * MAT.flower.length)]
  for (let i = 0; i < 5; i++) {
    const a = (i / 5) * Math.PI * 2
    const p = new THREE.Mesh(new THREE.SphereGeometry(0.062, 5, 4), pm)
    p.position.set(Math.cos(a) * 0.09, 0.26, Math.sin(a) * 0.09); g.add(p)
  }
  const ctr = new THREE.Mesh(new THREE.SphereGeometry(0.055, 6, 5), MAT.flowerC)
  ctr.position.y = 0.27; g.add(ctr)
  scene.add(g)
  flowers.push({ mesh: g, growing: true, ts: 1 + Math.random() * 0.4 })
}

function tryFlower(x, z) {
  if (Math.sqrt((x - lastFX) ** 2 + (z - lastFZ) ** 2) > 1 && flowers.length < 130) {
    if (Math.random() < 0.55) spawnFlower(x, z)
    lastFX = x; lastFZ = z
  }
}

/* ════════════════════════════════════════
   DIALOG SYSTEM
════════════════════════════════════════ */
let dlgLines = [], dlgIdx = 0, dlgCB = null, dlgActive = false
let typeTimer = null, typeFull = '', typeDone = false

function showDlg(spk, lines, cb) {
  dlgLines = lines; dlgIdx = 0; dlgCB = cb || null; dlgActive = true
  document.getElementById('hud').style.display = 'block'
  document.getElementById('dlg').style.display = 'block'
  document.getElementById('dlgSpk').textContent = spk
  typeText(lines[0])
}

function typeText(txt) {
  typeFull = txt; typeDone = false
  document.getElementById('dlgTxt').textContent = ''
  if (typeTimer) clearInterval(typeTimer)
  let i = 0
  typeTimer = setInterval(() => {
    document.getElementById('dlgTxt').textContent += txt[i]; i++
    if (i >= txt.length) { clearInterval(typeTimer); typeDone = true }
  }, 22)
}

function advDlg() {
  if (!typeDone) { clearInterval(typeTimer); typeDone = true; document.getElementById('dlgTxt').textContent = typeFull; return }
  dlgIdx++
  if (dlgIdx < dlgLines.length) typeText(dlgLines[dlgIdx])
  else {
    dlgActive = false
    document.getElementById('dlg').style.display = 'none'
    if (dlgCB) dlgCB()
  }
}

document.getElementById('dlg').addEventListener('click', advDlg)
document.addEventListener('keydown', e => {
  if (dlgActive && (e.code === 'Space' || e.code === 'Enter' || e.code === 'KeyE')) advDlg()
})

/* ════════════════════════════════════════
   ACHIEVEMENT
════════════════════════════════════════ */
function showAch(msg) {
  document.getElementById('tMsg').textContent = msg
  const t = document.getElementById('toast'); t.classList.add('on')
  setTimeout(() => t.classList.remove('on'), 4200)
}

/* ════════════════════════════════════════
   MINI-GAMES
════════════════════════════════════════ */
let mgOpen = false

function openMG(game, label) {
  mgOpen = true
  document.getElementById('mgW').style.display = 'flex'
  document.getElementById('mgTit').textContent = label
  const el = document.getElementById('mgCon')
  if (game === 'showman') buildShowman(el)
  else if (game === 'news') buildNews(el)
  else if (game === 'fruit') buildFruit(el)
}
function closeMG(won, ach) {
  document.getElementById('mgW').style.display = 'none'
  mgOpen = false
  if (won && ach) setTimeout(() => showAch(ach), 400)
}

/* Simon Says */
function buildShowman(el) {
  const cols = [0xff6b9d, 0xffd93d, 0x5bc8ff, 0x7ddf60]
  const lbls = ['♦ Pink', '♣ Kuning', '♠ Biru', '♥ Hijau']
  const hex = h => '#' + h.toString(16).padStart(6, '0')
  let seq = [], inp = [], lvl = 1, ph = 'watch'
  el.innerHTML = `
    <div style="color:#999;font-size:13px;text-align:center;margin-bottom:14px">
      Ikuti urutan cahaya! &nbsp;Level <span id="sl" style="color:#f2c14e;font-weight:600">1</span></div>
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-bottom:14px">
      ${cols.map((c, i) => `<button id="sb${i}" onclick="sgp(${i})"
        style="height:80px;border-radius:14px;border:1.5px solid ${hex(c)};
        background:${hex(c)}1a;color:${hex(c)};font-size:14px;font-weight:600;
        cursor:pointer;transition:all .14s;font-family:'DM Sans',sans-serif">${lbls[i]}</button>`).join('')}
    </div>
    <div id="smsg" style="color:#f2c14e;text-align:center;font-size:13px;min-height:20px"></div>
    <button class="mgX" onclick="closeMG(false)">Tutup</button>`

  window.sgp = idx => {
    if (ph !== 'input') return; flash(idx); inp.push(idx)
    if (inp[inp.length - 1] !== seq[inp.length - 1]) {
      document.getElementById('smsg').textContent = 'Salah~ Coba lagi!'
      setTimeout(startLvl, 1200); return
    }
    if (inp.length === seq.length) {
      lvl++
      if (lvl > 5) {
        document.getElementById('smsg').textContent = 'Perfect! Kamu keren banget! ✨'
        setTimeout(() => closeMG(true, 'Bintang Showman — semua urutan hafal!'), 1500); return
      }
      document.getElementById('smsg').textContent = `Benar! Level ${lvl} ~`
      setTimeout(startLvl, 1000)
    }
  }
  function flash(idx) {
    const b = document.getElementById(`sb${idx}`), c = hex(cols[idx])
    b.style.background = c; b.style.boxShadow = `0 0 22px ${c}88`
    setTimeout(() => { b.style.background = c + '1a'; b.style.boxShadow = 'none' }, 300)
  }
  function startLvl() {
    inp = []; ph = 'watch'; document.getElementById('sl').textContent = lvl
    document.getElementById('smsg').textContent = 'Perhatikan...'
    seq.push(Math.floor(Math.random() * 4)); let i = 0
    const iv = setInterval(() => {
      flash(seq[i]); i++
      if (i >= seq.length) { clearInterval(iv); setTimeout(() => { ph = 'input'; document.getElementById('smsg').textContent = 'Giliranmu!' }, 700) }
    }, 820)
  }
  setTimeout(startLvl, 400)
}

/* Balaka Raksa Quiz */
function buildNews(el) {
  const qs = [
    { q: 'Apa nama board game edukatif karya tim UNESA ini?', o: ['Balaka Raksa', 'Kota Pintar', 'Edu Kingdom', 'Jaga Anak'], a: 0 },
    { q: 'Dibuat oleh mahasiswa dari fakultas apa di UNESA?', o: ['FIP', 'FT', 'FISIP', 'FBS'], a: 3 },
    { q: 'PIMNAS ke-38 diadakan di universitas mana?', o: ['UI', 'ITB', 'Unhas Makassar', 'UGM'], a: 2 },
    { q: 'Siapa ketua tim Balaka Raksa?', o: ['Roudlotuz Zahro', 'Putri Wulan Septiani', 'Syafa Nameyra', 'Faqih Fahmi'], a: 1 },
    { q: 'Balaka Raksa berfokus melindungi hak siapa?', o: ['Hewan liar', 'Anak jalanan', 'Nelayan', 'Petani'], a: 1 },
  ]
  let cur = 0, score = 0
  function render() {
    if (cur >= qs.length) {
      el.innerHTML = `<div style="text-align:center;padding:8px">
        <div style="font-size:32px;margin-bottom:10px;color:#f2c14e">✦</div>
        <div style="font-size:16px;font-weight:500;color:#f2c14e;margin-bottom:6px">Skor: ${score} / ${qs.length}</div>
        <div style="font-size:13px;color:#aaa;margin-bottom:18px">${score >= 4 ? 'Kamu tau banget tentang ini! Bangga~ 💛' : 'Bagus sudah mencoba!'}</div>
        <div style="background:#0a0920;border-radius:14px;padding:16px;text-align:left;font-size:12.5px;color:#ccc;line-height:2;margin-bottom:18px">
          <strong style="color:#f2c14e">✦ BALAKA RAKSA</strong><br>
          Inovasi mahasiswa FBS UNESA, lolos PKM-RSH 2025.<br>
          Tim: Putri Wulan Septiani, Syafa Nameyra,<br>
          <strong style="color:#f9e4a0">✨ Roudlotuz Zahro Nur Wadziva ✨</strong>, dan Faqih Fahmi.<br>
          Board game edukatif untuk melindungi hak anak jalanan.<br><br>
          <strong style="color:#f2c14e">Medali Perunggu</strong> di PIMNAS 38, Universitas Hasanuddin Makassar.
        </div>
        <button onclick="closeMG(true,'Medali Perunggu PIMNAS 38 — Balaka Raksa! Bangga banget 💛')"
          style="background:linear-gradient(135deg,#f2c14e,#d89a10);color:#1a0e00;border:none;
          border-radius:12px;padding:13px 32px;font-size:14px;font-weight:600;cursor:pointer;
          font-family:'DM Sans',sans-serif;letter-spacing:.5px">✨ Terima Medali</button></div>`; return
    }
    const q = qs[cur]
    el.innerHTML = `<div style="color:#555;font-size:10px;letter-spacing:1.5px;text-transform:uppercase;margin-bottom:8px">
        Soal ${cur + 1} / ${qs.length}</div>
      <div style="color:#ecdba0;font-size:14px;margin-bottom:14px;line-height:1.65">${q.q}</div>
      <div>${q.o.map((o, i) => `<button class="mgBtn" onclick="npa(${i})">${o}</button>`).join('')}</div>
      <button class="mgX" onclick="closeMG(false)">Tutup</button>`
    window.npa = i => {
      const bs = el.querySelectorAll('.mgBtn')
      bs[i].style.background = i === q.a ? '#0e3020' : '#2e0e0e'
      bs[i].style.borderColor = i === q.a ? '#3acc7a' : '#cc3a3a'
      if (i !== q.a) { bs[q.a].style.background = '#0e3020'; bs[q.a].style.borderColor = '#3acc7a' }
      else score++
      setTimeout(() => { cur++; render() }, 850)
    }
  }
  render()
}

/* Fruit Catch */
function buildFruit(el) {
  el.innerHTML = `<canvas id="fc" width="460" height="282"
    style="border-radius:14px;background:#091409;display:block;margin:0 auto;
    box-shadow:0 0 0 1px rgba(255,255,255,.06)"></canvas>
    <div style="text-align:center;margin:10px 0 4px;color:#555;font-size:10px;letter-spacing:1.5px;text-transform:uppercase">
      ← → Gerak &nbsp;·&nbsp; Tangkap buah, hindari 💣</div>
    <button class="mgX" onclick="closeMG(false)">Tutup</button>`
  const fc = document.getElementById('fc'), fx = fc.getContext('2d')
  const FW = 460, FH = 282
  let bx = FW / 2, sc = 0, lives = 3, over = false, won = false, ft = 0, items = []
  const fkeys = {}, emj = ['🍓', '🍊', '🍋', '🍇', '🍑', '🫐']
  const fkd = e => fkeys[e.key] = true, fku = e => fkeys[e.key] = false
  document.addEventListener('keydown', fkd); document.addEventListener('keyup', fku)

  function fl() {
    if (!mgOpen) { document.removeEventListener('keydown', fkd); document.removeEventListener('keyup', fku); return }
    fx.clearRect(0, 0, FW, FH)
    // Background
    fx.fillStyle = '#091409'; fx.fillRect(0, 0, FW, FH)
    // Grid lines
    fx.strokeStyle = 'rgba(255,255,255,.025)'; fx.lineWidth = 1
    for (let gx = 0; gx < FW; gx += 26) { fx.beginPath(); fx.moveTo(gx, 0); fx.lineTo(gx, FH); fx.stroke() }
    for (let gy = 0; gy < FH; gy += 26) { fx.beginPath(); fx.moveTo(0, gy); fx.lineTo(FW, gy); fx.stroke() }

    if (!over) {
      if ((fkeys['ArrowLeft'] || fkeys['a'] || fkeys['A']) && bx > 34) bx -= 5
      if ((fkeys['ArrowRight'] || fkeys['d'] || fkeys['D']) && bx < FW - 34) bx += 5
      ft++
      if (ft % Math.max(28 - Math.floor(sc / 2), 12) === 0)
        items.push({ x: 22 + Math.random() * (FW - 44), y: -18, vy: 1.8 + Math.random() * 2 + sc * 0.018, bomb: Math.random() < 0.22, e: Math.random() < 0.22 ? '💣' : emj[Math.floor(Math.random() * 6)] })
      for (let i = items.length - 1; i >= 0; i--) {
        const it = items[i]; it.y += it.vy
        if (Math.abs(it.x - bx) < 34 && Math.abs(it.y - (FH - 32)) < 22) {
          if (it.bomb) { lives--; if (!lives) { over = true; won = false } }
          else { sc++; if (sc >= 20) { over = true; won = true } }
          items.splice(i, 1)
        } else if (it.y > FH + 20) { if (!it.bomb) { lives--; if (!lives) { over = true; won = false } } items.splice(i, 1) }
      }
    }

    fx.font = '22px serif'; items.forEach(it => fx.fillText(it.e, it.x - 11, it.y + 9))

    // Basket
    const grad = fx.createLinearGradient(bx - 32, FH - 42, bx + 32, FH - 22)
    grad.addColorStop(0, '#a07040'); grad.addColorStop(1, '#6a4020')
    fx.fillStyle = grad; fx.beginPath(); fx.roundRect(bx - 32, FH - 42, 64, 22, 7); fx.fill()
    fx.fillStyle = 'rgba(255,200,100,.2)'; fx.fillRect(bx - 28, FH - 42, 56, 5)

    // HUD top bar
    fx.fillStyle = 'rgba(0,0,0,.55)'; fx.fillRect(0, 0, FW, 30)
    fx.fillStyle = '#f2c14e'; fx.font = 'bold 13px "DM Sans",sans-serif'
    fx.fillText(`🍓 ${sc} / 20`, 12, 20)
    fx.fillStyle = '#ff8888'; fx.fillText('♥'.repeat(Math.max(0, lives)), FW - 72, 20)

    if (over) {
      fx.fillStyle = 'rgba(0,0,0,.76)'; fx.fillRect(0, 0, FW, FH)
      fx.fillStyle = won ? '#f2c14e' : '#ff7070'; fx.font = 'bold 21px "DM Serif Display",serif'
      fx.textAlign = 'center'
      fx.fillText(won ? 'Yeay! Kamu menang!' : 'Coba lagi ya~', FW / 2, FH / 2 - 8)
      fx.fillStyle = 'rgba(255,255,255,.55)'; fx.font = '13px "DM Sans",sans-serif'
      fx.fillText(`Skor: ${sc}`, FW / 2, FH / 2 + 16); fx.textAlign = 'left'
      if (won) setTimeout(() => closeMG(true, 'Fruit Master — tangkapan top banget!'), 900)
      return
    }
    requestAnimationFrame(fl)
  }
  fl()
}

/* ════════════════════════════════════════
   GAME STATE
════════════════════════════════════════ */
let running = false, phase = 'idle'
let jipi, aping, cats = [], portals = [], ambNPCs = []
let apingVisible = false, apingMet = false, apingTimer = 0
let playerMoving = false

const KEYS = {}
document.addEventListener('keydown', e => {
  KEYS[e.code] = true
  if (!dlgActive && !mgOpen && e.code === 'KeyE') tryInteract()
})
document.addEventListener('keyup', e => KEYS[e.code] = false)
canvas.addEventListener('click', () => { if (!dlgActive && !mgOpen) tryInteract() })

/* ════════════════════════════════════════
   MOVEMENT  (isometric camera-relative)
════════════════════════════════════════ */
const FWD = new THREE.Vector3(-1, 0, -1).normalize()
const RGT = new THREE.Vector3(1, 0, -1).normalize()

function updatePlayer(dt) {
  if (dlgActive || mgOpen) return
  let dx = 0, dz = 0
  if (KEYS['KeyW'] || KEYS['ArrowUp'])    { dx += FWD.x; dz += FWD.z }
  if (KEYS['KeyS'] || KEYS['ArrowDown'])  { dx -= FWD.x; dz -= FWD.z }
  if (KEYS['KeyA'] || KEYS['ArrowLeft'])  { dx -= RGT.x; dz -= RGT.z }
  if (KEYS['KeyD'] || KEYS['ArrowRight']) { dx += RGT.x; dz += RGT.z }
  if (dx || dz) {
    const len = Math.sqrt(dx * dx + dz * dz), spd = 3.4 * dt
    jipi.mesh.position.x += (dx / len) * spd
    jipi.mesh.position.z += (dz / len) * spd
    jipi.mesh.rotation.y = Math.atan2(dx / len, dz / len)
    playerMoving = true
    tryFlower(jipi.mesh.position.x, jipi.mesh.position.z)
    const r = Math.sqrt(jipi.mesh.position.x ** 2 + jipi.mesh.position.z ** 2)
    if (r > 12.4) {
      const a = Math.atan2(jipi.mesh.position.z, jipi.mesh.position.x)
      jipi.mesh.position.x = Math.cos(a) * 12.4
      jipi.mesh.position.z = Math.sin(a) * 12.4
    }
  } else playerMoving = false
}

/* ════════════════════════════════════════
   INTERACT
════════════════════════════════════════ */
function tryInteract() {
  if (dlgActive || mgOpen || !running) return
  const px = jipi.mesh.position.x, pz = jipi.mesh.position.z
  for (const c of cats) {
    if (c.onHead) continue
    if (Math.sqrt((c.mesh.position.x - px) ** 2 + (c.mesh.position.z - pz) ** 2) < 1.8) { petCat(c); return }
  }
  for (const p of portals) {
    if (Math.sqrt((p.mesh.position.x - px) ** 2 + (p.mesh.position.z - pz) ** 2) < 2.2) { openMG(p.game, p.label); return }
  }
  if (apingVisible && !apingMet) {
    if (Math.sqrt((aping.mesh.position.x - px) ** 2 + (aping.mesh.position.z - pz) ** 2) < 2.8) { meetAping(); return }
  }
  for (const n of ambNPCs) {
    if (Math.sqrt((n.rig.mesh.position.x - px) ** 2 + (n.rig.mesh.position.z - pz) ** 2) < 2.2) {
      if (!dlgActive) showDlg(n.name, n.lines); return
    }
  }
}

/* ════════════════════════════════════════
   CATS
════════════════════════════════════════ */
function petCat(cat) {
  if (!cat.petted) {
    cat.petted = true; cat.petT = 160
    showDlg(cat.name, [`Ngeong~ 🐱`, `(${cat.name} mulai purring senang dipet~)`, `Purrr ♪`])
  } else if (!jipi.catOnHead) {
    jipi.catOnHead = true; cat.onHead = true
    cat.mesh.position.set(0, 0.18, 0); jipi.head.add(cat.mesh)
    showDlg(cat.name, [`(${cat.name} loncat ke atas kepalamu!)`, `Purrr~ 😺`])
  }
}

/* ════════════════════════════════════════
   STORY FLOW
════════════════════════════════════════ */
function meetAping() {
  apingMet = true
  showDlg('Aping', [
    '...', 'Jipi.', 'Akhirnya kita ketemu juga di sini.',
    'Tau gak... aku yang bikin tempat ini.', 'Khusus buat kamu.',
    'Bingung kan, kenapa aku tau namamu?',
    '...karena aku adalah orang yang paling tau kamu.',
    'Selamat ulang tahun, Jipi. 🎂', 'Aku sayang banget sama kamu.',
    'Ikut aku ke satu tempat dulu ya~',
  ], cakeScene)
}

function cakeScene() {
  showDlg('Narrator', [
    '(Sebuah ruangan muncul...)', '(Dinding biru dengan corak batik yang simpel.)',
    '(Di ujung ruangan ada papan tulis.)', '(Di tengah ada meja putih—)',
    '(di atasnya ada kue lapis Tugu Surabaya, chocolate flake di atasnya...)',
    '(Aping mengambil sebuah strawberry dari sakunya)',
    '(ia meletakkannya perlahan di atas kue)', '(ia tersenyum padamu)',
    'Aping: Ini buat kamu, Jipi. 🍓',
    'Aping: Kamu tau gak, aku banyak belajar dari kamu.',
    'Aping: Setiap hari bareng kamu itu worth it banget.',
    'Aping: Makasih ya udah mau jadi pacarku. 💛',
  ], songScene)
}

function songScene() {
  showDlg('Semua', [
    '(Sebuah ruangan lain muncul—)',
    '(Ada alat musik drum band, seperti yang dipake pawai.)',
    '(Meja bundar besar, semua orang duduk mengelilinginya.)',
    '(Aping dan dua orang lain berdiri di depan keyboard di atas meja...)',
    '🎵 Happy birthday to you~ 🎵', '🎵 Happy birthday to you~ 🎵',
    '🎵 Happy birthday dear Jipi... 🎵', '🎵 Happy birthday to you! 🎵',
    '— 🎉🎉🎉 —',
    'Aping: Semoga kamu selalu sehat, selalu bahagia,',
    'Aping: selalu tau betapa berartinya kamu buat aku.',
    'Aping: I love you, Jipi. Selamat ulang tahun. 🌟',
    '~ Selesai ~', '(terima kasih sudah main sampai selesai 💛)',
  ], () => showAch('Happy Birthday Jipi! Dari Aping, dengan sepenuh hati 🌟'))
}

/* ════════════════════════════════════════
   E PROMPT
════════════════════════════════════════ */
function updateEPrompt() {
  if (!running || dlgActive || mgOpen) { document.getElementById('epr').style.display = 'none'; return }
  const px = jipi.mesh.position.x, pz = jipi.mesh.position.z
  let h = null
  for (const c of cats) {
    if (!c.onHead && Math.sqrt((c.mesh.position.x - px) ** 2 + (c.mesh.position.z - pz) ** 2) < 1.8) { h = `E — Sapa ${c.name}`; break }
  }
  if (!h) for (const p of portals) {
    if (Math.sqrt((p.mesh.position.x - px) ** 2 + (p.mesh.position.z - pz) ** 2) < 2.2) { h = `E — ${p.label}`; break }
  }
  if (!h && apingVisible && !apingMet && Math.sqrt((aping.mesh.position.x - px) ** 2 + (aping.mesh.position.z - pz) ** 2) < 2.8) h = 'E — Sapa orang ini'
  if (!h) for (const n of ambNPCs) {
    if (Math.sqrt((n.rig.mesh.position.x - px) ** 2 + (n.rig.mesh.position.z - pz) ** 2) < 2.2) { h = `E — ${n.name}`; break }
  }
  const el = document.getElementById('epr')
  if (h) { el.textContent = h; el.style.display = 'block' } else el.style.display = 'none'
}

/* ════════════════════════════════════════
   CAMERA FOLLOW (smooth isometric)
════════════════════════════════════════ */
const camT = new THREE.Vector3(0, 18, 18)
const lookT = new THREE.Vector3()
function updateCamera() {
  const tp = jipi.mesh.position
  camT.x += (tp.x - camT.x) * 0.07
  camT.z += (tp.z + 18 - camT.z) * 0.07
  camera.position.set(camT.x, 18, camT.z)
  lookT.set(tp.x, 0.4, tp.z)
  camera.lookAt(lookT)
}

/* ════════════════════════════════════════
   MAIN LOOP
════════════════════════════════════════ */
let lastT = 0
function loop(t) {
  const dt = Math.min((t - lastT) / 1000, 0.05); lastT = t
  if (!running) { renderer.render(scene, camera); requestAnimationFrame(loop); return }

  updatePlayer(dt)
  animChar(jipi, playerMoving, dt)
  updateCamera()
  updateEPrompt()

  // Aping appear
  if (phase === 'explore' && !apingVisible) {
    apingTimer += dt
    if (apingTimer > 14) {
      apingVisible = true; aping.mesh.visible = true
      showDlg('???', ['(seseorang muncul dari kejauhan...)', '(ia melambai padamu...)'])
    }
  }

  // Aping face player
  if (apingVisible && !apingMet) {
    const dx = jipi.mesh.position.x - aping.mesh.position.x
    const dz = jipi.mesh.position.z - aping.mesh.position.z
    aping.mesh.rotation.y = Math.atan2(dx, dz)
    animChar(aping, false, dt)
  }

  // Cats wander
  for (const c of cats) {
    if (c.onHead) continue
    c.wT -= dt * 60
    if (c.wT < 0) { c.wA += (Math.random() - 0.5) * Math.PI; c.wT = 70 + Math.random() * 130 }
    if (Math.random() < 0.007 && !dlgActive) {
      c.mesh.position.x += Math.cos(c.wA) * 0.015
      c.mesh.position.z += Math.sin(c.wA) * 0.015
      const cr = Math.sqrt(c.mesh.position.x ** 2 + c.mesh.position.z ** 2)
      if (cr > 9) { c.wA += Math.PI; c.mesh.position.x *= 0.97; c.mesh.position.z *= 0.97 }
    }
    if (c.petted) { c.petT--; if (c.petT <= 0) c.petted = false }
  }

  // Portal animations
  for (const p of portals) {
    const ti = t * 0.001
    p.vRing.rotation.z = ti * 0.7
    p.gRing.rotation.z = -ti * 0.4
    p.orbs.forEach(o => {
      o.angle += o.spd * dt
      o.mesh.position.set(
        Math.cos(o.angle) * o.r,
        0.26 + Math.sin(o.angle * 1.6) * 0.16,
        Math.sin(o.angle) * o.r
      )
    })
    p.light.intensity = 0.4 + Math.sin(t * 0.003) * 0.22
    p.inner.material.opacity = 0.07 + Math.sin(t * 0.002 + 1) * 0.05
  }

  // Flowers grow + sway
  for (const f of flowers) {
    if (f.growing) {
      const ns = f.mesh.scale.x + 0.04
      f.mesh.scale.setScalar(Math.min(ns, f.ts))
      if (f.mesh.scale.x >= f.ts) f.growing = false
    }
    f.mesh.rotation.y += Math.sin(t * 0.001 + f.mesh.position.x) * 0.002
  }

  // Ambient particles float
  const pa = pGeo.attributes.position.array
  for (let i = 0; i < partData.length; i++) {
    const d = partData[i]
    pa[i * 3 + 1] = partBase[i * 3 + 1] + Math.sin(t * 0.001 * d.spd + d.ph) * d.amp
  }
  pGeo.attributes.position.needsUpdate = true

  starField.rotation.y = t * 0.000022
  renderer.render(scene, camera)
  requestAnimationFrame(loop)
}

/* ════════════════════════════════════════
   START
════════════════════════════════════════ */
function startGame() {
  document.getElementById('intro').style.display = 'none'
  document.getElementById('ctrls').style.display = 'block'

  buildWorld()

  // Trees around the planet edge
  const treeData = [
    [9, -7, 1], [-8, 9, 0.9], [10.5, 4.5, 0.85], [-9.5, -5, 1],
    [5, 11, 0.9], [-6, -10, 1], [11, -1, 0.85], [-11, 2, 0.9],
    [7, -11, 1], [-7, 8, 0.85], [3, -12, 0.9], [-4, 12, 0.85],
    [8, 8, 0.8], [-8, -8, 0.9], [-2, -11, 0.88], [12, -5, 0.82]
  ]
  treeData.forEach(([x, z, s]) => makeTree(x, z, s))

  // Mushrooms scattered
  const mushroomData = [[4.5, 2], [-3.5, -5], [7, -2], [-6, 5], [2, 8], [-8, 3], [5, -9], [-2, 6], [3, -4]]
  mushroomData.forEach(([x, z]) => makeMushroom(x, z))

  // Player character — Jipi
  jipi = makeChar(MAT.shirtJ, MAT.hair)
  jipi.mesh.position.set(0, 0.28, 0); jipi.baseY = 0.28

  // Aping (hidden)
  aping = makeChar(MAT.shirtA, MAT.hairA)
  aping.mesh.position.set(-3.5, 0.28, -2.5); aping.baseY = 0.28
  aping.mesh.visible = false

  // Ambient NPC
  const npc1 = makeChar(MAT.shirtN, new THREE.MeshStandardMaterial({ color: 0x5a3010, roughness: 0.9 }))
  npc1.mesh.position.set(4, 0.28, -1)
  ambNPCs.push({
    rig: npc1, name: 'Warga Bintang', lines: [
      'Selamat datang di planet kecil ini~ ✨',
      'Tempat ini biasanya sepi... senang ada yang datang!',
      'Kalau mau main, coba dekati portal-portal berkilau itu.'
    ]
  })

  // Cats
  cats = [
    makeCat(2.8, -2.2, 0xf5d08a, 'Mochi'),
    makeCat(-3, 1.6, 0xe8e8e8, 'Kumo'),
    makeCat(1.2, 3.2, 0xcc6633, 'Tora'),
  ]

  // Portals
  portals = [
    makePortal(5.5, 3, 0xff6b9d, 'The Greatest Showman', 'showman'),
    makePortal(-5.5, -3, 0x6aecb0, 'Balaka Raksa', 'news'),
    makePortal(0.5, -5.5, 0xf2c14e, 'Fruit Catch', 'fruit'),
  ]

  running = true; phase = 'dialog'
  requestAnimationFrame(loop)

  setTimeout(() => {
    showDlg('???', [
      '...', 'Oh! Kamu sudah sampai!',
      'Selamat datang di planet kecil ini, Jipi.',
      'Iya, aku tau namamu.',
      '...Kamu mau tanya siapa aku?',
      'Hmm. Nanti kamu bakal tau sendiri ♪',
      'Jalan-jalan dulu aja. Ada kucing-kucing di sini yang suka ditemani.',
      'Kalau ketemu portal berkilau, bisa dicoba buat main.',
      'Atau tidak perlu—cukup jalan aja.',
      'Oh ya—perhatikan tanah di sekelilingmu saat kamu berjalan. ✨',
      'Selamat menjelajah, Jipi.',
    ], () => { phase = 'explore' })
  }, 600)
}
</script>
</body>
</html>
HTMLEOF
echo "Lines: $(wc -l < /home/claude/work/planet-jipi-v2.html)"
echo "Size: $(wc -c < /home/claude/work/planet-jipi-v2.html) bytes"
