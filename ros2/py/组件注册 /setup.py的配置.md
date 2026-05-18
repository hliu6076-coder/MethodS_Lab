#### 3.setup.py 中加入注册节点入口点

```python
entry_points={
        'console_scripts': [
            # >>格式：'可执行命令名 = 包名.文件名:入口函数名'<<
            'my_node = my_pkg.my_node:main',
        ],
    }
```