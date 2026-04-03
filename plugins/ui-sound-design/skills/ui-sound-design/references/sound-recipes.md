# UI Sound Recipes

Self-contained implementations for common UI sounds using the Web Audio API. Each recipe uses a shared `getAudioContext()` singleton.

## Shared Context Setup

```javascript
let audioCtx = null;
function getAudioContext() {
  if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
  if (audioCtx.state === 'suspended') audioCtx.resume();
  return audioCtx;
}
```

---

## Click {#click}

Short noise burst through a bandpass filter for tactile feedback.

**Parameters:**
- `frequency`: 2000 (range 800–6000) — Higher creates sharper tones
- `Q`: 2 (range 0.5–10) — Higher yields tonal qualities
- `duration`: 0.05 (range 0.02–0.1) — Shorter produces crisper effects
- `volume`: 0.3 (range 0.1–0.6) — Keep subtle for frequent interactions

```javascript
function playClick({ frequency = 2000, Q = 2, duration = 0.05, volume = 0.3 } = {}) {
  const ctx = getAudioContext();
  const now = ctx.currentTime;

  const bufferSize = ctx.sampleRate * duration;
  const buffer = ctx.createBuffer(1, bufferSize, ctx.sampleRate);
  const data = buffer.getChannelData(0);
  for (let i = 0; i < bufferSize; i++) data[i] = Math.random() * 2 - 1;

  const source = ctx.createBufferSource();
  source.buffer = buffer;

  const filter = ctx.createBiquadFilter();
  filter.type = 'bandpass';
  filter.frequency.value = frequency;
  filter.Q.value = Q;

  const gain = ctx.createGain();
  gain.gain.setValueAtTime(volume, now);
  gain.gain.exponentialRampToValueAtTime(0.001, now + duration);

  source.connect(filter);
  filter.connect(gain);
  gain.connect(ctx.destination);
  source.start(now);

  source.onended = () => {
    source.disconnect();
    filter.disconnect();
    gain.disconnect();
  };
}
```

**Variations:**
- Soft click: `frequency 1200, Q 1, duration 0.06, volume 0.15`
- Hard click: `frequency 4000, Q 6, duration 0.03, volume 0.4`
- Keyboard click: `frequency 3500, Q 8, duration 0.025, volume 0.25`

---

## Toggle {#toggle}

Rising sine sweep for "on" state, falling for "off" state.

**Parameters:**
- `startFreq` / `endFreq`: 500/700 (on) or 700/500 (off) (range 300–1200)
- `duration`: 0.12 (range 0.08–0.2)
- `volume`: 0.25 (range 0.1–0.4)

```javascript
function playToggle(isOn = true, { duration = 0.12, volume = 0.25 } = {}) {
  const ctx = getAudioContext();
  const now = ctx.currentTime;

  const startFreq = isOn ? 500 : 700;
  const endFreq = isOn ? 700 : 500;

  const osc = ctx.createOscillator();
  osc.type = 'sine';
  osc.frequency.setValueAtTime(startFreq, now);
  osc.frequency.exponentialRampToValueAtTime(endFreq, now + duration);

  const gain = ctx.createGain();
  gain.gain.setValueAtTime(volume, now);
  gain.gain.exponentialRampToValueAtTime(0.001, now + duration);

  osc.connect(gain);
  gain.connect(ctx.destination);
  osc.start(now);
  osc.stop(now + duration + 0.01);
}
```

**Variations:**
- Minimal toggle: range 550–650, duration 0.08, volume 0.15
- Retro toggle: square wave, range 400–800, duration 0.1
- Smooth toggle: triangle wave, range 450–750, duration 0.15

---

## Hover {#hover}

Gentle high-frequency sine with fast fade, nearly subliminal.

**Parameters:**
- `frequency`: 2400 (range 1800–4000)
- `duration`: 0.06 (range 0.03–0.1) — Must be very short
- `volume`: 0.08 (range 0.03–0.15) — Keep very quiet

