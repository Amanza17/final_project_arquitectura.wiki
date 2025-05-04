# Computer Vision with ELP Stereo Camera and 3D Detection

This computer vision system is built on **ROS 2** and aims to detect people and estimate their distance using an ELP stereo camera.

## 📷 ELP Camera Drivers

Existing drivers from another developer were adapted to capture images from the ELP stereo camera. Based on that, additional functionality was implemented to:

- Publish rectified images from both sensors.
- Generate a **3D point cloud (PointCloud2)** using `OpenCV` and `StereoSGBM`.

The topic published by this node is:

- `/stereo/point_cloud_color`

## 🧠 Person Detection (YOLO)

A node runs **YOLO** to detect people in the image:

- YOLO's output is a 2D point representing the centroid of the detected person.
- This 2D point is published to the topic:

- `/person_detection_2d`

## 🔁 2D → 3D Projection

Another node receives the 2D detections and queries the point cloud to extract the corresponding 3D coordinates:

- Uses the point cloud from `/stereo/point_cloud_color`.
- Finds the 3D coordinate of the pixel detected by YOLO.
- Publishes the estimated 3D position of the person to the topic:

- `/detection3d`

## 🌳 Integration with Behavior Tree

A **Behavior Tree** node subscribes to `/detection3d` and enables conditional behaviors based on distance:

- If the distance to the person is **below a configured threshold**, the node returns `SUCCESS`.
- If the person is outside the desired range, it returns `FAILURE`.

This allows modular integration of visual perception with the robot's decision-making system.

## ⚙️ Requirements

- ROS 2 Humble or later
- OpenCV (with stereo image support)
- YOLOv5 or similar (integrated as a ROS node)
- `pcl_ros` for point cloud handling
- `behavior_tree_ros` or `py_trees` for Behavior Tree integration

## 📁 Node Structure

```plaintext
elp_stereo_driver/
  └── stereo_camera_node           # Publishes images and point cloud

yolo_detector/
  └── yolo_node                    # Publishes 2D detections

projection_node/
  └── detection_2d_to_3d           # Publishes 3D detection

bt_nodes/
  └── proximity_check_node         # Behavior Tree node that acts based on distance
