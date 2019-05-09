### 履帶專題3-雲台馬達與Xtion攝影機

目標:能夠用手動遙控調整雲台馬達，以及使用程式獲取Xtion攝影機的深度影像及rgb影像。

1.雲台馬達:Dynamixel MX-28

* 下載windows端設定程式[R+ Manager 2.0 ](http://www.robotis.us/roboplus2/)，使用方式參考[說明文件](http://emanual.robotis.com/docs/en/software/rplus2/manager/)

* 請依照說明，將馬達韌體更新並測試馬達功能是否正常。

* Ubuntu ROS端需要安裝 `Dynamixel SDK ` 、 `dynamixel_workbench_msgs` 、 `Dynamixel_workbench` 這三個Package
前兩個可以透過指令直接安裝，最後一個因為官方已經更新程式，操作方法有變，請另外下載我保留的[舊版 Dynamixel_workbench](https://github.com/wetwilliam/tracked_robot_3/tree/master/dynamixel-workbench)到 catkin_ws/src 下編譯安裝。

* 安裝指令:
``sudo apt-get install ros-kinetic-dynamixel-sdk``
``sudo apt-get install ros-kinetic-dynamixel-workbench-msgs``

* 使用方式:
利用[my_dynamixel_workbench_tutorial](https://github.com/wetwilliam/tracked_robot_3/tree/master/my_dynamixel_workbench_tutorial)這個package下預先做好的launch檔來做控制，launch檔的baud rate等資訊請確認正確再執行。

* 如果你設定正確並執行，就可以對`/joint_command`這個service去呼叫 ，應該可以調整馬達位置了

* 搭配之前的[Manaul_node.cpp](https://github.com/wetwilliam/tracked_robot_3/blob/master/tracked_robot/src/Manual_mode.cpp)來完成鍵盤遙控。

* 其他操作參考[官方說明](http://emanual.robotis.com/docs/en/software/dynamixel/dynamixel_workbench/)

2.ASUS Xtion Pro 深度攝影機 

* ROS安裝 [Openni](http://wiki.ros.org/openni_launch)

* 確保你接上Xtion到你的電腦

* 安裝完直接開 rqt_gui 找到  rqt_image_view 這個 plugin，開起來找topic，應該可以找到深度和rgb的topic。

* 參考[Tutorial ](http://wiki.ros.org/image_transport/Tutorials/SubscribingToImages)撰寫一個可以同時接收深度和rgb的ROS程式，並且顯示在畫面上。


