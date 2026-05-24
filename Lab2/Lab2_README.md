# Лабораторная работа №2 — Планировщики процессов CPU

## Описание

Реализация пяти алгоритмов планирования процессов CPU на языке C. Каждый планировщик реализован в отдельном файле и собирается в самостоятельный исполняемый файл.

## Файлы

| Файл | Описание |
|------|----------|
| `driver.c` | Драйвер: читает задачи из файла, вызывает `add()` и `schedule()` |
| `CPU.c` | Виртуальный CPU; функция `run(Task*, int)` симулирует выполнение задачи |
| `list.c` / `list.h` | Утилиты для работы со связным списком (`insert`, `insert_tail`, `insert_priority`) |
| `task.h` | Структура задачи (`name`, `priority`, `burst`, `remaining_burst`) |
| `schedulers.h` | Общие прототипы: `add()`, `schedule()` |
| `schedule_fcfs.c` | First-Come, First-Served |
| `schedule_sjf.c` | Shortest Job First |
| `schedule_rr.c` | Round Robin (квант = 10) |
| `schedule_priority.c` | Приоритетное планирование |
| `schedule_priority_rr.c` | Приоритетное планирование + Round Robin |
| `schedule.txt` | Пример входного файла с задачами |
| `Makefile` | Правила сборки |

## Формат входного файла

Каждая строка описывает одну задачу:

```
[имя], [приоритет], [burst-время]
```

Пример (`schedule.txt`):

```
T1, 4, 20
T2, 3, 25
T3, 3, 25
T4, 5, 15
T5, 5, 20
T6, 1, 10
T7, 3, 30
T8, 10, 25
```

Приоритет: от `1` (низший) до `10` (высший).

## Сборка и запуск

### Общий формат

```bash
make <алгоритм>
./<алгоритм> <входной_файл>
```

### FCFS — First-Come, First-Served

Задачи выполняются в порядке поступления.

```bash
make fcfs
./fcfs schedule.txt
```

### SJF — Shortest Job First

Всегда выбирается задача с наименьшим burst-временем.

```bash
make sjf
./sjf schedule.txt
```

### RR — Round Robin

Задачи выполняются поочерёдно, каждая не дольше кванта времени (QUANTUM = 10). Если задача не завершилась — возвращается в конец очереди.

```bash
make rr
./rr schedule.txt
```

### Priority — Приоритетное планирование

Всегда выбирается задача с наивысшим числовым приоритетом.

```bash
make priority
./priority schedule.txt
```

### Priority + RR — Приоритетное планирование с Round Robin

Задачи с одинаковым приоритетом обслуживаются по Round Robin; между приоритетами — строго по убыванию приоритета.

```bash
make priority_rr
./priority_rr schedule.txt
```

### Сборка всех планировщиков сразу

```bash
make fcfs && make sjf && make rr && make priority && make priority_rr
```

### Очистка артефактов сборки

```bash
make clean
```

## Пример вывода

```
Running task = [T8] [10] [25] for 25 units.
Running task = [T4] [5] [15] for 15 units.
Running task = [T5] [5] [20] for 20 units.
...
```

Каждая строка содержит: имя задачи, приоритет, burst-время и фактически выделенное время CPU.

## Использование своего файла задач

Создайте текстовый файл в формате `имя, приоритет, burst` (по одной задаче на строку) и передайте его как аргумент:

```bash
./fcfs my_tasks.txt
./rr my_tasks.txt
```
