# free-fire<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>3D Battle Royale Prototype</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; user-select: none; }
  body { background: #000; overflow: hidden; font-family: -apple-system, sans-serif; color: #fff; }
  #canvas-container { width: 100vw; height: 100vh; position: absolute; top: 0; left: 0; }
  #crosshair {
    position: absolute; top: 50%; left: 50%;
    transform: translate(-50%, -50%);
    width: 14px; height: 14px; pointer-events: none; z-index: 5;
  }
  #crosshair::before, #crosshair::after {
    content: ''; position: absolute; background: rgba(255,255,255,0.8);
  }
  #crosshair::before { top: 6px; left: 0; width: 14px; height: 2px; }
  #crosshair::after { top: 0; left: 6px; width: 2px; height: 14px; }

  #hud {
    position: absolute; top: 16px; left: 16px; right: 16px;
    display: flex; justify-content: space-between; z-index: 10; pointer-events: none;
    font-weight: bold; text-shadow: 1px 1px 4px #000;
  }
  .hud-card {
    background: rgba(15, 23, 42, 0.75); padding: 8px 16px;
    border-radius: 8px; border: 1px solid rgba(255,255,255,0.15); font-size: 0.95rem;
  }

  #bottom-hud {
    position: absolute; bottom: 16px; left: 16px; right: 16px;
    display: flex; justify-content: space-between; align-items: flex-end; z-index: 10; pointer-events: none;
  }
  .hp-box { width: 220px; background: rgba(15,23,42,0.8); padding: 10px; border-radius: 8px; }
  .hp-bar { width: 100%; height: 14px; background: #334155; border-radius: 4px; overflow: hidden; margin-top: 4px; }
  .hp-fill { width: 100%; height: 100%; background: #22c55e; transition: width 0.1s; }
  .ammo-box { font-size: 1.5rem; color: #f59e0b; background: rgba(15,23,42,0.8); padding: 8px 18px; border-radius: 8px; }

  #overlay {
    position: absolute; inset: 0; background: rgba(0,0,0,0.85);
    display: flex; flex-direction: column; justify-content: center; align-items: center; z-index: 20;
  }
  #overlay h1 { font-size: 2.4rem; color: #f59e0b; margin-bottom: 12px; }
  #overlay p { color: #cbd5e1; font-size: 1rem; text-align: center; max-width: 500px; line-height: 1.6; margin-bottom: 24px; }
  .btn-play {
    background: #f59e0b; color: #0f172a; font-weight: bold; font-size: 1.1rem;
    padding: 12px 36px; border: none; border-radius: 8px; cursor: pointer;
  }
</style>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
</head>
<body>

<div id="crosshair"></div>

<div id="hud">
  <div class="hud-card" id="aliveDisplay">ALIVE: 10</div>
  <div class="hud-card" id="killsDisplay" style="color: #ef4444;">KILLS: 0</div>
  <div class="hud-card" id="zoneDisplay" style="color: #38bdf8;">SAFE ZONE: 100%</div>
</div>

<div id="bottom-hud">
  <div class="hp-box">
    <div style="font-size: 0.8rem; color: #94a3b8;">HEALTH</div>
    <div class="hp-bar"><div class="hp-fill" id="hpFill"></div></div>
  </div>
  <div class="ammo-box" id="ammoDisplay">30 / ∞</div>
</div>

<div id="overlay">
  <h1 id="overlayTitle">3D BATTLE ROYALE</h1>
  <p id="overlayDesc">WASD to Move &bull; Mouse to Aim & Look<br>Left Click to Shoot &bull; Stay inside Safe Zone<br>Eliminate all enemies to get BOOYAH!</p>
  <button class="btn-play" id="playBtn" onclick="startMatch()">PLAY NOW</button>
</div>

<div id="canvas-container"></div>

<script>
let scene, camera, renderer;
let isPlaying = false;
let kills = 0;
let enemies = [];
let bullets = [];
let obstacles = [];

const MAP_LIMIT = 200;
let zoneRadius = 180;
let zoneMesh;

const player = {
  pos: new THREE.Vector3(0, 1.6, 0),
  hp: 100,
  ammo: 30,
  reloading: false,
  yaw: 0,
  pitch: 0,
  speed: 0.4
};

const keys = {};
window.addEventListener('keydown', (e) => keys[e.key.toLowerCase()] = true);
window.addEventListener('keyup', (e) => keys[e.key.toLowerCase()] = false);

const container = document.getElementById('canvas-container');

window.addEventListener('mousemove', (e) => {
  if (document.pointerLockElement === container && isPlaying) {
    player.yaw -= e.movementX * 0.0025;
    player.pitch -= e.movementY * 0.0025;
    player.pitch = Math.max(-Math.PI / 2.2, Math.min(Math.PI / 2.2, player.pitch));
  }
});

window.addEventListener('mousedown', (e) => {
  if (isPlaying && document.pointerLockElement === container && e.button === 0) {
    shootPlayerBullet();
  }
});

function initWorld() {
  scene = new THREE.Scene();
  scene.background = new THREE.Color(0x87ceeb);
  scene.fog = new THREE.FogExp2(0x87ceeb, 0.012);

  camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);

  renderer = new THREE.WebGLRenderer({ antialias: true });
  renderer.setSize(window.innerWidth, window.innerHeight);
  renderer.shadowMap.enabled = true;
  container.appendChild(renderer.domElement);

  // Lighting
  const hemiLight = new THREE.HemisphereLight(0xffffff, 0x444444, 0.8);
  hemiLight.position.set(0, 50, 0);
  scene.add(hemiLight);

  const dirLight = new THREE.DirectionalLight(0xffffff, 0.8);
  dirLight.position.set(50, 80, 50);
  dirLight.castShadow = true;
  scene.add(dirLight);

  // Terrain Ground
  const groundGeo = new THREE.PlaneGeometry(MAP_LIMIT * 2, MAP_LIMIT * 2);
  const groundMat = new THREE.MeshLambertMaterial({ color: 0x3d6b2c });
  const ground = new THREE.Mesh(groundGeo, groundMat);
  ground.rotation.x = -Math.PI / 2;
  ground.receiveShadow = true;
  scene.add(ground);

  // Safe Zone Cylinder
  const zoneGeo = new THREE.CylinderGeometry(zoneRadius, zoneRadius, 60, 32, 1, true);
  const zoneMat = new THREE.MeshBasicMaterial({ color: 0x00f0ff, transparent: true, opacity: 0.25, side: THREE.DoubleSide });
  zoneMesh = new THREE.Mesh(zoneGeo, zoneMat);
  zoneMesh.position.y = 30;
  scene.add(zoneMesh);

  // Buildings & Obstacles
  const boxGeo = new THREE.BoxGeometry(10, 8, 10);
  const boxMat = new THREE.MeshLambertMaterial({ color: 0x8b5a2b });
  for (let i = 0; i < 25; i++) {
    const b = new THREE.Mesh(boxGeo, boxMat);
    b.position.set((Math.random() - 0.5) * (MAP_LIMIT * 1.5), 4, (Math.random() - 0.5) * (MAP_LIMIT * 1.5));
    b.castShadow = true;
    b.receiveShadow = true;
    scene.add(b);
    obstacles.push(b);
  }

  // Trees / Rocks
  const rockGeo = new THREE.DodecahedronGeometry(3);
  const rockMat = new THREE.MeshLambertMaterial({ color: 0x64748b });
  for (let i = 0; i < 40; i++) {
    const r = new THREE.Mesh(rockGeo, rockMat);
    r.position.set((Math.random() - 0.5) * (MAP_LIMIT * 1.6), 2, (Math.random() - 0.5) * (MAP_LIMIT * 1.6));
    r.castShadow = true;
    scene.add(r);
  }
}

function spawnEnemyBots(count) {
  enemies.forEach(e => scene.remove(e.mesh));
  enemies = [];

  const botGeo = new THREE.CylinderGeometry(0.8, 0.8, 3, 12);
  const botMat = new THREE.MeshLambertMaterial({ color: 0xef4444 });

  for (let i = 0; i < count; i++) {
    const mesh = new THREE.Mesh(botGeo, botMat);
    const angle = (i / count) * Math.PI * 2;
    const dist = 40 + Math.random() * 80;
    mesh.position.set(Math.cos(angle) * dist, 1.5, Math.sin(angle) * dist);
    mesh.castShadow = true;
    scene.add(mesh);

    enemies.push({
      mesh: mesh,
      hp: 100,
      shootCooldown: Math.random() * 120 + 60,
      speed: 0.12 + Math.random() * 0.08
    });
  }
}

function shootPlayerBullet() {
  if (player.reloading) return;

  const dir = new THREE.Vector3(0, 0, -1);
  dir.applyAxisAngle(new THREE.Vector3(1, 0, 0), player.pitch);
  dir.applyAxisAngle(new THREE.Vector3(0, 1, 0), player.yaw);

  const bulletGeo = new THREE.SphereGeometry(0.18, 8, 8);
  const bulletMat = new THREE.MeshBasicMaterial({ color: 0xfde047 });
  const bMesh = new THREE.Mesh(bulletGeo, bulletMat);
  bMesh.position.copy(player.pos).add(dir.clone().multiplyScalar(1.2));
  scene.add(bMesh);

  bullets.push({
    mesh: bMesh,
    dir: dir.normalize(),
    speed: 3.5,
    life: 90,
    isPlayer: true
  });

  player.ammo--;
  if (player.ammo <= 0) {
    player.reloading = true;
    document.getElementById('ammoDisplay').innerText = 'RELOADING...';
    setTimeout(() => {
      player.ammo = 30;
      player.reloading = false;
      document.getElementById('ammoDisplay').innerText = `${player.ammo} / ∞`;
    }, 1200);
  } else {
    document.getElementById('ammoDisplay').innerText = `${player.ammo} / ∞`;
  }
}

function shootBotBullet(bot) {
  const dir = new THREE.Vector3().subVectors(player.pos, bot.mesh.position).normalize();
  const bGeo = new THREE.SphereGeometry(0.18, 8, 8);
  const bMat = new THREE.MeshBasicMaterial({ color: 0xef4444 });
  const bMesh = new THREE.Mesh(bGeo, bMat);
  bMesh.position.copy(bot.mesh.position).add(dir.clone().multiplyScalar(1.2));
  scene.add(bMesh);

  bullets.push({
    mesh: bMesh,
    dir: dir,
    speed: 2.0,
    life: 80,
    isPlayer: false
  });
}

function startMatch() {
  document.getElementById('overlay').style.display = 'none';
  container.requestPointerLock();

  player.pos.set(0, 1.6, 0);
  player.hp = 100;
  player.ammo = 30;
  player.reloading = false;
  player.yaw = 0;
  player.pitch = 0;
  kills = 0;
  zoneRadius = 180;

  document.getElementById('killsDisplay').innerText = `KILLS: ${kills}`;
  document.getElementById('hpFill').style.width = '100%';
  document.getElementById('ammoDisplay').innerText = `${player.ammo} / ∞`;

  bullets.forEach(b => scene.remove(b.mesh));
  bullets = [];

  spawnEnemyBots(9);
  isPlaying = true;
}

function endGame(won) {
  isPlaying = false;
  document.exitPointerLock();

  const overlay = document.getElementById('overlay');
  const title = document.getElementById('overlayTitle');
  const desc = document.getElementById('overlayDesc');
  const btn = document.getElementById('playBtn');

  overlay.style.display = 'flex';
  if (won) {
    title.innerText = 'BOOYAH! 🏆';
    title.style.color = '#22c55e';
    desc.innerText = `Victory! You eliminated all opponents with ${kills} kills.`;
  } else {
    title.innerText = 'ELIMINATED 💀';
    title.style.color = '#ef4444';
    desc.innerText = `You were defeated in the Safe Zone. Total kills: ${kills}`;
  }
  btn.innerText = 'PLAY AGAIN';
}

function animate() {
  requestAnimationFrame(animate);

  if (!isPlaying) {
    renderer.render(scene, camera);
    return;
  }

  // Player Movement
  const forward = new THREE.Vector3(0, 0, -1).applyAxisAngle(new THREE.Vector3(0, 1, 0), player.yaw);
  const right = new THREE.Vector3(1, 0, 0).applyAxisAngle(new THREE.Vector3(0, 1, 0), player.yaw);
  const move = new THREE.Vector3();

  if (keys['w']) move.add(forward);
  if (keys['s']) move.sub(forward);
  if (keys['d']) move.add(right);
  if (keys['a']) move.sub(right);

  if (move.lengthSq() > 0) {
    move.normalize().multiplyScalar(player.speed);
    player.pos.add(move);
  }

  camera.position.copy(player.pos);
  camera.rotation.set(0, 0, 0);
  camera.rotation.y = player.yaw;
  camera.rotation.x = player.pitch;

  // Shrink Safe Zone
  if (zoneRadius > 25) {
    zoneRadius -= 0.04;
    zoneMesh.scale.set(zoneRadius / 180, 1, zoneRadius / 180);
    const zonePct = Math.round((zoneRadius / 180) * 100);
    document.getElementById('zoneDisplay').innerText = `SAFE ZONE: ${zonePct}%`;
  }

  // Zone Damage
  const distFromCenter = Math.hypot(player.pos.x, player.pos.z);
  if (distFromCenter > zoneRadius) {
    player.hp -= 0.12;
    document.getElementById('zoneDisplay').style.color = '#ef4444';
  } else {
    document.getElementById('zoneDisplay').style.color = '#38bdf8';
  }

  if (player.hp <= 0) {
    player.hp = 0;
    endGame(false);
  }
  document.getElementById('hpFill').style.width = `${Math.max(0, player.hp)}%`;

  // Enemies AI
  enemies.forEach(bot => {
    const distToPlayer = bot.mesh.position.distanceTo(player.pos);
    if (distToPlayer > 8 && distToPlayer < 70) {
      const dirToPlayer = new THREE.Vector3().subVectors(player.pos, bot.mesh.position).normalize();
      bot.mesh.position.add(dirToPlayer.multiplyScalar(bot.speed));
    }

    if (distToPlayer < 60) {
      bot.shootCooldown--;
      if (bot.shootCooldown <= 0) {
        shootBotBullet(bot);
        bot.shootCooldown = 80 + Math.random() * 50;
      }
    }
  });

  // Bullets Handling
  for (let i = bullets.length - 1; i >= 0; i--) {
    const b = bullets[i];
    b.mesh.position.add(b.dir.clone().multiplyScalar(b.speed));
    b.life--;

    if (b.life <= 0) {
      scene.remove(b.mesh);
      bullets.splice(i, 1);
      continue;
    }

    if (b.isPlayer) {
      for (let j = enemies.length - 1; j >= 0; j--) {
        const bot = enemies[j];
        if (b.mesh.position.distanceTo(bot.mesh.position) < 1.6) {
          bot.hp -= 40;
          scene.remove(b.mesh);
          bullets.splice(i, 1);

          if (bot.hp <= 0) {
            scene.remove(bot.mesh);
            enemies.splice(j, 1);
            kills++;
            document.getElementById('killsDisplay').innerText = `KILLS: ${kills}`;
            document.getElementById('aliveDisplay').innerText = `ALIVE: ${enemies.length + 1}`;
            if (enemies.length === 0) endGame(true);
          }
          break;
        }
      }
    } else {
      if (b.mesh.position.distanceTo(player.pos) < 1.4) {
        player.hp -= 15;
        scene.remove(b.mesh);
        bullets.splice(i, 1);
        if (player.hp <= 0) {
          player.hp = 0;
          endGame(false);
        }
      }
    }
  }

  renderer.render(scene, camera);
}

window.addEventListener('resize', () => {
  if (camera && renderer) {
    camera.aspect = window.innerWidth / window.innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(window.innerWidth, window.innerHeight);
  }
});

initWorld();
animate();
</script>
</body>
</html>
