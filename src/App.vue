<script setup lang="ts">
import { computed, onBeforeUnmount, ref, watch } from 'vue'

type RaceStatus = 'idle' | 'running' | 'paused' | 'finished'

const tickMs = 50
const startLinePx = 70
const finishLinePx = 70
const lineWidthPx = 8
const racerFrontOffsetPx = 40
const racerTailOffsetPx = 26
const startPassPx = 0
const finishTailPassPx = 2

const rabbitSpeed = ref(10)
const turtleSpeed = ref(2)
const rabbitSleepSec = ref(3)
const trackLength = ref(100)

const rabbitDistance = ref(0)
const turtleDistance = ref(0)
const elapsedTime = ref(0)
const rabbitSleepRemain = ref(0)
const rabbitHasRested = ref(false)
const rabbitVelocity = ref(0)
const turtleVelocity = ref(0)

const status = ref<RaceStatus>('idle')
const winner = ref('')
let timer: number | null = null

const startPosPx = startLinePx + lineWidthPx - startPassPx - racerFrontOffsetPx
const endOffsetPx = Math.max(0, finishLinePx - racerTailOffsetPx - finishTailPassPx)
const spanPx = startPosPx + endOffsetPx

function toLaneLeft(distance: number) {
  const progress = Math.min(distance / trackLength.value, 1)
  const percentPart = (progress * 100).toFixed(3)
  const pxPart = (progress * spanPx).toFixed(3)
  return `calc(${startPosPx}px + ${percentPart}% - ${pxPart}px)`
}

const rabbitLeft = computed(() => toLaneLeft(rabbitDistance.value))
const turtleLeft = computed(() => toLaneLeft(turtleDistance.value))

const rabbitMoving = computed(() => status.value === 'running' && rabbitSleepRemain.value <= 0.001)
const turtleMoving = computed(() => status.value === 'running')

const rabbitStepDuration = computed(() => {
  const duration = 0.66 - rabbitVelocity.value * 0.032
  return `${Math.max(0.2, Math.min(0.66, duration)).toFixed(2)}s`
})

const turtleStepDuration = computed(() => {
  const duration = 0.96 - turtleVelocity.value * 0.09
  return `${Math.max(0.34, Math.min(0.96, duration)).toFixed(2)}s`
})

const leader = computed(() => {
  const bothFinished =
    rabbitDistance.value >= trackLength.value && turtleDistance.value >= trackLength.value
  if (bothFinished) return '同时到达'
  if (Math.abs(rabbitDistance.value - turtleDistance.value) < 0.01) return '-'
  return rabbitDistance.value > turtleDistance.value ? '兔子' : '乌龟'
})

function formatNumber(value: number) {
  return value.toFixed(2).replace(/\.?0+$/, '')
}

function formatMetric(value: number, unit: string) {
  if (Number(value.toFixed(2)) === 0) return ''
  return `${formatNumber(value)} ${unit}`
}

function stopTimer() {
  if (timer !== null) {
    window.clearInterval(timer)
    timer = null
  }
}

function clampDistance() {
  rabbitDistance.value = Math.min(rabbitDistance.value, trackLength.value)
  turtleDistance.value = Math.min(turtleDistance.value, trackLength.value)
}

function finishRace() {
  const rabbitDone = rabbitDistance.value >= trackLength.value
  const turtleDone = turtleDistance.value >= trackLength.value
  if (!rabbitDone && !turtleDone) return false

  status.value = 'finished'
  rabbitVelocity.value = 0
  turtleVelocity.value = 0

  if (rabbitDone && turtleDone) {
    winner.value = '平局：同时冲过终点'
  } else if (rabbitDone) {
    winner.value = '兔子获胜'
  } else {
    winner.value = '乌龟获胜'
  }

  stopTimer()
  return true
}

