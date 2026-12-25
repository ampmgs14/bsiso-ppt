# Logistic Regression on the 14-Day Stack

<div class="grid grid-cols-12 gap-8 items-center mt-6">
  <div class="col-span-7 flex justify-center">
    <img src="/figures/data/lr-on-stack.svg" class="w-full max-w-[510px]" />
  </div>
  <div class="col-span-5 text-lg space-y-5">
    <div>
      <p class="font-bold accent">Learned Weight Stack</p>
      <p class="text-base mt-1">A transparent 14-layer weight stack (14 × 11 × 21) learns one weight per (day, lat, lon) cell across the 55 labeled events.</p>
    </div>
    <div>
      <p class="font-bold accent">Overlay &amp; Sum</p>
      <p class="text-base mt-1">Each event stack is multiplied cell-by-cell with the weight stack and summed into a single linear score <em>z</em>.</p>
    </div>
    <div>
      <p class="font-bold accent">Sigmoid Probability</p>
      <p class="text-base mt-1">The sigmoid function maps <em>z</em> into P(Fast) between 0 and 1, retaining the full physical grid structure.</p>
    </div>
  </div>
</div>
