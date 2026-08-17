# 🌌 Hi there, I'm Xiangyu Liu 👋

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=19&pause=1000&color=2E86C1&center=true&vCenter=true&width=600&lines=Undergraduate+%40+Wuhan+University;Geodesy+%26+Surveying+Engineering+(Excellence+Class);LEO+Orbit+Dynamics+%7C+3DGS+%7C+Spatial+Optimization" alt="Typing SVG" />
</p>

<p align="center">
  <a href="mailto:2023302141243@whu.edu.cn">
    <img src="https://img.shields.io/badge/Email-2023302141243%40whu.edu.cn-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <img src="https://img.shields.io/badge/Location-Wuhan%2C%20China-0052CC?style=flat-square&logo=google-maps&logoColor=white" alt="Location" />
  <img src="https://img.shields.io/badge/Rank-Top%2010%25%20(3%2F30)-success?style=flat-square" alt="Rank" />
  <img src="https://img.shields.io/badge/English-CET--4%20%7C%20CET--6-blueviolet?style=flat-square" alt="English" />
</p>

---

### 🔬 Research Interests & Focus
- 🛰️ **Satellite Dynamics & Orbit Determination**: LEO constellation orbit analysis, SGP4/SDP4 propagation, precise orbit energy differential algorithms & maneuver detection.
- 📱 **Computer Vision & Neural Rendering**: 3D Gaussian Splatting (3DGS) spatial voxelization, point cloud lightweighting, and mobile WebGL LOD scheduling.
- 📐 **Spatial Optimization & Modeling**: Mixed-Integer Linear Programming (MILP), heuristic algorithms (GA/PSO), and Vehicle Routing Problems (CVRP).

---

### 🛠️ Tech Stack & Toolkits

| Category | Badges / Tools |
| :--- | :--- |
| **Languages** | ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) ![C++](https://img.shields.io/badge/-C++-00599C?style=flat-square&logo=c%2B%2B&logoColor=white) ![MATLAB](https://img.shields.io/badge/-MATLAB-ED8B00?style=flat-square&logo=mathworks&logoColor=white) |
| **Optimization & Robotics** | ![ROS](https://img.shields.io/badge/-ROS%20%2F%20ROS2-22314E?style=flat-square&logo=ros&logoColor=white) ![Gurobi](https://img.shields.io/badge/-Gurobi-E2231A?style=flat-square) ![OR-Tools](https://img.shields.io/badge/-Google%20OR--Tools-4285F4?style=flat-square&logo=google) |
| **Spatial & Point Cloud** | ![CloudCompare](https://img.shields.io/badge/-CloudCompare-2C3E50?style=flat-square) ![ArcGIS](https://img.shields.io/badge/-ArcMap-0079C1?style=flat-square&logo=arcgis&logoColor=white) ![PlayCanvas](https://img.shields.io/badge/-PlayCanvas%20WebGL-E05D44?style=flat-square) |
| **Workflow & Environment** | ![Linux](https://img.shields.io/badge/-Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Git](https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white) ![LaTeX](https://img.shields.io/badge/-LaTeX-008080?style=flat-square&logo=latex&logoColor=white) |

---

### 🚀 Research & Innovation Projects

<details open>
<summary><b>🛰️ Low-Earth-Orbit (LEO) Satellite Orbit Determination & Maneuver Detection (Provincial Project Lead)</b></summary>
<br>

* **Data Processing & Dynamics Modeling**: Parsed Starlink high-precision ephemeris and built multi-shell orbital databases. Integrated IERS earth orientation parameters for precise coordinate transformations (Inertial $\leftrightarrow$ ECEF) and embedded the **120-order SGG-UGM-2 Earth Gravity Model** as background perturbation field.
* **High-Sensitivity Maneuver Detection**: Designed an epoch-wise energy differencing algorithm maintaining **1-minute temporal resolution**. Established core thresholds ($\Delta E = 15\,\text{m}^2/\text{s}^2$, $\Delta t_{\text{min}} = 2\,\text{min}$) to automate detection of thrust timing, duration, and acceleration across 4 mission phases (Orbit Raising, Parking, Mission Ops, De-orbit).
* **Tech**: `Python`, `TLE / SGP4 / SDP4`, `Orbit Dynamics`, `IERS Parameters`, `Gravity Field Models`
</details>

<details open>
<summary><b>📱 Mobile 3D Gaussian Splatting (3DGS) Lightweight Rendering & WebGL Delivery (Provincial Member)</b></summary>
<br>

* **Point Cloud Compression & Voxelization**: Resolved mobile GPU VRAM overflow crashes by implementing spatial voxel downsampling (`Voxel Size = 0.03`) and outlier floaters filtering, slashing single-scene storage/memory payload by **~60%**.
* **Dynamic LOD Scheduling**: Co-developed a mobile WebGL viewer based on **PlayCanvas**, implementing distance-aware Level-of-Detail (LOD) dynamic streaming for fluid rendering of high-fidelity 3DGS scenes on constrained devices[cite: 1].
* **Tech**: `3DGS`, `PlayCanvas WebGL`, `Point Cloud Optimization`, `PLY Processing`[cite: 1]
</details>

---

### 🏆 Key Competitions & Milestones

- 🥇 **National 1st Prize (Provincial Division)**, Contemporary Undergraduate Mathematical Contest in Modeling (CUMCM) | *Multi-UAV Coordinated Smoke Screen Optimization (GA + PSO)* (2025.09)[cite: 1]
- 🥈 **National 2nd Prize**, China Artificial Intelligence & Robot Competition | *Cross-platform Hardware Deployment & Obstacle Navigation under ROS* (2025.08)[cite: 1]
- 🥈 **National 2nd Prize**, Electrical Engineering Mathematical Contest in Modeling (EEMCM) | *Affine Markov Chain Population Demand & MIP Facility Siting with Gurobi* (2026.05)[cite: 1]
- 🥈 **National 2nd Prize**, "Huazhong Cup" Mathematical Modeling Contest | *Dynamic CVRP & Entropy-TOPSIS Station Topology Optimization* (2025.05)[cite: 1]
- 🎖️ **Honors**: WHU First-Class Scholarship (Multiple)[cite: 1], Merit Student ("三好学生")[cite: 1]

---

### 📊 GitHub Activity & Metrics

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=liky-ui&show_icons=true&theme=tokyonight&rank_icon=github&count_private=true" alt="GitHub Stats" width="48%" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=liky-ui&layout=compact&theme=tokyonight" alt="Top Langs" width="48%" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=liky-ui&theme=tokyonight" alt="GitHub Streak" width="97%" />
</p>
