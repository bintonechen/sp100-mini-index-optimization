# Mini-Index Fund Generation: AMPL vs Genetic Algorithm

## Project Overview
This project implements two optimization approaches to create a mini-index fund that tracks the S&P 100 index:

1. **AMPL (Mathematical Optimization)**
2. **Genetic Algorithm (AI-Driven)**

## HOW TO RUN:
1. Open Mini_Index_Fund_Generation.ipynb

2. Click "Run All" to:
- Fetch S&P 100 stock data
- Run both optimization approaches
- Display comparative results

## AMPL Configuration
If AMPL is not detected in your environment:

1. Uncomment one of these lines in the `calculate_weights_to_mimic_SP100()` function:
   ```python
   # add_to_path("/Applications/AMPL")  # For Mac
   # add_to_path("C:/AMPL")            # For Windows

2. Replace the path with your local AMPL installation directory
   
## Key Features
1. Real-time Data Fetching
- Automatically retrieves S&P 100 stock data using Yahoo Finance API

2. Dual Optimization Approaches 
- Mathematical optimization via AMPL 
- AI-driven optimization via Genetic Algorithm

3. Portfolio Size Comparison
- Tests portfolio sizes of 5, 10, 15, and 20 stocks

4. Comprehensive Performance Metrics
- Quarterly returns analysis
- Tracking error calculation
- Benchmark correlation scoring 
- Weight distribution visualization