# Reproducibility Guide

This guide describes how to reproduce all experimental results in the paper.

## 1. Environment Requirements

### Software Versions
- Python 3.8+
- PyTorch 1.12+
- NumPy 1.21+
- Pandas 1.3+
- scipy 1.7+
- matplotlib 3.4+

### Install Dependencies
```bash
pip install torch numpy pandas scipy matplotlib
```

## 2. Data Generation

### Generate Training and Test Datasets
```bash
cd microgrid_integrated/code
python generate_reproducible_dataset.py
```

Generated files:
- `数据/train_pv_load_price.csv` - Training set (20 days × 96 steps = 1920 steps)
- `数据/test_pv_load_price.csv` - Test set (30 days × 96 steps = 2880 steps)
- `数据/parameter_documentation.json` - Parameter documentation

### Random Seeds
| Dataset | Seed | Purpose |
|---------|------|---------|
| Training data | 42 | Generate PV, load, price sequences |
| Test data | 2024 | Generate test PV, load, price sequences |
| Algorithm training | [42, 123, 456, 789, 2024] | 5 independent seeds, results averaged |

## 3. Run Simulation Experiments

### Run Main Simulation
```bash
python microgrid_run.py
```

Select option 1 for basic simulation, input seeds: 42, 123, 456, 789, 2024

### Run MPC Comparison
```bash
python mpc_controllers.py
```

### Run Baseline Simulation
```bash
python -c "from microgrid_experiments import run_baseline_simulation; run_baseline_simulation(seed=42)"
```

## 4. Parameter Documentation

### PV Generation Formula
```
Daytime (6:00-18:00): PV(t) = PV_capacity * sin(π * (hour - 6) / 12) * weather_factor + N(0, 80)
Nighttime: PV(t) = 0
weather_factor: 30% probability U(0.6, 0.9), otherwise 1.0
PV_capacity = 1500 kW
```

### Load Generation Formula
```
Peak (8:00-11:00, 18:00-22:00): Load(t) = base_load * 1.8 + N(0, 100)
Flat (12:00-16:00): Load(t) = base_load * 0.7 + N(0, 100)
Valley (other periods): Load(t) = base_load * 0.5 + N(0, 100)
base_load = 600 kW
Constraints: 300 ≤ Load ≤ 1500
```

### Spot Price Formula
```
Day-ahead: day_ahead(t) = base_price * [1 + seasonality * (sin(π*(hour-8)/16) + 1)/2]
Real-time: real_time(t) = max(0.1, day_ahead(t) + N(0, volatility * day_ahead(t)))
base_price = 0.6, seasonality = 0.4, volatility = 0.3
```

### TOU Prices (Zhejiang 2025 Policy)
| Period | Price (CNY/kWh) | Time Range |
|--------|-----------------|------------|
| Critical peak | 1.242712 | 9:00-11:00, 15:00-17:00 |
| Peak | 1.129738 | 8:00-9:00, 17:00-23:00 |
| Flat | 0.753159 | 13:00-15:00, 23:00-24:00 |
| Valley | 0.286200 | 0:00-8:00, 11:00-13:00 |

### Algorithm Parameters
| Parameter | Value | Description |
|-----------|-------|-------------|
| γ (discount factor) | 0.99 | SAC discount factor |
| τ (soft update) | 0.005 | Target network update |
| lr (learning rate) | 3e-4 | Optimizer learning rate |
| α (entropy coefficient) | 0.2 | SAC entropy regularization |
| batch_size | 512 | Batch size |
| hidden_dim | 256 | Hidden layer dimension |
| replay_buffer_size | 1e6 | Replay buffer size |
| target_entropy | -3.0 | Target entropy |

### System Parameters
| Parameter | Value | Description |
|-----------|-------|-------------|
| PV capacity | 1500 kW | 3×500 kW arrays |
| Storage capacity | 1000 kWh | LiFePO4 battery |
| Storage power | 500 kW | Charge/discharge power |
| Charge/discharge efficiency | 0.95 | Bidirectional efficiency |
| SOC min | 0.2 | 20% |
| SOC max | 0.9 | 90% |
| Transformer capacity | 1250 kVA | |
| Demand charge | 48 CNY/kW/month | Zhejiang standard |
| Transformer capacity charge | 30 CNY/kVA/month | Zhejiang standard |

## 5. Reproduction Steps

### Step 1: Generate Data
```bash
cd microgrid_integrated/code
python generate_reproducible_dataset.py
```

### Step 2: Run Training (5 seeds)
```bash
python microgrid_run.py
# Select option 1, input seeds: 42, 123, 456, 789, 2024
```

### Step 3: Run Testing
```bash
python microgrid_run.py
# Select option 1, mode: test, use same seeds
```

### Step 4: Run Comparison Experiments
```bash
python mpc_controllers.py
```

### Step 5: Generate Figures
```bash
python generate_final_figures.py
```

## 6. Expected Results

### Statistics (based on seed 42)
- Training set PV mean: ~440 kW
- Training set load mean: ~570 kW
- Spot price mean: ~0.74 CNY/kWh
- Test set has consistent statistical properties with training set

### Statistical Methods
- 5 independent seeds (42, 123, 456, 789, 2024)
- Results reported as mean ± standard deviation
- 95% confidence intervals reported

## 7. Code Structure

```
microgrid_integrated/
├── code/
│   ├── microgrid_core.py              # Core environment class
│   ├── microgrid_config.py            # Configuration parameters
│   ├── microgrid_price.py             # Price model
│   ├── microgrid_experiments.py       # Experiment functions
│   ├── microgrid_run.py               # Entry point
│   ├── mpc_controllers.py             # MPC comparison
│   ├── generate_reproducible_dataset.py  # Data generation
│   ├── generate_final_figures.py      # Final figure generation
│   └── common_utils.py                # Common utilities
├── 数据/
│   ├── train_pv_load_price.csv        # Training dataset
│   ├── test_pv_load_price.csv         # Test dataset
│   ├── parameter_documentation.json   # Parameter documentation
│   └── REPRODUCIBILITY_GUIDE.md      # This file
├── data/
│   ├── daily_costs_30day_by_method.csv  # Daily cost data
│   ├── cost_breakdown_by_method.csv     # Cost breakdown
│   └── seed_results.csv                 # Seed results
├── 结果/
│   └── (experiment output)
└── 论文图片整理/
    └── (generated figures)
```

## 8. Notes

1. **Random seeds must be strictly consistent**: All random operations use the same seeds
2. **Data files must be generated by scripts**: Do not manually modify CSV files
3. **Environment versions must match**: Use specified versions of Python and dependencies
4. **GPU/CPU differences**: PyTorch may have minor floating-point differences, but results should be statistically consistent