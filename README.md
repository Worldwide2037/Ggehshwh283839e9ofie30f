<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>WORLD WAR 2037 | NEXAI</title>
<link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;600;700&display=swap" rel="stylesheet">
<style>
  *{margin:0;padding:0;box-sizing:border-box;font-family:'Vazirmatn',sans-serif;-webkit-tap-highlight-color:transparent}
  html,body{width:100%;height:100%;overflow:hidden;background:#0a1326;color:#fff}
  canvas{display:block;position:fixed;inset:0;touch-action:none}
  #crosshair{position:fixed;top:50%;left:50%;transform:translate(-50%,-50%);width:32px;height:32px;pointer-events:none;z-index:5}
  #crosshair .ring{position:absolute;inset:0;border:2px solid rgba(255,255,255,.75);border-radius:50%}
  #crosshair .dot{position:absolute;top:50%;left:50%;width:4px;height:4px;background:#ff3b3b;border-radius:50%;transform:translate(-50%,-50%)}
  #crosshair.fire{transform:translate(-50%,-50%) scale(1.35)}
  #topPanel{position:fixed;top:0;left:0;right:0;z-index:10;padding:10px 14px;padding-top:calc(10px + env(safe-area-inset-top));background:rgba(10,18,30,.85);backdrop-filter:blur(10px);border-bottom:1px solid rgba(74,158,255,.25);display:flex;justify-content:space-between;align-items:center;font-size:13px}
  #gunStatus{color:#7cc4ff;font-weight:600}
  #bottomPanel{position:fixed;left:0;right:0;bottom:0;z-index:10;padding:14px;padding-bottom:calc(14px + env(safe-area-inset-bottom));background:rgba(10,18,30,.9);border-top:1px solid rgba(74,158,255,.25);display:flex;gap:10px;align-items:center}
  #pickBtn{flex:1;padding:12px 18px;border-radius:12px;border:none;background:linear-gradient(135deg,#2563eb,#1e40af);color:#fff;font-family:inherit;font-size:14px;font-weight:700;cursor:pointer}
  #fireBtn{padding:14px 26px;border-radius:12px;border:none;background:linear-gradient(135deg,#ef4444,#dc2626);color:#fff;font-family:inherit;font-size:14px;font-weight:700;cursor:pointer}
  #fireBtn:active{transform:scale(.95)}
  #status{text-align:center;font-size:12px;color:#8fa3c4;margin-top:8px}
  #rotControls{position:fixed;left:14px;bottom:90px;z-index:11;display:flex;flex-direction:column;gap:6px;background:rgba(10,18,30,.8);padding:10px;border-radius:12px;border:1px solid rgba(74,158,255,.25);font-size:11px}
  #rotControls label{color:#8fa3c4;display:flex;justify-content:space-between;gap:8px}
  #rotControls input{width:100px}
  input[type=file]{display:none}
</style>
</head>
<body>
<canvas id="c"></canvas>
<div id="crosshair"><div class="ring"></div><div class="dot"></div></div>
<div id="topPanel">
  <div id="gunStatus">تفنگ: لود نشده</div>
  <div id="score">امتیاز: 0</div>
</div>
<div id="rotControls">
  <label>چرخش Y <input type="range" id="rotY" min="-180" max="180" value="180"></label>
  <label>چرخش X <input type="range" id="rotX" min="-180" max="180" value="0"></label>
  <label>چرخش Z <input type="range" id="rotZ" min="-180" max="180" value="0"></label>
  <label>موقعیت X <input type="range" id="posX" min="-2" max="2" step="0.05" value="0.35"></label>
  <label>موقعیت Y <input type="range" id="posY" min="-2" max="2" step="0.05" value="-0.35"></label>
  <label>موقعیت Z <input type="range" id="posZ" min="-2" max="0" step="0.05" value="-0.7"></label>
</div>
<div id="bottomPanel">
  <button id="pickBtn">📁 انتخاب فایل تفنگ (.glb)</button>
  <button id="fireBtn">شلیک</button>
</div>
<div id="status">ابتدا یک فایل تفنگ انتخاب کن</div>
<input type="file" id="file" accept=".glb,.gltf">

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/loaders/GLTFLoader.js"></script>
<script>
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x87b8e8);
scene.fog = new THREE.Fog(0xa9cdf0, 30, 120);
const camera = new THREE.PerspectiveCamera(72, innerWidth/innerHeight, 0.1, 300);
camera.position.set(0, 1.7, 0);
camera.rotation.order = 'YXZ';
const renderer = new THREE.WebGLRenderer({ canvas: document.getElementById('c'), antialias: true });
renderer.setSize(innerWidth, innerHeight);
renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
renderer.shadowMap.enabled = true;
addEventListener('resize', () => { camera.aspect = innerWidth/innerHeight; camera.updateProjectionMatrix(); renderer.setSize(innerWidth, innerHeight); });

