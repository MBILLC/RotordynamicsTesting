# Dymola 2027x cross-tool regression of RotorDynamics: fixes, changes and results

Date: 2026-12-18. Library: RotorDynamics `main` at bb4345d plus **uncommitted** changes in 93 files (nothing committed or pushed; a branch is needed before committing). References: Modelon Impact. Harness: ModCheck 91b36a6 (Windows clone), Dymola 2027x driven from WSL.

## 1. Results

| Run | Checks | FAIL | Cases that don't run |
|---|---|---|---|
| Examples (11 cases), before this work | 127/204 | 16 | 3 |
| Examples, final | **203/205** | 2 (tolerance artefact, §5) | 0 |
| TestModels (177 cases), final | **2786/2887** | 101 in 33 cases (triaged in §5) | 0 |

Every Example and TestModel now translates and simulates in Dymola. Reports:
`RotordynamicsTesting/Testing/Resources/HtmlReports/Dymola_Examples_final_20261218/index.html` and `.../Dymola_TestModels_final_20261218/index.html`.

## 2. Model fixes for Dymola rejections (RotorDynamics repo)

| Problem in Dymola | Fix | Files |
|---|---|---|
| Discontinuous Ramp derivative differentiated ("differentiated if-then-else was not continuous") | `Modelica.Blocks.Sources.Ramp` → `RotorDynamics.Sources.SmoothRamp` with the same modifiers, wherever Dymola differentiates the ramp | SpiralBevelDriveDemo (wRamp **and tauRamp**), TwoStageGearboxDemo, and 29 TestModels (the gear-mesh, bevel, hypoid, rack-pinion, worm, reversal and no-load-loss checks) |
| **SmoothRamp itself**: its clipped internal clock `tau` has a derivative jump at `startTime + duration`; an `exact` Speed source differentiates the output twice and pulls `der(tau)` in | `tau` removed; the branches use `time` directly, with unclipped normalized corner times `x1`, `x2`. The output is mathematically identical; verified on Impact: the 80 other SmoothRamp cases pass **1566/1566 at rtol factor 1** against their references | `Sources/SmoothRamp.mo` |
| `sum(... for i)` in a `smoothOrder` function ("Cannot handle unexpanded expression with iterators") | Horner form of the worm friction quartic | `Interfaces/PartialLubricatedMesh.mo` |
| Redeclare written as an element in the class body | Moved into the `extends CrossedHelicalMesh(...)` modifier | `Components/WormMesh.mo` |
| Unconnected top-level flange: Dymola adds `flow = 0` on top of the sensor's own flow equations, so the model is structurally singular | A nested `PrescribedMotion` model (inputs → flange potentials) drives the sensor flange | AngleSensorCheck, AccelerationSensorCheck, SupportAccelerationSensorCheck, SupportDisplacementSensorCheck |
| No equation for the spin angle (since `placeLine` was removed) | A zero-speed `Sources.Speed(exact = true, pinLateral = false)` spin anchor at bearing1.flange_a | MomentLeverArm |
| Integer with `fixed = true` and an initial algorithm (over-specified) | `fixed = true` dropped | GearMeshTorqueReversalCheck |
| ClutchAdapter `rotational` is final: fixed start values cannot be set from outside | Not set (Impact value 0 = Dymola default) | ClutchedGearboxReversalCheck |

## 3. Initialization (your rule: Impact t=0 value as fixed start value)

- **Before:** 86 of 156 models produced Dymola's "initial conditions are not fully specified".
- **After:** 11 models. In all of them, the Impact value at t=0 is 0, which is also Dymola's assumed value, so the two tools start from the same state.
- **Method.**
  - Impact was run to t = 1e-6 s at rtol 1e-8 for each model. Protected variables were read with `include_protected_variables`.
  - Each value went in as a `start = …, fixed = true` modifier. Single array elements use `fixed = {true, false}` arrays.
  - For inherited components, the modifier goes on the base model. A derived model with a different value overrides it in its `extends(...)`.
  - 64 models were edited by script, plus BearingAndShafts, MultiBodyMountReaction, MomentLeverArm and CarrierPostCheck by hand.
- **Values that are not 0:**
  - MultiBodyMountReaction: `clampB.flange.t[2] = 0.1045`.
  - GearTrainPoseCheck, TwoStageGearboxDemo(3D), GearboxToothFaultDemo(3D), GearMeshExcitationCheck, GearMeshGeometryCheck and GearMeshFrictionVibrationCheck: `gear.flange_a.phi` and `gear.r_c` of 1e-6 to 4e-3.
- **Derived models where the inherited fixed values over-specify initialization.** Their `extends` releases the base's values again with `fixed = false`:
  - the steady-state models GearMeshRatioSteadyInitCheck, PlanetarySteadyInitCheck and GearboxToothFaultSteadyStartDemo;
  - HelicalAxialModeCheck, which releases `gear2.flange_a.theta`.
