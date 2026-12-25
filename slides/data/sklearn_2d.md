# Input to scikit-learn (2D Matrix)

<div class="grid grid-cols-12 gap-8 items-center mt-6">
  <div class="col-span-7 flex justify-center">
    <img src="/figures/data/sklearn-2d.svg" class="w-full max-w-[510px]" />
  </div>
  <div class="col-span-5 text-lg space-y-5">
    <div>
      <p class="font-bold accent">Why scikit-learn?</p>
      <p class="text-base mt-1">Provides L2 regularization (α) and cross-validation pipelines needed to prevent overfitting on 55 events.</p>
    </div>
    <div>
      <p class="font-bold accent">2D Input Requirement</p>
      <p class="text-base mt-1"><code>scikit-learn</code> accepts 2D arrays <code>(samples × features)</code>, so each 14-day stack is reshaped into one row of 3,234 OLR values (Day -14 to Day -1).</p>
    </div>
    <div>
      <p class="font-bold accent">Event Function</p>
      <p class="text-base mt-1">Each BSISO event is represented as a function of OLR across all 3,234 grid-day points.</p>
    </div>
  </div>
</div>
