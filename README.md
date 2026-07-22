# SLIDER
SLIDER: Sparse History-Guided Aerial Robot Target Search using Sliding Local Maps. Accepted by IEEE Robotics and Automation Letters (RA-L), 2026. Learn more about the project by clicking the cover image below (Youtube link).

<p align="center">
  <a href="https://ieeexplore.ieee.org/document/11614439" target="_blank"><img alt="Paper" src="https://img.shields.io/badge/Paper-IEEE-00629B?logo=ieee&amp;logoColor=white"/></a>
  <a href="https://arxiv.org/abs/2607.10553" target="_blank"><img alt="Paper" src="https://img.shields.io/badge/Paper-arXiv-b31b1b?logo=arxiv&amp;logoColor=white"/></a>
  <a href="https://www.bilibili.com/video/BV1ppKV64Ezg" target="_blank"><img alt="Video" src="https://img.shields.io/badge/Video-Bilibili-FB7299?logo=bilibili&amp;logoColor=white"/></a>
</p>
<p align="center">
  <a href="https://youtu.be/zQBXoAjwBf4" target="_blank"><img src=".datas/SLIDER-cover.png" alt="SLIDER video" width="800" height="400" border="1" /></a>
</p>


## 🎥 Demonstration

#### Visualization Demo

![slider-visualizations](.datas/slider-visulizations.gif)

#### 🚁 Real-World Flight

We validated SLIDER on a custom-built UAV platform in unstructured environments. The system demonstrates robust performance with onboard computing.

![slider-demo1](.datas/slider-building.gif)

![slider-demo2](.datas/slider-park.gif)


## 🤓 Acknowledgments

We would like to express our gratitude to the following projects, which have provided significant support and inspiration for our work:
- [STEAM](https://github.com/Poaos/STEAM): An Efficient Framework for Fast UAV Exploration. [Under Review]
- [SUPER](https://github.com/hku-mars/SUPER): Safety-assured high-speed navigation for MAVs. Our work uses its planning module.
- [EPIC](https://github.com/Robotics-STAR-Lab/EPIC): A Lightweight LiDAR-Based UAV Exploration Framework for Large-Scale Scenarios.
- [MARSIM](https://github.com/hku-mars/MARSIM): A Light-weight Point-realistic Simulator for LiDAR-based UAVs.


SLIDER builds on the lightweight topological mapping module from STEAM, our prior work. **The code will be released after STEAM becomes publicly available**.


## Citation

```bibtex
@ARTICLE{11614439,
  author={Hou, Xiaolei and Pan, Zheng and Lan, Hua and Zou, Zhenghao and Chen, Yinhong and Zhu, Chenxi and Lyu, Yang and Hu, Jinwen and Zhao, Chunhui},
  journal={IEEE Robotics and Automation Letters}, 
  title={SLIDER: Sparse History-Guided Aerial Robot Target Search Using Sliding Local Maps}, 
  year={2026},
  volume={},
  number={},
  pages={1-8},
  keywords={Timing;Memory;Robots;Costing;Costs;Autonomous aerial vehicles;Modeling;Clouds;Distance measurement;Real-time systems;Aerial Systems: Perception and Autonomy;Aerial Systems: Applications;Search and Rescue Robots},
  doi={10.1109/LRA.2026.3715036}}
```
