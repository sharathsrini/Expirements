<p align="center"><img src="assets/banner.svg" width="100%" alt="Planning Experiments: A*, Hybrid A*, RRT*, dynamic window and potential fields, side by side"></p>

My scratchpad while building planners for a small autonomous vehicle. Each file is one idea tried quickly; the cleaned-up versions live in [Path Planning for Autonomous Vehicles](https://github.com/sharathsrini/Path-Planning-For-Autonomous-Vehicles).

### Map of the experiments

```mermaid
flowchart TB
    subgraph Grid search
      A["A-star_clean.py<br/>A* on a grid"] --> H["local_planner-hybridAstar-Clean.ipynb<br/>Hybrid A* for a car"]
      A --> R["Astar_ROS.py<br/>A* as a ROS node"]
    end
    subgraph Sampling
      T["rrt_star.py<br/>RRT*"] --> TS["rrt_star_steering.py<br/>RRT* with steering limits"]
    end
    subgraph Reactive
      D["dwa2.py<br/>dynamic window approach"]
      P["potentialfield.py<br/>attractive and repulsive fields"]
    end
    subgraph Following
      DB["dubins_path.py"] --> PP["pure_pursuit_test.py"]
    end
```

| Start with | Why |
|---|---|
| [`local_planner-hybridAstar-Clean.ipynb`](local_planner-hybridAstar-Clean.ipynb) | The cleanest Hybrid A* notebook, with plots |
| [`Dynamic_window_approach.ipynb`](Dynamic_window_approach.ipynb) | Picks speed and turn rate each step by scoring short predicted arcs |
| [`RRTstar.ipynb`](RRTstar.ipynb) | Sampling-based planning, step by step |
| [`potentialfield.py`](potentialfield.py) | The simplest reactive planner, about 100 lines |

[`grid.csv`](grid.csv) is the occupancy grid most experiments load.

### Run any of them

```bash
pip install numpy scipy matplotlib jupyter
python potentialfield.py            # or open a notebook
```

The ROS scripts expect ROS 1 (Kinetic or Melodic) and a `/map` topic.

---

<sub>By <a href="https://github.com/sharathsrini">Sharath Srinivasan</a> · more work at <a href="https://sharathsrini.github.io">sharathsrini.github.io</a></sub>