function tickRace() {
  const frameDt = tickMs / 1000
  let remaining = frameDt
  const prevRabbit = rabbitDistance.value
  const prevTurtle = turtleDistance.value
  const eps = 1e-9

  while (remaining > eps) {
    const midpoint = trackLength.value / 2

    if (
      rabbitSleepSec.value > 0 &&
      !rabbitHasRested.value &&
      rabbitSleepRemain.value <= eps &&
      rabbitDistance.value >= midpoint - eps
    ) {
      rabbitDistance.value = Math.min(rabbitDistance.value, midpoint)
      rabbitHasRested.value = true
      rabbitSleepRemain.value = rabbitSleepSec.value
      continue
    }

    const rabbitMovingNow = rabbitSleepRemain.value <= eps
    let step = remaining

    if (rabbitMovingNow && rabbitSleepSec.value > 0 && !rabbitHasRested.value && rabbitSpeed.value > 0) {
      const toMid = (midpoint - rabbitDistance.value) / rabbitSpeed.value
      if (toMid > eps && toMid < step) step = toMid
    }

    if (!rabbitMovingNow && rabbitSleepRemain.value < step) {
      step = rabbitSleepRemain.value
    }

    if (turtleSpeed.value > 0) {
      const toTurtleFinish = (trackLength.value - turtleDistance.value) / turtleSpeed.value
      if (toTurtleFinish > eps && toTurtleFinish < step) step = toTurtleFinish
    }

    if (rabbitMovingNow && rabbitSpeed.value > 0) {
      const toRabbitFinish = (trackLength.value - rabbitDistance.value) / rabbitSpeed.value
      if (toRabbitFinish > eps && toRabbitFinish < step) step = toRabbitFinish
    }

    if (step <= eps) break

    elapsedTime.value += step
    turtleDistance.value += turtleSpeed.value * step

    if (rabbitMovingNow) {
      rabbitDistance.value += rabbitSpeed.value * step
    } else {
      rabbitSleepRemain.value = Math.max(rabbitSleepRemain.value - step, 0)
    }

    clampDistance()
    remaining -= step

    if (finishRace()) break
  }

  rabbitVelocity.value = (rabbitDistance.value - prevRabbit) / frameDt
  turtleVelocity.value = (turtleDistance.value - prevTurtle) / frameDt
}

function startRace() {
  if (status.value === 'running') return

  if (status.value === 'finished' || status.value === 'idle') {
    rabbitDistance.value = 0
    turtleDistance.value = 0
    elapsedTime.value = 0
    rabbitSleepRemain.value = 0
    rabbitHasRested.value = false
    rabbitVelocity.value = 0
    turtleVelocity.value = 0
    winner.value = ''
  }

  status.value = 'running'
  stopTimer()
  timer = window.setInterval(tickRace, tickMs)
}

function pauseRace() {
  if (status.value !== 'running') return
  status.value = 'paused'
  rabbitVelocity.value = 0
  turtleVelocity.value = 0
  stopTimer()
}

function resetRace() {
  stopTimer()
  rabbitDistance.value = 0
  turtleDistance.value = 0
  elapsedTime.value = 0
  rabbitSleepRemain.value = 0
  rabbitHasRested.value = false
  rabbitVelocity.value = 0
  turtleVelocity.value = 0
  winner.value = ''
  status.value = 'idle'
}

watch(trackLength, () => {
  clampDistance()
  if (status.value === 'finished') {
    finishRace()
  }
})

onBeforeUnmount(() => {
  stopTimer()
})
</script>

