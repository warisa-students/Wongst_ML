# Topic

- Develop a data‑driven framework to predict residual stress distributions in friction stir spot welds (FSSW) of aluminum alloys.
- Use both process parameters and in‑situ thermal measurements as model inputs.
- Define target outputs as residual stresses at five circumferential locations around each weld spot.
- Include key FSSW process parameters as input features: tool rotation speed, plunge depth, and dwell time.
- Augment these with temperature features extracted from infrared thermography (about 400–500 frames per weld).
- For tractability, initially focus on one or a small number of representative image locations or time‑series trajectories (e.g., selected pixels/regions of interest).
- Design the code and data pipeline so that multiple spatial points per weld can be incorporated later without major restructuring.


# Tasks

- Collect raw data into `raw_data` folder.
- Develop a data processing pipeline.