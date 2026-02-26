## Predicting Vehicle Fuel Economy from Technical Specifications (U.S. EPA Fuel Economy Dataset)  
* Built a multi-output CatBoost regressor to forecast MPG/MPGe from pre-test vehicle specs, engineering 50+ features
including transmission family/gear count and key powertrain indicators.
* Parsed messy text fields into structured signals (engine-description flags like flex-fuel/direct-injection and normalized
EV motor descriptors) and achieved strong generalization on unseen model years (R² 0.94).
