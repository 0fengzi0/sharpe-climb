# Trust the reference book, penalise thin pools, use the gross budget

On top of the anchor-weight/QP-cap/prim-mom change:

- `REFERENCE` 55 → 100 (`strategy/joint-book.js`): in the joint
  mean-variance step, the head book's opinion is weighted more heavily
  against the whole-prefix opinion. The prefix opinion was pulling the
  book away from the execution layer's fresher repricing; raising the
  reference aversion improved the paired delta monotonically over
  35/55/80/100 and plateaued by 130.
- `SYM_DEPTH_BETA` 2.5 → 4.0 (`strategy/risk.js`): per-symbol depth
  shortfalls inflate that symbol's variance more in the stress
  covariance, so the QP sleeves size down in thin pools where impact
  costs bite. Monotone over 1.5/2.5/3.0/3.5/4.0, reversing at 4.5.
- `FINAL_SCALE` 1.2 (`strategy/index.js`): the joint book's mean gross
  sat near 0.53 against a cap of 1 and a floor of 0.5; scaling the
  final book by 1.2 uses more of the gross budget (mean gross 0.63)
  while turnover stays ~1.1x head.

In-sample (32 public paths, paired against the previous head): Sharpe
6.70 → 7.04, Δ̂ +0.338 (SE 0.113, ρ 0.987), Δ̂ at 2x costs +0.354,
mean gross 0.628, peek ic_hour 0.002. Split halves: +0.178 / +0.545;
even/odd paths: +0.308 / +0.351 — all positive. Without the gross
scale the same change is Δ̂ +0.307 (SE 0.084). These are in-sample
numbers and prove nothing about the check's fresh paths.
