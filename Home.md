此頁面為導覽頁面
# 分類
## 感測器
### 雷射測距儀(LRF)
- [hokuyo_node](http://wiki.ros.org/hokuyo_node)(kinetic版本不能使用。)
    
    HOKUYO原廠雷射測距儀驅動節點
- [urg_node](http://wiki.ros.org/urg_node)

    通用雷射測距儀驅動節點
### 陀螺儀(IMU)
- [mpu6050_serial_to_imu](https://github.com/fsteinhardt/mpu6050_serial_to_imu)

    轉發Arduino MPU6050-DMP 範例程式的teapo封包 至 ROS imu topic

## 定位與建圖

### 建圖同時定位(SLAM)
- [hector_mapping](http://wiki.ros.org/hector_mapping)

    只需要雷射測距儀資料即可建圖（據說為最強健的2D SLAM，未測試)
- [gmapping](http://wiki.ros.org/gmapping)

    slam_gmapping port to ROS

### ICP 里程計
- [laser_scan_matcher](http://wiki.ros.org/laser_scan_matcher)

### 姿態估測
- [robot_pose_ekf](http://wiki.ros.org/robot_pose_ekf)
