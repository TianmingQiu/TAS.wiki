# Task1 

## Path Planner
- Global Planner: [A chinese material](http://blog.csdn.net/dazhushenxu/article/details/77833023) It may be useful for the oral exam as well since it introduced many algorithms mentioned in the lecture.  
- Local Planner: [A chinese material](http://blog.csdn.net/lqygame/article/details/72861439) which describes DWA local planner used by ROS move_base.  **RECOMMEND!** It also introduced some different cost function.
[Local planner guide](https://github.com/cogsys-tuebingen/gerona/wiki/Local-Planner)


## TEB Local Planner
- [ROS package](http://wiki.ros.org/teb_local_planner)
- [TEB_Para](https://www.cnblogs.com/shhu1993/p/6351307.html?utm_source=itdadao&utm_medium=referral)

## Hector mapping
Hector mapping is a method that only based on laser signals for 2D SLAM.
- [The original paper](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.302.2579&rep=rep1&type=pdf) and [the chinese version](http://www.cnblogs.com/scomup/p/7075296.html)  
- A [PPT](http://tedusar.eu/cms/sites/tedusar.eu.cms/files/Hector_SLAM_USAR_Kohlbrecher_RRSS_Graz_2012.pdf) from TU Darmstadt, especially from page 21


## GMapping  
This is the most widely used algorithm for 2D SLAM. But it needs odometry which we do not have.  So we use hector mapping to provide the 'fake' odometry.  
Actually it is just a kind of particle filter.
- [The original paper](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.73.1897&rep=rep1&type=pdf)
- [Berkley slides](https://pdfs.semanticscholar.org/39da/3a83e62853c911c1aa52001576191765bcde.pdf)  

## Improvement
- [Para Tuning](http://kaiyuzheng.me/documents/navguide.pdf)
- [Fuzzy control for automatic parking](http://www.ijcas.org/admin/paper/files/ijcas_v6_n3_pp.434-443.pdf)

# Task 2
## Game Theory
- [Paper from Wollherr](https://link.springer.com/content/pdf/10.1007%2Fs12369-016-0342-2.pdf)
- [Suggested paper form tutorial](https://drive.google.com/file/d/1OALX_qNPbjGKZvN8vD-B1has9QQ5c-y3/view)



## Trailor Modelling
- [Paper 1](http://www.cec.uchile.cl/~martin/my_publications/my_conf_papers/teckchew_IROS2005.pdf)
- [Paper 2](http://ai2-s2-pdfs.s3.amazonaws.com/2beb/7d8e2bcb282471bfa5f18abb7b933ff4614c.pdf) 