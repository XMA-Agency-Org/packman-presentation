<template>
  <div class="flow-wrap">
    <h1 class="title">Current Packman Signup Flow</h1>

    <div class="pipeline">
      <template v-for="(step, i) in steps" :key="i">
        <div class="step-col">
          <div class="box" :class="step.color">
            <span class="num">{{ i + 1 }}.</span>
            {{ step.label }}
          </div>
          <span class="sub" :class="step.subClass">{{ step.sub }}</span>
        </div>
        <div v-if="i < steps.length - 1" class="arrow">→</div>
      </template>
      <div class="arrow">→</div>
      <div class="step-col">
        <div class="box dashboard">Dashboard</div>
        <span class="sub"></span>
      </div>
    </div>

    <p class="stat">0 emails captured in steps 1–6. No retargeting possible.</p>
  </div>
</template>

<script setup>
const steps = [
  { label: 'What do you sell?',     sub: 'Does nothing',              color: 'red',    subClass: '' },
  { label: 'Upload product photo',  sub: 'Drop-off ⚠',               color: 'red',    subClass: 'warn' },
  { label: 'Instagram link',        sub: 'Optional but still a step', color: 'red',    subClass: '' },
  { label: 'Logo / Name / Colors',  sub: 'Manual if AI fails',        color: 'red',    subClass: '' },
  { label: 'Pick a template',       sub: '6 options, 2 verticals',    color: 'red',    subClass: '' },
  { label: 'Scroll TOS',            sub: 'Before registering',        color: 'red',    subClass: '' },
  { label: 'Register with Google',  sub: '',                          color: 'orange', subClass: '' },
  { label: 'Phone number',          sub: '',                          color: 'orange', subClass: '' },
  { label: 'Verify number',         sub: '',                          color: 'orange', subClass: '' },
]
</script>

<style scoped>
.flow-wrap {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 100%;
  padding: 2rem 2.5rem;
  background: oklch(0.98 0.005 95);
  gap: 2rem;
}

.title {
  font-size: 2.2rem;
  font-weight: 900;
  color: oklch(0.21 0.034 264);
  letter-spacing: -0.02em;
  margin: 0;
}

.pipeline {
  display: flex;
  align-items: flex-start;
  gap: 0;
  flex-wrap: nowrap;
}

.step-col {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
  min-width: 0;
}

.box {
  border-radius: 10px;
  padding: 0.55rem 0.5rem;
  font-size: 0.72rem;
  font-weight: 700;
  color: white;
  text-align: center;
  width: 82px;
  min-height: 68px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  line-height: 1.3;
}

.num {
  font-size: 0.65rem;
  opacity: 0.85;
  margin-bottom: 0.15rem;
}

.red    { background: oklch(0.53 0.22 27); }
.orange { background: oklch(0.65 0.19 48); }
.dashboard {
  background: oklch(0.21 0.034 264);
  width: 80px;
}

.arrow {
  font-size: 1rem;
  color: oklch(0.45 0.045 257);
  padding: 0 0.15rem;
  margin-top: 1.5rem;
  flex-shrink: 0;
}

.sub {
  font-size: 0.6rem;
  color: oklch(0.45 0.045 257);
  text-align: center;
  max-width: 82px;
  line-height: 1.3;
  min-height: 1.5rem;
}

.warn { color: oklch(0.53 0.22 27); font-weight: 700; }

.stat {
  font-size: 1.4rem;
  font-weight: 900;
  color: oklch(0.21 0.034 264);
  margin: 0;
  text-align: center;
}
</style>
