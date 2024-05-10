We perform a hyperparameter grid search on each architecture to find the ideal hyperparameter settings.
## Transformer
## RetNet
## Longnet
On the LongNet we chose different hyperparameters to test, namely the lr, gradient clipping levels (GClp), and weight decay (WDk). To speed up the process, we implemented PyTorch Lightning's lr_find method and selected a `lr = 2.29e-5`. Then we performed the grid search over GClp and WDk.