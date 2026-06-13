# Dark Store Autonomous Robots Behaviour Management using Reinforcement Learning

## Introduction

This project is a multi-robot autonomous **dark store** fulfillment system powered by **Q-learning** and the **Robot Operating System (ROS)**.

With the rapid growth of quick-commerce and on-demand grocery delivery, dark stores rely heavily on automation to fulfill orders quickly and accurately. This system tackles two of the most critical challenges in dark store robotics:
- **Optimal path planning**
- **Efficient task coordination**

This project demonstrates how **reinforcement learning (RL)**—specifically Q-learning—can be used to:
- Enable autonomous mobile robots (AMRs) to navigate the dark store's aisles and storage racks
- Avoid obstacles and deadlocks in real-time while multiple robots operate simultaneously
- Efficiently schedule and distribute order-fulfillment tasks (item pickups and drop-offs) across multiple agents

By integrating Q-learning with ROS in a simulated Gazebo environment, this system showcases:
- Smart route learning via reward-based feedback
- A local controller to prevent collisions between agents
- A task scheduler that dynamically assigns jobs based on location and priority

> 🧠 In short, this project presents a modular, scalable, and intelligent approach to dark store automation using model-free reinforcement learning.

## Problem Statement

Design and implement a reinforcement learning algorithm for
task scheduling in a collaborative robotic
system, with a focus on order fulfillment
within dark stores. The goal is
to improve efficiency and reduce the number
of deadlocks, while operating in a
non-deterministic environment.

## Abstract

Autonomous systems have undergone a revolutionary transformation with the advent of artificial intelligence
and machine learning, namely reinforcement learning (RL).
This project investigates the use of Q-learning in dark store
automation and autonomous mobile robot (AMR) navigation. It
uses the ROS (Robot Operating System) to tackle the problems of
job scheduling and deadlock avoidance, demonstrating the power of RL in dynamic situations. We demonstrate
effective job coordination and obstacle avoidance by integrating
Q-learning with ROS, highlighting the potential for AI-driven
solutions to improve operational efficiency in dark stores, which
includes optimized path planning strategies for order picking and delivery.

## Implementation

This project integrates **Q-learning** and the **Robot Operating System (ROS)** to build an intelligent, multi-robot order-fulfillment system designed for dynamic dark store environments.


### 1. Robot Navigation Using Q-Learning

We model the dark store as a `21×21` grid environment and use Q-learning to enable autonomous path planning.

- **States**: Each grid cell represents a unique state `(i, j)`.
- **Actions**: `{Up, Right, Down, Left}` corresponding to `{0, 1, 2, 3}`.
- **Rewards**:
  - `+100` for reaching the goal (e.g. a pickup or drop-off shelf)
  - `-100` for hitting an obstacle (e.g. a shelf, rack, or another robot)
  - `-1` for each move (to promote shorter paths)

The Q-values `Q(s, a)` are updated using the Bellman equation, and action selection is driven by an **epsilon-greedy policy** to balance exploration and exploitation.

A **negative Euclidean reward gradient** ensures the robot learns the most efficient routes, while harsh penalties deter collisions with shelves, racks, and other robots.

### 2. Real-Time Path Planning

When a new order is placed:
- It is dynamically assigned to a free robot.
- The robot trains a Q-learning agent in real time to find the optimal path to the item's location and back to the dispatch point.
- The learned `Q-table` is used to make navigation decisions based on maximizing cumulative rewards.

### 3. Collision & Deadlock Avoidance

To manage multi-robot coordination and prevent conflicts, we implement a ROS service called `local_controller`:

- Maintains a global **occupancy grid** of the dark store floor.
- Each robot must request permission to move to a new cell.
- If the cell is occupied, the robot waits or selects an alternative route.
- This ensures no two robots occupy the same cell at any time, avoiding deadlocks and collisions.

### 4. Task Scheduling

A second ROS service, `tasker`, is responsible for assigning order-fulfillment tasks to robots efficiently:

- Robots request assignments dynamically.
- A **utility score** is calculated for each available task based on:
  - Distance to the item's pickup location
  - Task priority (e.g. order urgency)
- The scheduler assigns the highest-utility task to the requesting robot.
- A user-friendly **GUI** and **CLI** allow real-time monitoring and task management.

### 5. ROS Integration

The entire system is built around ROS for modularity and scalability:

- **ROS Topics**:
  - Used for odometry updates and motion commands (`/cmd_vel`, etc.).
- **ROS Services**:
  - `local_controller`: Manages deadlock avoidance.
  - `tasker`: Handles intelligent task scheduling.

ROS enables asynchronous communication and easy integration of multiple nodes, making the architecture extensible and simulation-friendly.

## Running the Project

### Requirements
- **Ubuntu 20.04** (or compatible version)
- **ROS Noetic** (or compatible version)
- **Gazebo** (for simulation)
- **Python 3** (for Q-learning implementation)

To run the project, follow these steps:
1. Clone this repository into the `src` directory of your catkin workspace.
2. Navigate to the root of your catkin workspace and build the project using the following commands
```bash
catkin_make
source devel/setup.bash
```
3. Launch the Gazebo simulation environment with the following command
```bash
roslaunch fredbots final_ql.launch
```
