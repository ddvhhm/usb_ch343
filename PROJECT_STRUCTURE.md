# 项目结构说明

## 目录结构

```
USB_To_TTL_CH343/
├── 文档文件
│   ├── README.md                    # 项目主说明文档
│   ├── LICENSE                      # MIT开源许可证
│   ├── PROJECT_STRUCTURE.md         # 项目结构说明（本文档）
│   ├── CH340DS1.PDF                 # CH340芯片数据手册
│   └── sch_image.png                # 原理图总览图片
│
├── 设计文件
│   ├── ch343_type_c版.rar           # Type-C版本完整设计文件压缩包
│   └── type_c版/                    # Type-C版本设计文件
│       ├── 图1.png                  # Type-C版本PCB实物/渲染图
│       └── typec版下载器PCB_Project/ # Altium Designer项目文件
│           ├── typec版下载器PCB_Project.PrjPcb      # 项目主文件
│           ├── typec版下载器PCB_Project.PrjPcbStructure # 项目结构文件
│           ├── typec版原理图.SchDoc                 # 原理图设计文件
│           ├── PCB1.PcbDoc                          # PCB布局设计文件
│           ├── PCB1.PcbLib                          # PCB库文件
│           └── Project Outputs for typec版下载器PCB_Project/ # 生产输出文件
│               ├── Gerber文件
│               ├── BOM清单
│               └── 装配图等
│
└── 待补充文件
    └── usb版/                       # USB-A接口版本（计划中）
```

## 文件说明

### 1. 文档文件
- **README.md**: 项目的主要说明文档，包含特性介绍、使用说明、制作指南等
- **LICENSE**: MIT开源许可证，允许自由使用、修改和分发
- **PROJECT_STRUCTURE.md**: 项目文件结构说明文档
- **CH340DS1.PDF**: CH340芯片的官方数据手册，包含电气特性、引脚定义等
- **sch_image.png**: 项目原理图的总览图片

### 2. 设计文件
- **ch343_type_c版.rar**: 包含Type-C版本所有设计文件的压缩包，方便下载
- **type_c版/**: Type-C接口版本的设计文件目录
  - **图1.png**: PCB的实物照片或3D渲染图
  - **typec版下载器PCB_Project/**: Altium Designer项目文件
    - **.PrjPcb文件**: Altium Designer项目文件，用Altium Designer打开
    - **.SchDoc文件**: 原理图设计文件
    - **.PcbDoc文件**: PCB布局设计文件
    - **.PcbLib文件**: PCB元件库文件
    - **Project Outputs/**: 生产所需的输出文件，如Gerber文件、BOM清单等

### 3. 软件工具要求
- **Altium Designer**: 用于打开和编辑.PrjPcb、.SchDoc、.PcbDoc文件
- **PDF阅读器**: 查看数据手册
- **图片查看器**: 查看原理图和PCB图片
- **压缩软件**: 解压.rar文件

### 4. 生产文件说明
Gerber文件位于`Project Outputs for typec版下载器PCB_Project/`目录中，包含：
- 各层铜箔文件（.GTL, .GBL, .GTO, .GBO等）
- 钻孔文件（.TXT）
- 丝印层文件
- 阻焊层文件

### 5. 版本说明
- **当前版本**: Type-C接口版本（主要版本）
- **计划版本**: USB-A接口版本（待开发）

### 6. 使用建议
1. 首次接触建议先阅读README.md了解项目概况
2. 制作前仔细查看原理图(sch_image.png)和PCB布局(图1.png)
3. 使用Altium Designer打开项目文件进行查看或修改
4. 生产时使用Gerber文件确保兼容性

## 更新维护
项目结构会随着版本更新而调整，请关注README.md中的更新日志。