# Audio Rules — Formal Validation Rulebook

Rules for validating and reviewing Web Audio API UI sound code. Each rule has an ID, priority, description, and pass/fail examples.

## Priority Levels

| Priority | Meaning |
|----------|---------|
| **Critical** | Violations cause runtime errors, audio glitches, or resource leaks. Must fix. |
| **High** | Violations produce audibly wrong or wasteful output. Should fix. |
| **Medium** | Violations break best practices or produce suboptimal results. Fix when possible. |

---

## Critical — Context Management

### `context-singleton`

**Use a single AudioContext for the entire application.**

```javascript
// ✅ PASS
let audioCtx = null;
function getAudioContext() {
  if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
  if (audioCtx.state === 'suspended') audioCtx.resume();
  return audioCtx;
}

// ❌ FAIL
function playSound() {
  const ctx = new AudioContext(); // new context every call
}
```

### `context-resume-suspended`

**Always check for and resume a suspended AudioContext.**

```javascript
// ✅ PASS
const ctx = getAudioContext();
if (ctx.state === 'suspended') ctx.resume();

// ❌ FAIL
const ctx = getAudioContext();
// assumes context is running — silent on first interaction
```

### `node-cleanup`

**Disconnect nodes after playback ends.**

OscillatorNodes auto-disconnect after `stop()`. BufferSourceNodes do not — use `onended` to clean up.

```javascript
// ✅ PASS — BufferSource with cleanup
const source = ctx.createBufferSource();
const filter = ctx.createBiquadFilter();
const gain = ctx.createGain();
source.connect(filter);
filter.connect(gain);
gain.connect(ctx.destination);
source.start(now);
source.onended = () => {
  source.disconnect();
  filter.disconnect();
  gain.disconnect();
};

// ✅ PASS — Oscillator (auto-disconnects after stop)
osc.start(now);
osc.stop(now + duration + 0.01);

// ❌ FAIL — BufferSource without cleanup
source.connect(filter);
filter.connect(gain);
gain.connect(ctx.destination);
source.start(now);
// filter and gain nodes leak
```

---

## Critical — Envelope Safety

### `gain-no-zero-target`

**Never use `exponentialRampToValueAtTime(0, ...)`.**

```javascript
// ✅ PASS
gain.gain.exponentialRampToValueAtTime(0.001, now + duration);

// ❌ FAIL
gain.gain.exponentialRampToValueAtTime(0, now + duration);
```

### `gain-set-before-ramp`

**Always call `setValueAtTime()` before any ramp.**

```javascript
// ✅ PASS
gain.gain.setValueAtTime(volume, now);
gain.gain.exponentialRampToValueAtTime(0.001, now + duration);

// ❌ FAIL
gain.gain.exponentialRampToValueAtTime(0.001, now + duration);
// no setValueAtTime — ramp start is undefined
```

---

## High — Envelope & Scheduling

### `exponential-over-linear`

**Use `exponentialRampToValueAtTime` by default.**

```javascript
// ✅ PASS — natural decay
gain.gain.setValueAtTime(0.3, now);
gain.gain.exponentialRampToValueAtTime(0.001, now + 0.15);

// ⚠️ ACCEPTABLE — only for very short transitions
gain.gain.setValueAtTime(0.3, now);
gain.gain.linearRampToValueAtTime(0.001, now + 0.03);

// ❌ FAIL — linear for perceptible durations
gain.gain.setValueAtTime(0.3, now);
gain.gain.linearRampToValueAtTime(0.001, now + 0.2);
```

### `scheduling-capture-once`

**Capture `ctx.currentTime` once per sound function.**

```javascript
// ✅ PASS
const now = ctx.currentTime;
gain.gain.setValueAtTime(volume, now);
gain.gain.exponentialRampToValueAtTime(0.001, now + duration);
osc.start(now);
osc.stop(now + duration + 0.01);

// ❌ FAIL
gain.gain.setValueAtTime(volume, ctx.currentTime);
gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + duration);
osc.start(ctx.currentTime); // different time than above
```

