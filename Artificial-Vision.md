# Computer Vision with ELP Stereo Camera and 3D Detection

This computer vision system is built on **ROS 2** and aims to detect people and estimate their distance using an ELP stereo camera.

## 📷 ELP Camera Drivers

We used drivers developed by @Heiko and @Amanza17.

Heiko drivers mainly generate two rectified images ang fulfills camera info messages.

Addapting that, @Amanza17 's drivers are capable of genereating a point cloud published in /point_cloud_color and generates a tf to help debugging in rviz. Here we link the repos form both drivers:

-Heiko www...
-Amanza17 www....


## 🧠 Person Detection (YOLO)

We launch yolo in order to detect people in the image. Using one of the lenses we detect the person, and pass that info through a parser, which allows us to get the center of the person detected on the image.

- YOLO's output is a 2D point representing the centroid of the detected person.
- This 2D point is published to the topic:

- `/detections_2d`

## 🔁 2D → 3D Projection

Another node receives the 2D detections and queries the point cloud to extract the corresponding 3D coordinates:

- Uses the point cloud from `/point_cloud_color`.
- Finds the 3D coordinate of the pixel detected by YOLO.
- Publishes the estimated 3D position of the person to the topic:

- `/detection3d`

## 🌳 Integration with Behavior Tree

A **Behavior Tree** node subscribes to `/detection3d` and enables conditional behaviors based on distance:

- If the distance to the person is **below a configured threshold**, the node returns `SUCCESS`.
- If the person is outside the desired range, it returns `FAILURE`.

This allows modular integration of visual perception with the robot's decision-making system.

-- more info about BT on bt page --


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
