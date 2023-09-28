## Goal 

Understand SLAM well enough to:
- evaluate the performance of a SLAM algorithm
- adapt an existing SLAM implementation to new sensor data (i.e UWB)
- given assumptions we have about the competition (e.g robot moves in 2D), simplify existing SLAM implementations to improve latency and improve performance

![image](https://github.com/PurdueLunabotics/wiki/assets/41026849/2394d814-e0e5-4f06-bb1a-2656f6762257)

> [diagram from slambook-en](https://github.com/gaoxiang12/slambook-en)

## Learn intuition
- why? from one of the slam goats [Andrew Davison](https://www.doc.ic.ac.uk/~ajd/index.html):

![image|20](https://github.com/PurdueLunabotics/wiki/assets/41026849/c748fa0f-8d02-4de4-87e5-f5e6e7329b59)


- Try running and visualizing some SLAM algorithms, requires installing [docker](https://docs.docker.com/engine/install/)
  - https://github.com/KopanevPavel/SLAM-Dockers
  - https://github.com/koide3/slam_docker_collection

- Try running each algorithm on different [datasets](https://www.eth3d.net/datasets)
  - this may require some code adaptation to load the data correctly
  - try to answer these questions for each algorithm/dataset pair (may require writing code to answer):
    - what are the inputs (monocular, stereo, imu, a combination, etc)? 
    - How do the inputs look like (i.e noisy? lots of features? no features?)?
    - how does the algorithm represent the scene estimate (i.e point cloud, octree, occupancy grid)?
    - how fast are the outputs (pose estimate and scene estimate) generated?
    - what type of compute (GPU/CPU) does the algorithm use while running? How much memory, CPU time, etc is used?
    - is there a neural network involved? 
       - if so, how much data and compute was used to train it? 
       - What is inference cost? 
       - Do they open source their code, weights, and/or dataset? If not, probably difficult to reproduce within our timeline.


## Learn theory
![image](https://github.com/gaoxiang12/slambook-en/raw/master/resources/cheatsheet.png)
- why? so you can actually implement it duh
- [from above, read the slambook-en](https://github.com/gaoxiang12/slambook-en)
- try reading the papers behind a slam algorithm you choose to analyze when understanding intuition, then match concepts and math to the textbook (ASK QUESTIONS IN DISCORD!)

