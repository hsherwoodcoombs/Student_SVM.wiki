# Classification vs. Regression

This problem would be considered **binary classification** because the goal is to identify (and classify) the students who need intervention to prevent failure. 
- Classification takes discrete class labels as inputs and evaluates a decision boundary. The evaluation is based on accuracy.

# Exploring the Data
The student data is divided between features and our target (passed)

## We can make a number of observations simply off the dataset including graduation rate:

Total number of students: 395

Number of features (excluding the target column): 30

Number of students who passed: 265

Number of students who failed: 130

Graduation rate of the class: 67.09%

## Taking a deeper looking and applying some scikit-learn utilities we can come up with a few more notable points:

- We are working with a pandas dataframe
- The dataframe is indexed 0 to 394
- There are **395 data entries** (rows) and **31 features** (columns)
    - Therefore, our data-frame is 395 rows x 31 columns
- Datatypes: there are 13 features of type int and 18 features which act as objects
- Student Ages
    - The oldest test subject is 22 and the youngest is 15
    - The average subject from the test was 17
- Absences
    - The maximum number of absences among the test subjects was 75 and the minimum was 0
    - The average was 4

It is often the case that the data you obtain contains non-numeric features. This can be a problem, as most machine learning algorithms expect numeric data to perform computations with. Since our data has many columns with categorical variables (two or more non-numerical values) it is an easy solution to create more columns by expanding the categories out: we call these "dummy" variables. 

## Training and Testing Data Split
The next step is to randomly shuffle and split the data into training and testing subsets. I choose to perform a 75%-25%. 

The results of my split: 

Training set: 296 samples (296, 48)

Test set: 99 samples  (296, 48)

Notice how the shape of the data has changed since we added the dummy variables!