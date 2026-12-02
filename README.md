# DOF Explorer 🤖

An interactive Python notebook for learning how different three-degree-of-freedom robot configurations move.

## Current version: DOF Explorer 2.0

The latest notebook is **[DOF_Explorer_2.0.ipynb](DOF_Explorer_2.0.ipynb)**.

It provides interactive joint controls and a 3D visualization of three simplified robot models:

| Configuration | Joint types | Model represented |
|---|---|---|
| RRR | 3 revolute | Planar three-link robot arm |
| RPP | 1 revolute + 2 prismatic | Cylindrical-style robot |
| PPP | 3 prismatic | Cartesian robot |

## Features

- Select an RRR, RPP or PPP configuration.
- Change joint values using interactive sliders.
- View the resulting robot configuration in a 3D coordinate plot.
- Read the calculated end-effector X, Y and Z coordinates.
- Explore the basic forward-kinematics idea behind each model.

## Kinematics in this project

- **RRR:** Calculates the endpoint using cumulative revolute-joint angles and fixed link lengths.
- **RPP:** Converts a base rotation, radial extension and vertical extension into Cartesian coordinates.
- **PPP:** Represents independent translations along the X, Y and Z axes.

These are simplified educational models. The dimensions and slider ranges are illustrative and are not calibrated to a physical robot. The project does not currently implement inverse kinematics, dynamics, path planning, ROS integration or hardware control.

## Run in Google Colab

1. Open [DOF_Explorer_2.0.ipynb](DOF_Explorer_2.0.ipynb) in GitHub.
2. Select **Open in Colab**, or download the notebook and upload it to Google Colab.
3. Run the cells from top to bottom.
4. Use the dropdown and sliders to explore the robot configurations.

## Requirements

- Python 3
- NumPy
- Matplotlib
- ipywidgets
- Jupyter Notebook or Google Colab

Install dependencies if needed:

```bash
pip install numpy matplotlib ipywidgets
```

## Project background

The first version of DOF Explorer started as a simple interactive 2D RRR robot-arm visualization. Later experiments introduced RRR, RPP and PPP configuration selection. Version 2.0 brings these configurations into a more consistent 3D coordinate-based learning interface.

## Future improvements

- Add inverse-kinematics demonstrations.
- Add clearer joint-axis and coordinate-frame visualizations.
- Add more robot configurations after their kinematics are implemented and validated.
- Add trajectory visualization.

## Author

Mithravinda U
