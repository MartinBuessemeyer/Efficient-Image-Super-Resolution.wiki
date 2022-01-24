### Allgemein Literature
Book:
* Dive into deep learning
* Deep Learning
* Pattern Recognition and Machine Learning (Bishop)

Online course:
* [CS231n: Convolutional Neural Networks for Visual Recognition](http://cs231n.stanford.edu/2016/syllabus.html)

### Part I - ISR methods
Paper and other materials
* Enhanced Deep Residual Networks for Single Image Super-Resolution, 2017 [PDF](https://arxiv.org/abs/1707.02921)
* RFDN: Residual Feature Distillation Network for Lightweight Image Super-Resolution, 2020 [PDF](https://arxiv.org/pdf/2009.11551.pdf)
* AIM 2020 Challenge summary paper [PDF](https://arxiv.org/pdf/2009.06943.pdf)

Code
* RFDN model: https://github.com/njulj/RFDN
* Training framework: https://github.com/sanghyun-son/EDSR-PyTorch

### Part II - Our ideas
* Knowledge distillation
  * [article](https://medium.com/neuralmachine/knowledge-distillation-dc241d7c2322), [Survey paper](https://arxiv.org/abs/2006.05525)
* Over-parameterization
  * Ding, Xiaohan, et al. "Repvgg: Making vgg-style convnets great again." CVPR 2021 [​Code](https://github.com/DingXiaoH/RepVGG)
* Early exits techniques
  * [Dynamic neural network survey paper](https://arxiv.org/abs/2102.04906)
* Further idea?

### Evaluation
Commonly used datasets
  * e.g., DIV2K …

Measurement
* PSNR, SSIM, VMaf
* Memory usage (Model size, feature map size)
* FLOPs
* Inference speed on CPU/GPU

### Roadmap
1. Reproduce the RFDN results using their codes
2. Design our network with new ideas
3. Implementation and evaluation
4. Comparison

### TODO Next Week
* Initial Stuff
* GPU Ressourcen/Zugang anfragen (Martin)
  * https://gitlab.hpi.de/deeplearning/students/cluster-usage-documentation/-/blob/master/general_information/layout.md
  * https://gitlab.hpi.de/deeplearning/students/cluster-usage-documentation/-/tree/master
* ggf. Dockersetup (Martin)
* Github aufsetzen (Martin)
* Code clonen (Björn)
* Code angucken (alle)
* RFDN Code ausführen
* Training Framework
* RFDN Paper lesen (alle)
* Datasets (welche, woher, Format)
  * https://data.vision.ee.ethz.ch/cvl/DIV2K/ (DIV2K)
  * https://www.kaggle.com/hsankesara/flickr-image-dataset (Flickr2k)
  * https://openmmlab.oss-cn-hangzhou.aliyuncs.com/datasets/OST_dataset.zip (OST)


* pytorch lightning?
* discord! (Martin)
