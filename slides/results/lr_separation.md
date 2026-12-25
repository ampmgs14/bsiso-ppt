# Linear Separation in (PC1, PC2)

<div class="grid grid-cols-12 gap-8 items-center mt-4">
  <div class="col-span-7 flex justify-center">
    <img src="/figures/results/lr_separation.png" class="max-h-[385px] w-auto rounded" />
  </div>
  <div class="col-span-5 space-y-4">
    <div>
      <p class="font-bold accent text-base">Decision Boundary (P = 0.5)</p>
      <p class="text-sm mt-1">Logistic Regression fits a single straight boundary across the two PCA coordinates: <em>z = w₁·PC1 + w₂·PC2 + b = 0</em>.</p>
    </div>
    <div>
      <p class="font-bold accent text-base">Clear Regime Tails</p>
      <p class="text-sm mt-1">Events right of P = 0.3 (strong positive PC1, dry basin) are predominantly Slow; events left of P = 0.7 (moist precursor) are predominantly Fast.</p>
    </div>
    <div>
      <p class="font-bold accent text-base">Transition Zone</p>
      <p class="text-sm mt-1">Moderate overlap sits between P = 0.3 and P = 0.7, showing why probabilistic output is more informative than a hard label.</p>
    </div>
  </div>
</div>
