# Источники переноса документации

Дата переноса: **16.12.2026**. Назначение: репозиторий `SchamanGrin/my_transcription`, подготовленный владельцем для разработки.

Исходное хранилище — папка [neral transcribator](https://drive.google.com/drive/folders/1z5PnPF0-1YLd8yoIRMbpvCVuP9qM1DSA). Перед переносом сверены состав папки, актуальные редакции и SHA-256 исходных файлов. Содержимое исходных документов в Drive этим переносом не изменялось.

## Снимки исходников

Хеши ниже относятся к байтам, полученным из Drive **до** адаптации ссылок для Git. Они не являются хешами итоговых файлов репозитория: содержимое последних фиксируется Git-коммитом.

### speech-processing.md

- Путь в репозитории: [specs/speech-processing.md](../specs/speech-processing.md).
- Редакция: **0.5**.
- [Исходный файл в Drive](https://drive.google.com/file/d/10ga5XBbbfEHEGFkpeg0ckpB6LsS0Sy0w/view).
- SHA-256 исходных байтов: `4397caeb06d84e6b089c2dcf80066fd04220f56be52a84e2c02c92755c30fd54`.

### single-vm-deployment.md

- Путь в репозитории: [specs/single-vm-deployment.md](../specs/single-vm-deployment.md).
- Редакция: **0.2**.
- [Исходный файл в Drive](https://drive.google.com/file/d/17Gi6CHXaQUTW8ptlw41-vpeAG39IHTbg/view).
- SHA-256 исходных байтов: `654c98a6b0b17c385748b177e41e20c440df08553132726bf5f8eae128bffbcb`.

### research-tools-and-pipelines.md

- Путь в репозитории: [docs/research/research-tools-and-pipelines.md](../docs/research/research-tools-and-pipelines.md).
- Редакция: **0.3**.
- [Исходный файл в Drive](https://drive.google.com/file/d/1RNU2a_RvwXedXpzBMsKL2JEuFj3WWqZI/view).
- SHA-256 исходных байтов: `bb557cd00cf5b687d8d6f77a6f1aec874d7cf84ce602be519cd52107d55cf7cf`.

### research-evaluation-datasets.md

- Путь в репозитории: [docs/research/research-evaluation-datasets.md](../docs/research/research-evaluation-datasets.md).
- Редакция: **0.3**.
- [Исходный файл в Drive](https://drive.google.com/file/d/1NWWZI8ps3IVPPAeYteS_XIlFfUX041x-/view).
- SHA-256 исходных байтов: `678935e6a40491250200a3db406be7aa3477d21f88ee1c703313fa12382c3118`.

### research-russian-gpu-providers.md

- Путь в репозитории: [docs/research/research-russian-gpu-providers.md](../docs/research/research-russian-gpu-providers.md).
- Редакция: **0.1**.
- [Исходный файл в Drive](https://drive.google.com/file/d/1v4PaMHgBVnp-Xw7jb-uL7ggDtrW30msw/view).
- SHA-256 исходных байтов: `9181fefd35b1cc4c2a7f485d13d2f4b1a8c65e39879ad61ddc42b4ad54b71546`.

## Изменения при переносе

1. Две спецификации размещены в `specs/`, три исследования — в `docs/research/`.
2. Ссылки между этими пятью файлами заменены на относительные пути репозитория. Ссылки на внешние первоисточники сохранены.
3. В заголовках спецификаций вместо будущего переноса из Drive указана рабочая копия в Git и ссылка на этот документ.
4. Указатель R11 в `speech-processing.md` приведён к перенесённой редакции `single-vm-deployment.md` **0.2**. В исследовании датасетов ссылка на текущую спецификацию не закрепляет устаревший номер 0.4.
5. В исследовании инструментов сохранено историческое основание 0.4 и добавлено пояснение о приоритете текущих спецификаций 0.5/0.2. Оно не добавляет альтернативы исследования в обязательную поставку.
6. Созданы `README.md`, `docs/development.md` и этот перечень источников. Порядок первого короткого прогона и ограничения эталона перенесены из обсуждения готовности к эксперименту.

Сценарии, контракт `schema_version: "2.0"`, выбранные библиотеки/модели и границы MVP при переносе не изменялись. Редакции исходных требований сохранены; изменения выше относятся к размещению, навигации и передаче контекста разработчику. Предложение оценивать основной результат по финальному JSON обозначено в `development.md` как предложение для внешнего оценщика, а не новое обязательное требование сервиса.

## Происхождение формата спецификаций

Формат основан на [AGENTS.md Neral Project OS](https://github.com/SchamanGrin/ai-personal-workspace/blob/main/AGENTS.md) и [Research skill](https://github.com/SchamanGrin/ai-personal-workspace/blob/main/.agents/skills/research/SKILL.md): цель и границы, наблюдаемое поведение, сценарии «Дано / Когда / Тогда», принятые решения и источники.

Прочитанные blob SHA: `AGENTS.md` — `b10cfc7ecc3f0b3fbac23724a43ff5c7f84e7813`, Research skill — `a35b2ca5749e6e2eed4378cb1e0dea7bb42b0e37`. Эти ссылки описывают происхождение оформления; файлы и инструкции инфраструктуры другого проекта не импортированы в этот репозиторий.

## Пределы переноса

Перенесены документы. Сборка приложения, получение моделей, загрузка полных аудиофайлов, аренда VM и выполнение тестового набора не производились. Примеры конфигураций и JSON сохраняют исходный статус примеров; измеренные показатели скорости и качества отсутствуют.
