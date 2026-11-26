# Итоговая проверочная работа по аттестации

Москалева Александра, группа 3-ИСП9-54

Задание: [control_attestation.md](https://github.com/softboxdev/programming_course/blob/main/control_works/control_attestation.md)

Тема: разработка веб-приложений на Python: списки, SQLite, Flask. Работа состоит из двух частей, в каждой части A, B, C, D.

## Часть I

- [answers.md](part1/answers.md) - части A, B, C (задания 1-33)
- [lists.py](part1/lists.py) - задания 34, 35, 36, 39
- [students_db.py](part1/students_db.py) - задание 37
- [app.py](part1/app.py), [templates/students.html](part1/templates/students.html) - задание 38

## Часть II

- [answers.md](part2/answers.md) - части A, B, C (задания 1-33)
- [collections_tasks.py](part2/collections_tasks.py) - задания 34, 35, 36, 39
- [books_db.py](part2/books_db.py) - задание 37
- [app.py](part2/app.py), [templates/books.html](part2/templates/books.html) - задание 38

## Проверка

Функции из заданий 34-36 и 39 проверяются примерами из условия (doctest):

```bash
python3 -m doctest -v part1/lists.py
python3 -m doctest -v part2/collections_tasks.py
```

Функции работы с базой и маршруты Flask запускаются из своей папки:

```bash
cd part1
python3 students_db.py
python3 app.py
```

Страница открывается по адресу http://127.0.0.1:5000/students. Для части II то же самое в папке `part2`, страница http://127.0.0.1:5000/books, фильтр по автору: `/books?author=Толстой`.
