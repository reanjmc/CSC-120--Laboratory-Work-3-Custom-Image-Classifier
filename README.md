### https://colab.research.google.com/drive/1TM7--O3VQFNYv4rQOgQGzD9BptGylN8S?usp=sharing - LW3 Custom Image CLassifier Google Collab 

### https://drive.google.com/file/d/1r0m2mdijyY0xIGIO7lIU5O_Nv637QMQO/view?usp=sharing - my_image_classifier.keras MODEL SAVED


**Part 2: Training and Evaluating the Image Classification Model**
**Guide Questions (Student Reflection & Explanation)**

**1. Dataset Preparation**
__How did you organize your dataset in Google Drive?__
I created a main folder called ImageDataset and inside it I made separate folders for each plant species. Each folder contains images of the same plant and the folder name represents the class label.
__Why is folder structure important for TensorFlow image loading?__
TensorFlow uses the folder names as labels, so the folder structure helps the system automatically classify the images correctly.

**2. Model Training**
__What is the role of convolutional layers in image classification?__
Convolutional layers extract important features from images such as edges, shapes, and patterns to help the model recognize objects.
__Why do we split data into training and validation sets?__
The training set is used to train the model, while the validation set is used to test its performance on unseen data.

**3. Performance Analysis**
__What accuracy did your model achieve?__
The model achieved around (insert your accuracy here) validation accuracy after training.
__How did the number of images affect the model’s performance?__
More images improved the model’s learning and helped increase accuracy.

**4. Critical Thinking**
__What challenges did you encounter while using your own dataset?__
Some challenges included collecting enough images and dealing with unsupported or corrupted image files.
__How can data augmentation improve your model?__
Data augmentation creates modified versions of images, which helps increase the dataset and improve model performance.

**5. Application**
__Suggest a real-world application for your trained model.__
The model can be used for a plant identification system.
__How can this system be integrated into a mobile or web application?__
The model can be deployed in a mobile or web app where users upload images and the system predicts the plant species.


**Part 8: Save and Reuse the Model**
**Guide Questions (Student Explanation & Reflection)**


**Visualization & Overfitting**
__1. What signs indicated overfitting in your first model?__
Overfitting was indicated when the training accuracy was high while the validation accuracy was lower.
__2. How did data augmentation affect validation accuracy?__
Data augmentation improved validation accuracy by providing more varied training data.

**Model Improvement**
__3. What is the purpose of dropout layers?__
Dropout layers reduce overfitting by randomly disabling some neurons during training.
__4. Why does data augmentation improve generalization?__
Data augmentation increases the variety of images, helping the model perform better on new data.

**Performance Comparison**
__5. Compare accuracy before and after improvements.__
The improved model showed better validation accuracy compared to the initial model.
__6. Which technique contributed most to improvement?__
Data augmentation contributed the most because it increased dataset diversity.

**Deployment & Application**
__7. Why is saving the model important?__
Saving the model allows it to be reused later without retraining.
__8. How can this model be deployed in a real-world system?__
The model can be integrated into a web or mobile app where users upload images and the system predicts the plant species.
