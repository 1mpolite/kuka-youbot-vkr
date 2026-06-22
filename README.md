# KUKA youBot — ВКР

ROS-система автономного управления мобильным роботом KUKA youBot в среде с препятствиями.

## Возможности

- построение 2D-карты помещения с помощью gmapping;
- построение 3D-карты с помощью RTAB-Map;
- навигация через move_base и DWAPlannerROS;
- локальный объезд препятствий;
- автономное исследование помещения через explore_lite;
- работа с лидаром Hokuyo;
- работа с RGB-D камерой ASUS Xtion PRO LIVE;
- преобразование depth-данных камеры в `camera_scan`;
- TF-привязка камеры к модели робота.

## Структура

- `catkin_ws/src/orl` — собственный пакет ВКР: launch-файлы, конфигурации навигации, costmap, DWA, camera_scan и RTAB-Map.
- `catkin_ws/src/youbot_description` — описание модели KUKA youBot, URDF и meshes.
- `rtabmap_view_ws/src/rtabmap_ros` — исходники RTAB-Map для отдельного workspace визуализации 3D-карты.

## Основные компоненты

`gmapping`, `move_base`, `DWAPlannerROS`, `explore_lite`, `RTAB-Map`, `RViz`, `rtabmapviz`.

## Оборудование

- мобильная платформа KUKA youBot;
- лидар Hokuyo URG;
- RGB-D камера ASUS Xtion PRO LIVE.
