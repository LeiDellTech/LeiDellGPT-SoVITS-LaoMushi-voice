# LeiDellGPT-SoVITS-LaoMushi-voice

基于 [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS)（v2Pro）微调的中文音色模型。

## 文件

- `models/lms_e4_s528.pth` — SoVITS 权重
- `models/lms-e4.ckpt` — GPT 权重
- `ref/ref.wav` + `ref/ref_text.txt` — 参考音频及文字

## 使用

配合 [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS) 推理：

```bash
git clone https://github.com/LeiDellTech/LeiDellGPT-SoVITS-LaoMushi-voice.git
cd LeiDellGPT-SoVITS-LaoMushi-voice && git lfs pull
```

在 GPT-SoVITS 目录下：

```bash
python -s GPT_SoVITS/inference_cli.py \
  --gpt_model models/lms-e4.ckpt \
  --sovits_model models/lms_e4_s528.pth \
  --ref_audio ref/ref.wav \
  --ref_text ref/ref_text.txt \
  --ref_language 中文 \
  --target_text target.txt \
  --target_language 中文 \
  --output_path ./output
```

也可用 GPT-SoVITS WebUI 加载这两个模型交互合成。

## 致谢

基础框架与底模来自 [RVC-Boss/GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS)。

## 许可

代码以 MIT 发布；模型权重仅供学习研究。请勿用于伪造他人声音、诈骗等违法用途，使用风险自负。