```javascript
function playHover({ frequency = 2400, duration = 0.06, volume = 0.08 } = {}) {
  const ctx = getAudioContext();
  const now = ctx.currentTime;

  const osc = ctx.createOscillator();
  osc.type = 'sine';
  osc.frequency.value = frequency;

  const gain = ctx.createGain();
  gain.gain.setValueAtTime(0.001, now);
  gain.gain.exponentialRampToValueAtTime(volume, now + 0.01);
  gain.gain.exponentialRampToValueAtTime(0.001, now + duration);

  osc.connect(gain);
  gain.connect(ctx.destination);
  osc.start(now);
  osc.stop(now + duration + 0.01);
}
```

**Variations:**
- Glass hover: `frequency 3200, duration 0.08, volume 0.06`
- Warm hover: triangle wave, `frequency 1800, duration 0.07, volume 0.1`

---

## Success {#success}

Ascending two-tone major third interval conveying a positive outcome.

**Parameters:**
- `baseFreq`: 523 (range 400–800) — C5 default
- `interval`: 1.25 (range 1.125–1.5) — Major third ratio
- `noteDuration`: 0.12 (range 0.08–0.2)
- `gap`: 0.08 (range 0.04–0.15) — Silence between notes
- `volume`: 0.3 (range 0.15–0.5)

```javascript
function playSuccess({ baseFreq = 523, interval = 1.25, noteDuration = 0.12, gap = 0.08, volume = 0.3 } = {}) {
  const ctx = getAudioContext();
  const now = ctx.currentTime;

  [0, 1].forEach((i) => {
    const freq = baseFreq * Math.pow(interval, i);
    const start = now + i * (noteDuration + gap);

    const osc = ctx.createOscillator();
    osc.type = 'sine';
    osc.frequency.value = freq;

    const gain = ctx.createGain();
    gain.gain.setValueAtTime(volume, start);
    gain.gain.exponentialRampToValueAtTime(0.001, start + noteDuration);

    osc.connect(gain);
    gain.connect(ctx.destination);
    osc.start(start);
    osc.stop(start + noteDuration + 0.01);
  });
}
```

**Variations:**
- Triumphant: three notes ascending a major triad (intervals 1, 1.25, 1.5)
- Gentle ding: single triangle note at 880 Hz, duration 0.3, volume 0.2
- Sparkle: sine at 1047 Hz, quick decay, add detuned oscillator

---

## Error {#error}

Low buzzy descending tone using sawtooth through lowpass filter.

**Parameters:**
- `startFreq`: 400 (range 200–600)
- `endFreq`: 200 (range 100–350)
- `filterFreq`: 1500 (range 800–3000)
- `duration`: 0.25 (range 0.15–0.4)
- `volume`: 0.25 (range 0.15–0.4)

```javascript
function playError({ startFreq = 400, endFreq = 200, filterFreq = 1500, duration = 0.25, volume = 0.25 } = {}) {
  const ctx = getAudioContext();
  const now = ctx.currentTime;

  const osc = ctx.createOscillator();
  osc.type = 'sawtooth';
  osc.frequency.setValueAtTime(startFreq, now);
  osc.frequency.exponentialRampToValueAtTime(endFreq, now + duration);

  const filter = ctx.createBiquadFilter();
  filter.type = 'lowpass';
  filter.frequency.value = filterFreq;
  filter.Q.value = 1;

  const gain = ctx.createGain();
  gain.gain.setValueAtTime(volume, now);
  gain.gain.exponentialRampToValueAtTime(0.001, now + duration);

  osc.connect(filter);
  filter.connect(gain);
  gain.connect(ctx.destination);
  osc.start(now);
  osc.stop(now + duration + 0.01);
}
```

**Variations:**
- Gentle error: sine wave, 350→250 Hz, duration 0.2, volume 0.15
- Critical error: sawtooth, 500→150 Hz, filterFreq 2500, two pulses with 0.1 s gap
- Validation error: triangle, 300→220 Hz, duration 0.15, volume 0.12

---

## Warning {#warning}

Mid-range double pulse signaling "pay attention" without negativity.

**Parameters:**
- `frequency`: 600 (range 400–900)
- `pulseDuration`: 0.08 (range 0.05–0.12)
- `gap`: 0.08 (range 0.05–0.12)
- `volume`: 0.25 (range 0.15–0.4)

