This tutorial will help you to build a QT environment in ROS.


### 1. Install ROS on your device

   You can simply follow the ros wiki page .
[Ros Installation(Kinetic)](http://wiki.ros.org/kinetic/Installation/Ubuntu)



### 2. Install QT Creator and some depanded package

 2.1 Run the command below in the terminal.

```
sudo apt-get install qtcreator
```

Install Qt-Ros package as bellow(for Ubuntu 16.04)

```
sudo add-apt-repository ppa:levi-armstrong/qt-libraries-xenial

sudo add-apt-repository ppa:levi-armstrong/ppa

sudo apt-get update && sudo apt-get install qt57creator-plugin-ros libqtermwidget57-0-dev
```

2.2 Configure system to use the new version of Qt
 
After installation you need to tell qtchooser where to find this install. Replace the two lines in the file below with the location to the local version shown below. Make sure to change username and version in the file path to match your system.

File:

```
sudo gedit /usr/lib/x86_64-linux-gnu/qt-default/qtchooser/default.conf
```

File content:

```
/opt/qt57/bin
/opt/qt57/lib
```

2.3 Run ROS Qt Creator setup script

* clone the repository

```
git clone https://github.com/Levi-Armstrong/ros_qtc_plugins
```

* Next in a terminal, navigate into the repository directory and execute the command below.

```
 bash setup.sh -d
```

2.4 You will find out the package 
_libqtermwidget57-0-dev_
can't install completely. 

Don't care about it , let's move on. Type following code in terminal and run.

```
qtcreator-ros
```

2.4 Qt Dependances needed in ROS

Also, install another two packages for ROS (here Kinetic version), which will be used to create a ROS GUI template in C++. From now on, Qt’s journey in ROS has just started.

```
sudo apt-get install ros-kinetic-qt-create

sudo apt-get install ros-kinetic-qt-build
```

2.5 Set the Kit in Qt

From the top control panel  Tools>Options>Build&Run>Kits

Add a new kit and here are some instruction.

Note that the Qt version should be 5.7 .

We have to set the compiler c++ & c

c++ : choose g++ and  Path is  `/usr/bin/g++`

c : choose gcc and Path is `/usr/bin/cc`

CMake setting:

    CATKIN_DEVEL_PREFIX:STRING=/home/nvidia/catkin_ws/devel
    CMAKE_CXX_COMPILER:STRING=%{Compiler:Executable:Cxx}
    CMAKE_C_COMPILER:STRING=%{Compiler:Executable:C}
    CMAKE_INSTALL_PREFIX:INTERNAL==/home/nvidia/catkin_ws/install
    CMAKE_PREFIX_PATH:STRING=/home/nvidia/catkin_ws/devel;/opt/ros/kinetic
    QT_QMAKE_EXECUTABLE:STRING=%{Qt:qmakeExecutable}
    
2.6 Every time you build the package , please choose the build folder as 

```
catkin_ws/bulid/<package name>
```

You can build in the Qt IDE now.




### 3. First Qt program

You can create a qt_ros package with the command

    catkin_create_qt_pkg <package name>



### 4. CmakeList Qt 5 version


```
cmake_minimum_required(VERSION 2.8.0)
project(qt_ui)
set(CMAKE_INCLUDE_CURRENT_DIR ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTOUIC ON)
##############################################################################
# Catkin
##############################################################################
find_package(catkin REQUIRED COMPONENTS
    qt_build
    roscpp)
find_package(Qt5Widgets REQUIRED)
find_package(Qt5Gui REQUIRED)
find_package(Qt5Multimedia REQUIRED)
find_package(Qt5MultimediaWidgets REQUIRED)
find_package(Qt5OpenGL REQUIRED)
find_package(Qt5Qml REQUIRED)
find_package(Qt5Quick REQUIRED)
set(QT_LIBRARIES Qt5::Widgets Qt5::Gui)#added

include_directories(${catkin_INCLUDE_DIRS}
    ${Qt5Widgets_LIBRARIES}
    ${Qt5Widgets_INCLUDE_DIRS}
    )
catkin_package()
##############################################################################
# Sections
##############################################################################
file(GLOB QT_FORMS RELATIVE ${CMAKE_CURRENT_SOURCE_DIR} ui/*.ui)
file(GLOB QT_RESOURCES RELATIVE ${CMAKE_CURRENT_SOURCE_DIR} resources/*.qrc)
file(GLOB_RECURSE QT_MOC RELATIVE ${CMAKE_CURRENT_SOURCE_DIR} FOLLOW_SYMLINKS include/qt_ui/*.hpp)
QT5_ADD_RESOURCES(QT_RESOURCES_CPP ${QT_RESOURCES})
QT5_WRAP_UI(QT_FORMS_HPP ${QT_FORMS})
QT5_WRAP_CPP(QT_MOC_HPP ${QT_MOC})
##############################################################################
# Sources
##############################################################################
file(GLOB_RECURSE QT_SOURCES RELATIVE ${CMAKE_CURRENT_SOURCE_DIR} FOLLOW_SYMLINKS src/*.cpp)
##############################################################################
# Binaries
##############################################################################
add_executable(qt_ui ${QT_SOURCES} ${QT_RESOURCES_CPP} ${QT_FORMS_HPP} ${QT_MOC_HPP})
target_link_libraries(qt_ui ${QT_LIBRARIES} ${catkin_LIBRARIES})
install(TARGETS qt_ui RUNTIME DESTINATION ${CATKIN_PACKAGE_BIN_DESTINATION})
`
```

### 5. Start your Qt programming journey

Here are few useful links, helping you learn more about Qt.

[The Qt Creator ROS plugin wiki page](https://ros-qtc-plugin.readthedocs.io/en/latest/_source/Improve-ROS-Qt-Creator-Plugin-Developers-ONLY.html#installation-procedure-for-ubuntu-16-04)

[[Tutorial] How to build a GUI in ROS with Qt / C++?](http://www.cnblogs.com/casperwin/p/6206193.html)

[Install-old-qtcreator-on-ubuntu-14-04](https://askubuntu.com/questions/480866/install-old-qtcreator-on-ubuntu-14-04)


