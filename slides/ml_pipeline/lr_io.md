# Logistic Regression: Input and Output

<div class="grid grid-cols-12 gap-8 items-center mt-5">
  <div class="col-span-7 flex justify-center">
    <img src="/figures/ml_pipeline/lr-io.svg" class="w-full max-w-[510px]" />
  </div>
  <div class="col-span-5 space-y-4">
    <div>
      <p class="font-bold accent text-base">Input (55 × 2)</p>
      <p class="text-sm mt-1">Each 14-day BSISO precursor enters as two orthogonal PCA coordinates (PC1, PC2), fit strictly on the 36 training years per fold.</p>
    </div>
    <div>
      <p class="font-bold accent text-base">Linear Model (3 Parameters)</p>
      <p class="text-sm mt-1">Instead of 3,234 noisy weights, Logistic Regression learns only <em>w₁</em>, <em>w₂</em>, and intercept <em>b</em> with L2 regularization (α = 10).</p>
    </div>
    <div>
      <p class="font-bold accent text-base">Probabilistic Output</p>
      <p class="text-sm mt-1">Sigmoid maps <em>z</em> to P(Fast) ∈ [0, 1] for every held-out monsoon year, giving both a regime prediction and confidence.</p>
    </div>
  </div>
</div>