```javascript
function playWarning({ frequency = 600, pulseDuration = 0.08, gap = 0.08, volume = 0.25 } = {}) {
  const ctx = getAudioContext();
  const now = ctx.currentTime;

  [0, 1].forEach((i) => {
    const start = now + i * (pulseDuration + gap);

    const osc = ctx.createOscillator();
    osc.type = 'triangle';
    osc.frequency.value = frequency;

    const gain = ctx.createGain();
    gain.gain.setValueAtTime(volume, start);
    gain.gain.exponentialRampToValueAtTime(0.001, start + pulseDuration);

    osc.connect(gain);
    gain.connect(ctx.destination);
    osc.start(start);
    osc.stop(start + pulseDuration + 0.01);
  });
}
```

**Variations:**
- Subtle warning: sine, 500 Hz, single pulse, duration 0.15, volume 0.15
- Urgent warning: triangle, 750 Hz, three pulses, gap 0.05
- Advisory tone: sine, 550 Hz, two pulses, long gap 0.15

---

## Notification {#notification}

Bell-like FM synthesis, distinctive and attention-grabbing without harshness.

**Parameters:**
- `frequency`: 880 (range 600–1400) — A5 default
- `modRatio`: 1.4 (range 1.2–3.0) — Higher = more metallic
- `modDepth`: 1500 (range 500–3000) — Higher = brighter
- `duration`: 0.4 (range 0.2–0.8)
- `volume`: 0.25 (range 0.15–0.4)

```javascript
function playNotification({ frequency = 880, modRatio = 1.4, modDepth = 1500, duration = 0.4, volume = 0.25 } = {}) {
  const ctx = getAudioContext();
  const now = ctx.currentTime;

  const modulator = ctx.createOscillator();
  const modGain = ctx.createGain();
  modulator.frequency.value = frequency * modRatio;
  modGain.gain.setValueAtTime(modDepth, now);
  modGain.gain.exponentialRampToValueAtTime(0.001, now + duration);

  const carrier = ctx.createOscillator();
  const carrierGain = ctx.createGain();
  carrier.frequency.value = frequency;
  carrierGain.gain.setValueAtTime(volume, now);
  carrierGain.gain.exponentialRampToValueAtTime(0.001, now + duration);

  modulator.connect(modGain);
  modGain.connect(carrier.frequency);
  carrier.connect(carrierGain);
  carrierGain.connect(ctx.destination);

  modulator.start(now);
  carrier.start(now);
  modulator.stop(now + duration + 0.01);
  carrier.stop(now + duration + 0.01);
}
```

**Variations:**
- Soft bell: `frequency 660, modRatio 1.2, modDepth 500, duration 0.6, volume 0.15`
- Alert ping: `frequency 1100, modRatio 2.0, modDepth 2000, duration 0.2, volume 0.3`

---

## Whoosh {#whoosh}

Filtered white noise with frequency sweep conveying movement and transition.

**Parameters:**
- `startFilterFreq`: 500 (range 200–2000)
- `endFilterFreq`: 4000 (range 2000–8000)
- `duration`: 0.2 (range 0.1–0.4)
- `Q`: 1 (range 0.5–5)
- `volume`: 0.2 (range 0.1–0.4)

```javascript
function playWhoosh({ startFilterFreq = 500, endFilterFreq = 4000, duration = 0.2, Q = 1, volume = 0.2 } = {}) {
  const ctx = getAudioContext();
  const now = ctx.currentTime;

  const bufferSize = ctx.sampleRate * duration;
  const buffer = ctx.createBuffer(1, bufferSize, ctx.sampleRate);
  const data = buffer.getChannelData(0);
  for (let i = 0; i < bufferSize; i++) data[i] = Math.random() * 2 - 1;

  const source = ctx.createBufferSource();
  source.buffer = buffer;

  const filter = ctx.createBiquadFilter();
  filter.type = 'bandpass';
  filter.frequency.setValueAtTime(startFilterFreq, now);
  filter.frequency.exponentialRampToValueAtTime(endFilterFreq, now + duration);
  filter.Q.value = Q;

  const attackEnd = now + duration * 0.3;
  const gain = ctx.createGain();
  gain.gain.setValueAtTime(0.001, now);
  gain.gain.exponentialRampToValueAtTime(volume, attackEnd);
  gain.gain.exponentialRampToValueAtTime(0.001, now + duration);

  source.connect(filter);
  filter.connect(gain);
  gain.connect(ctx.destination);
  source.start(now);

  source.onended = () => {
    source.disconnect();
    filter.disconnect();
    gain.disconnect();
  };
}
```

