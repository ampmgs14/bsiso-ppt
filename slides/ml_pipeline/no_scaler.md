# Why No StandardScaler on OLR Anomalies?

<div class="mt-8 space-y-6 text-lg max-w-3xl">
  <div>
    <p class="font-bold accent">Standard Practice vs Physical Data</p>
    <p class="text-base mt-1">Most <code>scikit-learn</code> pipelines standardize features by default to bring mixed variables (such as temperature, pressure, and wind) onto a common scale.</p>
  </div>

  <div>
    <p class="font-bold accent">Single Physical Unit</p>
    <p class="text-base mt-1">Here, all 3,234 features are OLR anomalies in the exact same physical unit (<code>W/m²</code>), so cross-unit rescaling is unnecessary.</p>
  </div>

  <div>
    <p class="font-bold accent">Preserving Spatial Variance</p>
    <p class="text-base mt-1">Dividing each grid point by its standard deviation (σ) inflates low-variance regions and downweights large convective anomalies over the Indian Ocean and Bay of Bengal.</p>
  </div>
</div>
