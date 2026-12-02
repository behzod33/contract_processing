# Данные и модели — откуда скачать

Файлы ниже не хранятся в git (больше 50 МБ — лимит GitHub, либо закрытые данные). Скачайте их и положите по указанному пути.

| Путь | Размер | Откуда / как получить |
| --- | --- | --- |
| `models/Qwen2.5-VL-3B-Instruct/*.safetensors` | 7.2 ГБ | Модель [Qwen/Qwen2.5-VL-3B-Instruct](https://huggingface.co/Qwen/Qwen2.5-VL-3B-Instruct) с Hugging Face |

```bash
pip install -U huggingface_hub
huggingface-cli download Qwen/Qwen2.5-VL-3B-Instruct --local-dir models/Qwen2.5-VL-3B-Instruct
```
