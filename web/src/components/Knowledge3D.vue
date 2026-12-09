<script setup lang="ts">
/**
 * Three.js 知识点 3D 视图：发光柱体阵列 + 地面网格 + 粒子 + GIS 风格连线。
 * 点击柱体向父组件发出 select 事件，联动 2D 图表过滤。
 */
import { onBeforeUnmount, onMounted, ref, watch } from "vue";
import * as THREE from "three";
import { OrbitControls } from "three/examples/jsm/controls/OrbitControls.js";

type KpPoint = { kp: string; value: number };

const props = defineProps<{ points: KpPoint[] }>();
const emit = defineEmits<{ select: [kp: string | null] }>();

const el = ref<HTMLDivElement>();

let renderer: THREE.WebGLRenderer | null = null;
let scene: THREE.Scene | null = null;
let camera: THREE.PerspectiveCamera | null = null;
let controls: OrbitControls | null = null;
let group: THREE.Group | null = null;
let particles: THREE.Points | null = null;
let raf = 0;
let resizeObserver: ResizeObserver | null = null;
let autoRotateTimer: number | null = null;
const barMeshes: THREE.Mesh[] = [];
const BAR_H = 8; // value=100 对应的高度
const COLORS = ["#1d4ed8", "#0ea5e9", "#38bdf8", "#34d399"]; // 低 → 高

function barColor(value: number): THREE.Color {
  const t = Math.min(Math.max(value, 0), 100) / 100;
  const start = new THREE.Color(COLORS[0]);
  const end = new THREE.Color(COLORS[COLORS.length - 1]);
  return start.lerp(end, t);
}

function makeLabel(text: string): THREE.Sprite {
  const canvas = document.createElement("canvas");
  canvas.width = 256;
  canvas.height = 64;
  const ctx = canvas.getContext("2d")!;
  ctx.fillStyle = "rgba(13, 25, 48, 0.75)";
  ctx.fillRect(0, 0, 256, 64);
  ctx.font = "28px 'Microsoft YaHei', sans-serif";
  ctx.fillStyle = "#bae6fd";
  ctx.textAlign = "center";
  ctx.textBaseline = "middle";
  ctx.fillText(text.length > 8 ? `${text.slice(0, 8)}…` : text, 128, 32);
  const texture = new THREE.CanvasTexture(canvas);
  const sprite = new THREE.Sprite(
    new THREE.SpriteMaterial({ map: texture, transparent: true, depthTest: false })
  );
  sprite.scale.set(3.2, 0.8, 1);
  return sprite;
}

function buildBars() {
  if (!group) return;
  // 清理旧对象
  group.traverse((obj) => {
    const mesh = obj as THREE.Mesh & { material?: THREE.Material & { map?: THREE.Texture } };
    mesh.geometry?.dispose?.();
    if (mesh.material) {
      (mesh.material.map as THREE.Texture | undefined)?.dispose?.();
      mesh.material.dispose();
    }
  });
  group.clear();
  barMeshes.length = 0;

  const points = props.points.slice(0, 12);
  const cols = Math.ceil(Math.sqrt(points.length));
  const spacing = 3.4;
  const half = ((cols - 1) * spacing) / 2;
  const hub = new THREE.Vector3(0, BAR_H + 2.5, 0);

  points.forEach((point, idx) => {
    const height = Math.max((point.value / 100) * BAR_H, 0.25);
    const geometry = new THREE.BoxGeometry(1.6, height, 1.6);
    geometry.translate(0, height / 2, 0); // 从地面向上生长
    const color = barColor(point.value);
    const material = new THREE.MeshStandardMaterial({
      color,
      emissive: color,
      emissiveIntensity: 0.55,
      metalness: 0.25,
      roughness: 0.35,
      transparent: true,
      opacity: 0.92,
    });
    const mesh = new THREE.Mesh(geometry, material);
    const x = (idx % cols) * spacing - half;
    const z = Math.floor(idx / cols) * spacing - half;
    mesh.position.set(x, 0, z);
    mesh.userData = { kp: point.kp, value: point.value };
    group!.add(mesh);
    barMeshes.push(mesh);

    const label = makeLabel(point.kp);
    label.position.set(x, height + 0.9, z);
    group!.add(label);

    // GIS 风格贝塞尔连线：柱顶 → 中央枢纽
    const mid = new THREE.Vector3((x + hub.x) / 2, Math.max(height, 3) + 2.4, (z + hub.z) / 2);
    const curve = new THREE.QuadraticBezierCurve3(new THREE.Vector3(x, height, z), mid, hub);
    const line = new THREE.Line(
      new THREE.BufferGeometry().setFromPoints(curve.getPoints(32)),
      new THREE.LineBasicMaterial({
        color: new THREE.Color("#38bdf8"),
        transparent: true,
        opacity: 0.35,
        blending: THREE.AdditiveBlending,
      })
    );
    group!.add(line);
  });

  // 中央枢纽光球
  const hubMesh = new THREE.Mesh(
    new THREE.SphereGeometry(0.45, 24, 24),
    new THREE.MeshBasicMaterial({ color: new THREE.Color("#7dd3fc"), transparent: true, opacity: 0.9 })
  );
  hubMesh.position.copy(hub);
  group.add(hubMesh);
}

