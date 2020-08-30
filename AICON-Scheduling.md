# AICON: Resource Management with Deep Reinforcement Learning
Resource management using DEEP RM

## State Space
***
* Consists of the machine status which shows the CPU and Memory utilization
* The resource profile of the jobs currently present in the job slots

## Action Space
***
Type: Discrete(6)

Num | Action|
----|------------------------------|
0   | Select a job from job slot 0 |
1   | Select a job from job slot 1 |
2   | Select a job from job slot 2 |
3   | Select a job from job slot 3 |
4   | Select a job from job slot 4 |
5   | Void Action                  |
