Price Elasticity of Demand Analysis

Retail pricing optimization using Random Forest (R²=0.95) + elasticity modeling across 100K transactions

🎯 Key Results
✅ Overall elasticity: -0.0515 (highly inelastic → price ↑ = revenue ↑)

✅ Cross-price elasticity: +0.0470 (competitors ↑ = our sales ↑ 0.05%)

✅ Revenue simulation: 20% price hike → 19.99% revenue boost

✅ Random Forest: R² 0.95, RMSE 12.80 (Price + Item_Encoded = top features)

✅ 176 products → all inelastic (perfect for price increases)

📊 Live Demo
Click price_elasticity.ipynb to see:

Elasticity heatmaps & simulations

Random Forest feature importance

Revenue optimization charts

Competitor cross-price analysis

💼 Business Impact
text
20% Price ↑ → 19.99% Revenue ↑ 
Monitor competitors → Capitalize on +0.047 cross-elasticity
Deploy RF model for dynamic pricing
🛠️ Tech Stack
text
🐍 Python | 📚 Pandas/NumPy | 🌲 RandomForestRegressor | 📊 Plotly
⚙️ Scikit-learn | 🔢 Elasticity modeling | 💰 Revenue simulation
🚀 Run Locally
bash
pip install -r requirements.txt
jupyter notebook price_elasticity.ipynb