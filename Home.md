Welcome to the coresets-decision-boundaries wiki!

On CIFAR-10, using a coreset of 10 samples (1 for each class), we compute the feature representations (using the penultimate layer of a DNN) of each. At inference time, a sample's feature representation is classified using a 1-NN rule wrt the coreset features.

It appears that this method is not robust to adversarial perturbations and that the coreset accuracy is essentially equal to the model's, even as we vary the attack strength.

Example runs:

Against a reasonably strong attack (20-step Linf PGD with epsilon 8/255)
```
python eval.py --adversarial --attack_iters 20 --epsilon 8
```
we get:
**Test Accuracy: 5.55 %**
**Coreset Accuracy: 5.82 %**
**Attack Success: 94.45 %**


Against a weak attack (1-step Linf PGD with epsilon 4/255)
```
python eval.py --adversarial --attack_iters 1 --epsilon 4
```
we get:
**Test Accuracy: 60.17 %**
**Coreset Accuracy: 60.69 %**
**Attack Success: 39.83 %**

Against an even weaker attack (1-step Linf PGD with epsilon 1/255)
```
python eval.py --adversarial --attack_iters 1 --epsilon 1
```
we get:
**Test Accuracy: 88.16 %**
**Coreset Accuracy: 88.19 %**
**Attack Success: 11.84 %**