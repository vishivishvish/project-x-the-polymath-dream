# Plan: recreating the MSc thesis as a new arXiv paper

Working title of the thesis: *Image Dataset Augmentation for Autonomous Vehicles with Generative Adversarial Networks* (Heriot-Watt University, Dubai, about 2019).
Status: audit and build plan, 31 Dec 2026. No experiments beyond a timing smoke test have been run, and this document reports no results.

## 1. Inventory of the source files

Downloaded from the public Dropbox folder into `/workspace/project-x/thesis-arxiv/source/` and unzipped. The same zip (identical MD5) was already on the box at `/workspace/msc-thesis/`, but that copy has no GTSRB folder.

| Path | Size | What it is |
|---|---|---|
| `thesis.zip` | 341 MB | The downloaded Dropbox archive |
| `Project Code/main.py` | 4.3 KB | DCGAN entry point and flags (TensorFlow 1.x) |
| `Project Code/model.py` | 20.2 KB | DCGAN class: generator, discriminator, losses, training loop |
| `Project Code/ops.py` | 5.0 KB | Layers: conv, deconv, batch norm, lrelu, linear |
| `Project Code/cnn.py` | 6.1 KB | Keras traffic-sign classifier, exported from a notebook |
| `Project Code/contrast.py` | 1.4 KB | Contrast and CLAHE preprocessing script |
| `GTSRB Dataset/gtsrb-german-traffic-sign.zip` | 312 MB | Kaggle-style GTSRB bundle |
| `GTSRB Dataset/{Train,Test,Meta}.tar` + `.csv` | | The official GTSRB layout, unpacked to `GTSRB Dataset/extracted/` |
| `Result Screenshots/Generated Signs/{Red,Blue} Signs/` | 8 PNGs | red-17, red-25, red-33, red-47, blue-1, blue-12, blue-32, blue-85 |
| `Result Screenshots/Training Progress/Red Signs/` | 9 PNGs | epochs 1, 2, 3, 5, 10, 20, 30, 40, 45 |
| `Result Screenshots/Training Progress/Blue Signs/` | 17 PNGs | epochs 1, 2, 3, 5, 8, 10, 15, 20, 25, 30, 35, 40, 45, 50, 55, 60, 65 |

Missing: `utils.py` (imported by main.py, model.py and ops.py), any checkpoints, logs, generated-image folders, the prepared GAN training folders (for example `data/blueCircle/`), any classifier weights or outputs, and any written thesis, report or slides.

### Dataset
- GTSRB has 43 classes. Train.csv lists 39,209 training images and Test.csv lists 12,630 test images. Image sizes range from 25x25 to about 266x232.
- `extracted/` holds the training images in folders `0/` to `42/`, the 12,630 test images loose in the root, 43 class templates (`0.png` to `42.png`, 100x100 RGBA), an empty `GT-final_test.csv`, and two lock files.
- Training counts per class: 0:210, 1:2220, 2:2250, 3:1410, 4:1980, 5:1860, 6:420, 7:1440, 8:1410, 9:1470, 10:2010, 11:1320, 12:2100, 13:2160, 14:780, 15:630, 16:420, 17:1110, 18:1200, 19:210, 20:360, 21:330, 22:390, 23:510, 24:270, 25:1500, 26:600, 27:240, 28:540, 29:270, 30:450, 31:780, 32:240, 33:689, 34:420, 35:1200, 36:390, 37:210, 38:2070, 39:300, 40:360, 41:240, 42:240.
- The classes are imbalanced by about 10:1 (2,250 down to 210).
- `cnn.py` uses the pickled split instead: train 34,799, validation 4,410, test 12,630, all 32x32x3. That is the standard Udacity "traffic-signs-data" pickle release, here pulled from `bitbucket.org/jadslim/german-traffic-signs`.
- The tars and CSVs came out of the zip with no read permission (`----------`). I ran `chmod u+rw` on them.

