## 聊聊注释

个人理解有些注释是可以方便未来的自己或者他人阅读的，但如果注释阻塞了你的想法or影响你的美观了，请大胆删掉它

#### 1.ros2节点的最小实现
```python
ros2 的最小实现

#!/usr/bin/env python3
import rclpy
from rclpy.node import Node

class MinimalNode(Node):
    def __init__(self):
        super().__init__('minimal_node')

def main(args=None):
    rclpy.init(args=args)
    node = MinimalNode()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()
```
#### 2.多个发布者和接收者
```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from std_msgs.msg import String          # 用于接收原始数据
from piper_msgs.msg import PosCmd        # 这是你自定义的消息,这个看你自己从哪里拿数据

class TransformNode(Node):
    def __init__(self):
        super().__init__('transform_node')
        self.subscription = self.create_subscription(
            String,                      
            '/raw_serial',                
            self.raw_data_callback,      
            10                           
        )

        # --- 创建发布者：发送处理后的数据 ---
        self.publisher = self.create_publisher(
            PosCmd,                      # 消息类型
            '/processed_pose',            # 话题名
            10                           # 队列长度
        )

    def raw_data_callback(self, msg: String):
    	# 加入你自己的想实现的内容
        # 发布处理后的消息
        self.publisher.publish(pose)

def main(args=None):
    rclpy.init(args=args)
    node = TransformNode()
    node.destroy_node()
    rclpy.shutdown()
```   
#### 3.setup.py 中加入注册节点入口点

```python
entry_points={
        'console_scripts': [
            # >>格式：'可执行命令名 = 包名.文件名:入口函数名'<<
            'my_node = my_pkg.my_node:main',
        ],
    }
```
#### 4.launch的最小实现 (基于launch 库的声明式 + 命令式混合写法的风格),有其他的launch实现可以自己去看一眼 

```python
from launch import LaunchDescription
from launch.actions import IncludeLaunchDescription
from ament_index_python.packages import get_package_share_directory
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch_ros.actions import Node
from launch.actions import ExecuteProcess #命令行的导包
import os

def generate_launch_description():
    ld = LaunchDescription()
    # 类型一：可执行命令名启动
    mini_node = Node(
        package='tf2_ros', #包名
        executable='static_transform_publisher', #可执行命令名
        name='static_tf_chassis_to_laser',
        arguments=['0', '0', '0.05', '0', '0', '-1.5708', 'chassis', 'laser'], #参数配置
        output='screen'
    )
    # 类型二：launch文件启动
    ld.add_action(static_tf_publisher)
    serial_launch_file = os.path.join(
        get_package_share_directory('rm_bringup'), #文件名
        'launch',                      
        'bringup.launch.py'                
    )

    serial_launch = IncludeLaunchDescription(
        PythonLaunchDescriptionSource(serial_launch_file)
    )

    ld.add_action(serial_launch)
    # 类型三：cmd终端命令文件启动。cmd内容用''和,隔开应该可以实现空格，当然也可以打空格整合在一起
    can_activate_cmd = ExecuteProcess(
        cmd=['bash', './pkg/piper/can_activate.sh', 'can0', '1000000'],
        name='can_activate',
        output='screen'
    )
    ld.add_action(can_activate_cmd)

    return ld
```
#### 5.tf广播的（接收和发送）（静态和动态）
###### 注意对于两个需要静态tf的接收者来说，需要两个静态tf而不是一个
```python
import math
import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Pose
from tf2_ros import StaticTransformBroadcaster, TransformStamped
from tf_transformations import quaternion_from_euler, quaternion_multiply
import numpy as np
import tf2_ros
import tf_transformations

class OffsetTfBroadcastNode(Node):
    def __init__(self):
        super().__init__('offset_tf_broadcast_node')

        # flag
        self.pre_offset_used = False
        self.post_offset_used = False

        # tf listener
        self.tf_buffer = tf2_ros.Buffer()
        self.tf_listener = tf2_ros.TransformListener(self.tf_buffer, self)

        # static tf broadcaster
        self.static_pre_offset_tf_broadcaster = StaticTransformBroadcaster(self)
        self.static_post_offset_tf_broadcaster = StaticTransformBroadcaster(self)

        # timer
        self.pre_offset_single_use_timer = self.create_timer(3, self.pre_offset_single_use_timer_callback)
        self.post_offset_single_use_timer = self.create_timer(7, self.post_offset_single_use_timer_callback)
        
```
###### 今日断点，明天再加