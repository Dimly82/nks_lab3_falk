# ЛР3 — Развертывание дообученной языковой модели (AI Ethics)

**Дисциплина:** Нейрокомпьютерные системы  
**Модель:** `Qwen/Qwen2.5-0.5B-Instruct` + LoRA (`../lab2/lora_adapter_ai_ethics`)

## Структура

```
lab3/
├── api_server.py        # FastAPI-сервер + веб-интерфейс
├── run_chat.py          # Консольный чат
├── merge_model.py       # Слияние адаптера для oobabooga
├── screenshots/
├── static/index.html
├── requirements.txt
└── .gitignore
```

## Установка

```bash
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Запуск

**Консольный чат:**
```bash
python run_chat.py
```

**FastAPI-сервер** (`http://localhost:8000`):
```bash
python api_server.py
```

**Oobabooga** — сначала слить адаптер:
```bash
python merge_model.py
# Результат: ./my_finetuned_model_lab3/
# Скопировать в text-generation-webui/models/
```

## Примечание

Веса базовой модели загружаются автоматически с Hugging Face. Файлы `*.safetensors` и `*.bin` исключены из Git — для хранения адаптера используйте Git LFS или укажите путь к сетевой папке кафедры в README.
