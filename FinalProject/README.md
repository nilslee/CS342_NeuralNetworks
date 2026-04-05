# Convolutional Neural Network for Skin Condition Classification
Detailed write up in [Final Project Write Up](./CS342_Final_Project_Write_Up.pdf)
## Dataset Used
HAM10000 dataset (https://www.kaggle.com/datasets/kmader/skin-cancer-mnist-ham10000)

### Metadata fields:
- image_id: A unique identifier for each dermatoscopic image.
- dx: The ground-truth diagnosis label (e.g., nv, mel, akiec, etc.).
- dx_type: The method used to verify the diagnosis, including histo (histopathology), follow_up, consensus, and confocal.
- age: The age of the patient (numerical, with some missing values).
- sex: The sex of the patient (male, female, or unknown).
- localization: The location of the lesion on the patient’s body (e.g., back, lower extremity,
scalp).
- lesion_id: An identifier for each lesion; multiple images can correspond to the same
lesion

### Target classes
- akiec (Actinic keratoses and intraepithelial carcinoma)
- bcc (Basal cell carcinoma) 
- bkl (Benign keratosis-like lesions)
- df (Dermatofibroma)
- mel (Melanoma)
- nv (Melanocytic nevi)
- vasc (Vascular lesions)


## Model Architecture
1. Four convolutional blocks, each composed of the following sequence:
    - A convolutional layer with increasing filter sizes across blocks (32, 64, 128, and 256 filters
    respectively), using 3x3 kernels and stride of 1.
    - A batch normalization layer, which normalizes the output of the convolution to stabilize and
    accelerate training.
    - A ReLU (Rectified Linear Unit) activation function to introduce non-linearity.
    - A 2x2 max pooling layer, which reduces spatial dimensions and helps the network become
    invariant to small translations.

2. Global average pooling to reduce the spatial dimensions
4. Flatten results and pass through Dropout layer (rate = 0.5)
5. Fully connected classifier with a softmax output over the seven classes

## Experiment Hypotheses
### 1. Generalization Across Body Location: 
The model’s ability to classify skin lesions may differ depending on the anatomical
location of the lesion, due to variation in skin texture, pigmentation, and imaging conditions (e.g.,
lighting, angle, hair coverage). Body location could influence the visual features learned by the
model, and regions with less representation in the training set may suffer from lower performance.

### 2. Bias Analysis by Age and Sex
Skin lesion appearance may vary with age and sex due to biological and hormonal
differences, such as skin elasticity, pigmentation, and prevalence of certain conditions. These
variations could impact model fairness and lead to unequal performance across demographic groups.
