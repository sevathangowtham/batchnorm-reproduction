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