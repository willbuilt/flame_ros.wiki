# ROS info

## Published Messages
| Topic                                                               | Type                                  | Description |
| --------------------------------------------------------------------|---------------------------------------|-------------|
| /camera/rgb/camera_info                                             | sensor_msgs/CameraInfo                | TODO        |
| /camera/rgb/image_rect_color                                        | sensor_msgs/Image                     | TODO        |
| /camera/rgb/image_rect_color/compressed                             | sensor_msgs/CompressedImage           | TODO        |
| /camera/rgb/image_rect_color/compressed/parameter_descriptions      | dynamic_reconfigure/ConfigDescription | TODO        |
| /camera/rgb/image_rect_color/compressed/parameter_updates           | dynamic_reconfigure/Config            | TODO        |
| /camera/rgb/image_rect_color/compressedDepth                        | sensor_msgs/CompressedImage           | TODO        |
| /camera/rgb/image_rect_color/compressedDepth/parameter_descriptions | dynamic_reconfigure/ConfigDescription | TODO        |
| /camera/rgb/image_rect_color/compressedDepth/parameter_updates      | dynamic_reconfigure/Config            | TODO        |
| /camera/rgb/image_rect_color/theora                                 | theora_image_transport/Packet         | TODO        |
| /camera/rgb/image_rect_color/theora/parameter_descriptions          | dynamic_reconfigure/ConfigDescription | TODO        |
| /camera/rgb/image_rect_color/theora/parameter_updates               | dynamic_reconfigure/Config            | TODO        |
| /flame/debug/features                                               | sensor_msgs/Image                     | TODO        |
| /flame/debug/features/compressed                                    | sensor_msgs/CompressedImage           | TODO        |
| /flame/debug/features/compressed/parameter_descriptions             | dynamic_reconfigure/ConfigDescription | TODO        |
| /flame/debug/features/compressed/parameter_updates                  | dynamic_reconfigure/Config            | TODO        |
| /flame/debug/features/compressedDepth                               | sensor_msgs/CompressedImage           | TODO        |
| /flame/debug/features/compressedDepth/parameter_descriptions        | dynamic_reconfigure/ConfigDescription | TODO        |
| /flame/debug/features/compressedDepth/parameter_updates             | dynamic_reconfigure/Config            | TODO        |
| /flame/debug/features/theora                                        | theora_image_transport/Packet         | TODO        |
| /flame/debug/features/theora/parameter_descriptions                 | dynamic_reconfigure/ConfigDescription | TODO        |
| /flame/debug/features/theora/parameter_updates                      | dynamic_reconfigure/Config            | TODO        |
| /flame/debug/idepthmap                                              | sensor_msgs/Image                     | TODO        |
| /flame/debug/idepthmap/compressed                                   | sensor_msgs/CompressedImage           | TODO        |
| /flame/debug/idepthmap/compressed/parameter_descriptions            | dynamic_reconfigure/ConfigDescription | TODO        |
| /flame/debug/idepthmap/compressed/parameter_updates                 | dynamic_reconfigure/Config            | TODO        |
| /flame/debug/idepthmap/compressedDepth                              | sensor_msgs/CompressedImage           | TODO        |
| /flame/debug/idepthmap/compressedDepth/parameter_descriptions       | dynamic_reconfigure/ConfigDescription | TODO        |
| /flame/debug/idepthmap/compressedDepth/parameter_updates            | dynamic_reconfigure/Config            | TODO        |
| /flame/debug/idepthmap/theora                                       | theora_image_transport/Packet         | TODO        |
| /flame/debug/idepthmap/theora/parameter_descriptions                | dynamic_reconfigure/ConfigDescription | TODO        |
| /flame/debug/idepthmap/theora/parameter_updates                     | dynamic_reconfigure/Config            | TODO        |
| /flame/debug/wireframe                                              | sensor_msgs/Image                     | TODO        |
| /flame/debug/wireframe/compressed                                   | sensor_msgs/CompressedImage           | TODO        |
| /flame/debug/wireframe/compressed/parameter_descriptions            | dynamic_reconfigure/ConfigDescription | TODO        |
| /flame/debug/wireframe/compressed/parameter_updates                 | dynamic_reconfigure/Config            | TODO        |
| /flame/debug/wireframe/compressedDepth                              | sensor_msgs/CompressedImage           | TODO        |
| /flame/debug/wireframe/compressedDepth/parameter_descriptions       | dynamic_reconfigure/ConfigDescription | TODO        |
| /flame/debug/wireframe/compressedDepth/parameter_updates            | dynamic_reconfigure/Config            | TODO        |
| /flame/debug/wireframe/theora                                       | theora_image_transport/Packet         | TODO        |
| /flame/debug/wireframe/theora/parameter_descriptions                | dynamic_reconfigure/ConfigDescription | TODO        |
| /flame/debug/wireframe/theora/parameter_updates                     | dynamic_reconfigure/Config            | TODO        |
| /flame/mesh                                                         | pcl_msgs/PolygonMesh                  | TODO        |
| /flame/nodelet_stats                                                | flame_ros/FlameNodeletStats           | TODO        |
| /flame/stats                                                        | flame_ros/FlameStats                  | TODO        |
| /rosout                                                             | rosgraph_msgs/Log                     | TODO        |
| /tf                                                                 | tf2_msgs/TFMessage                    | TODO        |

## Services
| Service                                                     | Type                            | Args           | Description |
|-------------------------------------------------------------|---------------------------------|----------------|-------------|
| /camera/rgb/image_rect_color/compressed/set_parameters      | dynamic_reconfigure/Reconfigure | `config`       | TODO        |
| /camera/rgb/image_rect_color/compressedDepth/set_parameters | dynamic_reconfigure/Reconfigure | `config`       | TODO        |
| /camera/rgb/image_rect_color/theora/set_parameters          | dynamic_reconfigure/Reconfigure | `config`       | TODO        |
| /flame/debug/features/compressed/set_parameters             | dynamic_reconfigure/Reconfigure | `config`       | TODO        |
| /flame/debug/features/compressedDepth/set_parameters        | dynamic_reconfigure/Reconfigure | `config`       | TODO        |
| /flame/debug/features/theora/set_parameters                 | dynamic_reconfigure/Reconfigure | `config`       | TODO        |
| /flame/debug/idepthmap/compressed/set_parameters            | dynamic_reconfigure/Reconfigure | `config`       | TODO        |
| /flame/debug/idepthmap/compressedDepth/set_parameters       | dynamic_reconfigure/Reconfigure | `config`       | TODO        |
| /flame/debug/idepthmap/theora/set_parameters                | dynamic_reconfigure/Reconfigure | `config`       | TODO        |
| /flame/debug/wireframe/compressed/set_parameters            | dynamic_reconfigure/Reconfigure | `config`       | TODO        |
| /flame/debug/wireframe/compressedDepth/set_parameters       | dynamic_reconfigure/Reconfigure | `config`       | TODO        |
| /flame/debug/wireframe/theora/set_parameters                | dynamic_reconfigure/Reconfigure | `config`       | TODO        |
| /flame_ros/get_loggers                                      | roscpp/GetLoggers               |                | TODO        |
| /flame_ros/set_logger_level                                 | roscpp/SetLoggerLevel           | `logger level` | TODO        |
