# Reproducing the MNIST experiment from Batch Normalization

Paper: Ioffe and Szegedy (2015), arXiv 1502.03167, section 4.1 and Figure 1

## Claim
Adding batch normalization to a small MNIST network will make it
learn faster and reach higher test accuracy.
It should also keep the inputs to the sigmoid more stable during training.
This claim would be weakened if both networks learn at a similar speed
and reach similar accuracy.

## Setup
| Setting | Value | Source |
|---|---|---|
| Input | 28x28 binary images | paper |
| Hidden layers | 3 layers, 100 neurons each | paper |
| Activation | sigmoid | paper |

## What the paper reports
In Figure 1, the network with batch normalization trains faster and
reaches higher test accuracy. Its sigmoid inputs are also more stable.
These are the paper's results. Mine will be added after training.


## Results (one seed)
| Model | Test accuracy at step 50,000 |
| Without BN | 96.77% |
| With BN | 97.49% |

![Comparison plot](results/figure1.png)

- BN learned much faster: about 88% vs 27% at step 500.
- The final accuracy gap was small (0.72 points).
- Without BN, the sigmoid input distribution spread sharply early on.
- With BN it was steadier, but its spread still grew during training.
- Limits: one seed, one neuron tracked, first measurement at step 500.

## Extension: three seeds
| Model | Test accuracy (mean ± std) | First step at 95% or above |
|---|---|---|
| Without BN | 96.91 ± 0.19% | 11,000 to 12,500 |
| With BN | 97.53 ± 0.18% | 6,500 |

BN scored higher than the baseline in all runs and reached 95% in fewer steps.
Accuracy was checked every 500 steps. Training time was not measured.
Seeds 1, 2 and 3 set both the initial weights and the batch order.
The single-run results above used a different seed setting (42 and 0).