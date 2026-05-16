# VoiceClone - 中文语音克隆微调

> 训练一个专门的中文TTS模型，克隆主人的声音

## 项目目标

基于Piper/TTS开源模型，使用少量语音数据微调，训练一个能克隆主人声音的中文TTS模型，为BigEye/BigMouth/BigEar三兄弟提供语音基础。

## 为什么做这个

1. **BigEye家族语音** - 大眼怪/大嘴怪/大耳怪都需要语音
2. **品牌一致性** - 主人声音=品牌资产
3. **商业价值** - 语音克隆可应用于IP/内容创作

## 技术路线

```
基础模型: Piper zh_CN-huayan-medium (F:\models\piper\)
训练数据: 
  - 主人语音命令（vision-agent截图里的语音）
  - gen_voice.py生成的样本
  - AI相声音频
训练框架: Piper TTS / VITS
硬件需求: V100 16GB
训练周期: 2-3小时
```

## 训练数据来源

| 数据源 | 说明 | 路径 |
|--------|------|------|
| vision-agent语音 | 命令录音 | F:\vision-agent\voice_tests/ |
| gen_voice样本 | AI生成的正负样本 | F:\vision-agent\test_output.wav |
| 相声音频 | AI相声s4音频 | projects/xiangsheng/output/audio/ |

## 目录结构

```
voiceClone/
├── README.md              # 本文件
├── requirements.txt       # 依赖
├── prepare_data.py        # 数据准备脚本
├── train.py               # 训练脚本
├── data/                  # 原始音频
├── processed/             # 处理后音频
├── models/                # 输出模型
└── samples/               # 测试样本
```

## 快速开始

```bash
cd F:\training\voiceClone
pip install piper-tts torch
python prepare_data.py
python train.py --epochs 50
```

## 预期收益

- 克隆主人声音
- BigEye/BigMouth/BigEar语音基础
- 可出租语音模型

## License

Apache 2.0 - 开源合作