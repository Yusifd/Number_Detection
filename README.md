# Number_Detection

# 📌 Number Detection 🔢

A **deep learning project** using **TensorFlow/Keras** to recognize handwritten digits from the **MNIST dataset** and **custom uploaded images**.  

This project demonstrates:
- 🖼️ **Image preprocessing** for digit recognition  
- 🧠 **Neural network training** on MNIST  
- 📈 **Model evaluation** with accuracy plots  
- 🔮 **Digit prediction** from user-uploaded images  

---

## 📂 Project Workflow

### 1. **Image Upload & Preprocessing**
- Upload an image via **Google Colab**
- Convert to **grayscale**, apply **auto-contrast**, resize to **28×28 pixels**
- Normalize pixel values to **[0,1]**
- Invert colors if necessary (to match MNIST digit style)

### 2. **Model Architecture**
- **Input Layer** → Flatten (28×28 image)  
- **Hidden Layer** → Dense (128 units, ReLU)  
- **Dropout** → 20% (to prevent overfitting)  
- **Output Layer** → Dense (10 units, Softmax for digits 0–9)

### 3. **Training**
- Dataset: **MNIST** (60,000 training, 10,000 test images)  
- Optimizer: **Adam**  
- Loss: **Sparse categorical crossentropy**  
- Epochs: **10**

### 4. **Evaluation**
- ✅ Prints **test accuracy**  
- 📊 Plots **training vs validation accuracy**

### 5. **Prediction**
- Predicts digit from **uploaded image**  
- Displays image with **predicted label**

---

## 🛠️ Requirements
Install dependencies:
```bash
pip install tensorflow matplotlib pillow numpy
## 🚀 Quick Start

Clone the repository and move into the project folder:

```bash
git clone https://github.com/Yusifd/Number_Detection.git
cd Number_Detection