scene.add(new THREE.AmbientLight(0xffffff, 0.6));
const sun = new THREE.DirectionalLight(0xfff4dc, 1.4);
sun.position.set(30, 60, 20); sun.castShadow = true; sun.shadow.mapSize.set(1024, 1024);
sun.shadow.camera.left = -50; sun.shadow.camera.right = 50; sun.shadow.camera.top = 50; sun.shadow.camera.bottom = -50;
scene.add(sun);

const ground = new THREE.Mesh(new THREE.PlaneGeometry(200, 200), new THREE.MeshStandardMaterial({ color: 0x3b4048, roughness: 0.9 }));
ground.rotation.x = -Math.PI/2; ground.receiveShadow = true; scene.add(ground);
const grid = new THREE.GridHelper(200, 100, 0x3b82f6, 0x1e2f4d); grid.position.y = 0.01; scene.add(grid);

// ============================================================
// تفنگ
// ============================================================
const gunGroup = new THREE.Group();
camera.add(gunGroup);
scene.add(camera);

let currentGun = null;
let gunWrapper = null;

const fileInput = document.getElementById('file');
const statusEl = document.getElementById('status');
const gunStatusEl = document.getElementById('gunStatus');

document.getElementById('pickBtn').onclick = () => fileInput.click();

fileInput.onchange = (e) => {
  const file = e.target.files[0];
  if (!file) return;
  statusEl.textContent = 'در حال لود: ' + file.name;
  const reader = new FileReader();
  reader.onload = () => {
    const loader = new THREE.GLTFLoader();
    loader.parse(reader.result, '', (gltf) => {
      // حذف تفنگ قبلی
      if (gunWrapper) gunGroup.remove(gunWrapper);

      const model = gltf.scene;

      // ۱. اسکیل خودکار
      const box = new THREE.Box3().setFromObject(model);
      const size = new THREE.Vector3(); box.getSize(size);
      const maxDim = Math.max(size.x, size.y, size.z) || 1;
      const s = 1.0 / maxDim;
      model.scale.set(s, s, s);

      // ۲. وسط‌چین کردن
      const box2 = new THREE.Box3().setFromObject(model);
      const center = new THREE.Vector3(); box2.getCenter(center);
      model.position.sub(center);

      // ۳. تشخیص خودکار محور طولی و چرخش مناسب
      if (size.x > size.y && size.x > size.z) {
        // محور X طولانی → بچرخان تا به Z (جلو) بیاد
        model.rotation.set(0, Math.PI / 2, 0);
      } else if (size.y > size.x && size.y > size.z) {
        // محور Y طولانی → بچرخان تا به Z بیاد
        model.rotation.set(Math.PI / 2, 0, 0);
      } else {
        // محور Z از قبل درسته → فقط ۱۸۰ درجه بچرخان
        model.rotation.set(0, Math.PI, 0);
      }

      // ۴. ساخت گروه برای کنترل‌پذیری
      gunWrapper = new THREE.Group();
      gunWrapper.add(model);
      gunWrapper.position.set(0.35, -0.35, -0.7);

      model.traverse(o => {
        if (o.isMesh) { o.castShadow = true; o.receiveShadow = true; }
      });

      gunGroup.add(gunWrapper);
      currentGun = model;

      // ۵. پر کردن کنترل‌های چرخش با مقادیر فعلی
      document.getElementById('rotY').value = Math.round(THREE.MathUtils.radToDeg(model.rotation.y));
      document.getElementById('rotX').value = Math.round(THREE.MathUtils.radToDeg(model.rotation.x));
      document.getElementById('rotZ').value = Math.round(THREE.MathUtils.radToDeg(model.rotation.z));
      document.getElementById('posX').value = 0.35;
      document.getElementById('posY').value = -0.35;
      document.getElementById('posZ').value = -0.7;

      gunStatusEl.textContent = 'تفنگ: ' + file.name + ' ✅';
      statusEl.textContent = 'حالا شلیک کن!';
    }, (err) => {
      console.error(err);
      statusEl.textContent = '❌ خطا در خواندن فایل';
      statusEl.style.color = '#f87171';
    });
  };
  reader.readAsArrayBuffer(file);
};

