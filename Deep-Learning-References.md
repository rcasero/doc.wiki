## Convolutional neural networks (CNNs) trained by backpropagation

* Y. LeCun, B. Boser, J. S. Denker, D. Henderson, R. E. Howard, W. Hubbard, L. D. Jackel. _Backpropagation Applied to Handwritten Zip Code Recognition_. Neural Computation, 1(4):541-551, 1989. DOI: [10.1162/neco.1989.1.4.541](https://doi.org/10.1162/neco.1989.1.4.541) 

* First use of convolutional neural networks (CNNs) trained by backpropagation. 

[[images/lecun1989_cnn_architecture.png]]


## DETR network

* N. Carion, F. Massa, G. Synnaeve, N. Usunier, A. Kirillov and S. Zagoruyko. _End-to-End Object Detection with Transformers_. [arXiv:2005.12872](https://arxiv.org/abs/2005.12872), 2020.
* DETR network: In object detection, replace anchor boxes + proposals + Non Maximum Suppression by a transformer that regresses a fixed number of boxes and classifies the object inside each box. One important class is "empty", for empty boxes.
* Comparable results to Faster R-CNN, but fewer FLOPS and number of parameters.
* Extended with panoptic segmentation box for instance segmentation of object within each box.

[[images/carion2020_detr.png]]
[[images/carion2020_detr_segmentation.png]]
