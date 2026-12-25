# Out-of-Sample Probabilities (LOYO CV)

<div class="grid grid-cols-12 gap-8 items-center mt-4">
  <div class="col-span-7 flex justify-center">
    <img src="/figures/results/lr_sigmoid.png" class="max-h-[385px] w-auto rounded" />
  </div>
  <div class="col-span-5 space-y-4">
    <div>
      <p class="font-bold accent text-base">Unseen Monsoon Years</p>
      <p class="text-sm mt-1">Every point is predicted out-of-sample under 37-fold Leave-One-Year-Out cross-validation using only (PC1, PC2).</p>
    </div>
    <div>
      <p class="font-bold accent text-base">Calibrated Sigmoid Curve</p>
      <p class="text-sm mt-1">High-confidence upper tail (P &gt; 0.7) is purely Fast events, while the lower tail (P &lt; 0.3) is almost entirely Slow events.</p>
    </div>
    <div>
      <p class="font-bold accent text-base">LOYO Performance (2 PCs)</p>
      <p class="text-sm mt-1">Accuracy: <strong>0.636</strong> &nbsp;|&nbsp; ROC-AUC: <strong class="accent">0.719</strong> &nbsp;|&nbsp; Brier: <strong>0.215</strong></p>
    </div>
  </div>
</div>
