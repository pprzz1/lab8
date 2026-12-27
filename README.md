# Лабораторная работа № 8 — CI/CD

Расчёт итоговой стоимости заказа. При сумме от 5000 рублей применяется скидка 5%, результат округляется вниз до целого рубля. Нулевая и отрицательная суммы недопустимы.

## Проверки

```bash
python -m pip install -r requirements.txt
ruff check .
pytest
pip-audit -r requirements.txt
```

Конвейер GitHub Actions находится в `.github/workflows/ci.yml`. Запускается при push в main и pull request в main. Задания: lint, tests, audit.