- **Judgment call to check: CouplingReactionTorque.** Impact's t=0 value is a rotor tilt of **−1.5 rad (86°)**, an artefact of an underdetermined initialization; the end state is the same in both tools. I did **not** copy that value in. Instead the rotor's lateral states are fixed at 0, and the Impact reference was re-stored. The case now passes all 28 checks in Dymola.
- **The 11 models still warning:**
  - `InertialFlexibleShaft.lumpedMass` and `*Sensor.v`: protected, so a fix would have to go into the component.
  - `DoubleHelicalReversalCheck.dz`: a binding, not a state.
  - ClutchAdapter: final.
  - All have Impact value 0, so the same start in both tools.
- **Not addressed:** 16 models still report start-less **iteration variables** of the initialization problem (for example `gearMesh.delta_c`, `sigma`, `inContact`).

## 4. Impact references and case list (RotordynamicsTesting clone)

- **Re-stored references.** 149 cases were re-stored at the case rtol, with every case at rtol ≤ 1e-8. They are the cases whose models (or base models) changed: init fixes, SmoothRamp swaps, WormMesh users and the sensor/MomentLeverArm fixes. PlanetaryOverhungSmoke_NoBacklash is an expected failure and has no reference.
- **Backup** of the old references: `Testing/Resources/ReferenceResults_backup_20261218/`.
- **rtol 1e-7 → 1e-8** in `regression_cases.yaml` for 5 cases: GearMeshExcitationCheck, GearboxToothFaultDemo, GearMeshRippleTorqueCheck, TwoStageGearboxDemo and GearboxToothFaultSteadyStartDemo.
- **GearboxToothFaultSteadyStartDemo** (your instruction): reference at **rtol 1e-10**, comparison capped at **max_rtol 1e-9**. The reason is documented above the case in the YAML.

  | Dymola rtol | max `F_loa` deviation (% of range) |
  |---|---|
  | 1e-6 | 12.8 % |
  | 1e-8 | 3.5 % |
  | 1e-9 | 0.3 % |
  | 1e-10 | 1e-4 % |

  - The deviation comes from the lightly damped ramp-in transient (t = 0.018–0.037 s). Impact is already converged at 1e-8.
  - At 1e-9 the case passes **8/8 at the default 1 % tolerance, so `F_loa` was not widened**. A 1e-8 comparison would have needed about 5 %, which would hide real changes in that transient.
- CouplingReactionTorque and the two SpiralBevelDriveDemo cases were re-stored again after their last edits.
- `Dymola/regression_cases_rotordynamics_dymola.yaml` was regenerated from the updated case list.

## 5. Remaining FAILs (final run), triaged

Re-running each failing case at `--rtol-factor 1` separates tolerance artefacts from real differences.

| Class | Cases | Evidence |
|---|---|---|
| **Tolerance artefact of the 100× check factor** (pass at rtol factor 1) | PlanetaryGearboxDemo(+_FloatingSun) a_sensor, BearingAndShafts, RingModeFrequencyCheck, PlanetarySequentialSidebandCheck(+_RigidRim), PlanetaryThreePlanetCheck, GearMeshFrictionCheck + 5 variants, CouplingMisalignmentCheck_off50um/_off800um, LubricatedSpurStageCheck_L2, GearMeshSteadyInitCheck | e.g. a_sensor 0.02 % at rtol 1. Options: `max_rtol` per case, as for SteadyStart |
| **ModCheck Dymola-backend bug: modifiers leak between cases of one model** | MomentLeverArm_L2_200mm, _Lb_60mm, _L3_20mm, _L3_300mm | Each passes 4/4 when run alone. In the batch, `d_lever` = 0.28 m = L_b 0.06 + L2 0.2 carried over from the previous case. Cause: `dymola_source.py` re-translates only when compiler flags change, and `simulateExtendedModel(initialNames=…)` values persist in the translated model. Fix: re-translate (or reset the earlier runtime names to their defaults) when the case or its modifier set changes |
| **ModCheck Dymola-backend bug: expected-failure text** | PlanetaryOverhungSmoke_NoBacklash | Dymola does stop with "BOTH flanks penetrated at once" at t = 1.35e-5 s (seen in `dslog.txt`), but the harness matches against the translation log, so the regex misses |
| Chattering zero-backlash control: not reproducible across tools by design | GearMeshBacklashCheck_NoBacklash | Impact 2 separations, Dymola 0 (b_eff = 0; see the rotordynamics-library skill §3.1) |
| 0/1 indicators that switch on a tie | PlanetarySidebandCheck gamma_r/gamma_s[2..4] | The indicators are reversed between the tools; needs a look at how gamma is defined |
| Start-up edge of a ratio quantity | PlanetaryFaultSignature_Sun/Planet/RingTooth loadShare1, loadShareSpread | Spikes at t < 5 ms only (< 2 % of samples); the end values agree exactly. A ratio of forces that are near 0 at start-up is ill-conditioned (regression-testing skill §12d) |
| Residual-level steady-state quantities | RackPinion*ReversalCheck(+_drawn, _PinionBelow) err_gap (-1.67e-6 vs 1.7e-11), CrossedHelicalMeshCheck_niemann238_frictionless P_residual_rel (-1.8e-3 vs -9.1e-4) | Quantities at noise level; the tolerance is absolute-relative on a ~0 value |
| Local transient differences | GearMeshOrbitInvarianceCheck F_1 (6 % at t ≈ 0.087 s), GearMeshFrictionReversalVariantsCheck lossPower (2.6 % at the reversal, t = 0.543 s), PlanetaryMeshPhasingCheck F_sun (0.06 %) | Not yet investigated: candidates for the same rtol study as SteadyStart |

