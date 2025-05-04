# Visión Artificial con Cámara Estéreo ELP y Detección 3D

Este sistema de visión artificial está desarrollado sobre **ROS 2** y tiene como objetivo detectar personas y estimar su distancia en el entorno utilizando una cámara estéreo ELP.

## 📷 Drivers de la Cámara ELP

Se han adaptado drivers existentes de otro desarrollador que permiten capturar imágenes desde la cámara estéreo ELP. A partir de esa base, se ha añadido funcionalidad para:

- Publicar imágenes rectificadas desde ambos sensores.
- Generar una **nube de puntos 3D (PointCloud2)** utilizando `OpenCV` y `StereoSGBM`.

El topic generado por este nodo es:

- `/stereo/point_cloud_color`

## 🧠 Detección de Personas (YOLO)

Se lanza un nodo que ejecuta **YOLO** para la detección de personas en la imagen:

- La salida de YOLO es un punto 2D en la imagen correspondiente al centroide de la persona detectada.
- Este punto 2D se publica en el topic:

- `/person_detection_2d`

## 🔁 Proyección 2D → 3D

Otro nodo recibe las detecciones 2D y consulta la nube de puntos para extraer la coordenada 3D correspondiente:

- Usa la nube de puntos `/stereo/point_cloud_color`.
- Busca la coordenada 3D del píxel detectado por YOLO.
- Publica la posición estimada en 3D de la persona en el topic:

- `/detection3d`

## 🌳 Integración con Behavior Tree

Se dispone de un nodo de tipo **Behavior Tree** que se suscribe a `/detection3d` y permite comportamientos condicionados por la distancia:

- Cuando la distancia a la persona es **menor a un umbral configurado**, el nodo retorna `SUCCESS`.
- Si la persona está fuera del rango deseado, retorna `FAILURE`.

Esto permite integrar la percepción visual con la toma de decisiones del robot de manera modular.

## ⚙️ Requisitos

- ROS 2 Humble o superior
- OpenCV (con soporte para imágenes estéreo)
- YOLOv5 o similar (integrado como nodo ROS)
- `pcl_ros` para el manejo de nubes de puntos
- `behavior_tree_ros` o `py_trees` para integración con Behavior Trees

## 📁 Estructura de los Nodos

```plaintext
elp_stereo_driver/
  └── stereo_camera_node           # Publica imágenes y point cloud

yolo_detector/
  └── yolo_node                    # Publica detecciones 2D

projection_node/
  └── detection_2d_to_3d           # Publica detección 3D

bt_nodes/
  └── proximity_check_node         # Nodo Behavior Tree que actúa según la distancia
