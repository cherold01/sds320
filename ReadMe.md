# Nepal Flash Flood Change Detection

This project investigates change detection for the Nepal flash flood of August 26, 2026. The final pipeline uses the `ChangeDetection` package from TorchGeo. Several other change-detection algorithms were also tested.

## Environment

Install the project environment using `environment.yml`.

## Final pipeline

`pipeline_whole_AOI.ipynb` is the final, self-contained notebook. It can be used to train the model, generate predictions, and visualize the results. User settings allow you to run prediction-only or visualization-only workflows.

## Other notebooks

The remaining notebooks document the prototyping process and are included for reproducibility and comparison.

- `data_availability.ipynb` checks data availability for the area and dates of interest.
- `change_detection_mini.ipynb` compares several zero-shot change-detection algorithms.

The following notebooks must be run in this order:

1. `data_loader.ipynb`
2. `preprocessing.ipynb`
3. `torchgeo.ipynb`
4. `model_comparison.ipynb`

These notebooks were used to prototype the final modeling pipeline.
