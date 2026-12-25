# Raw OLR vs OLR Anomaly

<div class="grid grid-cols-12 gap-8 items-center mt-4">
  <div class="col-span-7 flex justify-center">
    <img src="/figures/results/raw_vs_anomaly.png" class="max-h-[385px] w-auto rounded" />
  </div>
  <div class="col-span-5 space-y-4">
    <div>
      <p class="font-bold accent text-base">Anomalies Outperform Consistently</p>
      <p class="text-sm mt-1">Removing the 1979 to 2022 daily seasonal cycle raises LOYO ROC-AUC across every setup (0.481 to 0.623 full grid; 0.642 to 0.719 with 2 PCs).</p>
    </div>
    <div>
      <p class="font-bold accent text-base">Why Raw OLR Loses Skill</p>
      <p class="text-sm mt-1">Raw OLR is dominated by the background summer climatology (climatologically wet Bay of Bengal vs drier western basin), masking intraseasonal variability.</p>
    </div>
    <div>
      <p class="font-bold accent text-base">Isolating the BSISO Precursor</p>
      <p class="text-sm mt-1">Daily OLR anomalies remove the mean seasonal cycle, isolating the anomalous dry/moist Indian Ocean state linked to propagation regime.</p>
    </div>
  </div>
</div>
