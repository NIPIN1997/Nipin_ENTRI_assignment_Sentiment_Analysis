# Sentiment Analysis
## Dataset
The dataset has columns: Comment, Emotion
## Preprocessing
1. The dataset was checked for missing values. No missing values were identified in the dataset.
2. The dataset was checked for duplicate comments. There were 3 duplicate comments. The duplicate comments were removed keeping only the first occurrence.
3. Text cleaning was applied to the dataset.
4. Tokenization was applied to the comments.
5. Stop words were removed from the tokens.
6. The dataset was split into training and test sets.
7. CountVectorizer was applied on train and test sets separately to create a bag of words.
## Training the model
The algorithms used are: 
1. Naive Bayes
2. SVC
## Comparing the models
SVC was identified as the best model with an accuracy of 93.26%.