### Screenshots
- Every grid is 8x8, which is 64 samples and matches `batch_size`/`sample_num` = 64. Most screenshots are about 1024x1024 and look like nearest-neighbour upscales of roughly 512 px grids, which fits 64x64 samples. That is an inference, not a recorded setting.
- **Red Signs**: red-bordered signs. Visible are speed limits 30/50/60/70/80/100, STOP, No Entry, the end-of-speed-limit sign, and prohibitory signs. A few blue signs also appear, for example a blue "30" in red-33. Quality is fairly good, but there are artefacts: washed-out or blank signs, partial signs, and background fragments.
- **Blue Signs**: blue circular mandatory signs with arrows (turn, ahead, keep left/right and similar). They are blurrier, and many samples are background or partial signs.
- Training progress goes from noise (epoch 1) to recognisable signs by about epoch 10, and keeps improving to epoch 45 (red) and epoch 65 (blue).
- The red epoch-10 grid looks unusually contrasty and speckled, while later red epochs look natural. This may show preprocessing, but it is not conclusive.
- There are no accuracy numbers, loss curves or classifier outputs anywhere.

## 2. The pipeline as the code actually describes it

1. **Preprocessing (`contrast.py`)**. It loops over `data/blueCircle/*.jpg`.
   - `change_contrast(filepath, 150)` computes a contrast-adjusted image. It then applies a Gaussian blur, an unsharp-style sharpening, a distance transform, added noise and a median filter. **Its return value is discarded**, so none of this affects the saved files.
   - `clahe(filepath)` reads the **original** file, converts BGR to LAB, applies CLAHE (clipLimit 2.0, tile 8x8) to the L channel, and converts back.
   - `cv2.imwrite(filepath, result)` overwrites the input in place.
   - So in practice this is CLAHE on the L channel of the blue-circle folder. Whether the red folder was processed the same way is not recorded.
2. **GAN training (`main.py`, `model.py`, `ops.py`)**. This is an unconditional DCGAN.
   - Data comes from `data_dir/dataset_name/*.jpg`. Images are resized, or centre-cropped if `--crop`, to `output_height` and scaled to [-1, 1].
   - Defaults: epoch 50 (changed from the upstream 25), Adam lr 0.0002, beta1 0.5, batch 64, input 108, output 64, z drawn uniformly from [-1, 1]. `z_dim` is set from `generate_test_images`, which defaults to 100. `dataset` still defaults to `celebA`.
   - Generator: z goes through a linear layer to 4x4x512, then four fractionally-strided 5x5 convolutions (512, 256, 128, 64, 3). It uses batch norm and ReLU, with tanh at the output.
   - Discriminator: four strided 5x5 convolutions (64, 128, 256, 512) with batch norm and leaky ReLU (0.2), then a linear layer to 1.
   - Loss: the original GAN sigmoid cross-entropy. Each step updates D once and G twice.
   - The code also contains the conditional (MNIST) variant, but it is only used when `dataset == 'mnist'`.
   - Two separate models were trained, one on "Red Signs" and one on "Blue Signs". The red run has snapshots up to epoch 45 and the blue run up to epoch 65.
3. **Classifier (`cnn.py`)**. Keras on the pickled 32x32 GTSRB split.
   - Preprocessing: BGR to grayscale, `equalizeHist`, divide by 255, giving 32x32x1 inputs.
   - Classic augmentation with ImageDataGenerator: shift 0.1, zoom 0.2, shear 0.1, rotation 10 degrees.
   - Network: Conv 60 (5x5), Conv 60 (5x5), MaxPool, Conv 30 (3x3), Conv 30 (3x3), MaxPool, Flatten, Dense 500, Dropout 0.5, Dense 43 softmax. Adam lr 0.001.
   - Training: fit_generator with batch 50, 2,000 steps per epoch, 10 epochs. It ends by evaluating on the test set and predicting one image downloaded from the web.
   - The file does not run as saved. It is a notebook export with `!` and `%` magics, a line broken as `wit` / `h open(...)`, and inconsistent indentation.
   - **Nothing connects the GAN output to the classifier.** No code adds generated images to training, and no results are stored.
