# Операционные системы — Лабораторные работы

Репозиторий содержит четыре лабораторные работы по курсу «Операционные системы», написанные на языке C. Каждая работа охватывает отдельную тему и реализована в собственной директории.

## Структура проекта

```
OperationSystems/
├── Lab1/   — Собственная командная оболочка UNIX (shell)
├── Lab2/   — Алгоритмы планирования процессов CPU
├── lab3/   — Виртуальная память и трансляция адресов
└── lab4/   — Пул потоков на POSIX Threads
```

## Краткое описание лабораторных

| # | Тема | Язык | Сборка |
|---|------|------|--------|
| 1 | Командная оболочка UNIX | C | `gcc myshell.c utility.c -o myshell` |
| 2 | Планировщики CPU (FCFS, SJF, RR, Priority, Priority+RR) | C | `make <target>` |
| 3 | Виртуальная память / трансляция логических адресов | C | `gcc prob3.c -o prob3` |
| 4 | Пул потоков POSIX | C | `make` |

## Требования

- GCC (GNU Compiler Collection)
- GNU Make
- POSIX-совместимая ОС (Linux / macOS)
- Для Lab4 — библиотека POSIX Threads (`libpthread`)

## Быстрый старт

```bash
# Lab1 — shell
cd Lab1 && gcc myshell.c utility.c -o myshell && ./myshell

# Lab2 — все планировщики
cd Lab2 && make fcfs && ./fcfs schedule.txt

# Lab3 — виртуальная память
cd lab3 && gcc prob3.c -o prob3 && ./prob3 addresses.txt

# Lab4 — пул потоков
cd lab4 && make && ./example
```

Подробная инструкция по каждой лабораторной — в соответствующем `README.md` внутри директории.
