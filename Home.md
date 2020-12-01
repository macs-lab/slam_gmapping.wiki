### HOW TO USE:

#### INSTALL:

cd into workspace (i.e. catkin_ws):

$ git clone https://github.com/macs-lab/slam_gmapping.git

$ git clone https://github.com/ros-perception/openslam_gmapping.git

$ cd..

$ catkin_make

#### START MIR DRIVER (in a new tab):
$ roslaunch mir_driver mir.launch disable_map:=true

#### START GMAPPING (in a new tab):
$rosrun gmapping slam_gmapping scan:=f_scan(OR b/scan)

DO NOT USE "scan" to avoid overlapping map

#### SAVE MAP (in a new tab):
$ rosrun map_server map_saver -f {directory path}