4. **Class grouping**. No code groups the classes. The folder name `blueCircle` and the screenshots show two unconditional models, one per colour group. The exact class lists are not recorded.
   - Blue is almost certainly the mandatory classes 33 to 40 (5,639 training images).
   - Red plausibly means the red-bordered prohibitory signs, possibly with STOP (14), No Entry (17) and the danger triangles. This is unknown.

## 3. Upstream code and attribution

- **DCGAN**: `main.py`, `model.py` and `ops.py` are **carpedm20/DCGAN-tensorflow**, MIT License, Copyright (c) 2016 Taehoon Kim (https://github.com/carpedm20/DCGAN-tensorflow).
  - Compared against the full git history, the closest commit is **529950a (17 Jul 2018, "move self.data length check to the right place")**. Ignoring whitespace, the only differences are: the default epoch changed from 25 to 50; `__init__` arguments re-wrapped; and an extra, unused `conv2d_transpose` function appended to `ops.py`, which duplicates `deconv2d`.
  - The current master has diverged further (out_dir handling and more).
  - A copy of the upstream repo is at `/workspace/project-x/thesis-arxiv/upstream/DCGAN-tensorflow/`.
- **What `utils.py` contained**: the upstream helper module at that commit. It provides:
  - `get_image`, `imread`, `transform`, `center_crop` and `inverse_transform`: image loading, cropping and resizing, and scaling to [-1, 1];
  - `save_images`, `merge`, `imsave` and `image_manifold_size`: the sample grids;
  - `show_all_variables`, `visualize` (test-mode sampling, including z-manifold interpolation) and `to_json`;
  - `pp`.
  - It relies on `scipy.misc.imread/imresize/imsave`, which were removed in later SciPy versions. It can be restored from commit 529950a, or rewritten for the port.
- **Classifier**: `cnn.py` follows a public Keras GTSRB tutorial. It has the same preprocessing, the same ImageDataGenerator settings, the same 60/60/30/30 architecture, and the same training schedule (batch 50, 2,000 steps, 10 epochs) as the GeeksforGeeks article "OpenCV and Keras | Traffic Sign Classification for Self-Driving Car" (https://www.geeksforgeeks.org/machine-learning/opencv-and-keras-traffic-sign-classification-for-self-driving-car/, marked updated 27 Dec 2019). The article links the jadslim Bitbucket dataset. The file also keeps course-style `# TODO` markers. Treat the classifier as tutorial-derived and say so.
- **Dataset**: GTSRB, Stallkamp et al., IJCNN 2011. Cite it. I could not confirm the dataset's redistribution licence from the official pages, so check it before publishing generated or real samples or releasing data.
- The paper should state that the GAN code is adapted from carpedm20/DCGAN-tensorflow (MIT) and that the classifier follows a public tutorial. It should also cite DCGAN (Radford, Metz, Chintala, 2015) and GAN (Goodfellow et al., 2014).

## 4. Compute on the box

- 8 CPU cores (Intel Xeon), 15 GB RAM, no GPU, 113 GB free disk. Python 3.13 is installed system-wide. I created a Python 3.12 venv at `/workspace/project-x/thesis-arxiv/.venv` with torch 2.16.0+cpu, torchvision, numpy, pillow and scipy.
- Smoke test (`smoke/bench.py`, 20 DCGAN steps on the 5,639 blue mandatory training images resized to 64x64, plus 50 classifier steps):
  - DCGAN: about 0.38 s per step, 88 steps per epoch, about 34 s per epoch, so **about 36 min for 65 epochs** on the blue set.
  - Classifier: about 0.023 s per step, so **about 7.5 min** for 10 epochs x 2,000 steps.
- These are rough estimates from a short run. Data loading and FID add overhead.
- **Feasible on CPU.** A full matrix of about 6 conditions x 3 seeds x 2 data regimes is about 36 classifier runs, roughly 5 h. Add GAN training: two group DCGANs take about 1 to 2 h, per-class DCGANs for rare classes take minutes each, and a small conditional GAN or diffusion model at 32x32 takes a few hours. The whole programme is roughly 1 to 2 days of wall-clock compute, and runs can go in the background. A GPU (for example Colab) would make the diffusion comparison more comfortable but is not required at 32x32 to 64x64.

## 5. Gap list

| Item | Exists? | Action |
|---|---|---|
| GAN code | Yes, TF1, adapted from upstream | Port to PyTorch (or TF2 compat), keeping the architecture and hyperparameters |
| `utils.py` | No | Restore from upstream 529950a or reimplement in the port |
| Classifier code | Yes, broken notebook export, tutorial-derived | Clean reimplementation in PyTorch or modern Keras |
| Preprocessing | Partly (`contrast.py`, CLAHE on `blueCircle`) | Rebuild; decide whether CLAHE is part of the method |
| Red/blue class lists | No | Infer from screenshots and document the assumption; ask Vishnu |
| Prepared GAN training folders, checkpoints, logs | No | Recreate from GTSRB |
| Generated samples | Only screenshots | Regenerate; the screenshots serve as qualitative reference |
| Link from GAN output to classifier training, and labels for generated images | No | Build from scratch. The unconditional group GANs give no class labels, which is the central design problem |
| Augmentation evaluation (accuracy with and without GAN data) | No | Run from scratch |
| Written thesis, abstract, references | No | Write from scratch |
| Figures | Screenshots only | Regenerate clean figures; reuse screenshots only as "original 2019 samples", if at all |

## 6. Proposed framing

The honest and strongest framing is a **reproduction and re-evaluation**. It rebuilds the 2019 DCGAN augmentation pipeline and tests, with proper controls, whether GAN-generated signs improve GTSRB classification. It compares against classic augmentation, evaluates low-data and rare-class regimes where augmentation can matter, and adds modern conditional generators.

Key design issue: an unconditional GAN trained on a colour group produces images with **no class label**. Usable labels need one of these:
- (a) one GAN per class;
- (b) a class-conditional GAN;
- (c) pseudo-labels from a classifier, which risks confirming its own biases.

The paper can present this as a lesson from the original design.

Prior work already reports mixed results. Soufi & Valdenegro-Toro (2019) found GAN augmentation helped, but classic augmentation sometimes did better. So a careful, controlled study is publishable as a reproduction or empirical note even if GAN augmentation does not win. Do not promise a positive result.

Title options:
1. *Reproducing and Re-evaluating DCGAN-Based Image Augmentation for Traffic Sign Recognition on GTSRB*
2. *Do GAN-Generated Traffic Signs Help? A Controlled Study of Generative Augmentation for GTSRB Classification*
3. *Image Dataset Augmentation for Autonomous Vehicles with Generative Adversarial Networks: A Reproduction and Extension* (keeps the thesis title)
4. *From Colour-Grouped DCGANs to Conditional Generators: Revisiting Generative Augmentation for Traffic Sign Classification*

## 7. Minimal but credible experiment set

All classifier experiments use the same classifier (the thesis CNN, optionally plus a stronger modern CNN as a robustness check), the same test set (12,630 images), and at least 3 seeds, reporting mean ± standard deviation.

Conditions:
1. No augmentation.
2. Classic augmentation (the thesis ImageDataGenerator settings).
3. Thesis-style DCGAN: group-level unconditional GANs (red and blue), with labels assigned by a stated rule, for example pseudo-labels or per-class splits. Report this as the original design.
4. Per-class DCGAN for the rare classes, or a class-conditional DCGAN or cGAN.
5. Optional modern comparison: a small class-conditional diffusion model at 32x32, or a pretrained diffusion model adapted to signs. This is optional because of compute.
6. Classic augmentation combined with generative augmentation.

Data regimes:
- Full training set.
- Low-data or imbalanced regime, for example 10% of the data or rare classes capped at N samples. Generative augmentation is most likely to matter here.

How much synthetic data to add: sweep the ratio, for example +25%, +50%, +100% per class.

Metrics:
- Overall test accuracy and macro-averaged accuracy.
- Per-class accuracy, especially for rare classes, plus a confusion matrix.
- Balanced accuracy or F1.
- Generator quality: FID (and optionally KID or precision/recall) per group or class, plus sample grids that can be compared with the 2019 screenshots.
- Label sanity: the agreement between generated images and their intended class, measured with an independently trained classifier.

Report negative or null results as they come out.

## 8. Modernisation choices

- Port to **PyTorch**. TF1 APIs (`tf.app.flags`, `tf.contrib.layers.batch_norm`, `tf.Session`) and `scipy.misc.imread` do not work on current Python. Keep layer sizes, initialisation (stddev 0.02), lr 0.0002, beta1 0.5, batch 64, 64x64 output, and the two-G-steps heuristic, and document every deviation.
- Use the official GTSRB split, or the pickle split used by `cnn.py`. State which, and keep the validation set separate from training.
- Fix seeds and log the configs. Put the code in a public repository (GitHub) and link it from the paper.
- Use 32x32 for the classifier, as in the thesis. Train the GANs at 64x64 as in the thesis, then downsample, or train them at 32x32. Decide and document.

## 9. Paper outline (arXiv LaTeX)

1. Abstract
2. Introduction: motivation (data scarcity and imbalance for traffic signs), the 2019 thesis context, and contributions
3. Related work: GTSRB and CNN classifiers; GAN augmentation for traffic signs; diffusion-based augmentation; evaluation pitfalls
4. Original 2019 pipeline, reconstructed: preprocessing, colour grouping, DCGAN, classifier
5. Method: reproduction choices, labelling strategies, modern generators, experimental protocol
6. Experiments: setup, conditions, regimes, metrics
7. Results: tables and figures (to be filled only from actual runs)
8. Discussion: when generative augmentation helps or does not; limitations (CPU-scale models, single dataset, reconstruction assumptions)
9. Conclusion
- Appendix: hyperparameter tables, extra sample grids, per-class tables, code and licence notes
- Use the arXiv or article class. Figures as PDF or PNG. File names must use only `a-z A-Z 0-9 _ + - . , =`.

## 10. Related and newer work to cite (verified links)

- Stallkamp, Schlipsing, Salmen, Igel (2011), *The German Traffic Sign Recognition Benchmark*, IJCNN 2011. PDF: https://www.ini.rub.de/upload/file/1470692848_f03494010c16c36bab9e/StallkampEtAl_GTSRB_IJCNN2011.pdf
- Soufi & Valdenegro-Toro (2019), *Data augmentation with Symbolic-to-Real Image Translation GANs for Traffic Sign Recognition*, arXiv:1907.12902. https://arxiv.org/abs/1907.12902. Reports GAN augmentation gains, but classic augmentation sometimes better.
- Lukashou (2019), *Improving benchmarks for autonomous vehicles testing using synthetically generated images*, arXiv:1904.10261. https://arxiv.org/abs/1904.10261
- Konushin, Faizov, Shakhuro (2021), *Road images augmentation with synthetic traffic signs using neural networks*, arXiv:2101.04927. https://arxiv.org/abs/2101.04927. Rare-class focus.
- Dewi, Chen, Liu, Tai (2021 online; 2022 in volume), *Synthetic Data generation using DCGAN for improved traffic sign recognition*, Neural Computing and Applications 34:21465–21480. https://link.springer.com/article/10.1007/s00521-021-05982-z. This is the closest published DCGAN-for-traffic-signs work, though it targets detection.
- Lee, Yoon, Kwon (2020), *Generative Adversarial Network for Class-Conditional Data Augmentation*, Applied Sciences 10(23):8415. https://www.mdpi.com/2076-3417/10/23/8415
- Azizi et al. (2023), *Synthetic Data from Diffusion Models Improves ImageNet Classification*, arXiv:2304.08466. https://arxiv.org/abs/2304.08466
- Trabucco et al. (2023), *Effective Data Augmentation With Diffusion Models*, arXiv:2302.07944. https://arxiv.org/abs/2302.07944
- Zhou, Sahak, Ba (2023), *Training on Thin Air: Improve Image Classification with Generated Data*, arXiv:2305.15316. https://arxiv.org/abs/2305.15316
- Li, Huang, Jia, Gao, Liu, Yang, Cao (2026), *Structured-Prior-Guided Diffusion Inpainting with Physical Consistency for Traffic Sign Augmentation*, arXiv:2609.02348. https://arxiv.org/abs/2609.02348. Diffusion for rare signs, evaluated on TT100K detection.
- Still to add, with verified citations: the original GAN and DCGAN papers, FID (Heusel et al., 2017), and StyleGAN2-ADA.

## 11. arXiv submission requirements

- **Endorsement.** Since 21 Jan 2026, an institutional email alone no longer qualifies a new submitter. Automatic endorsement needs **both** an institutional email **and** claimed prior authorship of an arXiv paper in the same endorsement domain. Otherwise the author needs a **personal endorsement** from an established arXiv author in that domain, for example the former thesis supervisor if they are an arXiv author. Sources: https://blog.arxiv.org/2026/01/21/attention-authors-updated-endorsement-policy/ and https://info.arxiv.org/help/endorsement.html. Update 31 Dec 2026: Vishnu is already an arXiv author (arXiv:2602.19655).
- **Licence.** The submitter chooses one, and the choice is irrevocable for that version: CC BY 4.0, CC BY-SA 4.0, CC BY-NC-SA 4.0, CC BY-NC-ND 4.0, the arXiv perpetual non-exclusive licence, or CC0. https://info.arxiv.org/help/license/index.html
- **Format.** LaTeX source is preferred. PDF produced from TeX is not accepted as the source. Authors submit themselves and agree to the submittal agreement. https://info.arxiv.org/help/submit/index.html
- **Category.** cs.CV is the natural primary category, with cs.LG as a cross-list.
- **Third-party material.** The submittal agreement requires the right to include third-party material. Credit the MIT DCGAN code, the tutorial-derived classifier, and GTSRB.

## 12. Ordered steps and time estimates

| # | Step | Estimate |
|---|---|---|
| 1 | Get Vishnu's decisions (section 13) | depends on him |
| 2 | Set up the repo; port the DCGAN to PyTorch; rebuild data loading and sample grids; restore the utils functions | 0.5–1 day |
| 3 | Prepare the red and blue training folders from GTSRB, with and without CLAHE; confirm the grouping assumption | 2–3 h |
| 4 | Retrain the red and blue DCGANs (about 45 and 65 epochs); compare sample grids with the 2019 screenshots; compute FID | 2–4 h compute plus 2 h analysis |
| 5 | Reimplement the classifier; reproduce the baseline and classic-augmentation results | 0.5 day |
| 6 | Build the augmentation link: labelling strategy, per-class or conditional GAN, optional diffusion model | 1–2 days |
| 7 | Run the full experiment matrix with seeds; collect metrics | 1–2 days compute, mostly unattended |
| 8 | Analyse, make tables and figures | 0.5–1 day |
| 9 | Write the paper in LaTeX, with related work and citations checked | 2–3 days |
| 10 | Vishnu reviews; handle endorsement and licence; submit (Vishnu submits himself) | depends on him |

## 13. Decisions only Vishnu can make

1. Author list: sole author, or co-authors such as the thesis supervisor?
2. Affiliation to show (Great Learning, independent, or other), and whether to name Heriot-Watt Dubai and the supervisor, for example in an acknowledgements note that the work originated as an MSc thesis.
3. Framing: present it explicitly as a reconstruction of the 2019 thesis, or as a new standalone study?
4. The red and blue class lists, and whether CLAHE was applied to both groups, if he remembers.
5. Scope: include the modern conditional GAN and diffusion comparison, or keep to DCGAN?
6. Compute: stay on the CPU box, or use a GPU service?
7. Target category (cs.CV or cs.LG), licence choice, and endorsement route (does he have an institutional email or prior arXiv papers, or a possible endorser?).
8. Whether to release the code publicly, and where.

## 14. Scope update, 31 Dec 2026 (decided by Vishnu)

### 14.1 Stay close to the original goal: augmentation for autonomous vehicles
The thesis goal (as stated on Vishnu's website) was *image dataset augmentation for autonomous vehicles using GANs*. Keep that framing and title (title option 3, "... : A Reproduction and Extension"), and make the AV relevance explicit:
- **Rare-sign regime (core).** Rare/long-tail signs are an AV safety problem. The low-data and rare-class experiments (section 7) are the main AV-motivated evaluation.
- **Hard-conditions robustness test (core, cheap).** Evaluate every classifier on corrupted copies of the GTSRB test set: low light/darkening, motion blur, fog/haze, noise, JPEG compression, partial occlusion, at several severities. Report whether each augmentation method improves robustness, not just clean accuracy. Implement corruptions in code (document the exact functions/parameters); optionally also generate corruption-style training augmentation as a control.
- **Detection in full road scenes (optional; future work if compute-bound).** Use GTSDB (German Traffic Sign Detection Benchmark, full scenes) and paste generated signs into scenes to train a small detector. Several extra days, realistically needs a GPU. Default: mention as future work / follow-up paper.

### 14.2 2027-level extensions: three generation families
The paper compares three ways of generating synthetic training signs, plus the classic-augmentation control:

1. **GANs (the 2019 thesis, reproduced).** Original colour-group DCGANs, plus a class-conditional GAN to fix the labelling problem (section 6).
2. **Diffusion models (now in scope, no longer optional).**
   - CPU-feasible: a small class-conditional DDPM at 32x32 trained on GTSRB (few-step sampling, e.g. DDIM).
   - GPU-tier (if a GPU is available): fine-tune a pretrained text-to-image model (e.g. LoRA on Stable Diffusion) per class, and/or image-to-image/ControlNet-style generation conditioned on the official sign templates, for scene-realistic signs.
   - Measure FID and label fidelity like the GANs.
3. **Procedural generation written by coding LLMs (new).**
   - Use a coding LLM (e.g. Claude) to write a renderer that procedurally generates labelled signs from the 43 GTSRB class templates already in the dataset (`Meta/0.png` to `Meta/42.png`): perspective/rotation, scale, lighting and colour shifts, blur, weather overlays, occlusion, backgrounds sampled from real GTSRB crops (domain randomisation).
   - Labels are free and exact (the template class), which directly addresses the GAN labelling problem.
   - Record the prompts and the LLM-written code in the repo; report how much human editing was needed. This doubles as a small study of "LLM-as-data-engineer" for synthetic data, which fits Project X themes.
   - Optional: let the LLM iterate on the renderer using classifier feedback (e.g. per-class error rates) as a closed loop, reported separately.

### 14.3 Updated experiment matrix
Conditions: (1) no aug, (2) classic aug, (3) 2019 colour-group DCGAN, (4) class-conditional GAN, (5) class-conditional diffusion, (6) LLM-written procedural renderer, (7) best generative + classic, (8) optional mixture of generators.
Regimes: full data; low-data/rare-class. Synthetic ratio sweep (+25/50/100% per class). 3 seeds.
Evaluation: clean test accuracy (overall, macro, rare-class), hard-conditions robustness (14.1), FID/KID per generator, label fidelity via an independent classifier, and generation cost (CPU/GPU time per 1k images).

### 14.4 Plan and paper changes
- Title stays close to the thesis; suggested: *Image Dataset Augmentation for Autonomous Vehicles: Revisiting GANs, Diffusion Models and LLM-Written Procedural Generators for Traffic Sign Recognition*.
- New paper sections: robustness evaluation; procedural generation with coding LLMs; generator comparison and cost.
- Extra steps (add to section 12): diffusion model training (1-2 days CPU, faster on GPU); LLM-written renderer (0.5-1 day); robustness suite (0.5 day); extra experiment runs (+1-2 days compute). Total now roughly 10-14 days on CPU; a GPU shortens it a lot.
- Citations to add, each verified before use: DDPM (Ho et al. 2020), DDIM, latent diffusion/Stable Diffusion, LoRA, ControlNet, domain randomisation (Tobin et al. 2017), common-corruption robustness benchmarks (Hendrycks & Dietterich 2019), GTSDB (Houben et al. 2013), plus recent work on LLM-generated procedural/synthetic data.
