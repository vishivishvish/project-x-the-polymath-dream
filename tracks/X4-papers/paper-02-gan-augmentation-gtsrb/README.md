# Paper #2: GAN-based augmentation for traffic-sign recognition (MSc thesis recreation)

**Status (31 Dec 2026):** audit and plan done. Phase 1 (code port + baselines) was started and then deliberately paused by Vishnu before any training ran, to save Grok Bot usage. **No experimental results exist yet.** Anyone (human, Claude, or another agent) can pick this up from here.

- Full build plan: [PLAN.md](PLAN.md)
- Original 2019 code (unchanged, for reference): [original-2019-code/](original-2019-code/)

## Background

- Vishnu's MSc (Heriot-Watt University, Dubai campus, ~2019; subjects incl. Machine Learning, Software Engineering, Big Data Analytics) thesis: *Image Dataset Augmentation for Autonomous Vehicles with Generative Adversarial Networks*.
- It was never properly published. On 31 Dec 2026 Vishnu decided to recreate it as a **new arXiv paper**, his Paper #2 (Paper #1: arXiv:2602.19655, see [../README.md](../README.md)).
- **No written thesis, report or slides survive.** The only source is a Dropbox folder (341 MB): https://www.dropbox.com/scl/fo/id6kdpb89jeo1x5vf1lph/ALEeur5BzPUfp6EJsXfjU0I?rlkey=vh2wja9xlrjp28ernw7zsbngl&dl=0 (use `dl=1` to download as zip). Contents: `Project Code/` (5 .py files, copied here), `GTSRB Dataset/` (312 MB zip, not committed), `Result Screenshots/` (34 sample-grid PNGs, 28 MB, not committed).
- Vishnu's instruction: start from whatever files exist, and fill every gap by creating things from scratch, to publish a final new paper.

## Audit findings (summary; details in PLAN.md)

- `main.py`, `model.py`, `ops.py`: TensorFlow 1 DCGAN = **carpedm20/DCGAN-tensorflow** (MIT, (c) 2016 Taehoon Kim), closest to commit `529950a` (17 Jul 2018). Only changes: epoch default 25 to 50, re-wrapped args, one unused duplicate function. `utils.py` is imported but missing; restore it from that commit. Flags still default to celebA.
- `cnn.py`: Keras GTSRB classifier following the GeeksforGeeks tutorial "OpenCV and Keras | Traffic Sign Classification for Self-Driving Car". Notebook export; does not run as saved. Grayscale + histogram equalisation, 32x32, ImageDataGenerator (shift/zoom/shear/rotation), conv 60-60-30-30, dense 500, dropout 0.5, 43 outputs, 10 epochs x 2000 steps, batch 50. Uses the Udacity pickle split (34,799 / 4,410 / 12,630).
- `contrast.py`: only CLAHE on the L channel is actually saved (other steps computed then discarded); overwrites `data/blueCircle/` in place.
- 2019 pipeline: CLAHE, then two **unconditional** DCGANs (red signs, blue signs; 64x64, batch 64, Adam 2e-4, beta1 0.5, z=100), trained to epoch 45 (red) and 65 (blue), plus a separate classifier. **Nothing ever fed GAN images into the classifier, and no accuracy numbers exist.** That missing experiment is the paper.
- Red/blue class lists were not recorded (blue likely GTSRB classes 33-40). Ask Vishnu if he remembers.
- Central design problem: unconditional group GANs produce unlabelled images, so a labelling strategy is needed (per-class GAN, class-conditional GAN, or pseudo-labels).
- Credit in the paper: carpedm20 DCGAN (MIT), the GeeksforGeeks tutorial, GTSRB (Stallkamp et al. 2011). Check GTSRB redistribution terms before publishing sample images.

## Decisions so far

| Decision | Status |
|---|---|
| Authorship | **Sole author: Vishnu Subramanian** (decided 31 Dec 2026) |
| arXiv endorsement | Vishnu is already an arXiv author (Paper #1, arXiv:2602.19655). Under the Jan 2026 policy, auto-endorsement applies within the same endorsement domain, so confirm Paper #1's category vs. target cs.CV (cross-list cs.LG). |
| Framing | Proposed default: *reproduction and extension* of the 2019 thesis, reporting honestly whether GAN augmentation helps (null results are fine). |
| Experiment set | Proposed: no-aug, classic aug, original red/blue DCGAN, class-conditional GAN, classic+generative; full data and low-data/rare-class regimes; 3 seeds; overall/macro/rare-class accuracy + FID. |
| Affiliation (Great Learning vs Independent Researcher) | **Open** |
| Scope (31 Dec 2026) | Stay close to original AV goal: rare-sign regime + hard-conditions robustness test; detection on GTSDB optional/future work. 2027 extensions **in scope**: diffusion models and procedural generation written by coding LLMs. See PLAN.md section 14. |
| Release code publicly on GitHub | **Open** |
| Whether to name Heriot-Watt / supervisor (e.g. acknowledgements) | **Open** |
| Compute | Grok Bot box is CPU-only (8 cores, 15 GB RAM, no GPU): ~0.38 s/DCGAN step (~36 min for 65 epochs on blue set), ~7.5 min per classifier run. Full matrix ~1-2 days CPU. A GPU (Colab/Kaggle/local) would be much faster. |

## Next steps (ordered; see PLAN.md section 12 for estimates)

1. Port DCGAN + classifier to PyTorch (keep 2019 hyperparameters as a faithful config; document deviations); restore `utils.py` behaviour.
2. Rebuild red/blue GAN training sets from GTSRB with CLAHE; build a low-data/rare-class split.
3. Retrain red/blue DCGANs; compare with 2019 screenshots; compute FID.
4. Classifier baselines (no-aug, classic aug), 3 seeds.
5. Build the GAN-to-classifier augmentation link (class-conditional GAN), plus the diffusion model and the LLM-written procedural renderer (PLAN.md section 14).
5b. Build the hard-conditions robustness test set (blur, fog, low light, noise, occlusion).
6. Full experiment matrix; tables and figures. Never fabricate numbers.
7. Write the paper in LaTeX (outline and verified related work in PLAN.md sections 9-10).
8. Vishnu reviews, picks licence, and submits himself.
