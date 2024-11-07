# Overview

The DSops Building GHG Emission Calculator’s back-end is responsible for processing data inputs, running calculations based on the emission factor method, and applying machine learning models to estimate missing activity data. This calculation layer is critical to providing accurate estimates for various GHG emission sources, including electricity usage, water consumption, and commuting emissions. The back end is implemented primarily with Python and makes extensive use of machine learning to enhance estimation accuracy.

The following sections break down each aspect of the calculation, with a focus on the electricity usage estimation process.

***

# Emission Factor Method

The app uses the emission factor (or emission coefficient) method, where total GHG emissions for an activity are calculated by multiplying the activity data (e.g., electricity usage) by a predefined emission factor. This method is widely recognized for its effectiveness in providing accurate GHG estimates and is supported by global standards such as the Greenhouse Gas Protocol.

***
# GHG Emission from Electricity Usage
## Key Steps in Electricity Estimation
### 1. Data Preprocessing

* The app loads a dataset containing historical building energy performance data and processes it by removing non-essential columns.
* Missing values are handled by either dropping or imputing data, depending on the feature’s relevance to the final calculations.

### 2. Handling Missing Values and Categorizing Data

* For missing categorical data, default categories are assigned, and continuous variables are imputed with relevant averages or grouped means.
* Building size is categorized into large or small based on the main function and floor area (GFA), simplifying subsequent modeling tasks.

### 3. Model Construction for Electricity Estimation

* Using a Random Forest Regressor, the app trains a model on historical building data to predict the Energy Use Intensity (EUI) of the building. The model is trained on features such as building function, AC type, green certifications, and other relevant building characteristics.
* Cross-validation is used to evaluate the model's performance, with Mean Squared Error (MSE) as the primary metric.

### 4. Calculation of Total Electricity Emissions

* The model outputs an estimate of the building’s electricity consumption per unit area (EUI). This value is multiplied by the building’s Gross Floor Area (GFA) to yield the estimated annual electricity usage.
* The total electricity consumption is then multiplied by a location-specific emission factor to calculate the Scope 2 emissions from electricity.

## Synthesis of Activity Data
In cases where the dataset lacks sufficient activity data, the back end uses synthetic data generation to fill in gaps. This approach ensures a robust dataset that can support accurate modeling:

1. SMOTE for Resampling:
* Synthetic Minority Over-sampling Technique (SMOTE) is used to enhance minority classes in categorical and binary features, ensuring balanced data distribution.
python

2. Generative Adversarial Networks (GANs):
* A GAN architecture is used to generate synthetic data based on existing patterns, increasing the model’s training data for improved accuracy.
