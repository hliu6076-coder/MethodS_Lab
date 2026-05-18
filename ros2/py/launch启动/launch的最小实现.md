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