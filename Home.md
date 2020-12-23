# How to use (with mir100)

#### 1) Install 
- cd into workspace (i.e. catkin_ws):
- $ git clone https://github.com/ros-perception/slam_gmapping
- $ git clone https://github.com/ros-perception/openslam_gmapping.git
- $ cd..
- $ catkin_make

#### 2) Start mir.driver (in a new tab):
- $ roslaunch mir_driver mir.launch disable_map:=true

#### 3) Start gampping (in a new tab):
- $rosrun gmapping slam_gmapping scan:=f_scan(OR b/scan)

#### 4) Start Rviz (in a new tab):
- For example: $ rviz -d $(rospack find mir_navigation)/rviz/navigation.rviz

#### 5) Move robot around until desired area is covered in Rviz

#### 6) Save map (in a new tab):
- $ rosrun map_server map_saver -f {directory path}


