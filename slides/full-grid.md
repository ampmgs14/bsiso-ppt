# Full Grid Input (55 × 3,234)

<div class="mt-8 space-y-6 text-lg max-w-3xl">
  <div>
    <p class="font-bold accent">3,234 Unknown Weights from 55 Events (p ≫ n)</p>
    <p class="text-base mt-1">Passing all 14 daily OLR grids directly forces Logistic Regression to fit 3,234 free weights using only 55 labeled events.</p>
  </div>

  <div>
    <p class="font-bold accent">Overfitting to Daily Grid Noise</p>
    <p class="text-base mt-1">Neighboring pixels are strongly correlated and contain daily weather noise, so the model memorizes noise unless heavily penalized (α = 10⁶).</p>
  </div>

  <div>
    <p class="font-bold accent">Leave-One-Year-Out Performance Plateaus</p>
    <p class="text-base mt-1">Even at optimal L2 regularization (α = 10⁶), skill stays modest because redundant grid points dilute the large-scale BSISO signal.</p>
  </div>

  <div class="pt-4 border-t border-gray-200 flex gap-10 text-base">
    <div><span class="text-gray-500">Accuracy</span><p class="text-xl font-bold mt-0.5">0.618</p></div>
    <div><span class="text-gray-500">ROC-AUC</span><p class="text-xl font-bold accent mt-0.5">0.623</p></div>
    <div><span class="text-gray-500">Brier Score</span><p class="text-xl font-bold mt-0.5">0.242</p></div>
  </div>
</div>
