1. Clone this repo:
   ```
   cd ~/ros2
   git clone git@github.com:ana-gt/dexter_ws 
   cd dexter_ws
   mkdir src
   ```

2. Open folder with VSCode, Docker extension

3. In VSCode, open a new terminal, and clone the git repos:
   ```
   vcs import src < dexter_ws.rosinstall
   ```

4. Add a COLCON_IGNORE to the trac_ik_kinematics_plugin package, to avoid installing all MoveIt dependencies:
   ```
   cd src/trac_ik/trac_ik_kinematics_plugin
   touch COLCON_IGNORE
   ``` 

5. Build
   ```
   colcon build
   ```


## To run Rviz sim:

In a regular machine:

```
xhost local:root
cd ~/ros2/dexter_ws 
docker exec -it dexter_rolling_container bash
```


PS.-
To see container name:
```
docker container ls
```