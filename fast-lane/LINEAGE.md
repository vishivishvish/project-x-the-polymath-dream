# Deep Learning Lineage Checklist

Every technical idea on the road from ancient matrices to GPT-3, and the Fast Lane week that teaches it. Source: the flight read "The Long Road to Attention" (Dec 2026).

**Status key:** **Done** means a graded Q&A on it scored 8/10 or more. **Partial** means it was answered but scored below 8, so it needs a re-check. **Open** means not yet asked. A week isn't fully done until every idea it owns is at least Partial. Review questions update these statuses too; the review schedule lives in [REVIEW.md](REVIEW.md).

## 1. Math foundations

| # | Idea | Who, when | Week | Status |
|---|---|---|---|---|
| 1 | Solving linear systems on a grid (Gaussian elimination) | *Nine Chapters*, about 2,000 years ago; Gauss | Q1 W1 | Open |
| 2 | Matrices and matrix multiply | Sylvester 1850; Cayley 1858 | Q1 W1 | Partial (Q8, 7/10) |
| 3 | Non-commutativity (AB ≠ BA): a matrix is an action | Cayley 1858 | Q1 W1 | Partial (Q8, 7/10) |
| 4 | Dot product (algebra and geometry faces) | Gibbs and Heaviside, 1880s | Q1 W1 | Done (Q6, 8/10) |
| 5 | Cosine similarity | | Q1 W1 | Done (Q7, 8/10) |
| 6 | Cost of matrix multiply (n × m × p) | Strassen 1969; AlphaTensor 2022 | Q1 W1 | Open (Q9) |
| 7 | Cauchy-Schwarz inequality | Cauchy 1821; Bunyakovsky 1859; Schwarz 1888 | Q1 W2 | Open |
| 8 | Eigenvectors and eigenvalues | | Q1 W2 | Open (Q10) |
| 9 | Singular value decomposition (SVD) | | Q1 W2 | Open |
| 10 | Latent Semantic Analysis (SVD on word counts) | Deerwester, Dumais et al. 1990 | Q1 W2 | Open |
| 11 | Markov chains and n-gram language models | Markov 1913 | Q1 W3 | Open |
| 12 | Information as surprise (−log p), entropy | Shannon 1948 | Q1 W3 | Open |
| 13 | Entropy of English; prediction is compression | Shannon 1951 | Q1 W3 | Open |
| 14 | KL divergence | Kullback and Leibler 1951 | Q1 W3 | Open |
| 15 | Cross-entropy loss with one-hot targets | | Q1 W3 | Partial (Q5, 0/10) |
| 16 | Softmax and temperature | Boltzmann 1870s; Gibbs 1902; named by Bridle 1990 | Q1 W3 | Partial (Q5, 4/10) |
| 17 | Least squares | Legendre 1805; Gauss 1809 | Q1 W4 | Open |
| 18 | Chain rule, gradients, Jacobians | Leibniz, late 1600s | Q1 W4 | Open |

## 2. Neurons and learning

| # | Idea | Who, when | Week | Status |
|---|---|---|---|---|
| 19 | McCulloch-Pitts neuron (weighted sum plus threshold) | McCulloch and Pitts 1943 | Q1 W5 | Open |
| 20 | Perceptron and its learning rule; convergence theorem | Rosenblatt 1958 | Q1 W5 | Open |
| 21 | XOR and the limits of one layer | Minsky and Papert 1969 | Q1 W5 | Open |
| 22 | Multi-layer perceptron (hidden layers) | | Q1 W5 | Open |
| 23 | Activations: sigmoid, tanh, ReLU | Nair and Hinton 2010; Glorot, Bordes, Bengio 2011 | Q1 W5 | Open |
| 24 | Universal approximation theorem | Cybenko 1989; Hornik 1989 | Q1 W5 | Open |
| 25 | Backpropagation and reverse-mode autodiff | Linnainmaa 1970; Werbos 1974; Rumelhart, Hinton, Williams 1986 | Q1 W5 | Open |
| 26 | Gradient descent | Cauchy 1847 | Q1 W6 | Open |
| 27 | Stochastic gradient descent (SGD), mini-batches | Robbins and Monro 1951 | Q1 W6 | Open |
| 28 | Momentum | | Q1 W6 | Open |
| 29 | Adam and AdamW | Kingma and Ba 2014; Loshchilov and Hutter 2017 | Q1 W6 | Open |
| 30 | Learning-rate schedules and warmup | Vaswani et al. 2017 | Q1 W6 | Open |
| 31 | Weight initialization (Xavier, He) | Glorot and Bengio 2010; He et al. 2015 | Q1 W6 | Open |
| 32 | Gradient clipping | Pascanu, Mikolov, Bengio 2013 | Q1 W6 | Open |
| 33 | Overfitting, bias-variance, double descent | | Q1 W7 | Open |
| 34 | Weight decay and early stopping | | Q1 W7 | Open |
| 35 | Dropout | Srivastava, Hinton et al. 2014 | Q1 W7 | Open |
| 36 | Label smoothing | Szegedy et al. 2015 | Q1 W7 | Open |
| 37 | Batch normalization | Ioffe and Szegedy 2015 | Q1 W7 | Open |
| 38 | Layer normalization | Ba, Kiros, Hinton 2016 | Q1 W7 | Open |
| 39 | Support vector machines and kernels | Cortes and Vapnik 1995 | Q1 W7 | Open |
| 40 | Neural probabilistic language model (learned word vectors) | Bengio et al. 2003 | Q1 W7 | Open |

## 3. Before Transformers

