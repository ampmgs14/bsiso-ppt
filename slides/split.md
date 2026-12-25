# Train-Test Split: Leave-One-Year-Out

<div class="grid grid-cols-12 gap-8 items-center mt-6">
  <div class="col-span-7 flex justify-center">
    <img src="/figures/loyo-split.svg" class="w-full max-w-[490px]" />
  </div>
  <div class="col-span-5 text-lg space-y-5">
    <div>
      <p class="font-bold accent">Leave-One-Year-Out (37 Folds)</p>
      <p class="text-base mt-1">Hold out one entire monsoon year for testing and train on the remaining 36 years; repeat across all 37 years (all 55 events).</p>
    </div>
    <div>
      <p class="font-bold accent">Why Not 5-Fold Stratified?</p>
      <p class="text-base mt-1">Multiple BSISO events occur in the same summer. Random splits place one in train and another in test, leaking shared seasonal background.</p>
    </div>
    <div>
      <p class="font-bold accent">No Leakage</p>
      <p class="text-base mt-1">Scaling and PCA are fit strictly on the 36 training years inside every fold.</p>
    </div>
  </div>
</div>
