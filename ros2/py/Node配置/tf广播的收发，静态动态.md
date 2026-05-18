#### 5.tf广播的（接收和发送）（静态和动态）
###### 注意对于两个需要静态tf的接收者来说，需要两个静态tf而不是一个
```python
import math
import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Pose
from tf2_ros import StaticTransformBroadcaster, TransformStamped ，TransformBroadcaster
from tf_transformations import quaternion_from_euler, quaternion_multiply
import tf2_ros

class OffsetTfBroadcastNode(Node):
    def __init__(self):
        super().__init__('offset_tf_broadcast_node')

        # tf listener       <---------tf的接收
        self.tf_buffer = tf2_ros.Buffer()
        self.tf_listener = tf2_ros.TransformListener(self.tf_buffer, self)

        # static tf broadcaster       <---------静态tf的发布
        self.static_pre_offset_tf_broadcaster = StaticTransformBroadcaster(self)
        self.static_post_offset_tf_broadcaster = StaticTransformBroadcaster(self)

        # dynamic tf broadcaster        <---------动态tf的发布
        self.dynamic_broadcaster = TransformBroadcaster(self)   # 注意：不是 Static 版本
        self.timer = self.create_timer(0.5, self.publish_dynamic_tf)

        def publish_dynamic_tf(self):
        """每 0.5 秒发布一个动态变化的坐标变换 odom -> base_link"""
        
            t = self.get_clock().now().to_msg()  # 必须使用当前时间，不能复用同一时间戳
            dynamic_tf = TransformStamped()
            dynamic_tf.header.stamp = t
            dynamic_tf.header.frame_id = 'odom'
            dynamic_tf.child_frame_id = 'base_link
            dynamic_tf.transform.translation.x = 0.0
            dynamic_tf.transform.translation.y = 0.0
            dynamic_tf.transform.translation.z = 0.0

            dynamic_tf.transform.rotation.x = 0.0
            dynamic_tf.transform.rotation.y = 0.0
            dynamic_tf.transform.rotation.z = 0.0
            dynamic_tf.transform.rotation.w = 0.0

        self.dynamic_broadcaster.sendTransform(dynamic_tf)
        
def main(args=None):
    rclpy.init(args=args)
    node = TransformNode()
    rclpy.spin(node)  # 保持节点运行，等待回调函数被调用
    node.destroy_node()
    rclpy.shutdown()

```