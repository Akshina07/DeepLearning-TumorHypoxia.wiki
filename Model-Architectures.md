# MODEL ARCHITECTURES AND DESCRIPTION

## 1. INCEPTION-V3 

### a. Model architecture 

[[images_git/p1.png]]

Inception V3 was trained using a dataset of 1,000 classes from the original ImageNet dataset which was trained with over 1 million training images. With 42 layers deep, the computation cost is only about 2.5 higher than that of Google Net, and much more efficient than that of VGGNet. The techniques described below were used in InceptionV3.

### b. Factorizing Convolutions 
The aim of factorizing Convolutions is to reduce the number of connections/parameters without decreasing the network efficiency. Two 3×3 convolutions replaces one 5×5 convolution as follows:
- By using 1 layer of 5×5 filter, 
number of parameters = 5×5=25
- By using 2 layers of 3×3 filters, number of parameters = 3×3+3×3=18
- Number of parameters is reduced by 28% 
This technique was used in module A as:

[[images_git/p2.png]]

### c. Factorization Into Asymmetric Convolutions
One 3×1 convolution followed by one 1×3 convolution replaces one 3×3 convolution as follows:
- By using 3×3 filter, 
number of parameters = 3×3=9
- By using 3×1 and 1×3 filters, 
number of parameters = 3×1+1×3=6
- Number of parameters is reduced by 33%
This technique was used in module B as:

[[images_git/p3.png]]

This technique was used in Module C as:

[[images_git/p4.png]]

**WITH FACTORIZATION, THE NUMBER OF PARAMETERS ARE REDUCED FOR THE WOLE NETWORK MAKING IT LESS LIKELY TO BE OVERFITTED.**

### d. Auxiliary Classifier
Auxiliary classifier compose of pooling, full connected and softmax layers in between the network architecture. The authors claim that it can be used for combating vanishing gradient and providing regularization. In inceptionV3 only 1 auxiliary classifier is used on the top of the last 17×17 layer, instead of using 2 auxiliary classifiers and it used as a regularization only.

[[images_git/p5.png]]

### e. Efficient Grid Size Reduction
Conventionally, such as AlexNet and VGGNet, the feature map downsizing is done by max pooling. But the drawback is either too greedy by max pooling followed by conv layer, or too expensive by conv layer followed by max pooling. Here, an efficient grid size reduction is proposed as follows:

[[images_git/p6.png]]

With the efficient grid size reduction, 320 feature maps are done by conv with stride 2. 320 feature maps are obtained by max pooling. And these 2 sets of feature maps are concatenated as 640 feature maps and go to the next level of inception module.

**LESS EXPENSIVE AND STILL EFFICIENT NETWORK IS ACHIEVED BY THIS EFFICIENT GRID SIZE REDUCTION**

### f. Transfer Learning architecture

[[images_git/p7.png]]

## 2. RESNET-50 ARCHITECTURE

[[images_git/p8.png]]
 
The ResNet-50 model consists of 5 stages each with a convolution and Identity block. Each convolution block has 3 convolution layers and each identity block also has 3 convolution layers. The ResNet-50 has over 23 million trainable parameters.

**Why Resnet?** When deeper networks starts converging, a degradation problem has been exposed: with the network depth increasing, accuracy gets saturated and then degrades rapidly. ResNet, known as Residual Networks are classic neural networks used as a backbone for many computer vision tasks. The fundamental breakthrough with ResNet was it allowed to train extremely deep neural networks with 150+layers successfully. Prior to ResNet training very deep neural networks was difficult due to the problem of vanishing gradients. Increasing network depth does not work by simply stacking layers together. Deep networks are hard to train because of the notorious vanishing gradient problem — as the gradient is back-propagated to earlier layers, repeated multiplication may make the gradient extremely small. As a result, as the network goes deeper, its performance gets saturated or even starts degrading rapidly.

### a. SKIP CONNECTION : STRENGTH OF RESNET 
ResNet first introduced the concept of skip connection. The diagram below illustrates skip connection. The figure on the left is stacking convolution layers together one after the other. On the right we still stack convolution layers as before but we now also add the original input to the output of the convolution block. This is called skip connection

[[images_git/p9.png]]

Skip connections mitigate the problem of vanishing gradient by allowing this alternate shortcut path for gradient to flow through. They allow the model to learn an identity function which ensures that the higher layer will perform at least as good as the lower layer, and not worse.

## 3. MODEL ARCHITECTURE USED FOR HYPOXIA DATA SET

### a. FEATURE EXTRACTION INCEPTION-V3 MODEL A

[[images_git/p10.png]]

### b. FEATURE EXTRACTION INCEPTION-V3 MODEL B

[[images_git/p11.png]]

### c. FINE TUNING RESNET-50

[[images_git/p12.png]]