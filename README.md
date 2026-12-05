# Laptop Price Analysis and Prediction

Exploratory data analysis and machine learning on 1,275 laptop models: what drives laptop prices, and how well price and laptop type can be predicted from the specifications. Course project; the task brief is in [`Machine Learning Project.pdf`](Machine%20Learning%20Project.pdf).

## Dataset

`laptop_prices.csv`: 1,275 laptops with 23 columns, including brand, type, screen size and resolution, RAM, CPU, GPU, storage, operating system, weight and price in euros.

## What I did and what I found

| Task | Method | Finding |
|---|---|---|
| **a. Top brands** | count products per brand | Dell (291), Lenovo (289), HP (268), Asus (152), Acer (101) |
| **b. Price by brand** | mean price per brand | Highest: Razer (€3,346 on average). Lowest: Vero (€217) |
| **c. What correlates with price** | Pearson correlation and heatmap | RAM is the strongest (r = 0.74), then CPU frequency (0.43); weight (0.21) and screen size (0.07) matter little |
| **d. Feature engineering** | new `StorageTotal` column | primary + secondary storage |
| **e. Predict price** (regression) | Linear Regression vs. Random Forest on RAM, screen size, CPU frequency, primary storage and GPU brand (one-hot encoded); 80/20 split and 5-fold cross-validation | **Random Forest is best**, see table below |
| **f. Predict laptop type** (classification) | Random Forest classifier on screen size, RAM, primary storage and weight | 70.6% accuracy; weight is by far the most important feature |

### Price prediction

| Model | Test RMSE | Test R² | 5-fold CV R² |
|---|---:|---:|---:|
| Linear Regression | €405.6 | 0.669 | 0.601 |
| **Random Forest** | **€325.6** | **0.786** | **0.706** |

### Laptop-type classification

The Random Forest classifier reached **70.6% accuracy** on 255 test laptops (weighted F1 0.70). Feature importance: weight 0.54, screen size 0.17, RAM 0.17, primary storage 0.12. It recognises the common types well (Notebook F1 0.82), but it never predicts the rare ones, such as Netbook and Workstation, because there are only a few dozen examples of each.

## Next steps

- Compare the Random Forest classifier with other classifiers (logistic regression, gradient boosting) and use class weights for the rare laptop types.
- Drop the 12 laptops with no `TypeName` before classifying (the label encoder currently treats the missing value as a seventh type).
- Add CPU model, GPU model and screen resolution to the price model.

## How to run

1. Open `Sadia Islam Nova_Online_ML Project.ipynb` in Google Colab or Jupyter.
2. Point `file_path` to `laptop_prices.csv` (included in this repository). The notebook mounts Google Drive by default.
3. Install the requirements if needed: `pip install pandas numpy matplotlib seaborn scikit-learn`

## License

The notebook code is released under the [MIT License](LICENSE). The MIT License does not cover `laptop_prices.csv`, which keeps the licence of its original source, or the course brief `Machine Learning Project.pdf`.

## Author

**Sadia Islam Nova** · [Portfolio](https://1804091sadia.github.io) · [LinkedIn](https://www.linkedin.com/in/sadia-islam-nova)
