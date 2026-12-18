# SongPrep 推理

[SongPrep f66d260](https://github.com/tencent-ailab/SongPrep/tree/f66d260d21236ca61521b98902d589e614cd0bf5) 支持歌词转写和段落识别。仅限学术用途，见 [LICENSE](LICENSE)。在 CUDA 环境安装 `requirements.txt` 的依赖及 omegaconf、einops、safetensors、numpy、tqdm。

将 [SongPrep-7B](https://huggingface.co/tencent/SongPrep-7B) 放在 `run.py` 旁，保留目录内的 `mucodec.safetensors`。单曲和批量推理分别运行

    python3 run.py -i input.wav
    python3 run_vllm.py -i wav_directory
