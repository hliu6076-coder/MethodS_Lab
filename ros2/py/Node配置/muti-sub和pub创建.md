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