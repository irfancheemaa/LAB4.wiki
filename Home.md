Welcome to the LAB4 wiki!

Two question were asked.

First question pertaining whether to keep the features in question 1.

- Yes, it would be ok to keep the feature because it allows us to know who survived based on the gender. The features could also be used to figure more about the data. 

Second question: algorithm you got better accuracy? Can you justify why?

- I was able to obtain better accuracy with SVM, which was 0.57 compared to 0.46 for NB. The advantage of using SVM is that it is able to handle multiple continuous and categorical variables. One great benefit of using SVM is that it generates optimal hyperplane which is used to minimize error. 


a. Description 
- k-nearest neighbor classier and classification problems using SVM and NB.

b. Objective 
- The first objective of the lesson was to find the correlation between 'survived' (target column) and 'sex' for the Titanic use case mentioned in the lessons PowerPoints, and discuss if we should keep those features. For question 2 and 3 Navies and support vector machine models were used to determine which would give better accuracy results and why. 

c. Design/Implementation 
- The following images contain the question that were answered and commented where it was necessary.
- The first few images are for question 1. It shows the process how it was implemented and the results of the accuracy for SVM and KNeighbor classifier.

1.  The required files are opened using using pandas. 
![](https://github.com/irfancheemaa/LAB4/blob/main/Screenshots/1.PNG)
2. Then the train data is checked for null files and correlation between 'sex' and 'survived' determined. 
![](https://github.com/irfancheemaa/LAB4/blob/main/Screenshots/2.PNG)
3. Using seaborn to looking at the data visually. 
![](https://github.com/irfancheemaa/LAB4/blob/main/Screenshots/3.PNG)
4. After combining the dataset, survived and passengerid is removed. 
![](https://github.com/irfancheemaa/LAB4/blob/main/Screenshots/4.PNG)
5.The support vector machine and KNeighbor classifier are used to determine the accuracy of each. 
![](https://github.com/irfancheemaa/LAB4/blob/main/Screenshots/5.PNG)

- The images below are for question 2. 
6. Glass dataset is opened and the data looked at to see what's inside. Also, assigning features to X variable and target to y variable.  
![](https://github.com/irfancheemaa/LAB4/blob/main/Screenshots/6.PNG)
7. Then the X and y variables are passed into the train_test_split function. 
![](https://github.com/irfancheemaa/LAB4/blob/main/Screenshots/7.PNG)
8.The Navies Bayes model is fitted with the training dataset and predicted based on test
![](https://github.com/irfancheemaa/LAB4/blob/main/Screenshots/8.PNG)
- The image below is for question 3. SVM method was applied and compared to Naïve Bayes to see which would give better accuracy. 
9. Support vector machine method is used to compare it with the previous method. 
![](https://github.com/irfancheemaa/LAB4/blob/main/Screenshots/9.PNG)
d. Video Link
https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=95d7a102-1680-4fe4-b3f4-accd016f4d86
e. Conclusion
- i: What you learned form the ICP.
- For this ICP I learned how to impalement three different methods, which are SVM, KNeighbor and Navies Bayes. Also, comparing the accuracy of each and find out why there is difference in the accuracies. 
- ii: What are the challenges you have faced.
- I had trouble at first splitting the dataset into the right categories before I could apply each method.  