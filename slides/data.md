# Precursor Window (Day −14 to Day −1)

<div class="grid grid-cols-12 gap-8 items-center mt-6">
  <div class="col-span-7 flex justify-center">
    <img src="/figures/precursor-window.svg" class="w-full max-w-[450px]" />
  </div>
  <div class="col-span-5 text-lg space-y-5">
    <div>
      <p class="font-bold accent">Window</p>
      <p class="text-base mt-1">14 days before each BSISO onset (Day −14 to Day −1).</p>
    </div>
    <div>
      <p class="font-bold accent">Grid</p>
      <p class="text-base mt-1">0°–25°N, 50°–100°E (11 × 21 = 231 OLR points/day).</p>
    </div>
  </div>
</div>

---

# Labeled Dataset: 55 BSISO Events

<div class="grid grid-cols-12 gap-8 items-center mt-6">
  <div class="col-span-7 flex justify-center">
    <img src="/figures/dataset-table.svg" class="w-full max-w-[470px]" />
  </div>
  <div class="col-span-5 text-lg space-y-5">
    <div>
      <p class="font-bold accent">55 Events (1979–2022)</p>
      <p class="text-base mt-1">29 Slow (0) and 26 Fast (1) across 37 monsoon years.</p>
    </div>
    <div>
      <p class="font-bold accent">14 Layers per Event</p>
      <p class="text-base mt-1">Each event is a stack of 14 daily OLR grids (11 × 21).</p>
    </div>
    <div>
      <p class="font-bold accent">Two Versions</p>
      <p class="text-base mt-1">Built separately for Raw OLR and OLR Anomalies.</p>
    </div>
  </div>
</div>

---

# How Logistic Regression Works on the Stack

<div class="grid grid-cols-12 gap-8 items-center mt-6">
  <div class="col-span-7 flex justify-center">
    <img src="/figures/lr-overlay.svg" class="w-full max-w-[490px]" />
  </div>
  <div class="col-span-5 text-lg space-y-5">
    <div>
      <p class="font-bold accent">Learned Weight Stack</p>
      <p class="text-base mt-1">Starts empty (0) and learns one weight per (day, lat, lon) cell from the 55 labeled events.</p>
    </div>
    <div>
      <p class="font-bold accent">Overlay & Sum</p>
      <p class="text-base mt-1">Multiplies each OLR cell by its matching weight and sums all 3,234 terms into one score <em>z</em>.</p>
    </div>
    <div>
      <p class="font-bold accent">Probability Output</p>
      <p class="text-base mt-1">Sigmoid maps <em>z</em> to P(Fast) between 0 and 1.</p>
    </div>
  </div>
</div>

---

# Input to scikit-learn & Regularization

<div class="grid grid-cols-12 gap-8 items-center mt-6">
  <div class="col-span-7 flex justify-center">
    <img src="/figures/sklearn-input.svg" class="w-full max-w-[480px]" />
  </div>
  <div class="col-span-5 text-lg space-y-5">
    <div>
      <p class="font-bold accent">Event Representation</p>
      <p class="text-base mt-1">Each event is a function of OLR across all <strong>3,234</strong> grid-day points (14 × 11 × 21).</p>
    </div>
    <div>
      <p class="font-bold accent">Why 2D Input?</p>
      <p class="text-base mt-1"><code>scikit-learn</code> expects <code>(samples × features)</code> = (55 × 3,234); the weighted sum is identical to the 3D stack.</p>
    </div>
    <div>
      <p class="font-bold accent">L2 Regularization (α)</p>
      <p class="text-base mt-1">With 3,234 weights and 55 events, L2 penalty prevents extreme weight on any single pixel.</p>
    </div>
  </div>
</div>

---

# Why Flattening Changes Nothing

<div class="grid grid-cols-12 gap-8 items-center mt-6">
  <div class="col-span-7 flex justify-center">
    <img src="/figures/math-equivalence.svg" class="w-full max-w-[480px]" />
  </div>
  <div class="col-span-5 text-lg space-y-5">
    <div>
      <p class="font-bold accent">Identical Math</p>
      <p class="text-base mt-1">Multiplying matching cells in a 3D stack gives the exact same sum as a 1D dot product <em>w · x</em>.</p>
    </div>
    <div>
      <p class="font-bold accent">Reversible Shape</p>
      <p class="text-base mt-1">After training, the 3,234 weights reshape right back onto the (14 × 11 × 21) India grid.</p>
    </div>
  </div>
</div>
