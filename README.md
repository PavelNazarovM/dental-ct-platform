# Dental CT Platform

Веб-платформа для автоматического анализа стоматологических КТ-снимков (CBCT).

## Что умеет (MVP1)

- Загрузка КТ-снимков в формате DICOM
- Автоматическое определение кариеса на каждом зубе с помощью ИИ
- Визуализация поражённых областей прямо на снимке
- Генерация PDF-отчёта с рекомендациями на русском языке

## Стек

| Слой | Технология |
|---|---|
| Frontend | Next.js 14, TypeScript, Tailwind CSS, Cornerstone.js |
| Backend | FastAPI (Python), SQLAlchemy, Celery |
| База данных | PostgreSQL 15, Redis 7 |
| Хранилище файлов | MinIO (S3-compatible) |
| ML/AI | PyTorch, MONAI, ONNX Runtime |
| Инфраструктура | Docker, Docker Compose |

## Быстрый старт

```bash
# 1. Клонировать репозиторий
git clone https://github.com/PavelNazarovM/dental-ct-platform.git
cd dental-ct-platform

# 2. Скопировать пример конфига
cp .env.example .env

# 3. Запустить весь стек
docker compose up
```

Подробная инструкция: [docs/guides/local-setup.md](docs/guides/local-setup.md)

## Структура проекта

```
├── backend/    # FastAPI приложение
├── frontend/   # Next.js приложение
├── ml/         # Обучение и инференс моделей
├── docker/     # Docker Compose конфиги
└── docs/       # Документация
```

## Статус разработки

🚧 В разработке — Phase 0: инфраструктура
