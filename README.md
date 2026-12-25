<p align="center"><img src="assets/banner.svg" width="100%" alt="Planning Experiments: early drafts of a Hybrid A* planner"></p>

My first tries at a Hybrid A\* planner for a small autonomous vehicle, from 2018, kept for reference and no longer maintained. The planner they led to, and tested versions of the other methods, are in [Path Planning for Autonomous Vehicles](https://github.com/sharathsrini/Path-Planning-For-Autonomous-Vehicles).

<table><tr>
<td width="33%"><img src="plots/goal_0_-15.png" width="100%" alt="A path that loops round to a goal behind the car"></td>
<td width="33%"><img src="plots/goal_200_-200.png" width="100%" alt="A path to a goal ahead and to the right"></td>
<td width="33%"><img src="plots/goal_200_0.png" width="100%" alt="A path straight ahead that sways from side to side"></td>
</tr></table>

These early paths reach their goals but sway from side to side. That is why the later planner charges extra for steering and for changing it.

### Scripts, in rough order

| File | What it tries |
|---|---|
| [`01_first_hybrid_astar.py`](scripts/01_first_hybrid_astar.py) | The first version: arcs at a few steering angles, no car shape |
| [`02_with_footprint.py`](scripts/02_with_footprint.py) | Checks nine points of the car against the grid |
| [`03_with_footprint_clean.py`](scripts/03_with_footprint_clean.py) | The same, tidied |
| [`04_from_the_cart_notebook.py`](scripts/04_from_the_cart_notebook.py) | Exported from a notebook |
| [`05_ros_service.py`](scripts/05_ros_service.py) | Runs as a ROS service |
| [`06_ros_node_early.py`](scripts/06_ros_node_early.py), [`07_ros_node.py`](scripts/07_ros_node.py) | Run as a ROS node |
| [`08_new_state_grid.py`](scripts/08_new_state_grid.py) | Splits headings into 60 bins |
| [`09_local_planner.py`](scripts/09_local_planner.py) | Closest to the planner in the main repo |

The [`notebooks/`](notebooks) follow the same path. Start with [`09_local_planner_clean.ipynb`](notebooks/09_local_planner_clean.ipynb).

All the scripts are valid Python 3, but they were written for 2018 versions of numpy, and some call `np.int`, which numpy has since removed. Use `numpy<1.24`. Files 05 to 07 also need ROS 1.

### Credits

Earlier versions of this repo contained code from [PythonRobotics](https://github.com/AtsushiSakai/PythonRobotics) by Atsushi Sakai and contributors (MIT): RRT\*, Dubins paths, the dynamic window approach, potential fields and pure pursuit. Those files have been removed and are still in the git history under that licence.

---

<sub>By <a href="https://github.com/sharathsrini">Sharath Srinivasan</a> · more work at <a href="https://sharathsrini.github.io">sharathsrini.github.io</a></sub>
