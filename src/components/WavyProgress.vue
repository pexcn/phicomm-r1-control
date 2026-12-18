<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref, watch } from "vue";

// Omit value when the speaker doesn't report a completion fraction.
// The slider or adjacent status text supplies the accessible value.
const props = defineProps<{
  circular?: boolean;
  value?: number;
  flat?: boolean;
}>();
const svg = ref<SVGSVGElement>();
const track = ref<SVGPathElement>();
const wave = ref<SVGPathElement>();
const motion = window.matchMedia("(prefers-reduced-motion: reduce)");
const tau = 2 * Math.PI;
let width = 0;
let height = 0;
let visible = false;
let frame = 0;
let previous = 0;
let phase = 0;
let amplitude = props.flat ? 0 : 1;

function drawLine(fraction: number) {
  const y = height / 2;
  const line = (a: number, b: number) => (b > a ? `M${a} ${y}H${b}` : "");
  let start = 3;
  // The playback slider draws its own inactive track and handle.
  let end = width * fraction - 8;
  if (props.value === undefined) {
    const center = width * (0.5 + 0.42 * Math.sin(phase * 2.1));
    const half = width * (0.21 + 0.07 * Math.sin(phase * 4.2 + 1.3));
    start = Math.max(3, center - half);
    end = Math.min(width - 3, center + half);
    track.value!.setAttribute("d", line(3, start - 9) + line(end + 9, width - 3));
  }
  let path = "";
  if (end <= start || !amplitude) {
    wave.value!.setAttribute("d", line(start, end));
    return;
  }
  const steps = Math.ceil((end - start) / 1.5);
  for (let i = 0; i <= steps; i++) {
    const x = start + ((end - start) * i) / steps;
    const taper = Math.min(1, (x - start) / 6, (end - x) / 6);
    const offset = 4 * amplitude * taper * Math.sin(tau * (x / 21 - phase * 1.05));
    path += `${i ? "L" : "M"}${x.toFixed(1)} ${(y + offset).toFixed(1)}`;
  }
  wave.value!.setAttribute("d", path);
}

function drawRing(fraction: number) {
  const loading = props.value === undefined;
  const large = width > 80;
  const center = width / 2;
  const radius = center - (large ? 10 : 4.5);
  const gap = (large ? 11 : 6) / radius;
  const start = loading ? phase * 3.25 : -Math.PI / 2;
  const sweep = loading ? 0.56 + 0.21 * Math.sin(phase * 3 + 0.72) : fraction;
  const end = start + tau * sweep;
  function arc(from: number, to: number, depth: number) {
    if (from >= to) return "";
    let path = "";
    const steps = Math.ceil((to - from) * (large ? 36 : 16));
    for (let i = 0; i <= steps; i++) {
      const a = from + ((to - from) * i) / steps;
      const taper = Math.min(1, ((a - from) * radius) / 6, ((to - a) * radius) / 6);
      const r =
        radius + depth * taper * Math.sin(a * (large ? 18 : 8) - phase * (loading ? 4 : 2.3));
      path += `${i ? "L" : "M"}${(center + r * Math.cos(a)).toFixed(1)} ${(center + r * Math.sin(a)).toFixed(1)}`;
    }
    return path;
  }
  track.value!.setAttribute("d", arc(end + gap, start + tau - gap, 0));
  wave.value!.setAttribute("d", arc(start, end, large ? 3.7 : 1.45));
}

function paint(now: number) {
  frame = 0;
  if (!visible || !width || !height) return;
  // Keep the continuous animation near 30 fps even on high refresh rate screens.
  if (previous && now - previous < 30 && !motion.matches) {
    frame = requestAnimationFrame(paint);
    return;
  }
  const target = props.flat ? 0 : 1;
  const delta = previous ? Math.min(64, now - previous) : 0;
  previous = now;
  if (motion.matches) amplitude = target;
  else {
    phase += delta / 1000;
    const step = delta / 180;
    amplitude = props.flat ? Math.max(0, amplitude - step) : Math.min(1, amplitude + step);
  }
  const fraction = Math.max(0, Math.min(1, props.value ?? 0));
  if (props.circular) drawRing(fraction);
  else drawLine(fraction);
  if (!motion.matches && (amplitude > 0 || !props.flat) && props.value !== 0) {
    frame = requestAnimationFrame(paint);
  }
}

function refresh() {
  if (frame) return;
  previous = 0;
  frame = requestAnimationFrame(paint);
}
const resize = new ResizeObserver(([entry]) => {
  width = entry.contentRect.width;
  height = entry.contentRect.height;
  refresh();
});
const visibility = new IntersectionObserver(([entry]) => {
  visible = entry.isIntersecting;
  if (visible) refresh();
});
watch(() => [props.value, props.flat], refresh);
onMounted(() => {
  resize.observe(svg.value!);
  visibility.observe(svg.value!);
  motion.addEventListener("change", refresh);
});
onBeforeUnmount(() => {
  visible = false;
  cancelAnimationFrame(frame);
  resize.disconnect();
  visibility.disconnect();
  motion.removeEventListener("change", refresh);
});
</script>

<template>
  <svg ref="svg" class="wavy-progress" :class="{ circular }" aria-hidden="true">
    <path ref="track" stroke="var(--border)" />
    <path ref="wave" stroke="var(--accent)" />
  </svg>
</template>

<style scoped>
.wavy-progress {
  width: 100%;
  height: 26px;
  fill: none;
  stroke-width: 5;
  stroke-linecap: round;
  stroke-linejoin: round;
  pointer-events: none;
}
.circular {
  width: 38px;
  height: 38px;
  flex: none;
  stroke-width: 3;
}
.wavy-progress:not(.circular):dir(rtl) {
  transform: scaleX(-1);
}
</style>