**Variations:**
- Quick swipe: `duration 0.1, startFilterFreq 1000, endFilterFreq 6000, volume 0.15`
- Heavy swoosh: `duration 0.3, startFilterFreq 200, endFilterFreq 2000, Q 2`
- Reverse whoosh: `startFilterFreq 4000, endFilterFreq 500, duration 0.2`

---

## Pop {#pop}

Short sine with rapid pitch drop creating a satisfying, percussive feel.

**Parameters:**
- `startFreq`: 1200 (range 600–2400)
- `endFreq`: 300 (range 100–600)
- `duration`: 0.06 (range 0.03–0.1)
- `volume`: 0.3 (range 0.15–0.5)

```javascript
function playPop({ startFreq = 1200, endFreq = 300, duration = 0.06, volume = 0.3 } = {}) {
  const ctx = getAudioContext();
  const now = ctx.currentTime;

  const osc = ctx.createOscillator();
  osc.type = 'sine';
  osc.frequency.setValueAtTime(startFreq, now);
  osc.frequency.exponentialRampToValueAtTime(endFreq, now + duration);

  const gain = ctx.createGain();
  gain.gain.setValueAtTime(volume, now);
  gain.gain.exponentialRampToValueAtTime(0.001, now + duration);

  osc.connect(gain);
  gain.connect(ctx.destination);
  osc.start(now);
  osc.stop(now + duration + 0.01);
}
```

**Variations:**
- Bubble pop: `startFreq 2000, endFreq 400, duration 0.08, volume 0.25`
- Deep pop: `startFreq 600, endFreq 100, duration 0.1, volume 0.35`
- Light tap: `startFreq 1500, endFreq 500, duration 0.04, volume 0.2`

---

## UISoundLibrary Class

Bundled class providing a single interface for all sounds with master volume control.

```javascript
class UISoundLibrary {
  constructor() {
    this._ctx = null;
    this._masterVolume = 1.0;
    this._enabled = true;
  }

  _getCtx() {
    if (!this._ctx) {
      this._ctx = new (window.AudioContext || window.webkitAudioContext)();
    }
    if (this._ctx.state === 'suspended') this._ctx.resume();
    return this._ctx;
  }

  _scale(volume) {
    return Math.min(volume * this._masterVolume, 0.8);
  }

  setVolume(v) { this._masterVolume = Math.min(Math.max(v, 0), 1); }
  mute()   { this._enabled = false; }
  unmute() { this._enabled = true; }

  click(opts)        { if (this._enabled) playClick({ ...opts, volume: this._scale((opts?.volume ?? 0.3)) }); }
  toggle(isOn, opts) { if (this._enabled) playToggle(isOn, { ...opts, volume: this._scale((opts?.volume ?? 0.25)) }); }
  hover(opts)        { if (this._enabled) playHover({ ...opts, volume: this._scale((opts?.volume ?? 0.08)) }); }
  success(opts)      { if (this._enabled) playSuccess({ ...opts, volume: this._scale((opts?.volume ?? 0.3)) }); }
  error(opts)        { if (this._enabled) playError({ ...opts, volume: this._scale((opts?.volume ?? 0.25)) }); }
  warning(opts)      { if (this._enabled) playWarning({ ...opts, volume: this._scale((opts?.volume ?? 0.25)) }); }
  notification(opts) { if (this._enabled) playNotification({ ...opts, volume: this._scale((opts?.volume ?? 0.25)) }); }
  whoosh(opts)       { if (this._enabled) playWhoosh({ ...opts, volume: this._scale((opts?.volume ?? 0.2)) }); }
  pop(opts)          { if (this._enabled) playPop({ ...opts, volume: this._scale((opts?.volume ?? 0.3)) }); }
}

// Usage
const sounds = new UISoundLibrary();
sounds.click();
sounds.toggle(true);
sounds.success();
sounds.notification();
sounds.setVolume(0.5);
```