<template>
  <main class="page">
    <h1 class="title">🐢 龟兔赛跑 - 数学动画</h1>

    <section class="race-panel">
      <div class="lane-row">
        <div class="lane-label">兔子</div>
        <div class="lane">
          <div class="start-line"></div>
          <div class="finish-line">
            <span class="finish-marker" aria-hidden="true">
              <span class="marker-pole"></span>
              <span class="marker-flag"></span>
            </span>
          </div>

          <div
            class="racer rabbit-racer"
            :class="{
              active: rabbitMoving,
              sleeping: rabbitSleepRemain > 0 && status === 'running',
              braking: status === 'finished',
            }"
            :style="{ left: rabbitLeft, '--step-duration': rabbitStepDuration }"
          >
            <div class="rabbit-art">
              <span class="rabbit-ear ear-back"></span>
              <span class="rabbit-ear ear-front"></span>
              <span class="rabbit-body"></span>
              <span class="rabbit-head"></span>
              <span class="rabbit-tail"></span>
              <span class="rabbit-leg leg-back"></span>
              <span class="rabbit-leg leg-front"></span>
              <span class="rabbit-eye"></span>
            </div>
            <span v-if="rabbitSleepRemain > 0 && status === 'running'" class="sleep-tag">Zz</span>
          </div>
        </div>
      </div>

      <div class="lane-row">
        <div class="lane-label">乌龟</div>
        <div class="lane">
          <div class="start-line"></div>
          <div class="finish-line">
            <span class="finish-marker" aria-hidden="true">
              <span class="marker-pole"></span>
              <span class="marker-flag"></span>
            </span>
          </div>

          <div
            class="racer turtle-racer"
            :class="{ active: turtleMoving, braking: status === 'finished' }"
            :style="{ left: turtleLeft, '--step-duration': turtleStepDuration }"
          >
            <div class="turtle-art">
              <span class="turtle-shell"></span>
              <span class="turtle-body"></span>
              <span class="turtle-head"></span>
              <span class="turtle-eye"></span>
              <span class="turtle-leg leg-front"></span>
              <span class="turtle-leg leg-mid-front"></span>
              <span class="turtle-leg leg-mid-back"></span>
              <span class="turtle-leg leg-back"></span>
              <span class="turtle-tail"></span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section class="control-panel">
      <div class="slider-grid">
        <label class="slider-item">
          <div class="slider-title">🐇 兔子速度 <b>{{ rabbitSpeed.toFixed(0) }} m/s</b></div>
          <input v-model.number="rabbitSpeed" type="range" min="1" max="20" step="1" />
        </label>

        <label class="slider-item">
          <div class="slider-title">🐢 乌龟速度 <b>{{ turtleSpeed.toFixed(0) }} m/s</b></div>
          <input v-model.number="turtleSpeed" type="range" min="1" max="10" step="1" />
        </label>

        <label class="slider-item">
          <div class="slider-title">😴 兔子睡觉时间 <b>{{ rabbitSleepSec.toFixed(0) }} s</b></div>
          <input v-model.number="rabbitSleepSec" type="range" min="0" max="10" step="1" />
        </label>

        <label class="slider-item">
          <div class="slider-title">🏁 赛道长度 <b>{{ trackLength.toFixed(0) }} m</b></div>
          <input v-model.number="trackLength" type="range" min="50" max="200" step="10" />
        </label>
      </div>

      <div class="actions">
        <button class="btn start" @click="startRace">▶ 开始</button>
        <button class="btn pause" @click="pauseRace" :disabled="status !== 'running'">⏸ 暂停</button>
        <button class="btn reset" @click="resetRace">⟳ 重置</button>
      </div>
    </section>

    <section class="stats-panel">
      <article class="stat-card">
        <h3>⏱ 时间</h3>
        <p>{{ formatMetric(elapsedTime, 's') }}</p>
      </article>
      <article class="stat-card">
        <h3>🐇 兔子距离</h3>
        <p>{{ formatMetric(rabbitDistance, 'm') }}</p>
      </article>
      <article class="stat-card">
        <h3>🐢 乌龟距离</h3>
        <p>{{ formatMetric(turtleDistance, 'm') }}</p>
      </article>
      <article class="stat-card">
        <h3>🏆 {{ status === 'finished' ? '获胜者' : '领先者' }}</h3>
        <p>{{ leader }}</p>
      </article>
    </section>

  </main>
</template>

<style scoped>
.page {
  width: min(1120px, 93vw);
  margin: 0 auto;
  padding: 6px 0 8px;
}

.title {
  margin: 0 0 8px;
  color: #f4f8ff;
  text-align: center;
  font-size: clamp(20px, 2.4vw, 34px);
  font-weight: 900;
  letter-spacing: 0.5px;
}

.race-panel,
.control-panel,
.stats-panel {
  border-radius: 16px;
  background: #f3f3f3;
  box-shadow: 0 10px 22px rgba(8, 14, 40, 0.18);
}

.race-panel {
  background: #88c14a;
  padding: 14px 14px;
}

.lane-row {
  display: grid;
  grid-template-columns: 70px 1fr;
  align-items: center;
  gap: 10px;
}

