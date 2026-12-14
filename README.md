# Vehicle tracking with linear parameter-varying MPC

A six-state vehicle model predicts motion over ten steps. At each 20 ms simulation interval, a constrained quadratic program chooses increments in steering and acceleration. The first pair is applied before the model is updated.

## Reproduce the simulation

```sh
python -m pip install numpy==1.26.4 scipy==1.11.4 matplotlib==3.8.0 qpsolvers==4.13.0 quadprog==0.1.14
python MAIN_MPC_car_general.py
```

Tested on Python 3.11 with `MPLBACKEND=Agg` for a headless run. [Controller](MAIN_MPC_car_general.py) · [Dynamics, trajectories and constraints](support_files_car_general.py)

## Default trajectory

Trajectory 3, version 2 ran for **154 simulated seconds** across **7,701 samples**. The root mean square of the Euclidean position error was **1.010 m**. Peak position error was **5.047 m**. Both metrics compare simulated X and Y with the reference at matching timestamps. The 20 ms step describes model time. Wall-clock deadlines and hardware performance were not measured.

[Compare the simpler lateral controller](https://github.com/adityamourya6/Model-Predictive-Control-Systems-Linear-time-invarient-system-)
