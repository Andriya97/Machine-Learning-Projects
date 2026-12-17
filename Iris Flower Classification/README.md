# Iris Flower Classifier

A machine learning project that classifies Iris flowers into three species — Setosa, Versicolor, and Virginica — using flower measurements.

## How to Run

1. Open the notebook in Google Colab or Jupyter Notebook.
2. Ensure the required Python libraries are installed:
   - scikit-learn
   - pandas
   - matplotlib
3. Run all cells from beginning to end.
4. No external dataset files are needed because the Iris dataset is loaded directly from `sklearn.datasets`.

## Results (Test Set)

The dataset was split into 80% training data and 20% testing data.

| Model | Accuracy |
|---|---:|
| Baseline (most frequent) | 33.33% |
| k-Nearest Neighbours (k = 5) | 100% |
| Decision Tree | 93.33% |

### Confusion Matrix of the Chosen Model

Chosen model: k-Nearest Neighbours (k-NN)
The confusion matrix for the k-NN model is displayed in the notebook.

## Conclusion

The k-NN model achieved the highest test accuracy of 100%, outperforming the Decision Tree model, which achieved 93.33%. Both models performed significantly better than the baseline model, which achieved 33.33% accuracy. I chose k-NN because it correctly classified all 30 test samples. This experiment demonstrates how machine learning algorithms can classify flower species based on their measurements.