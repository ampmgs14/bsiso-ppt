# Why No StandardScaler on OLR Anomalies?

<div class="grid grid-cols-12 gap-8 items-center mt-6">
  <div class="col-span-7 flex justify-center">
    <img src="/figures/no-scaler.svg" class="w-full max-w-[490px]" />
  </div>
  <div class="col-span-5 text-lg space-y-5">
    <div>
      <p class="font-bold accent">Common Physical Unit</p>
      <p class="text-base mt-1">All 3,234 features are OLR anomalies in <code>W/m²</code>, so cross-unit scaling is unnecessary.</p>
    </div>
    <div>
      <p class="font-bold accent">Spatial Variance Matters</p>
      <p class="text-base mt-1">Dividing each grid point by its standard deviation inflates low-variance regions and downweights convective variability over the Bay of Bengal.</p>
    </div>
    <div>
      <p class="font-bold accent">LOYO CV Comparison</p>
      <p class="text-base mt-1">Without <code>StandardScaler</code>, ROC-AUC improves from 0.605 to 0.623 (full 3,234) and from 0.680 to 0.696 (5 PCs).</p>
    </div>
  </div>
</div>
