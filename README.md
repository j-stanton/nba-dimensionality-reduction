# NBA player archetypes with an autoencoder

What do NBA players look like when you squash nearly 50 stats down to just two numbers? This notebook takes 2022-23 season stats, compresses them with an autoencoder, and then groups players into archetypes.

## What's in here

1. **Cleaning the data.** The raw stats had some quirks:
   - a typo in one player's three-pointers ("1.s6"), rebuilt from 3PA × 3P%
   - missing shooting percentages, recomputed from the makes and attempts instead of filled with zeros
   - around 150 rows where field goals didn't equal twos plus threes because of rounding, fixed by rebuilding season totals and converting back to per-game numbers
2. **Autoencoder.** A Keras autoencoder with a 2D bottleneck and L1/L2 regularisation learns a compact picture of each player. Reconstruction error flags the players who don't fit the usual patterns.
3. **Clustering.** A self-organising map (MiniSom) and k-means group players in the 2D space, and z-scores by cluster show what makes each group different (for example defensive specialists versus inefficient low-usage players).

## Files

| File | What it is |
|---|---|
| `assignment2.ipynb` | The full analysis |
| `nba_2022-23_stats.csv` | Player stats for the 2022-23 season |
| `requirements.txt` | Python packages |

## Running it

```bash
pip install -r requirements.txt minisom
jupyter notebook assignment2.ipynb
```

Built with pandas, NumPy, scikit-learn, TensorFlow/Keras, MiniSom, Matplotlib and seaborn.
