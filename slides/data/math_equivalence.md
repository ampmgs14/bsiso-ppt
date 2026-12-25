# Why Flattening Changes Nothing

<div class="grid grid-cols-12 gap-8 items-center mt-6">
  <div class="col-span-7 flex justify-center">
    <img src="/figures/data/math-equivalence.svg" class="w-full max-w-[490px]" />
  </div>
  <div class="col-span-5 text-lg space-y-5">
    <div>
      <p class="font-bold accent">Identical Weighted Sum</p>
      <p class="text-base mt-1">Multiplying matching cells in a 3D stack gives the exact same scalar score as a 1D dot product <em>w · x</em> (400 = 400).</p>
    </div>
    <div>
      <p class="font-bold accent">Spatial Neighbors Stay Intact</p>
      <p class="text-base mt-1">Even though neighbors like 10 and 30 sit apart after flattening, Logistic Regression sums every <em>wᵢxᵢ</em> independently of column order. Co-varying pixels across the 55 events still learn coherent spatial weights.</p>
    </div>
    <div>
      <p class="font-bold accent">Reversible Mapping</p>
      <p class="text-base mt-1">After fitting, the 3,234 learned weights reshape directly back onto the (14 × 11 × 21) Indian monsoon grid.</p>
    </div>
  </div>
</div>
