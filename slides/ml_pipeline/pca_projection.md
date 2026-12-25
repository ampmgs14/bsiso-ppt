# Projecting One Event onto PC1 and PC2

<div class="grid grid-cols-12 gap-8 items-center mt-4">
  <div class="col-span-6 flex justify-center">
    <img src="/figures/ml_pipeline/pca.png" class="max-h-[385px] w-auto rounded" />
  </div>
  <div class="col-span-6 space-y-4">
    <div>
      <p class="font-bold accent text-base">Example: Event 1979-06-01</p>
      <p class="text-sm mt-1">Each dot is one BSISO event centered around the 55-event mean (+), projected onto two rotated PCA axes.</p>
    </div>
    <div>
      <p class="font-bold accent text-base">PC1 = +31.0 (Max Variance)</p>
      <p class="text-sm mt-1">Perpendicular drop onto the PC1 axis gives this event's coordinate along the direction of largest spread.</p>
    </div>
    <div>
      <p class="font-bold accent text-base">PC2 = +11.2 (90° Orthogonal)</p>
      <p class="text-sm mt-1">Perpendicular drop onto PC2 captures the remaining independent offset. In full 3,234-D space, every event compresses to one (PC1, PC2) pair.</p>
    </div>
  </div>
</div>
