# Why Dimensionality Reduction (PCA)?

<div class="mt-8 space-y-6 text-lg max-w-3xl">
  <div>
    <p class="font-bold accent">Why Not All 3,234 OLR Values?</p>
    <p class="text-base mt-1">With only 55 labeled events and 3,234 correlated grid-day pixels (p ≫ n), fitting all pixels directly captures daily weather noise alongside the large-scale BSISO signal.</p>
  </div>

  <div>
    <p class="font-bold accent">PC1: Maximum Variance Axis</p>
    <p class="text-base mt-1">PCA finds the single direction across the 3,234-D OLR space where the 55 events spread out the most, preserving the largest amount of basin-scale information.</p>
  </div>

  <div>
    <p class="font-bold accent">PC2: Orthogonal Contrast Axis</p>
    <p class="text-base mt-1">The second axis is perpendicular (90°) to PC1, capturing the largest remaining independent OLR contrast with zero overlap.</p>
  </div>

  <div>
    <p class="font-bold accent">Exploratory Goal</p>
    <p class="text-base mt-1">Projecting each 14-day stack onto the leading variance axes tests whether a small number of dominant Indian Ocean OLR modes can separate Fast from Slow regimes.</p>
  </div>
</div>