.lane-row + .lane-row {
  margin-top: 10px;
}

.lane-label {
  color: #1d2f1a;
  font-size: 26px;
  font-weight: 900;
  line-height: 1;
}

.lane {
  position: relative;
  height: 84px;
  border-radius: 46px;
  background: #aed08d;
  overflow: hidden;
}

.start-line,
.finish-line {
  position: absolute;
  top: 0;
  width: 6px;
  height: 100%;
  z-index: 2;
}

.start-line {
  left: 70px;
  background: repeating-linear-gradient(
    180deg,
    #2d611d 0,
    #2d611d 10px,
    #e9f6de 10px,
    #e9f6de 20px
  );
}

.finish-line {
  right: 70px;
  background: repeating-linear-gradient(
    180deg,
    #0e1112 0,
    #0e1112 10px,
    #ebf1f4 10px,
    #ebf1f4 20px
  );
  overflow: visible;
}

.finish-marker {
  position: absolute;
  left: 8px;
  top: 3px;
  width: 16px;
  height: 24px;
  z-index: 5;
}

.marker-pole {
  position: absolute;
  left: 0;
  bottom: 0;
  width: 2px;
  height: 24px;
  border-radius: 3px;
  background: linear-gradient(180deg, #68707a, #424951);
}

.marker-flag {
  position: absolute;
  left: 2px;
  top: 1px;
  width: 13px;
  height: 10px;
  border-radius: 1px 3px 3px 1px;
  background-image: linear-gradient(135deg, #0f1318 25%, #f3f6f8 25%, #f3f6f8 50%, #0f1318 50%, #0f1318 75%, #f3f6f8 75%, #f3f6f8 100%);
  background-size: 8px 8px;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.35);
  transform-origin: left center;
  animation: flag-wave 1.2s ease-in-out infinite;
}

.racer {
  --step-duration: 0.6s;
  position: absolute;
  top: 50%;
  width: 96px;
  height: 68px;
  transform: translate(-50%, -50%) scaleX(-1);
  transition: left 120ms linear, transform 180ms ease-out;
  z-index: 3;
}

.racer.braking {
  animation: finish-brake 240ms ease-out;
}

.rabbit-racer.sleeping {
  transform: translate(-50%, -50%) scaleX(-1) rotate(8deg);
}

.rabbit-racer.active {
  animation: rabbit-hop var(--step-duration) cubic-bezier(0.55, 0.02, 0.38, 0.99) infinite;
}

.sleep-tag {
  position: absolute;
  right: -10px;
  top: -10px;
  font-size: 13px;
  font-weight: 900;
  color: #5a4ead;
  animation: sleep-pop 1s ease-in-out infinite;
}

.rabbit-art,
.turtle-art {
  position: absolute;
  inset: 0;
}

.rabbit-body {
  position: absolute;
  left: 26px;
  top: 24px;
  width: 46px;
  height: 28px;
  background: #f2f2f2;
  border: 2px solid #b9b9b9;
  border-radius: 50% 48% 52% 52%;
}

.rabbit-head {
  position: absolute;
  left: 12px;
  top: 19px;
  width: 28px;
  height: 24px;
  background: #f8f8f8;
  border: 2px solid #b9b9b9;
  border-radius: 55% 45% 50% 50%;
}

.rabbit-ear {
  position: absolute;
  width: 9px;
  height: 24px;
  border-radius: 99px;
  background: #f4f4f4;
  border: 2px solid #bbbbbb;
  transform-origin: bottom center;
}

.rabbit-racer.active .rabbit-ear {
  animation: ear-flick calc(var(--step-duration) * 1.3) ease-in-out infinite;
}

.rabbit-ear.ear-front {
  left: 12px;
  top: -1px;
}

.rabbit-ear.ear-back {
  left: 22px;
  top: 1px;
}

.rabbit-eye {
  position: absolute;
  left: 20px;
  top: 27px;
  width: 4px;
  height: 4px;
  background: #1f2830;
  border-radius: 50%;
}

.rabbit-tail {
  position: absolute;
  left: 67px;
  top: 28px;
  width: 14px;
  height: 14px;
  background: #fdfdfd;
  border: 2px solid #bdbdbd;
  border-radius: 50%;
}

.rabbit-leg {
  position: absolute;
  width: 22px;
  height: 10px;
  border-radius: 8px;
  background: #f0f0f0;
  border: 2px solid #c1c1c1;
  transform-origin: 2px 50%;
}

.rabbit-leg.leg-front {
  left: 30px;
  top: 49px;
  animation-delay: -0.2s;
}

.rabbit-leg.leg-back {
  left: 55px;
  top: 50px;
}

.rabbit-racer.active .rabbit-leg {
  animation: rabbit-leg-kick var(--step-duration) ease-in-out infinite;
}

.rabbit-racer.sleeping .rabbit-leg,
.rabbit-racer.sleeping .rabbit-ear {
  animation-play-state: paused;
}

.turtle-shell {
  position: absolute;
  left: 26px;
  top: 21px;
  width: 48px;
  height: 35px;
  border-radius: 52% 48% 46% 42%;
  background: radial-gradient(circle at 35% 30%, #79b35a 0, #5d8e43 55%, #456a31 100%);
  border: 2px solid #304f24;
}

.turtle-body {
  position: absolute;
  left: 20px;
  top: 34px;
  width: 58px;
  height: 18px;
  border-radius: 14px;
  background: #799f57;
  border: 2px solid #456836;
}

.turtle-head {
  position: absolute;
  left: 8px;
  top: 26px;
  width: 19px;
  height: 17px;
  border-radius: 50% 45% 48% 52%;
  background: #83ad61;
  border: 2px solid #456836;
}

.turtle-eye {
  position: absolute;
  left: 13px;
  top: 30px;
  width: 3px;
  height: 3px;
  border-radius: 50%;
  background: #1f2b1b;
}

.turtle-leg {
  position: absolute;
  width: 13px;
  height: 10px;
  border-radius: 8px;
  background: #7a9e58;
  border: 2px solid #486b37;
  transform-origin: 3px 50%;
}

.turtle-leg.leg-front {
  left: 18px;
  top: 51px;
}

.turtle-leg.leg-mid-front {
  left: 34px;
  top: 53px;
  animation-delay: -0.2s;
}

.turtle-leg.leg-mid-back {
  left: 50px;
  top: 53px;
}

.turtle-leg.leg-back {
  left: 63px;
  top: 51px;
  animation-delay: -0.16s;
}

.turtle-tail {
  position: absolute;
  left: 74px;
  top: 38px;
  width: 8px;
  height: 8px;
  border-radius: 2px 50% 50% 2px;
  background: #6d9250;
}

.turtle-racer.active .turtle-leg {
  animation: turtle-leg-step var(--step-duration) ease-in-out infinite;
}

.turtle-racer.active {
  animation: turtle-walk calc(var(--step-duration) * 1.45) ease-in-out infinite;
}

.turtle-racer.active .turtle-shell {
  animation: turtle-shell-sway calc(var(--step-duration) * 1.9) ease-in-out infinite;
}

.control-panel {
  margin-top: 10px;
  padding: 12px 16px 10px;
}

.slider-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 10px 16px;
}

.slider-item {
  display: grid;
  gap: 6px;
}

.slider-title {
  color: #252525;
  font-size: 24px;
  font-weight: 800;
}

.slider-title b {
  margin-left: 10px;
  padding: 1px 12px;
  border-radius: 999px;
  background: #6275de;
  color: #fff;
}

input[type='range'] {
  width: 100%;
  accent-color: #2978e8;
}

.actions {
  margin-top: 10px;
  display: flex;
  justify-content: center;
  gap: 8px;
}

.btn {
  min-width: 124px;
  border: 0;
  border-radius: 12px;
  padding: 8px 12px;
  color: #fff;
  font-size: 24px;
  font-weight: 900;
}

.btn.start {
  background: #49b24f;
}

.btn.pause {
  background: #f2a100;
}

.btn.reset {
  background: #f44336;
}

.btn:disabled {
  opacity: 0.55;
}

.status {
  margin: 8px 0 0;
  text-align: center;
  color: #354a9f;
  font-size: 18px;
  font-weight: 800;
}

.stats-panel {
  margin-top: 10px;
  padding: 10px;
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 8px;
}

.stat-card {
  border-radius: 16px;
  background: #ebebeb;
  text-align: center;
  padding: 10px 6px;
}

.stat-card h3 {
  margin: 0;
  color: #666;
  font-size: 18px;
  font-weight: 800;
}

.stat-card p {
  margin: 4px 0 0;
  color: #2a2a2a;
  font-size: 28px;
  font-weight: 900;
}

@keyframes rabbit-leg-kick {
  0%,
  100% {
    transform: rotate(24deg) scaleX(1);
  }
  45% {
    transform: rotate(-24deg) scaleX(1.04);
  }
}

@keyframes turtle-leg-step {
  0%,
  100% {
    transform: rotate(9deg);
  }
  50% {
    transform: rotate(-9deg);
  }
}

@keyframes rabbit-hop {
  0%,
  48%,
  100% {
    transform: translate(-50%, -50%) scaleX(-1) translateY(0);
  }
  22% {
    transform: translate(-50%, -50%) scaleX(-1) translateY(-7px) scaleY(0.99);
  }
  60% {
    transform: translate(-50%, -50%) scaleX(-1) translateY(2px) scaleY(0.97);
  }
}

@keyframes turtle-walk {
  0%,
  100% {
    transform: translate(-50%, -50%) scaleX(-1) translateY(0);
  }
  50% {
    transform: translate(-50%, -50%) scaleX(-1) translateY(-1.5px);
  }
}

@keyframes ear-flick {
  0%,
  100% {
    transform: rotate(-4deg);
  }
  40% {
    transform: rotate(7deg);
  }
}

@keyframes turtle-shell-sway {
  0%,
  100% {
    transform: rotate(0deg) scaleY(1);
  }
  25% {
    transform: rotate(1.2deg) scaleY(1.02);
  }
  75% {
    transform: rotate(-1.2deg) scaleY(1.01);
  }
}

@keyframes finish-brake {
  0% {
    transform: translate(-50%, -50%) scaleX(-1.03);
  }
  40% {
    transform: translate(-50%, -50%) scaleX(-0.98) translateY(-1px);
  }
  100% {
    transform: translate(-50%, -50%) scaleX(-1);
  }
}

@keyframes sleep-pop {
  0%,
  100% {
    transform: translateY(0);
    opacity: 0.65;
  }
  50% {
    transform: translateY(-4px);
    opacity: 1;
  }
}

@keyframes flag-wave {
  0%,
  100% {
    transform: skewY(0deg) scaleX(1);
  }
  25% {
    transform: skewY(-4deg) scaleX(0.94);
  }
  50% {
    transform: skewY(3deg) scaleX(1.02);
  }
  75% {
    transform: skewY(-2deg) scaleX(0.97);
  }
}

@media (max-width: 1024px) {
  .lane {
    height: 84px;
  }

  .lane-label {
    font-size: 24px;
  }

  .racer {
    width: 82px;
    height: 58px;
  }

  .rabbit-body {
    left: 24px;
    width: 40px;
    height: 24px;
  }

  .rabbit-tail {
    left: 62px;
    top: 30px;
    width: 12px;
    height: 12px;
  }

  .finish-marker {
    left: 8px;
    top: 3px;
    transform: scale(0.85);
    transform-origin: left top;
  }

  .slider-title,
  .btn,
  .stat-card h3 {
    font-size: 22px;
  }

  .stat-card p {
    font-size: 30px;
  }
}

@media (max-width: 768px) {
  .lane-row {
    grid-template-columns: 1fr;
    gap: 10px;
  }

  .lane {
    height: 82px;
  }

  .lane-label {
    font-size: 22px;
  }

  .slider-grid,
  .stats-panel {
    grid-template-columns: 1fr;
  }

  .actions {
    flex-wrap: wrap;
  }

  .btn {
    width: 100%;
  }
}

@media (prefers-reduced-motion: reduce) {
  .racer,
  .racer *,
  .marker-flag {
    animation: none !important;
  }
}
</style>
