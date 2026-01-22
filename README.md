# Hong Kong Weather Analysis & Forecasting with Parallel Computing

This project implements a high-performance, data-intensive framework to analyze Hong Kong’s weather patterns using large-scale historical data from the Hong Kong Observatory. Leveraging parallel computing, we efficiently process and model over 4 million weather records, enabling both computational speed and robust climate insights.

## Key Features

- **Parallel Data Processing:**  
  Accelerated file processing by 80% using parallel data collection techniques.
- **Parallel Model Training:**  
  Achieved up to 4.55× faster training for complex algorithms (Random Forest, Support Vector Regression) via parallelization.
- **Comprehensive Meteorological Analysis:**  
  Integrated multiple weather variables (temperature, humidity, rainfall, solar radiation, wind speed, cloud cover, evaporation, pressure, dew point) for holistic insights.
- **Accurate Forecasting:**  
  Parallelized Support Vector Regression delivers optimal temperature prediction (Test RMSE: 1.98°C).

##  Key Insights

1. **Cloud Cover & UV Risk:**  
   Cloud cover scatters solar radiation, leading to substantial UV exposure risk even on cloudy days.
2. **Pressure Systems as Indicators:**  
   Atmospheric pressure systems reliably signal distinct weather conditions in Hong Kong.
3. **Urban Heat Island Effect:**  
   Urban areas consistently record temperatures 1–2°C higher than surrounding rural regions, confirming the heat island phenomenon.

## Results

- **Data Volume:** 4+ million weather records analyzed
- **Performance Gains:**  
  - 80% reduction in file processing time  
  - Up to 4.55× faster model training
- **Best Model:**  
  - Support Vector Regression (Test RMSE: 1.98°C)

