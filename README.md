# CNN-Based Detection of Solar Panel Soiling in Arid Climatic Conditions ☀️🧹

##  Project Overview
The accumulation of dust, sand, and pollen ("soiling") on solar panels significantly reduces energy output, particularly in arid regions like the Middle East. Traditional manual inspection is costly and inefficient. This project utilizes **Deep Learning** and **Computer Vision** to automate the detection of soiled panels, enabling smarter Condition-Based Maintenance (CBM).

In this study, three distinct Deep Learning architectures were developed and evaluated to classify solar panel images as either **Clean** or **Dusty**:
1.  **Baseline Custom CNN**
2.  **Regularized CNN** (with Batch Normalization & Dropout)
3.  **ResNet50** (Transfer Learning)

##  Dataset
The dataset consists of RGB images of solar panels sourced from public repositories, processed to ensure balanced training.

* **Total Images:** ~2,100
* **Training Set:** 1,600 images (Strictly balanced: 800 Clean / 800 Dusty)
* **Testing Set:** 513 images (299 Clean / 214 Dusty)
* **Preprocessing:**
    * Images resized to `256 x 256` pixels.
    * Pixel values normalized to the range `[0, 1]`.

##  Methodologies
* **Custom CNN:** A lightweight, 3-block convolutional network designed to learn specific dust textures from scratch.
* **Regularization:** Applied `BatchNormalization` and `Dropout (0.5)` to the custom model to combat overfitting.
* **Transfer Learning:** Utilized **ResNet50** (pre-trained on ImageNet) with a frozen base to evaluate if generic feature extractors are effective for this specific domain.

##  Model Performance
The models were evaluated on the independent test set. The primary focus was on the **Recall** of the "Dusty" class (sensitivity), as missing a dirty panel is a critical failure in maintenance scenarios.

| Model | Accuracy | Recall (Dusty) | Key Observation |
| :--- | :--- | :--- | :--- |
| **Baseline Custom CNN** | **71%** | **0.67** | Best overall balance; successfully identified 2/3rds of dusty panels. |
| **Regularized CNN** | 70% | 0.48 | Improved stability but became too conservative (missed more dust). |
| **ResNet50** | 64% | 0.28 | Severe class bias; pre-trained features failed to generalize to dust textures. |

##  Key Findings
* **Simpler is Better:** For this specific texture-based task with a moderate dataset, the lightweight Custom CNN outperformed the massive ResNet50.
* **Domain Mismatch:** ResNet50, trained on objects like dogs and cars, struggled to distinguish between the "white" of sun glare and the "white" of sand dust.
* **Regularization Trade-off:** While dropout stabilized training, it reduced the model's sensitivity to subtle dust patterns.

##  Technologies Used
* **Language:** Python 3.10+
* **Environment:** Google Colab
* **Libraries:**
    * `TensorFlow / Keras` (Model building)
    * `NumPy` (Data manipulation)
    * `Matplotlib` (Visualization)
    * `Scikit-learn` (Evaluation metrics)

##  How to Run
1.  Clone this repository:
    ```bash
    git clone [https://github.com/YourUsername/Solar-Panel-Soiling-Detection.git](https://github.com/YourUsername/Solar-Panel-Soiling-Detection.git)
    ```
2.  Open the `.ipynb` notebook in **Google Colab** or Jupyter Notebook.
3.  Upload the dataset to your Google Drive or local environment.
4.  Update the `train_dir` and `test_dir` paths in the code to point to your dataset.
5.  Run all cells to train the models and generate the confusion matrices.

##  Future Work
* **Data Augmentation:** Implement rotation, zooming, and brightness shifts to help the model distinguish between glare and dust.
* **Fine-Tuning:** Unfreeze the top layers of ResNet50 to allow it to adapt its features to the solar domain.
* **Multi-Class Detection:** Expand the system to detect physical defects (cracks, hotspots) alongside soiling.

---
**Author:** [Your Name]
**Student ID:** [Your ID]
**Institution:** Middle East College
