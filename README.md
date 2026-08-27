# LeiDellGPT-SoVITS-LaoMushi-voice

> 基于 [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS) 微调的「老牧师」中文音色配音模型。

本仓库提供一套用 GPT-SoVITS（v2Pro）训练得到的中文音色模型，使用约 2 分钟的录音微调而成，可用于零样本文本转语音（TTS）/ 配音。给定一段参考音频和文字，模型即可模仿该音色朗读任意中文文本。

## 模型文件

| 文件 | 说明 | 大小 |
| --- | --- | --- |
| `models/lms_e4_s528.pth` | SoVITS 声学模型权重（v2Pro，4 个 epoch） | 128.7 MB |
| `models/lms-e4.ckpt` | GPT 自回归语言模型权重（4 个 epoch） | 148.1 MB |
| `ref/ref.wav` | 参考音频（16kHz 单声道，9.2s） | 0.28 MB |
| `ref/ref_text.txt` | 参考音频对应的文字 | — |

> 两个权重文件需配合使用，缺一不可。

## 训练详情

- **基础框架**：GPT-SoVITS（RVC-Boss）
- **版本**：v2Pro
- **训练数据**：约 2 分钟中文录音，按字幕时间戳切成 66 条短句
- **训练配置**：
  - SoVITS：batch_size=1，fp16，segment_size=10240，4 个 epoch（528 步）
  - GPT：batch_size=1，16-mixed 精度，4 个 epoch
  - 硬件：NVIDIA RTX 3050 Laptop（4GB 显存）
- **底模**：GPT-SoVITS 官方 v2Pro 预训练底模（`s2Gv2Pro.pth` / `s1v3.ckpt`）

由于训练数据量较少（仅 2 分钟）且训练轮数有限，模型主要学到了音色与说话风格，复杂或长文本的发音可能不稳定。如需提升效果，可补充更多录音并以更高 epoch 继续微调。

## 快速开始（推理）

### 1. 安装 GPT-SoVITS

本仓库只包含模型权重，推理代码来自上游 GPT-SoVITS：

```bash
git clone https://github.com/RVC-Boss/GPT-SoVITS.git
```

按 GPT-SoVITS 官方文档安装 Python 3.10 环境与依赖（PyTorch CUDA、`requirements.txt` 等）。

### 2. 下载本仓库（含 LFS 模型）

```bash
git clone https://github.com/LeiDellTech/LeiDellGPT-SoVITS-LaoMushi-voice.git
cd LeiDellGPT-SoVITS-LaoMushi-voice
git lfs pull
```

### 3. 运行推理

把要合成的文字写入一个文本文件（如 `target.txt`），然后在 GPT-SoVITS 仓库目录下运行其命令行推理工具，指向本仓库的模型与参考音频：

```bash
cd /path/to/GPT-SoVITS
python -s GPT_SoVITS/inference_cli.py \
  --gpt_model /path/to/LeiDellGPT-SoVITS-LaoMushi-voice/models/lms-e4.ckpt \
  --sovits_model /path/to/LeiDellGPT-SoVITS-LaoMushi-voice/models/lms_e4_s528.pth \
  --ref_audio /path/to/LeiDellGPT-SoVITS-LaoMushi-voice/ref/ref.wav \
  --ref_text /path/to/LeiDellGPT-SoVITS-LaoMushi-voice/ref/ref_text.txt \
  --ref_language 中文 \
  --target_text /path/to/target.txt \
  --target_language 中文 \
  --output_path ./output
```

生成的音频为 `output/output.wav`。

也可使用 GPT-SoVITS 的 WebUI（`webui.py` → 推理页）加载本仓库的两个模型文件，配合 `ref/ref.wav` 与 `ref/ref_text.txt` 进行交互式合成，支持调节 top_p、temperature 等参数。

## 参考音频说明

`ref/ref.wav` 是一段约 9 秒的中文录音，`ref/ref_text.txt` 是其对应文字。推理时模型据此把握音色与语气。如需更换语气，可替换为同音色的其它录音并修改对应文字。

## 致谢

- [RVC-Boss/GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS) — 提供训练与推理框架及预训练底模。
- 本模型在 GPT-SoVITS v2Pro 底模基础上微调而成，权重中包含底模参数，最终用户应同时遵守 GPT-SoVITS 上游许可。

## 许可证

本仓库的代码与脚本以 **MIT** 许可证发布（见 [LICENSE](./LICENSE)）。

模型权重（`models/*.pth`、`models/*.ckpt`）为在 GPT-SoVITS 开源底模之上微调得到的衍生作品，仅供学习与研究用途。在使用本模型生成语音时，请确保：

- 不用于伪造他人声音、诈骗、诽谤等违法或侵权用途；
- 不冒充真实人物进行误导性传播；
- 遵守所在地区关于声音合成与深度伪造的相关法律法规。

## 免责声明

本模型仅供技术研究与学习用途，作者不对任何因使用本模型生成的音频而造成的后果承担责任。使用者需自行承担合规与法律风险。
