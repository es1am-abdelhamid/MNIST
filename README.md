

# MNIST Digit Classifier 🧠

**Author:** Eslam Abdelhamid OR Eslam A.Abd El-Razek  
**Author Contact:** eslamelshick@gmail.com

---

## 📂 Project Description

This project is an **MNIST Digit Classifier** designed to automatically classify handwritten digits from 0 to 9. The dataset contains 70,000 images of handwritten digits (60,000 for training and 10,000 for testing), with each image being 28x28 pixels in grayscale.

The project implements two different approaches for classification, using K-Fold Cross-Validation for robust evaluation and comparing performance:
1.  **Artificial Neural Network (ANN):** A basic feedforward network with flattening, where spatial relationships are not explicitly considered.
2.  **Convolutional Neural Network (CNN):** A more advanced architecture specifically designed for image data, leveraging convolution and pooling layers for spatial feature extraction, significantly improving classification accuracy.

---

## 🗂 Files Description

The repository structure is shown in the image below:


Here is a description of the core files:

| File Name | Description |
|-----------|-------------|
| `mnist.ipynb` | Jupyter Notebook containing the **data loading, preprocessing, model architectures (ANN and CNN), training with K-Fold Cross-Validation, evaluation metrics (accuracy, loss, F1-score), and results visualization**. This is the primary file to run. |
| `Confusion Matrix of ANN (Artificial Neural Networks).png` | Visualization showing the detailed classification results for the Artificial Neural Network. This highlights the categories where the simple ANN struggled. |
| `Confusion Matrix of CNN.png` | Visualization of the classification results for the Convolutional Neural Network. Comparing this with the ANN matrix clearly demonstrates the CNN's superior performance, especially in differentiating visually similar digits. |

---

## ⚡ How to Run the Project

This project is self-contained within the Jupyter Notebook. To get started, you don't need a Streamlit app. Follow these steps:

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/es1am-abdelhamid/MNIST.git
    cd MNIST
    ```

2.  **Open the Jupyter Notebook:**
    Launch Jupyter and open the `mnist.ipynb` file.

    ```bash
    jupyter notebook mnist.ipynb
    ```

3.  **Run all cells:**
    In the notebook interface, select 'Kernel' -> 'Restart & Run All' to execute the entire classification pipeline.

---

## 📊 Results

The model performance is thoroughly analyzed within the notebook. While both models achieve high overall accuracy, the CNN demonstrates a significant improvement over the ANN, as evidenced by a higher F1-score and less confusion between digits with similar features (like '4' and '9').

---
