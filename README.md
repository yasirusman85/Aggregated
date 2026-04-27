Research Summary and Results Analysis
We successfully implemented a Sequential Inference Workflow to evaluate your DenseNet121 ensemble without crashing the Google Colab environment. Here is a breakdown of what we did and what your results mean:

1. What We Did (The Process)
Memory Management: Instead of loading all three models into RAM simultaneously, we loaded one, generated predictions, saved them as lightweight numpy arrays, and then completely cleared the model from memory using gc.collect() before loading the next.
Controlled Testing: We sampled exactly 1000 images from the OASIS dataset. By setting shuffle=False in the data generator, we ensured that every model evaluated the exact same images in the exact same sequence, making the "Soft Voting" aggregation scientifically valid.
Aggregation (Soft Voting): We took the probability scores from all three models and averaged them. This allows the ensemble to reach a consensus, often correcting individual model errors.
2. Analysis of the Results
Looking at the output of the final cells:

Individual Model Performance:

Model 1: ~25.00% accuracy (performing near random chance for 4 classes).
Model 2: ~33.20% accuracy.
Model 3: 64.30% accuracy (The strongest individual performer).
Aggregated (Soft Voting) Performance:

Accuracy: 57.30%
Note: In this specific run, the aggregated accuracy is lower than your best model (Model 3). This usually happens when the "weaker" models (Model 1 and 2) provide incorrect predictions with high confidence, dragging down the average of the strong model.
3. Classification Report Insight
Moderate Dementia: Has the highest recall (0.81), meaning the ensemble is very good at identifying this stage when it is present.
Mild Dementia: Has high precision (0.85), meaning when the model predicts Mild Dementia, it is usually correct, though it misses many cases (low recall).
Conclusion for your research: This workflow proves that you can run complex ensembles on limited hardware. To improve the "Discovery" section of your paper, you might consider "Weighted Soft Voting," where you give more importance to Model 3 since it is significantly more accurate than the others.

