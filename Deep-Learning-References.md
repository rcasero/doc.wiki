## Convolutional neural networks (CNNs) trained by backpropagation

* Y. LeCun, B. Boser, J. S. Denker, D. Henderson, R. E. Howard, W. Hubbard, L. D. Jackel. _Backpropagation Applied to Handwritten Zip Code Recognition_. Neural Computation, 1(4):541-551, 1989. DOI: [10.1162/neco.1989.1.4.541](https://doi.org/10.1162/neco.1989.1.4.541) 

* First use of convolutional neural networks (CNNs) trained by backpropagation. 

[[images/lecun1989_cnn_architecture.png]]

## Faster R-CNN

* S. Ren, K. He, R. Girshick, J. Sun. _Faster R-CNN: Towards Real-Time Object Detection with Region Proposal Networks_, Procs. of the 28th International Conference on Neural Information Processing Systems (NIPS'15), 1:91-99, 2015. [Conference paper](https://papers.nips.cc/paper/5638-faster-r-cnn-towards-real-time-object-detection-with-region-proposal-networks), [arXiv:1506.01497](https://arxiv.org/abs/1506.01497).
* IEEE Transactions on Pattern Analysis and Machine Intelligence, 39(6), 2017. DOI: [10.1109/TPAMI.2016.2577031](https://doi.org/10.1109/TPAMI.2016.2577031).

## Mask R-CNN

* K. He, G. Gkioxari, P. Dollár, R. Girshick. _Mask R-CNN_, [arXiv:1703.06870](https://arxiv.org/abs/1703.06870), 2017.

## Transformer network

* A. Vaswani, N. Shazeer, N. Parmar, J. Uszkoreit, L. Jones, A. N. Gomez, L. Kaiser, I. Polosukhin. _Attention is all you need_, 31st Conference on Neural Information Processing Systems (NIPS 2017), 2017. [arXiv:1706.03762](https://arxiv.org/abs/1706.03762).

## Panoptic segmentation

* A. Kirillov, K. He, R. Girshick, C. Rother, P. Dollár. _Panoptic Segmentation_, The IEEE Conference on Computer Vision and Pattern Recognition (CVPR), 2019, pp. 9404-9413. [arXiv:1801.00868](https://arxiv.org/abs/1801.00868).

## DETR network

* N. Carion, F. Massa, G. Synnaeve, N. Usunier, A. Kirillov and S. Zagoruyko. _End-to-End Object Detection with Transformers_. [arXiv:2005.12872](https://arxiv.org/abs/2005.12872), 2020.
* DETR network: In object detection, replace anchor boxes + proposals + Non Maximum Suppression by a Transformer that regresses a fixed number of boxes and classifies the object inside each box. One important class is "empty", for empty boxes.
* Comparable results to Faster R-CNN, but fewer FLOPS and number of parameters.
* Extended with panoptic segmentation head for instance segmentation of object within each box.

[[images/carion2020_detr.png]]
[[images/carion2020_detr_segmentation.png]]
