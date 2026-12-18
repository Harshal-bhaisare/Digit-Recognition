# Handwritten Digit Recognition using CNN

## Project Overview
This project implements a Convolutional Neural Network (CNN) to recognize handwritten digits (0–9) using the MNIST dataset. The model learns patterns and features from handwritten images to accurately classify digits.

## Dataset
- **Dataset:** MNIST
- **Training Images:** 60,000
- **Testing Images:** 10,000
- **Image Size:** 28 × 28 pixels
- **Color Mode:** Grayscale
- **Classes:** 10 (Digits 0–9)

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- OpenCV
- Scikit-learn
- Jupyter Notebook

## CNN Architecture
The model consists of the following layers:

1. Input Layer (28 × 28 × 1)
2. Convolutional Layer (32 filters)
3. ReLU Activation
4. Max Pooling Layer
5. Convolutional Layer (64 filters)
6. ReLU Activation
7. Max Pooling Layer
8. Flatten Layer
9. Dense Layer (128 neurons)
10. Dropout Layer
11. Output Layer (10 neurons with Softmax)

## Project Workflow
1. Load the MNIST dataset.
2. Preprocess and normalize images.
3. Build the CNN architecture.
4. Compile and train the model.
5. Evaluate model performance.
6. Generate predictions on test images.
7. Test the model using custom handwritten digit images.
8. Visualize results using a confusion matrix.

## Model Evaluation
The model is evaluated using:
- Accuracy
- Loss
- Confusion Matrix
- Actual vs Predicted Images

## How to Run

**1. Clone the repository**
```bash
git clone https://github.com/USERNAME/Handwritten-Digit-Recognition.git
```

**2. Navigate to the project directory**
```bash
cd Handwritten-Digit-Recognition
```

**3. Install dependencies**
```bash
pip install tensorflow numpy matplotlib opencv-python scikit-learn
```

**4. Run the Jupyter Notebook**
```bash
jupyter notebook
```

Open the project notebook and execute the cells.

## Custom Image Prediction
The trained CNN model can also recognize handwritten digits from external images after preprocessing them into 28 × 28 grayscale format.

## Future Improvements
- Improve prediction accuracy.
- Build a simple web interface for digit recognition.
- Deploy the model using Streamlit.
- Optimize image preprocessing for different handwriting styles.

## Author
**Harshal Bhaisare**

GitHub: [Harshal-bhaisare](https://github.com/Harshal-bhaisare)
