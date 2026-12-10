# Contract Processing — техническое руководство

Краткое описание проекта — в [README.md](README.md).

Пайплайн, который превращает PDF-контракт в структурированный JSON. Одна мультимодальная модель
[Qwen2.5-VL-3B-Instruct](https://huggingface.co/Qwen/Qwen2.5-VL-3B-Instruct) работает и как OCR, и как LLM;
поддерживаются русский и английский.

```text
PDF ── PyMuPDF ──► картинки страниц ── Qwen2.5-VL (OCR)──► текст.md ── Qwen2.5-VL (LLM) ──► JSON
```

Извлекаемые поля: номер и дата договора, продавец и покупатель (название, страна), валюта, общая сумма,
условия и срок оплаты, страна происхождения товара.

## Структура

```text
notebooks/
├── model_final.ipynb   # финальная версия пайплайна (классы PDFConverter, VisionOCR, VisionLLM)
├── model.ipynb         # первая версия
└── model_test.ipynb    # черновик
source/import.pdf       # пример входного документа (публичный образец договора)
output_fitz/            # страницы примера, сконвертированные в PNG
models/                 # веса модели (вне git, см. DATASETS.md)
requirement.txt         # зависимости (pip freeze, кодировка UTF-16)
```

## Как запустить

1. Скачайте модель в `models/Qwen2.5-VL-3B-Instruct` — команда в [DATASETS.md](DATASETS.md).
2. Установите зависимости: `torch`, `transformers`, `accelerate`, `qwen-vl-utils`, `pymupdf`, `pillow`
   (точные версии — в `requirement.txt`).
3. Откройте `notebooks/model_final.ipynb` и выполните разделы 1–6 по порядку. В разделе 7 укажите свой PDF
   в `process_contract(pdf_path=...)` — например, `../source/import.pdf`.

Результат появится в `output/`: картинки страниц, распознанный текст `<имя>.md` и данные `<имя>_data.json`.

Желательна видеокарта с CUDA: на CPU модель работает, но медленно.
