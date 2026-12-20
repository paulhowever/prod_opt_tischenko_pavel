# Бинарный классификатор на Rust

Как ведут себя L-BFGS и наискорейший спуск с поиском шага по Армихо на одной и той же нейросети? В проекте реализованы оба оптимизатора, аналитическое обратное распространение ошибки и CLI для сравнения на двух наборах данных.

[Модель и команды](lab3/lab3/src/) · [Тесты](lab3/lab3/tests/) · [Оптимизаторы](lab2/lab2/)

## Быстрый старт

Из корня репозитория перейти в каталог третьей работы. В корне нет `Cargo.toml`.

```bash
cd lab3/lab3
cargo test --release
cargo run --release -- bench --csv1 dataset1.csv --csv2 dataset2.csv --out-dir bench_out
```

Тесты проверяют аналитические градиенты конечными разностями. Команда `bench` сопоставляет оптимизаторы на D1 и D2. Закрытый набор D3 используется отдельно на защите.

## Контроль со случайными метками

Команда `sanity` сравнивает F1 модели с исходными метками и с перемешанными метками обучения.

```bash
cargo run --release -- sanity --csv dataset1.csv --seed 42
cargo run --release -- sanity --csv dataset2.csv --seed 42
```

## Обучение и сохранение весов

```bash
cargo run --release -- train --csv dataset1.csv --method lbfgs --weights model.json --confusion
cargo run --release -- train --csv dataset2.csv --method lbfgs --weights model_d2.json --confusion
```

MLP состоит из полносвязного слоя с ReLU, опциональных остаточных блоков и линейного выхода. Используются BCE по логитам через softplus, L2 для весов и балансировка классов через `pos_weight`. По умолчанию разбиение train/test равно 80/20. Для подбора порога на отдельной валидации флаг `--three-way-split` задаёт 64/16/20.

Также доступны `--no-balance`, `--hidden N`, `--residual N`, `--l2 X`, `--seed N`, `--out-json report.json` и `--curve curve.csv`. Вызов без аргументов выводит справку.

## Структура курса

| Каталог | Содержание |
|---|---|
| [lab1](lab1/) | Градиентный спуск, методы Ньютона и Нелдера — Мида, трейт `Objective` |
| [lab2](lab2/lab2/) | BFGS, L-BFGS, нелинейный метод сопряжённых градиентов и поиск шага |
| [lab3](lab3/lab3/) | MLP, сравнение оптимизаторов, обучение, оценка и проверки |

Rust 2021 · `csv` · `rand` · `serde` · `serde_json` · `nalgebra`
