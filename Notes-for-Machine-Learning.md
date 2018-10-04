## Binary vs. multiclass vs. multi-label classification

[Explanation by whynote in stackoverflow](https://stackoverflow.com/questions/42081257/keras-binary-crossentropy-vs-categorical-crossentropy-performance)

> There are three main categories:
> * **binary** classification (two target classes)
> * **multi-class** classification (more than two exclusive targets)
> * **multi-label** classification (more than two non exclusive targets) in which multiple target classes can be on at the same time
> In the first case, binary cross-entropy should be used and targets should be encoded as one-hot vectors.
>
> In the second case, categorical cross-entropy should be used and targets should be encoded as one-hot vectors.
>
> In the last case, binary cross-entropy should be used and targets should be encoded as one-hot vectors. Each output neuron (or unit) is considered as a separate random binary variable, and the loss for the entire vector of outputs is the product of the loss of single binary variables. Therefore it is the product of binary cross-entropy for each single output unit.
>
> Binary cross-entropy is defined as: 
>
> ![binary cross-entropy formula](https://i.stack.imgur.com/Qb9x9.png) 
>
> and categorical cross-entropy is defined as: 
>
> ![categorical cross-entropy formula](https://i.stack.imgur.com/g0b6Y.png)