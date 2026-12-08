---
source: ai-assistant #664
type: url
captured: 2026-11-26 11:42:58
via: "сводка обсуждений"
url: "https://github.com/OpenSenseNova/SenseNova-U1"
---

# SenseNova U1.6: генерация инфографики с самопроверкой текста

Открытая модель SenseTime (Apache 2.0) рисует инфографику, сверяет надписи с запросом и при ошибке перерисовывает. На тесте UltraTextBench Lite набрала 86,04 балла за один проход и 92,28 после самопроверки. По этому тесту она первая среди открытых моделей, выше только GPT-Image-2. В шаблоне для ComfyUI проверку можно включить. Пока это пересказ сообщения, самостоятельных проверок в чате нет.

Найдено в обсуждении практиков вайбкодинга, 25.11.2026. Пересказ без цитат и без привязки к источнику обсуждения.

## GitHub - OpenSenseNova/SenseNova-U1: SenseNova-U series: Native Unified Paradigm with NEO-unify from the First Principles

https://github.com/OpenSenseNova/SenseNova-U1

English | 简体中文
SenseNova-U is a family of native multimodal models built on NEO-unify. The same model can understand an image, generate or edit one, and produce responses that alternate between text and images. U1 introduced this approach; U1.5 develops it further with an 8B-MoT model, an encoder-free and VAE-free visual path, and spatially coherent image reconstruction. Building on U1.5, U1.6 focuses on aesthetics, creative expression, and native self-correction through interleaved text and image generation.
U1.6 introduces the following changes:
- Refined aesthetics: U1.6 focuses on portraits, posters, and illustrations, bringing finer textures, more varied creative ideas, and a more contemporary style. In subjective user evaluations, overall aesthetic quality improved by 10% over U1.5.
- Native self-correction: U1.6 generates an infographic, reviews it against the prompt, and fixes text errors while preserving expressive typography and layout.
- Improved text accuracy: On UltraTextBench's dense infographic tasks, self-correction yielded a 7% average relative improvement over single-pass generation.
This repository contains the inference examples, training code, and documentation for U1, U1.5, and U1.6. The U1.6 guide covers the current checkpoints, workflows, and local setup; the U1.6 showcases collect text-to-image, image editing, and self-correction examples.
- 2026-11-24: Released U1.6 and its 4-step and 8-step distilled variants, now officially supported in ComfyUI. U1.6 brings richer visual expression and introduces native self-correction to better match the prompt.
- 2026-11-04: Released U1.5 TailSteer, a full checkpoint for more stable multi-turn image editing. Use it with the existing editing script by changing the model path.
- 2026-09-24: Released the U1.5 8-step V2 LoRA. Compared with the first 8-step adapter, it improves color balance and contrast while reducing oversharpening. It runs with the U1.5 base model.
- 2026-09-11: Published the U1.5 technical report, covering the architecture, training approach, and evaluations.
- 2026-08-20: Released U1.5 and the first 8-step LoRA. U1.5 improves instruction following, text and layout, native 4K generation, and image editing over Preview. Updates older than three months
| Weight | Contents | 
|---|---|
| SenseNova-U1.6-8B-MoT | Original sharded BF16 checkpoint and the default model for Quick start | 
| SenseNova-U1.6-8B-MoT-LoRAs | 4-step and 8-step LoRAs for the U1.6 base, with Python and ComfyUI files | 
| SenseNova-U1.6-8B-MoT-Native | Consolidated BF16, FP8 W8A8, and INT8 ConvRot W8A8 conversions | 
| SenseNova-U1.6-8B-MoT-GGUF | Q4_0, Q6_K, and Q8_0 conversions | 
Other releases and community integrations are listed in the model catalog.
Use a mostly idle Linux machine with one CUDA GPU. For the balanced setup below, plan for 24 GB of GPU memory and 64 GB of system RAM. Allow about 35 GB of disk space for the U1.6 weights. Install uv first. The commands use Python 3.11.
git clone --depth 1 https://github.com/OpenSenseNova/SenseNova-U1.git
cd SenseNova-U1
uv sync --locked --python 3.11
source .venv/bin/activate
hf download sensenova/SenseNova-U1.6-8B-MoT \
 --local-dir ./models/SenseNova-U1.6-8B-MoT
