# Computer Vision with ELP Stereo Camera and 3D Detection

This computer vision system is built on **ROS 2** and aims to detect people and estimate their distance using an ELP stereo camera.

## 📷 ELP Camera Drivers

We used drivers developed by @Heiko and @Amanza17.

Heiko drivers mainly generate two rectified images and fulfills camera info messages.

Adapting that, @Amanza17 's drivers are capable of generating a point cloud published in /point_cloud_color and generates a TF to help debugging in rviz. Here we link the repositories form both drivers:

-Heiko [www...](https://github.com/HeikoE/elp_stereo_camera.git)
-Amanza17 [www....](https://github.com/Amanza17/elp_stereocam_3d_ros2)


## Person Detection (YOLO)

We launch yolo in order to detect people in the image. Using one of the lenses we detect the person, and pass that info through a parser, which allows us to get the center of the person detected on the image.

- YOLO's output is a 2D point representing the centroid of the detected person.
- This 2D point is published to the topic:

- `/detections_2d`

## 🔁 2D → 3D Projection

Another node receives the 2D detections and queries the point cloud to extract the corresponding 3D coordinates:

- Uses the point cloud from `/point_cloud_color`.
- Finds the 3D coordinate of the pixel detected by YOLO.
- Publishes the estimated 3D position of the person to the topic:

- `/detection_3d`

## 🌳 Integration with Behavior Tree

A **Behavior Tree** node subscribes to `/detection_3d` and enables conditional behaviors based on distance:

- If the distance to the person is **below 1 meter to the camera**, the node returns `SUCCESS`.
- If the person is outside the desired range, it returns `FAILURE`.

-- more info about BT on bt page --
