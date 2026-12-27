# Robot Sensing and Navigation (EECE 5554)

Coursework from my MS in Robotics at Northeastern University, Fall 2023. I wrote ROS drivers for GPS, RTK GPS and an IMU, collected real data with them, and used that data for localization and mapping.

| Folder | What I did |
| --- | --- |
| `LAB1` | Wrote a ROS driver for a GPS puck and measured its error standing still and walking. |
| `LAB2` | Wrote a ROS driver for an RTK GPS and compared open sky with a path between buildings. Average walking error was 0.144 m in the open and 0.244 m near buildings. |
| `LAB3` | Wrote a ROS driver for a VectorNav VN-100 IMU, recorded it for about 5 hours, and measured noise and drift with Allan variance. |
| `LAB4` | Dead reckoning with data from Northeastern's autonomous car (NUANCE). Corrected the magnetometer for hard and soft iron effects, combined it with the gyro using a complementary filter to get heading, and compared the IMU path with GPS. |
| `LAB5` | Stitched photos into panoramas using Harris corners in MATLAB. |
| `Final Project` | Team of four. Ran and studied ORB-SLAM3 on the EuRoC dataset and on our own campus footage. |

Each lab folder has the code and a PDF report with the plots and results.

**Built with:** ROS, Python, MATLAB
