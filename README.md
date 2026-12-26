# Reproducing the MNIST experiment from Batch Normalization

Paper: Ioffe and Szegedy (2015), arXiv 1502.03167, section 4.1 and Figure 1

## Claim
Adding batch normalization to a small MNIST network will make it learn faster
and reach higher test accuracy. It should also keep the inputs to the sigmoid
more stable during training. This claim would be weakened if both networks
learn at a similar speed and reach similar accuracy.

## Setup
| Setting | Value | Source |
|---|---|---|
| Input | 28x28 binary images | paper |
| Hidden layers | 3 layers, 100 neurons each | paper |
| Activation | sigmoid | paper |
| Output and loss | 10 classes, cross-entropy | paper |
| Batch size and steps | 60, 50,000 | paper |
| Weight initialisation | small random Gaussian | paper |
| Weight std, biases | 0.1, zero | our choice |
| Pixel threshold | 0.5 | our choice |
| Optimiser | SGD, learning rate 0.1 | our choice |
| BN eps, momentum | 1e-5, 0.1 | our choice |
| Seeds (single run) | 42 for weights, 0 for batches | our choice |

## How to run
1. `pip install -r requirements.txt`
2. Run all cells in `baseline.ipynb`
3. Run all cells in `batchnorm.ipynb`

## Results (one seed)
| Model | Test accuracy at step 50,000 |
|---|---|
| Without BN | 96.77% |
| With BN | 97.49% |

![Comparison plot](results/figure1.png)

- BN learned much faster: about 88% vs 27% at step 500.
- The final accuracy gap was small (0.72 points).
- Without BN, the sigmoid input distribution spread sharply early on.
- With BN it was steadier, but its spread still grew during training.
- Limits: one seed, one neuron tracked, first measurement at step 500.

## Comparison with Figure 1
The paper reports faster training, higher accuracy and more stable sigmoid
inputs with batch normalization. My runs show the same overall trend, although
the inputs with BN still spread out over training. Possible reasons for any
differences are my own choices of optimiser, learning rate and initialisation,
which may not match the authors'. I did not test these.

## Extension: three seeds
| Model | Test accuracy (mean ± std) | First step at 95% or above |
|---|---|---|
| Without BN | 96.91 ± 0.19% | 11,000 to 12,500 |
| With BN | 97.53 ± 0.18% | 6,500 |

BN scored higher than the baseline in all runs and reached 95% in fewer steps.
Seeds 1, 2 and 3 set both the initial weights and the batch order.

## Limits
- Three seeds is a small sample.
- Only one sigmoid input was tracked.
- Accuracy was first measured at step 500 and then every 500 steps.
- Training time was not measured.
- The seed notebook is not yet in this repo.
