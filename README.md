# Drone Trajectory Simulation

First steps in flying a simulated drone from Python with `pysimverse`: a scripted diagonal flight, and live keyboard control.

## Run it

Install and open the PySimverse simulator, then:

```bash
git clone https://github.com/KanishkPatel0206/drone_traj_sim.git
cd drone_traj_sim
pip install pysimverse
python first_flight.py     # scripted flight
python teleop_key.py       # keyboard control
```

## What the scripts do

- **`first_flight.py`** takes off, then repeats short forward and right moves nine times. Together they make a staircase that approximates a diagonal line. Then it lands.
- **`teleop_key.py`** flies the drone from the keyboard. Keep its window in front.

| Key | Action |
|---|---|
| `T` / `L` | Take off / land |
| `W` / `S` | Up / down |
| `A` / `D` | Turn left / right |
| Arrow keys | Move forward, back, left, right |
| `Q` or `Esc` | Land and quit |

## Next steps

- Fly a true diagonal with velocity control
- Avoid obstacles

My later drone project, with vision and control, is [Drone_landing_Rl](https://github.com/KanishkPatel0206/Drone_landing_Rl).

## Licence

[MIT](LICENSE)
