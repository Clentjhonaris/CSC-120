1. What is the Fashion MNIST dataset?
The Fashion MNIST dataset is a collection of grayscale images of clothing items used for training and testing machine learning models.
It contains 70,000 images (60,000 training and 10,000 testing), each sized 28×28 pixels.
The images belong to 10 categories such as shirts, trousers, shoes, and bags.

2. Why do we normalize image pixel values before training?
Normalization scales pixel values (usually from 0–255 to 0–1) to make training more stable.
It helps the model converge faster by keeping input values small and consistent.
Normalized data improves numerical efficiency and often leads to better accuracy.

3. List the layers used in the neural network and their functions.
Flatten layer: Converts the 2D image into a 1D array for processing.
Dense (hidden) layer(s): Learns patterns and features from the input data.
Output layer (Dense with Softmax): Produces probabilities for each clothing class and selects the most likely label.

4. What does an epoch mean in model training?
An epoch is one complete pass of the entire training dataset through the model.
During each epoch, the model updates its weights based on prediction errors.
Multiple epochs help the model learn patterns more accurately.

5. Compare the predicted label and actual label for the first test image.
The predicted label is the class chosen by the model for the first test image.
The actual label is the true class provided in the dataset.
If both labels match, the prediction is correct; if not, it is a misclassification.

6. What could be done to improve the model’s accuracy?
Add more hidden layers or neurons to increase model capacity.
Train for more epochs or adjust the learning rate.
Use regularization techniques like dropout.
Apply data augmentation or use a convolutional neural network (CNN).

link for google colab (https://colab.research.google.com/drive/1653SyNA33_loq3bKI6Vzmjti_3AGlvSm?usp=sharing)