## 6. Open items and decisions for you

1. **Commit**: create a branch off `main` and commit the 93 RotorDynamics files, plus the case list, the Dymola case list and the re-stored references in RotordynamicsTesting. Nothing has been committed.
2. **ModCheck**: the two Dymola-backend bugs in §5 (modifier leakage, expected-failure log). Not fixed, because it is the shared harness.
3. **CouplingReactionTorque**: is fixing the rotor at 0, instead of copying Impact's −1.5 rad, the intended reading of your rule?
4. Per-case `max_rtol` for the tolerance-artefact cases, or accept them.
5. A component-level init fix in `InertialFlexibleShaft` and the sensors (protected states) is possible, but it changes many references.
6. The iteration-variable warnings in 16 models.
7. Skills and memory: the regression-testing and rotordynamics-library skills should get these lessons (Dymola zeroes top-level flows; SmoothRamp clipped-clock trap; modifier leakage in the Dymola backend).

## 7. Where things are

- Throwaway Impact workspace `rd-xtool-dymola`: deleted after the run.
- Dymola debug scripts: `C:\\Users\\HubertusTummescheit\\AppData\\Local\\Temp\\rd_dbg\\` (`initscan.py`, `dbg2.py`).
- Impact t=0 values: `/tmp/claude-1000/s/936273525393/scratchpad/t0_values.json` and `t0_left.json` (scratch, may be cleared).

## 8. Follow-up, 2026-12-18 afternoon

Owner decisions on §6:

- **CouplingReactionTorque** (item 3): confirmed. The lateral rotor states stay fixed at 0.
- **ModCheck** (item 2): both Dymola-backend bugs fixed on ModCheck branch
  `fix/dymola-runtime-modifier-leak` (`backends/dymola_source.py`):
  - *Modifier leakage.* The source now remembers which runtime names (`simulateExtendedModel`
    `initialNames`) and imported start values (`importInitial`, linearization) the last run of a
    problem string carried, and translates again when the next case of the same problem would
    inherit one it does not set itself.
  - *Expected-failure text.* A failed case's error now carries the tail of `dslog.txt`, where Dymola
    writes the model's assert; `dslog.txt` is removed before every case so a stale one is never quoted.
  - Verified: the 7 MomentLeverArm cases plus PlanetaryOverhungSmoke_NoBacklash in one batch went
    from 16/29 to **29/29**; the expected-failure case now matches "BOTH flanks penetrated at once"
    at t = 0.011 s. The offline acceptance tests (`compiler_options_acceptance.py`, 6 new checks;
    `expect_failure_acceptance.py`) pass. ModCheck's own Dymola suites give the same 3 FAILs with and
    without the change (Dym_Pendulum 1.4e-4, Dym_Linearize_HeatingSystem_nonlinear B), so they predate it.
  - With these fixes, 5 of the 101 TestModels FAILs in §5 are gone (MomentLeverArm ×4,
    PlanetaryOverhungSmoke_NoBacklash).
- **PlanetaryGearboxDemo, _FloatingSun** (item 4): reference 10× tighter, rtol 1e-8 → 1e-9, in
  both case lists, and re-stored in Impact. Impact's own check at the normal ×100 (1e-7) then failed
  `a_sensor` against the tighter reference (error 0.43) and passed 31/31 at 1e-8, so both cases carry
  `max_rtol: 1.0e-8`. Dymola: 62/62 at 1e-7 and at the 1e-8 cap. Old references in
  `ReferenceResults_backup_20261218b/`.
- **GearMeshOrbitInvarianceCheck** (§5, 6 % on `F_1`): the tolerance study found no convergence.
  With backlash on, the mesh separates ~35 times between 0.055 and 0.09 s; up to 0.073 s Impact and
  Dymola agree on every separation to the microsecond, after it the separations drift, and Dymola
  disagrees with itself between rtol 1e-10 and 1e-11 by 2226 N of `F_1[2]`.
  | Dymola rtol | 1e-8 | 1e-9 | 1e-10 | 1e-11 |
  |---|---|---|---|---|
  | `F_1[2]` funnel error (N), whole run | 897 | 1547 | 174 | 1304 |
  | max `F_1[2]` deviation from 0.12 s on (N, of ~3300) | 0.72 | 0.07 | 0.01 | 0.03 |

  The ring-down after the ramp ends (0.1 s) takes 20 ms. Owner decision: compare from 0.12 s on
  (`skip_initial_fraction: 0.6`, documented in the case list) and correct the model comment, which
  still said the ramped load keeps the mesh on one flank. Dymola: 16/16.
- **Commit** (item 1): done on branch `dymola-crosstool-2026-12` in RotorDynamics and
  RotordynamicsTesting, not pushed.

## Copyright

Copyright © 2026 Model Based Innovation LLC. All rights reserved.
