experiment_log.csv: one row per training run. This goes in the Run Log table

final_test_results.csv: test accuracy, parameter count, training time and best settings per model. This is the main results table.

per_class_accuracy.csv: accuracy per clothing class for the three models.

val_curves.png: validation accuracy per epoch for the three winners.

*_confusion.png: a confusion matrix for each winning model.

*_test.json: the most common mistakes per model, such as shirt vs. T-shirt.
