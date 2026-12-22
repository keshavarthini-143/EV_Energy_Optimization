# Title of the Project

**Energy Optimization in EV Charging Using Neural Network and Gaussian Probability**

This project predicts future electric vehicle (EV) charging demand using an Artificial Neural Network (ANN) and Gaussian Process Regression (GPR). It also uses the predicted demand to create a cost-effective charging schedule while considering charging station capacity and electricity prices.

## About

**Energy Optimization in Electric Vehicle Charging Using Neural Network and Gaussian Probability** is a project designed to predict EV charging station demand and optimize charging costs.

The increasing use of electric vehicles creates a need for efficient charging management. Charging stations may experience high demand during certain hours, which can increase electricity costs and create load management challenges.

This project uses historical EV charging data from the ACN-Data dataset to predict the next-hour charging demand. An Artificial Neural Network (ANN) learns the demand patterns, while Gaussian Process Regression (GPR) models the prediction errors and provides uncertainty information.

Based on the predicted demand, a Linear Programming (LP) optimization method schedules flexible charging energy during lower-tariff hours without exceeding the specified station capacity.

The main objective is to improve demand prediction and reduce estimated charging costs through intelligent scheduling.

## Features

- Predicts next-hour EV charging demand using an Artificial Neural Network.
- Uses Gaussian Process Regression to improve prediction accuracy by learning ANN prediction errors.
- Provides prediction intervals to represent uncertainty in demand forecasts.
- Identifies possible high-demand charging periods.
- Uses Linear Programming for charging schedule optimization.
- Considers electricity tariffs and charging station capacity.
- Uses historical ACN-Data for model training and testing.
- Provides demand prediction, uncertainty analysis, and cost comparison.
- Supports better planning of EV charging operations.

## Requirements

**Hardware Requirements**
- Processor: Intel i3 or above.
- RAM: Minimum 8 GB recommended.
- Storage: Sufficient space for the dataset, Python libraries, and project results.
- Internet connection for Google Colab and package installation.

**Software Requirements**
- Operating System: Windows 10/11 or Linux.
- Programming Language: Python 3.x.
- Development Environment: Google Colab or Visual Studio Code.
- Dataset: ACN-Data (historical EV charging dataset).

**Libraries and Frameworks**
- TensorFlow / Keras – For building and training the Artificial Neural Network.
- Scikit-learn – For data preprocessing and performance evaluation.
- NumPy – For numerical calculations.
- Pandas – For dataset loading and processing.
- SciPy – For Gaussian Process and optimization-related calculations.
- Matplotlib – For generating graphs and visualizations.
- OpenPyXL – For reading Excel datasets.

## System Architecture

The system follows these main steps:

1. **Dataset Collection:** Historical EV charging data is collected from the ACN-Data dataset.
2. **Data Preprocessing:** Missing values, time information, and demand-related features are processed.
3. **Feature Extraction:** Features such as hour, day, weekend, previous-hour demand, previous-day demand, and rolling average are prepared.
4. **ANN Model:** The Artificial Neural Network predicts the next-hour charging demand.
5. **Gaussian Process Regression:** GPR learns the residual errors from ANN predictions and provides uncertainty information.
6. **Demand Analysis:** The predicted demand is analyzed to identify possible high-demand periods.
7. **Optimization:** Linear Programming creates a charging schedule based on electricity tariffs and station capacity.
8. **Result Visualization:** Prediction accuracy, prediction intervals, demand alerts, and estimated cost comparisons are displayed.

<img width="870" height="477" alt="image" src="https://github.com/user-attachments/assets/3908f62a-d855-491a-a0a0-67d85229252f" />


## Output

### Output 1 – EV Charging Demand Prediction

The system predicts the next-hour EV charging demand using the trained ANN model and ANN-GP hybrid model.

**Reported ANN + GP performance:**
- MAE: 8.3425 kWh
- RMSE: 11.5266 kWh
- R² Score: 0.7893
  <img width="956" height="377" alt="image" src="https://github.com/user-attachments/assets/ca7dbb6c-57fd-4f97-99f2-bfbfe7c08571" />


### Output 2 – Prediction Uncertainty Analysis

The Gaussian Process Regression model estimates prediction uncertainty. A conformal calibration method is used to construct prediction intervals.

**Reported results:**
- Prediction Interval Coverage Probability (PICP): 96.50%
- Mean Prediction Interval Width (MPIW): 53.23 kWh
- Calibration quantile: 2.9619
<img width="953" height="376" alt="image" src="https://github.com/user-attachments/assets/cfe34c87-cd6e-48ad-bf2a-c8a650d448cc" />

### Output 3 – Peak Demand Alert

The system identifies possible high-demand periods using demand thresholds.

- Accuracy: 92%
- Precision: 78%
- Recall: 66%
- F1-score: 72%

### Output 4 – Optimized EV Charging Schedule

The Linear Programming method shifts flexible charging energy towards lower-tariff hours while maintaining the total scheduled energy and the specified capacity limit.

**Reported optimization results:**

| Parameter | Before Optimization | After Optimization |
|---|---:|---:|
| Total Energy | 26,025.52 kWh | 26,025.52 kWh |
| Estimated Cost | ₹2,10,913.47 | ₹2,02,693.43 |
| Maximum Hourly Load | 93.39 kWh | 93.39 kWh |

**Estimated Cost Reduction: 3.9%**

*Note: The cost reduction is based on illustrative electricity tariff values and the predicted demand. It is not a measured real-world saving.*
<img width="956" height="402" alt="image" src="https://github.com/user-attachments/assets/a8a82ba9-6ad4-4ed8-8892-bfefea0aa019" />


## Results and Impact

The proposed system combines Artificial Neural Networks and Gaussian Process Regression to predict EV charging demand and estimate prediction uncertainty. The model achieved an R² score of 0.7893 with an MAE of 8.3425 kWh on the test dataset.

The prediction intervals provide information about the uncertainty in the forecast, while the peak demand alert system helps identify possible high-demand periods.

The Linear Programming optimization method shifts flexible charging energy towards lower-tariff hours. In the reported experiment, the estimated charging cost was reduced by 3.9% while maintaining the same total energy and maximum hourly load.

This project can support better EV charging demand planning, cost management, and charging station energy management. It can also serve as a foundation for future work involving real-time charging data and individual EV charging requirements.

## Articles Published / References

The project is based on research related to:

1. Electric vehicle charging demand forecasting.
2. Artificial Neural Networks for time-series prediction.
3. Gaussian Process Regression and uncertainty estimation.
4. Conformal prediction for prediction interval calibration.
5. Linear Programming for energy scheduling and optimization.
6. ACN-Data: A Public Dataset for Electric Vehicle Charging Research.

[1] Z. J. Lee, T. Li, and S. H. Low, “ACN-Data: Analysis and Applications of an Open EV Charging Dataset,” in Proc. 10th ACM Int. Conf. Future Energy Systems (e-Energy ’19), 2019, pp. 139–149. 
authors.library.caltech.edu+1


[2] C. E. Rasmussen and C. K. I. Williams, Gaussian Processes for Machine Learning. Cambridge, MA, USA: MIT Press, 2006. 
the Gaussian Process web site


[3] J. Lei, M. G'Sell, A. Rinaldo, R. J. Tibshirani, and L. Wasserman, “Distribution-Free Predictive Inference for Regression,” Journal of the American Statistical Association, vol. 113, no. 523, pp. 1094–1111, 2018. 
Taylor & Francis Online


[4] D. P. Kingma and J. Ba, “Adam: A Method for Stochastic Optimization,” in Proc. Int. Conf. Learning Representations (ICLR), 2015. 
da
