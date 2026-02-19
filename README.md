California Housing Price Project
The focus of this project was to create a model to predict the housing price in the state of California. One of the goals was to use past data to practice and learn what variables could affect house pricing the most. This is a supervised regression model where the target is finding the median price of a home in the state of California.
Dataset
The data used in this project was the California Housing Prices dataset from Kaggle.
The dataset has 20,640 housing records with the following columns:
Longitude and latitude
Housing median age
Total rooms and total bedrooms
Population and households
Median income
Ocean proximity (categorical variable) – we switched this one to a numerical value
Median house value (target variable)
Exploratory Data Analysis (EDA)
During exploratory analysis:
Average income showed a strong positive correlation with house value.
Latitude and longitude did have an influence on housing prices.
The distribution of house prices appeared to be a little right-skewed.
Some values appeared maxed at the upper end of the distribution.
Visualizations included histograms and a correlation heatmap to better see relationships between variables.
Data Preprocessing
Several preprocessing steps were applied before model training:
Missing values in the bedrooms column were filled using the median to avoid problems with outliers.
Feature engineering was used by creating:
Rooms per household
Bedrooms per room
Population per household
The column ocean proximity was encoded using one-hot encoding.
The numerical features were scaled using StandardScaler to improve the model accuracy.
Models Implemented
Two regression models were created and trained:
Linear Regression
Used as a model to understand linear relationships between features and house prices.
Random Forest Regressor
A model capable of modeling non-linear relationships and feature interactions.
Model Evaluation
Model performance was compared using the following:
R² Score
Root Mean Squared Error
Random Forest performed better than Linear Regression, showing that housing prices are affected by variables that are non-linear.
Conclusion
In this project, machine learning was used to predict housing prices in California using demographic and geographic features from the dataset obtained from Kaggle. After cleaning the data, fixing features, and training models, Random Forest showed better predictive performance than Linear Regression. This shows that housing prices are influenced by variables that are non-linear. Overall, the project shows the importance of preparing a good model and the importance of using machine learning in real-life problems.
Tools used:
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
Google Colab
