<html><head></head><body><h1>CNN for Students</h1><h2>1. Overview</h2><p><strong>CNN for Students</strong> is a simple educational implementation of a <strong>Convolutional Neural Network (CNN)</strong> using <strong>TensorFlow and Keras</strong>.</p><p>The project uses the <strong>MNIST handwritten-digit dataset</strong> to demonstrate the complete basic workflow of an image-classification model:</p><pre><code class="language-text">MNIST Dataset
     ↓
Data Loading
     ↓
Image Normalization
     ↓
Convolution
     ↓
Max Pooling
     ↓
Convolution
     ↓
Max Pooling
     ↓
Flatten
     ↓
Fully Connected Layer
     ↓
10-Class Output
     ↓
Model Evaluation
</code></pre><p>The repository is intentionally small and is designed to help students understand the basic structure of a CNN without introducing unnecessary complexity.</p><hr><h1>2. Learning Objectives</h1><p>After going through this project, a student should understand:</p><ul><li><p>What a CNN is</p></li><li><p>Why CNNs are useful for image classification</p></li><li><p>How image datasets are loaded</p></li><li><p>Why image normalization is required</p></li><li><p>How convolutional layers extract visual features</p></li><li><p>How pooling reduces spatial dimensions</p></li><li><p>Why <code inline="">Flatten</code> is required before dense layers</p></li><li><p>How fully connected layers perform classification</p></li><li><p>How <code inline="">softmax</code> produces class probabilities</p></li><li><p>What a loss function does</p></li><li><p>How the Adam optimizer is used</p></li><li><p>How a CNN is trained and evaluated</p></li></ul><hr><h1>3. Technologies Used</h1>
Technology | Purpose
-- | --
Python | Programming language
TensorFlow | Deep learning framework
Keras | High-level neural-network API
MNIST | Handwritten-digit dataset

<hr><h1>26. Suggested Student Exercises</h1><p>Students can extend the project by experimenting with:</p><h3>Exercise 1 — Change the Number of Filters</h3><p>Try:</p><pre><code class="language-python">Conv2D(16, ...)
</code></pre><p>instead of:</p><pre><code class="language-python">Conv2D(32, ...)
</code></pre><p>Compare the results.</p><h3>Exercise 2 — Change the Number of Epochs</h3><p>Try:</p><pre><code class="language-text">1 epoch
5 epochs
10 epochs
</code></pre><p>Observe how training accuracy changes.</p><h3>Exercise 3 — Change the Batch Size</h3><p>Compare:</p><pre><code class="language-text">32
64
128
</code></pre><h3>Exercise 4 — Add Another Convolutional Layer</h3><p>Experiment with:</p><pre><code class="language-text">Conv2D
MaxPooling
Conv2D
MaxPooling
Conv2D
MaxPooling
</code></pre><h3>Exercise 5 — Add Dropout</h3><p>Add a dropout layer before the final classification layer and investigate whether it changes generalization.</p><h3>Exercise 6 — Visualize Predictions</h3><p>Modify the program to display:</p><ul><li><p>Input image</p></li><li><p>Actual label</p></li><li><p>Predicted label</p></li><li><p>Prediction confidence</p></li></ul><hr><h1>27. Possible Improvements</h1><p>The current repository is intentionally minimal. Possible improvements include:</p><ul><li><p>Add a validation dataset</p></li><li><p>Add data augmentation</p></li><li><p>Add dropout</p></li><li><p>Add model summary</p></li><li><p>Add confusion matrix</p></li><li><p>Save trained model weights</p></li><li><p>Add prediction on custom handwritten images</p></li><li><p>Add visualization of convolutional feature maps</p></li><li><p>Add training/validation accuracy plots</p></li><li><p>Add README documentation</p></li><li><p>Add requirements.txt</p></li><li><p>Add automated tests</p></li></ul><hr><h1>28. Educational Takeaway</h1><p>The most important idea is not simply getting a high accuracy number.</p><p>Students should understand the transformation:</p><pre><code class="language-text">Image
 ↓
Convolution
 ↓
Feature extraction
 ↓
Pooling
 ↓
Higher-level features
 ↓
Flatten
 ↓
Dense layers
 ↓
Class probabilities
</code></pre><p>Once this pipeline is understood, more advanced architectures such as <strong>VGG, ResNet, EfficientNet, and MobileNet</strong> become easier to understand.</p><hr><h1>29. References</h1><ul><li><p>Repository: <a href="https://github.com/msipc8426-code/Cnn_for_students">https://github.com/msipc8426-code/Cnn_for_students</a></p></li><li><p>TensorFlow/Keras documentation</p></li><li><p>MNIST handwritten-digit dataset</p></li><li><p>CNN fundamentals and computer-vision learning resources</p></li></ul><hr><h1>30. Summary</h1><p><strong>Cnn_for_students</strong> is a compact educational CNN project demonstrating image classification with TensorFlow/Keras.</p><p>The implementation covers the essential components of a CNN:</p><pre><code class="language-text">MNIST
  ↓
Normalization
  ↓
Conv2D
  ↓
MaxPooling
  ↓
Conv2D
  ↓
MaxPooling
  ↓
Flatten
  ↓
Dense
  ↓
Softmax
  ↓
Prediction
</code></pre><p>It provides a straightforward starting point for students who want to understand how a CNN processes images and learns to classify them.</p></body></html>