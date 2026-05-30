# CLAUDE.md — контекст проекта для Claude Code

## Проект
Dental CT Platform — веб-платформа для анализа стоматологических КТ-снимков.
Репозиторий: https://github.com/PavelNazarovM/dental-ct-platform

## Разработчик
- GitHub: PavelNazarovM
- Email: pn056051@gmail.com
- Роль: системный аналитик, 3 года опыта

## Архитектура
Монолит с чистым разделением модулей (прицел на микросервисы в будущем).

## Стек
- Frontend: Next.js 14 (App Router), TypeScript, Tailwind CSS, shadcn/ui, Cornerstone.js
- Backend: FastAPI (Python 3.11+), SQLAlchemy 2.0 async, Alembic, Pydantic v2
- БД: PostgreSQL 15 (основные данные), Redis 7 (очередь/кэш), MinIO (файлы)
- ML: PyTorch 2.x, MONAI, segmentation_models_pytorch, ONNX Runtime
- Задачи: Celery + Flower
- DICOM: pydicom, SimpleITK
- Контейнеры: Docker + Docker Compose

## Текущая фаза
Phase 0: Инфраструктура — структура проекта, docker-compose, env-конфиг

## Рабочая директория
c:\Users\pn056\OneDrive\Рабочий стол\Проект стомотологический

## Ветки Git
- main — production-ready, только через PR
- develop — интеграционная ветка
- feature/* — задачи

## Важные решения
- DICOM обрабатывается через Celery task после загрузки
- ML инференс через ONNX Runtime (не PyTorch) в продакшне
- Зубы нумеруются по FDI нотации (11-48)
- Аннотация данных через 3D Slicer → .seg.nrrd → NIfTI
- Pre-trained модель: Toothfairy2 (HuggingFace) как основа
