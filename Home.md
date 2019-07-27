Welcome to the ubiquitous_display_navigation wiki!

#### UDが２つのLidarを使って自律移動するためのパッケージです
![demo](https://github.com/ais-lab/ubiquitous_display_navigation/wiki/images/test_nav.gif)

推奨環境
---
- **ubuntu16.04 + ROS kinetic + GAZEBO 7**
- **ubuntu18.04 + ROS melodic + GAZEBO 9**

インストール方法
---
### 1. _gmapping_ と _navigation_ パッケージのインストール
- #### ROS kinetic の場合



    sudo apt-get install ros-kinetic-navigation

    sudo apt-get install ros-kinetic-slam-gmapping

- #### ROS melodic の場合



    sudo apt-get install ros-melodic-navigation

> melodicはまだ公式にgmappingが配信されていないため，自分でビルドする必要があります

    cd ~/{your_ws}/src
    git clone https://github.com/ros-perception/slam_gmapping.git
    cd ..
    git clone https://github.com/ros-perception/openslam_gmapping.git
    cd ~/{your_ws}
    catkin_make

### 2. ソースコードのインストール

    cd ~/{your_ws}/src
    git clone https://github.com/ais-lab/ubiquitous_display_navigation.git
    cd ..
    catkin_make

実行方法
---
### 1. SLAMを実行する
rosbagを使い __/tf__ と __/scan__ を記録し，引数にそのbagファイルを指定してください

    roslaunch ubiquitous_display_navigation gmapping.launch bag_filename:={filename}

### 2. NAVIGATIONを実行する
[こちらのパッケージ](https://github.com/ais-lab/ubiquitous_display_bringup)をインストールし，2つのLidarをマージしてから実行してください

    roslaunch ubiquitous_display_navigation navigation.launch

##### ゴール座標を指定する