function buildParticles() {
  if (!scene) return;
  const count = 260;
  const positions = new Float32Array(count * 3);
  for (let i = 0; i < count; i++) {
    positions[i * 3] = (Math.random() - 0.5) * 26;
    positions[i * 3 + 1] = Math.random() * 12;
    positions[i * 3 + 2] = (Math.random() - 0.5) * 26;
  }
  const geometry = new THREE.BufferGeometry();
  geometry.setAttribute("position", new THREE.BufferAttribute(positions, 3));
  particles = new THREE.Points(
    geometry,
    new THREE.PointsMaterial({
      color: new THREE.Color("#38bdf8"),
      size: 0.07,
      transparent: true,
      opacity: 0.55,
      blending: THREE.AdditiveBlending,
      depthWrite: false,
    })
  );
  scene.add(particles);
}

function animate() {
  raf = requestAnimationFrame(animate);
  controls?.update();
  if (particles) {
    const attr = particles.geometry.getAttribute("position") as THREE.BufferAttribute;
    for (let i = 0; i < attr.count; i++) {
      let y = attr.getY(i) + 0.012;
      if (y > 12) y = 0;
      attr.setY(i, y);
    }
    attr.needsUpdate = true;
    particles.rotation.y += 0.0006;
  }
  renderer?.render(scene!, camera!);
}

function raycast(event: PointerEvent): THREE.Mesh | null {
  if (!renderer || !camera) return null;
  const rect = renderer.domElement.getBoundingClientRect();
  const pointer = new THREE.Vector2(
    ((event.clientX - rect.left) / rect.width) * 2 - 1,
    -((event.clientY - rect.top) / rect.height) * 2 + 1
  );
  const raycaster = new THREE.Raycaster();
  raycaster.setFromCamera(pointer, camera);
  const hits = raycaster.intersectObjects(barMeshes, false);
  return hits.length ? (hits[0].object as THREE.Mesh) : null;
}

function onClick(event: PointerEvent) {
  const mesh = raycast(event);
  emit("select", mesh ? (mesh.userData.kp as string) : null);
}

function onMove(event: PointerEvent) {
  if (!renderer) return;
  renderer.domElement.style.cursor = raycast(event) ? "pointer" : "grab";
}

function init() {
  const container = el.value;
  if (!container || renderer) return;
  scene = new THREE.Scene();
  scene.fog = new THREE.Fog(0x050b18, 24, 52);

  camera = new THREE.PerspectiveCamera(50, 1, 0.1, 100);
  camera.position.set(9, 10, 13);
  camera.lookAt(0, 3, 0);

  renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
  container.appendChild(renderer.domElement);

  controls = new OrbitControls(camera, renderer.domElement);
  controls.enableDamping = true;
  controls.dampingFactor = 0.08;
  controls.autoRotate = true;
  controls.autoRotateSpeed = 0.7;
  controls.maxPolarAngle = Math.PI / 2.05;
  controls.minDistance = 6;
  controls.maxDistance = 32;
  controls.target.set(0, 3, 0);

  // 用户拖动时暂停自动旋转，避免与手势“打架”（表现为拖不动/划不了）；
  // 停止交互 4 秒后恢复自动旋转
  controls.addEventListener("start", () => {
    if (!controls) return;
    controls.autoRotate = false;
    if (autoRotateTimer) {
      window.clearTimeout(autoRotateTimer);
      autoRotateTimer = null;
    }
  });
  controls.addEventListener("end", () => {
    if (autoRotateTimer) window.clearTimeout(autoRotateTimer);
    autoRotateTimer = window.setTimeout(() => {
      if (controls) controls.autoRotate = true;
    }, 4000);
  });

  scene.add(new THREE.AmbientLight(0x9fc7ff, 0.7));
  const dir = new THREE.DirectionalLight(0xffffff, 1.1);
  dir.position.set(8, 14, 6);
  scene.add(dir);

  const grid = new THREE.GridHelper(30, 30, 0x38bdf8, 0x1e3a5f);
  (grid.material as THREE.Material).transparent = true;
  (grid.material as THREE.Material).opacity = 0.25;
  scene.add(grid);

  group = new THREE.Group();
  scene.add(group);
  buildParticles();

  renderer.domElement.addEventListener("click", onClick);
  renderer.domElement.addEventListener("pointermove", onMove);

  resizeObserver = new ResizeObserver(resize);
  resizeObserver.observe(container);
  resize();
  animate();
}

function resize() {
  const container = el.value;
  if (!container || !renderer || !camera) return;
  const width = container.clientWidth;
  const height = container.clientHeight;
  if (!width || !height) return;
  // 默认 updateStyle=true：同步设置 canvas 的 CSS 尺寸，避免高 DPR 设备上
  // canvas 按属性尺寸溢出容器，导致场景中心偏到可视区域右下角
  renderer.setSize(width, height);
  camera.aspect = width / height;
  camera.updateProjectionMatrix();
}

function dispose() {
  cancelAnimationFrame(raf);
  raf = 0;
  resizeObserver?.disconnect();
  resizeObserver = null;
  if (autoRotateTimer) {
    window.clearTimeout(autoRotateTimer);
    autoRotateTimer = null;
  }
  if (renderer) {
    renderer.domElement.removeEventListener("click", onClick);
    renderer.domElement.removeEventListener("pointermove", onMove);
    renderer.dispose();
    renderer.domElement.remove();
  }
  renderer = null;
  scene = null;
  camera = null;
  controls = null;
  group = null;
  particles = null;
  barMeshes.length = 0;
}

watch(
  () => props.points,
  () => buildBars(),
  { deep: true }
);

onMounted(init);
onBeforeUnmount(dispose);
</script>

<template>
  <div ref="el" class="three-panel"></div>
</template>

<style scoped>
.three-panel {
  width: 100%;
  height: 100%;
  min-height: 200px;
  cursor: grab;
}
</style>
