## Model Building
I used the best features I made in the feature engineering section and fitted three different models.  The models I used were the decision tree classier, random forest classification, and logistic regression. These models are some of the best classification machine learning libraries in the SK learn python library.  These models are also nice since SK learn allows for them to be built, predict, and score using only a few lines of code.  

## Model Analysis
In order to score how well my models performed I made a confusion matrix and calculated the accuracy for each of the models.  Below I show the results of the models in order of accuracy. 

***

Decision Tree 
|     |  1   |  0   |
|---- |----  | ---- |
|  1  |  67  |  46  |
|  0  |  35  |  50  |

Accuracy: 0.5909


***


Random Forest 
|     |  1   |  0   |
|---- |----  | ---- |
|  1  |  69  |  44  |
|  0  |  32  |  53  |

Accuracy: 0.6161


***


Logistic Regression 
|     |  1   |  0   |
|---- |----  | ---- |
|  1  |  72  |  41  |
|  0  |  34  |  51  |

Accuracy: 0.6212



***

## Evaluation

I was surprised that logistic regression performed better than random forest.  This could be do to me only using the ten most predictive features.  Im happy with around 60% accuracy that these models achieved since I would make most likely make money in the long term if I used these predictions on future games based on the test performance. In order to make these predictions better I could have spent more time on feature engineering to be able to come up with some better predictors.  



