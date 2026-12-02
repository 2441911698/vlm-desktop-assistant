# vlm-desktop-assistant
A local VLM-powered desktop object analysis and visual grounding assistant.

vlm-desktop-assistant/
├── app/                    # Gradio 桌面视觉助手 Web 界面入口
│   └── __init__.py
├── assets/                 # 测试用的真实桌面照片
├── configs/                # 模型路径、量化参数与推理配置
├── notebooks/              # 原理拆解与定位效果可视化 Notebook
├── outputs/                # 推理输出的带边界框结果图（不进 Git）
├── scripts/                # 阶段性实验脚本（如 01_llava_toy.py、02_qwen_vl_demo.py）
├── src/
│   ├── __init__.py
│   ├── models/             # 开源 VLM 加载与 4-bit 量化推理封装
│   │   └── __init__.py
│   ├── prompts/            # 问答、目标定位（Grounding）与场景分析提示词模板
│   │   └── __init__.py
│   └── utils/              # 坐标框解析、PIL/Matplotlib 图像标注工具
│       └── __init__.py
└── tests/                  # pytest 单元测试
    └── __init__.py