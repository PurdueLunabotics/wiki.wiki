# Rethinking Lunabotics Navigation
Currently, our navigation could use improvement in both speed and consistency. This doc makes a new architecture proposal to hopefully improve both sides

## General Architecture
The general steps will look like this:
- Have the behavior code decide when / where to navigate
- Generate a global plan to get from our starting location to the desired goal location
- At each time step, generate a better local plan that helps guide us along the general global goal
- Generate a proper control trajectory for each local plan
- Apply the proper controls based on feedback

![Untitled Diagram drawio-2](https://github.com/user-attachments/assets/1ac5bcc2-3e3d-44c2-9bac-f0e116bd0cb2 =x200)

## Global Plan
For the Global Plan, we can continue to use the already existing D* code. This works nicely since it already runs fast and updates when we see new obstacles, so the local plans can also be updated accordingly.
## Local Plan
For the Local Plan we can look at using Hybrid A*. Hybrid A* is a Kinematically-Constrained A* algorithm.

D* directly does not provide an always reasonable plan, as it may ask us to provide sharp turns (which can cause us to get stuck), and does not have a sense of orientation (we want to get to the goal  with the correct side of the robot facing forward). With Hybrid A*, we get a very reasonable plan, where we can constrain curvature and heading.

The reason to use a kinematically constrained local plan, rather than having the controller work off the global plan directly, is to avoid having to input obstacles into the controller. One of the main reasons we currently use MPPI (sampling-based MPC) is that the cost function for obstacles is very weird, and we can use a much faster solver if this gets removed. With Hybrid A*, we can write a controller with the single objective to follow the plan, which is simpler and faster.

To avoid expensive compute of re-running a full Hybrid A* every iteration, this algorithm will only be run on a local crop of the map around the robot, and the goal will be defined by aiming for some "distance ahead" along the global plan. (To create fast, short plans)
## Controller Plan
To compute actual trajectories to follow from the local plan, we can use an iLQR controller. iLQR is a variant of a traditional LQR controller that allows for non-linear state transitions / cost functions. Unlike MPPI however, it does not rely on sampling, but rather does local-linear approximations. Given that we will have a simple objective (of just plan following), iLQR should be able to run reasonably fast.

For the iLQR state / control representation, we can have the following:
state: x, y, $\theta$
control: $|v|$ (velocity magnitude), curvature

By inputting curvature into the control representation directly, we can design a controller that heavily punishes high curvature, giving feasible control inputs for the robot. If more fine-tuned control is needed, we could potentially control acceleration instead and make velocity an input of the state.
## Control
We can use a similar process we did before of running PID on the velocity of the wheels itself using an encoder. It may also be worth investigating running PID based on the IMU values instead, given we face wheel slippage
## Mapping
The actual tool for mapping will likely remain to be whatever we used last year. This is more of an implementation detail I don't want to be missed, but lets create helper functions to easily convert the output of the map to our local frame (as of now I think it's baked into D*, lets abstract that)