### `stop-after-envelope`

**Schedule `osc.stop()` slightly after the gain envelope ends.**

```javascript
// ✅ PASS — 0.01s padding
gain.gain.exponentialRampToValueAtTime(0.001, now + duration);
osc.stop(now + duration + 0.01);

// ❌ FAIL — stop at same time as envelope end
gain.gain.exponentialRampToValueAtTime(0.001, now + duration);
osc.stop(now + duration);
```

---

## High — Sound Design

### `noise-for-percussion`

**Use white noise (BufferSource) for percussive, atonal sounds.**

Clicks, whooshes, and snare-like sounds should use filtered noise, not oscillators.

### `oscillator-for-tonal`

**Use oscillators for pitched, melodic sounds.**

Success chimes, toggles, notifications should use oscillators (possibly with FM synthesis).

### `filter-for-character`

**Apply filters to shape the frequency character of a sound.**

A bandpass on noise creates focused clicks. A lowpass on sawtooth tames harshness.

---

## Medium — Parameters

### `volume-max-0.8`

**Never set gain above 0.8.**

```javascript
// ✅ PASS
gain.gain.setValueAtTime(0.3, now);  // default
gain.gain.setValueAtTime(0.8, now);  // maximum

// ❌ FAIL
gain.gain.setValueAtTime(1.0, now);
gain.gain.setValueAtTime(0.95, now);
```

### `filter-Q-per-type`

| Category | Q Range | Rationale |
|----------|---------|-----------|
| Click | 0.5–10 | Low Q = soft, high Q = focused/tonal |
| Whoosh | 0.5–5 | Low Q for broad sweep |
| Error | 0.5–3 | Gentle filtering to tame sawtooth |
| Others | 0.5–5 | Safe general range |

Q above 15 causes audible ringing — never appropriate for UI sounds.

### `duration-per-type`

| Category | Duration | Volume | Filter Q | Attack | Key Constraint |
|----------|----------|--------|----------|--------|----------------|
| Click | 10–80ms | 0.1–0.6 | 0.5–10 | 0ms | Noise source, not oscillator |
| Toggle | 80–200ms | 0.1–0.4 | — | 0ms | Frequency sweep direction = state |
| Hover | 30–80ms | 0.03–0.08 | — | 5–15ms | Must be subliminal |
| Success | 200–500ms | 0.15–0.5 | — | 0ms | Ascending pitch interval |
| Error | 150–400ms | 0.15–0.4 | 0.5–3 | 0ms | Descending pitch, dark timbre |
| Warning | 150–350ms | 0.15–0.4 | — | 0ms | Double pulse pattern |
| Notification | 200–800ms | 0.15–0.4 | — | 0ms | FM synthesis for bell character |
| Whoosh | 100–400ms | 0.1–0.4 | 0.5–5 | — | Noise + filter frequency sweep |
| Pop | 30–80ms | 0.15–0.5 | — | 0ms | Rapid pitch drop, sine wave |

---

## Review Mode — Output Format

### Per-Finding

```
file:line — [rule-id] Description of the violation
```

**Example:**
```
sounds.js:42 — [gain-no-zero-target] exponentialRampToValueAtTime targets 0; use 0.001
sounds.js:15 — [context-singleton] new AudioContext() called inside playClick(); use singleton
sounds.js:78 — [volume-max-0.8] gain set to 0.95; maximum is 0.8
```

### Summary Table

```
| Priority | Pass | Fail | Rules Checked |
|----------|------|------|---------------|
| Critical | 3    | 2    | context-singleton, context-resume-suspended, node-cleanup, gain-no-zero-target, gain-set-before-ramp |
| High     | 4    | 1    | exponential-over-linear, scheduling-capture-once, stop-after-envelope, noise-for-percussion, oscillator-for-tonal, filter-for-character |
| Medium   | 2    | 1    | volume-max-0.8, filter-Q-per-type, duration-per-type |
```

### Suggested Fixes

For each failing rule, provide the corrected code inline. Group fixes by file when reviewing multiple files.
