# NYC Taxi: модульный пайплайн данных + DVC

Предобработка из ноутбуков (ЛР №1–2) вынесена в воспроизводимые скрипты; тяжёлые данные версионируются DVC и не хранятся в Git.

```
params.yaml            # все параметры (единый источник истины)
dvc.yaml               # граф стадий: download -> clean -> features -> validate
src/                   # production-код (чистые функции + тонкие main())
tests/                 # юнит-тесты на синтетических данных
data/ metrics/         # артефакты: данные под DVC, метрики в Git
```

## Быстрый старт
```bash
pip install -r requirements.txt
python -m pytest -q          # юнит-тесты
dvc repro                    # весь пайплайн (кэширует неизменившиеся стадии)
dvc dag                      # граф зависимостей
dvc metrics show             # метрики стадий
dvc push / dvc pull          # обмен данными через remote
```

## Правила работы
* Код, `params.yaml`, `dvc.yaml`, `dvc.lock`, `*.dvc`, `metrics/` — в Git.
* Данные (`data/**`) — только в DVC-кэше и remote.
* Чтобы получить версию данных: `git checkout <тег> && dvc checkout`.