| # | Idea | Who, when | Week | Status |
|---|---|---|---|---|
| 41 | Convolutions and weight sharing | Fukushima 1980 (Neocognitron); LeCun 1989 | Q1 W8 | Open |
| 42 | LeNet-5 | LeCun, Bottou, Bengio, Haffner 1998 | Q1 W8 | Open |
| 43 | AlexNet: GPUs plus ImageNet plus ReLU plus dropout | Krizhevsky, Sutskever, Hinton 2012; ImageNet by Fei-Fei Li et al. 2009 | Q1 W8 | Open |
| 44 | Residual connections (ResNet) | He, Zhang, Ren, Sun 2015 | Q1 W8 | Open |
| 45 | Hebbian learning | Hebb 1949 | Q1 W9 | Open |
| 46 | Hopfield networks (memories as energy valleys) | Hopfield 1982 | Q1 W9 | Open |
| 47 | Boltzmann machines | Hinton and Sejnowski 1985 | Q1 W9 | Open |
| 48 | Restricted Boltzmann machines (RBMs) | Smolensky 1986; Hinton 2002 | Q1 W9 | Open |
| 49 | Contrastive divergence | Hinton 2002 | Q1 W9 | Open |
| 50 | Deep belief nets and greedy layer-wise pretraining | Hinton, Osindero, Teh 2006 | Q1 W9 | Open |
| 51 | Autoencoders | Hinton and Salakhutdinov 2006 | Q1 W9 | Open |
| 52 | Distributional hypothesis | Harris 1954; Firth 1957 | Q1 W10 | Open |
| 53 | One network, many NLP tasks | Collobert and Weston 2008, 2011 | Q1 W10 | Open |
| 54 | word2vec (skip-gram, CBOW, negative sampling); meaning as geometry | Mikolov et al. 2013 | Q1 W10 | Open |
| 55 | GloVe | Pennington, Socher, Manning 2014 | Q1 W10 | Open |
| 56 | Recurrent neural networks (RNNs) | Jordan 1986; Elman 1990 | Q1 W11 | Open |
| 57 | Backpropagation through time (BPTT) | | Q1 W11 | Open |
| 58 | Vanishing and exploding gradients | Hochreiter 1991; Bengio, Simard, Frasconi 1994 | Q1 W11 | Open |
| 59 | LSTM (cell state, gates, forget gate) | Hochreiter and Schmidhuber 1997; Gers et al. 2000 | Q1 W11 | Open |
| 60 | GRU | Cho et al. 2014 | Q1 W11 | Open |
| 61 | Sequence to sequence (encoder-decoder) and the bottleneck | Sutskever, Vinyals, Le 2014; Cho et al. 2014 | Q1 W11 | Open |
| 62 | Attention for translation (align and translate) | Bahdanau, Cho, Bengio 2014 | Q1 W11 | Open |
| 63 | Dot-product attention | Luong, Pham, Manning 2015 | Q1 W11 | Open |
| 64 | Memory networks and Neural Turing Machines (soft lookup) | Weston, Chopra, Bordes 2014; Graves, Wayne, Danihelka 2014 | Q1 W11 | Open |
| 65 | Self-attention (intra-attention) | Cheng, Dong, Lapata 2016; Parikh et al. 2016; Lin et al. 2017 | Q1 W11 | Open |
| 66 | VAEs, GANs, diffusion basics | Kingma and Welling 2013; Goodfellow et al. 2014; Ho et al. 2020 | Q1 W12 | Open |

## 4. The Transformer

| # | Idea | Who, when | Week | Status |
|---|---|---|---|---|
| 67 | Tokenization (subword, BPE) | Sennrich, Haddow, Birch 2016 | Q1 W13 | Open |
| 68 | Embeddings and weight tying | Press and Wolf 2017; Vaswani et al. 2017 | Q1 W13 | Open |
| 69 | Sinusoidal positional encodings | Vaswani et al. 2017 | Q1 W13 | Done (Q5, 9/10) |
| 70 | Rotary position embeddings (RoPE) | Su et al. 2021 | Q1 W13 | Partial (Q2, 6/10) |
| 71 | Queries, keys and values | Vaswani et al. 2017 | Q1 W13 | Partial (Q5, 5/10) |
| 72 | Scaling by √d | Vaswani et al. 2017 | Q1 W13 | Partial (Q5, 4/10) |
| 73 | Causal mask | | Q1 W13 | Open |
| 74 | Multi-head attention | Vaswani et al. 2017 | Q1 W13 | Open |
| 75 | Feed-forward (MLP) block | | Q1 W13 | Open |
| 76 | Residual stream plus LayerNorm in each block | | Q1 W13 | Open |
| 77 | Quadratic cost of attention (T × T × d) | | Q1 W13 | Open (Q9) |
| 78 | Why Transformers won: parallelism, short paths, dynamic weights | Sutton 2019 ("The Bitter Lesson") | Q1 W13 | Open |

## 5. Pretraining era (to 2020)

| # | Idea | Who, when | Week | Status |
|---|---|---|---|---|
| 79 | Self-supervised learning ("the cake") | LeCun 2016 | Q2 | Open |
| 80 | Contextual word vectors (ELMo) | Peters et al. 2018 | Q2 | Open |
| 81 | Pretrain then fine-tune (GPT-1) | Radford et al. 2018 | Q2 | Open |
| 82 | Masked language modeling (BERT) | Devlin et al. 2018 | Q2 | Open |
| 83 | Text-to-text framing (T5) | Raffel et al. 2019 | Q2 | Open |
| 84 | Zero-shot tasks from prompting (GPT-2) | Radford et al. 2019 | Q2 | Open |
| 85 | Scaling laws | Kaplan et al. 2020 | Q2 | Open (parked question) |
| 86 | In-context and few-shot learning (GPT-3) | Brown et al. 2020 | Q2 | Open |

**Count:** 86 ideas. Done: 3. Partial: 7. Open: 76.
