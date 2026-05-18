#### --开头

我打算借助这个仓库补充完善一下自己的工具链路和方法，包括但不限于：现在优先补全ros2的python最小实现，后续对stm32的理解，烧录方法的流程,以及我的疑难杂症token的配置
<details>
(我觉得终有一天可以发现他的机理，鼓励你们好好配置自己的环境，不要像我一样各种问题)。
</details>
我会按照我的理解来编写，如果有错建议发给我，我会尽量完善，或者你觉得不顺手or错误太多可以自己尝试实现.

## 聊聊注释

个人理解有些注释是可以方便未来的自己或者他人阅读的，但如果注释阻塞了你的想法or影响你的美观了，请大胆删掉它


#### ---框架：挑一个好看的看吧
```mermaid
flowchart TD
    METHODS_LAB --> ros2
    METHODS_LAB --> stm32
    METHODS_LAB --> 疑难杂症类别
    ros2 --> cpp
    ros2 --> py
    py --> 包与构建配置
    py --> 组件注册
    py --> launch启动
    py --> Node配置


    
```

#### 每次用tree生成一个覆盖就行

```bash
.
├── 疑难杂症类
│   └── linux的snap火狐处理方案.md
├── README.md
├── ros2
│   ├── cpp
│   └── py
│       ├── 包与构建配置 
│       ├── 组件注册 
│       │   └── setup.py的配置.md
│       ├── launch启动
│       │   └── launch的最小实现.md
│       └── Node配置
│           ├── 定时器实现.md
│           ├── 服务.md
│           ├── muti-sub和pub创建.md
│           ├── Node创建.md
│           └── tf广播的收发，静态动态.md
└── stm32
    └── 认识GPIO.md

9 directories, 10 files
```

#### --发现了新东西
发现了一个Graph View 插件，挺有意思的

#### --好用的网站或走头无路可以试试