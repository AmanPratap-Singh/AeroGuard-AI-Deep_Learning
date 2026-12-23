# AeroGuard AI – Aircraft Engine Health Monitoring

## Project Overview
AeroGuard AI is a Deep Learning project that predicts the Remaining Useful Life (RUL) of aircraft turbofan engines using historical sensor data.

It uses an LSTM neural network to analyze engine sensor measurements and estimate the number of remaining operating cycles before failure.

## Dataset
NASA C-MAPSS Turbofan Engine Degradation Dataset (FD001).

- Training records: 20,631
- Testing records: 13,096
- Training engines: 100
- Testing engines: 100
- Input features: 24

## Technologies
- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Model Architecture
- LSTM: 64 units
- Dropout: 0.2
- Dense: 32 neurons
- Output: 1 neuron
- Sequence length: 30 cycles
- Trainable parameters: 24,897

## Model Performance

| Metric | Result |
|---|---:|
| Raw Test MAE | 11.98 |
| Raw Test RMSE | 17.14 |
| Capped Test MAE | 10.91 |
| Capped Test RMSE | 15.82 |
| NASA Score | 603.06 |

Evaluated on 100 unseen test engines.

## Project Workflow
1. Data loading and exploration
2. Exploratory Data Analysis
3. RUL calculation and clipping
4. Feature scaling
5. Sequence generation
6. LSTM model development
7. Model training
8. Model evaluation
9. Prediction error analysis

## Future Improvements
- Experiment with GRU and CNN-LSTM.
- Hyperparameter tuning.
- Interactive engine health dashboard.
- Prediction interface.

## Disclaimer
This is an educational project based on NASA C-MAPSS data. It is not certified for real-world aircraft maintenance or aviation safety decisions.
