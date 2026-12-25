# Leave-One-Year-Out ROC Curve

<div class="grid grid-cols-12 gap-8 items-center mt-4">
  <div class="col-span-7 flex justify-center">
    <img src="/figures/results/lr_roc.png" class="max-h-[385px] w-auto rounded" />
  </div>
  <div class="col-span-5 space-y-4">
    <div>
      <p class="font-bold accent text-base">Unseen Monsoon Skill (AUC = 0.719)</p>
      <p class="text-sm mt-1">Across 37 held-out monsoon summers, the 2-EOF OLR model ranks a Fast onset above a Slow onset ~72% of the time, well above random chance (0.500).</p>
    </div>
    <div>
      <p class="font-bold accent text-base">Forecast Hit vs False-Alarm Tradeoff</p>
      <p class="text-sm mt-1">At a ~35% false-alarm rate, the model detects ~77% of fast-propagating BSISO initiations from 14-day precursor OLR alone.</p>
    </div>
    <div>
      <p class="font-bold accent text-base">Subseasonal OLR-Only Baseline</p>
      <p class="text-sm mt-1">Confirms that the pre-onset Indian Ocean convective state holds genuine predictive skill even before adding dynamical fields.</p>
    </div>
  </div>
</div>