// ============================================================
// کنترل‌های چرخش و موقعیت تفنگ
// ============================================================
document.getElementById('rotX').addEventListener('input', e => {
  if (currentGun) currentGun.rotation.x = THREE.MathUtils.degToRad(e.target.value);
});
document.getElementById('rotY').addEventListener('input', e => {
  if (currentGun) currentGun.rotation.y = THREE.MathUtils.degToRad(e.target.value);
});
document.getElementById('rotZ').addEventListener('input', e => {
  if (currentGun) currentGun.rotation.z = THREE.MathUtils.degToRad(e.target.value);
});
document.getElementById('posX').addEventListener('input', e => {
  if (gunWrapper) gunWrapper.position.x = parseFloat(e.target.value);
});
document.getElementById('posY').addEventListener('input', e => {
  if (gunWrapper) gunWrapper.position.y = parseFloat(e.target.value);
});
document.getElementById('posZ').addEventListener('input', e => {
  if (gunWrapper) gunWrapper.position.z = parseFloat(e.target.value);
});

// ============================================================
// کنترل بازیکن
// ============================================================
let yaw = 0, pitch = 0;
let dragging = false, lastX = 0, lastY = 0;
renderer.domElement.addEventListener('pointerdown', e => { dragging = true; lastX = e.clientX; lastY = e.clientY; });
addEventListener('pointerup', () => dragging = false);
addEventListener('pointermove', e => {
  if (!dragging) return;
  yaw -= (e.clientX - lastX) * 0.005;
  pitch -= (e.clientY - lastY) * 0.005;
  pitch = Math.max(-1.2, Math.min(1.2, pitch));
  lastX = e.clientX; lastY = e.clientY;
});

// ============================================================
// اهداف
// ============================================================
const targets = [];
let score = 0;
const scoreEl = document.getElementById('score');

function spawnTarget() {
  const t = new THREE.Mesh(
    new THREE.SphereGeometry(0.5, 16, 16),
    new THREE.MeshStandardMaterial({ color: 0xef4444, emissive: 0x330000 })
  );
  const ang = Math.random() * Math.PI * 2;
  const dist = 10 + Math.random() * 15;
  t.position.set(Math.cos(ang) * dist, 1 + Math.random() * 3, -Math.abs(Math.sin(ang) * dist) - 5);
  t.castShadow = true;
  scene.add(t);
  targets.push(t);
}
for (let i = 0; i < 5; i++) spawnTarget();

// ============================================================
// شلیک
// ============================================================
const raycaster = new THREE.Raycaster();
const crosshair = document.getElementById('crosshair');

function shoot() {
  crosshair.classList.add('fire');
  setTimeout(() => crosshair.classList.remove('fire'), 80);

  if (gunWrapper) {
    gunWrapper.position.z -= 0.05;
    setTimeout(() => { if (gunWrapper) gunWrapper.position.z += 0.05; }, 80);
  }

  raycaster.setFromCamera(new THREE.Vector2(0, 0), camera);
  const hits = raycaster.intersectObjects(targets);
  if (hits.length > 0) {
    const t = hits[0].object;
    scene.remove(t);
    targets.splice(targets.indexOf(t), 1);
    score += 10;
    scoreEl.textContent = 'امتیاز: ' + score;
    spawnTarget();
  }
}

document.getElementById('fireBtn').addEventListener('click', shoot);
document.addEventListener('keydown', e => {
  if (e.code === 'Space') { e.preventDefault(); shoot(); }
});

// ============================================================
// حلقه رندر
// ============================================================
function animate() {
  requestAnimationFrame(animate);
  camera.rotation.y = yaw;
  camera.rotation.x = pitch;
  targets.forEach(t => { t.position.y += Math.sin(performance.now() * 0.002 + t.position.x) * 0.01; });
  renderer.render(scene, camera);
}
animate();
</script>
</body>
</html>