python examples/t2i/inference.py \
 --model_path ./models/SenseNova-U1.6-8B-MoT \
 --prompt "A cinematic mountain lake at sunrise, realistic photography." \
 --bucket 4m --aspect_ratio 1:1 --num_steps 50 \
 --vram_mode balanced --attn_backend sdpa \
 --output output.pngU1.5 and U1.6 share the NEO-unify 8B-MoT architecture and have comparable memory requirements for the same workload, precision, and memory mode. The U1.5 memory and 8-step timing results cover RTX 5090 runs and H100 allocator-cap tests. Those timings use the 8-step V2 LoRA. The U1.6 command above uses the base checkpoint at 50 steps.
See installation for environment setup, examples for shared CLI options, and the U1.6 model guide for U1.6 workflows.
See the U1.5 release evaluations.
These results use the U1.6 base checkpoint. The full-resolution collage (about 47.5 MiB) and full-resolution self-correction WebP (about 33.7 MiB) are available separately. See the U1.6 showcases for more results, prompts, reference images, and the model's critiques.
For all checkpoints, adapters, and community releases, see the model catalog.
| Release | Scope | Guide | Showcase | 
|---|---|---|---|
| U1.6 | Text-to-image, image editing, and native self-correction | Guide | Showcase | 
| U1.5 | Image generation, editing, interleaved output, and visual understanding | Guide | Showcase | 
| U1.5 Preview | Native 4K generation and image editing | Guide | Showcase | 
| U1 infographic V1–V3 | Infographic generation and editing | Guide | Showcase | 
| U1 | Original 8B, A3B, and interleaved checkpoints | Guide | Showcase | 
For local inference, see installation and examples. The U1.5 memory and 8-step timing results cover RTX 5090 runs and H100 allocator-cap tests; the model guide has the LoRA command. Common problems are covered in the FAQ.
- U1 serving: LightLLM + LightX2V deployment. Serving uses a separate Docker environment.
- Training: Code and environment.
- Prompt enhancement: Optional U1.5 and U1 workflows.
The GitHub contributor graph lists commit authors. Open an issue to report a problem, or send a pull request for code, examples, or documentation. For a new official checkpoint, follow the model release guide.
Share feedback in Discord, or try the SenseNova demo. To join the Feishu group, open the full-size QR code and scan it with Feishu.
The U1.5 paper, U1.5 report, and U1 paper provide technical details.
@misc{sensenova2026neounify,
 title = {NEO-unify: Building Native Multimodal Unified Models End to End},
 author = {SenseNova},
 url = {https://huggingface.co/blog/sensenova/neo-unify},
 year = {2026}
}
@article{sensenova2026sensenovau1,
 title = {SenseNova-U1: Unifying Multimodal Understanding and Generation with NEO-unify Architecture},
 author = {Diao, Haiwen and Wu, Penghao and Deng, Hanming and Wang, Jiahao and Bai, Shihao and Wu, Silei and Fan, Weichen and Ye, Wenjie and Tong, Wenwen and Fan, Xiangyu and others},
 journal = {arXiv preprint arXiv:2605.12500},
 year = {2026}
}
@article{sensenova2026sensenovau1.5,
 title = {SenseNova-U1.5: Towards Native Unified Visual Intelligence},
 author = {Diao, Haiwen and Wang, Jiahao and Ding, Chenjing and Deng, Hanming and Chen, Jiangnan and Zhang, Ruixi and Wang, Ruohui and Tong, Wenwen and Fan, Xiangyu and Wang, Yubo and others},
 journal = {arXiv preprint arXiv:2609.11929},
 year = {2026}
}The repository is released under the Apache 2.0 License. Check the license on the specific model card before using its weights.
