# Лабораторная работа №4 — Пул потоков (POSIX Threads)

## Описание

Реализация пула потоков на базе POSIX Threads. Пул создаёт фиксированное количество рабочих потоков, которые ожидают задачи из общей очереди. Клиентская программа отправляет задачи через API пула, не зная о деталях многопоточного выполнения.

## Файлы

| Файл | Описание |
|------|----------|
| `threadpool.h` | Заголовочный файл: прототипы `pool_init`, `pool_submit`, `pool_shutdown`, `worker`, `execute` |
| `threadpool.c` | Реализация пула потоков |
| `client.c` | Клиентская программа — пример использования пула |
| `source.c` | Расширенная реализация с очередью задач, мьютексом и семафором |
| `Makefile` | Правила сборки |

## API пула потоков

```c
// Инициализировать пул (создать рабочие потоки)
void pool_init(void);

// Отправить задачу в пул
// somefunction — указатель на функцию-задачу
// p — аргумент, передаваемый в функцию
int pool_submit(void (*somefunction)(void *p), void *p);

// Дождаться завершения всех задач и освободить ресурсы
void pool_shutdown(void);
```

## Сборка

```bash
make
```

Команда собирает `client.o` и `threadpool.o` и линкует их в исполняемый файл `example`.

## Запуск

```bash
./example
```

### Ожидаемый вывод

```
I add two values 5 and 10 result = 15
```

## Очистка артефактов сборки

```bash
make clean
```

## Пример клиентского кода

```c
#include "threadpool.h"

struct data { int a; int b; };

void add(void *param) {
    struct data *temp = (struct data *)param;
    printf("I add two values %d and %d result = %d\n",
           temp->a, temp->b, temp->a + temp->b);
}

int main(void) {
    struct data work = { .a = 5, .b = 10 };

    pool_init();
    pool_submit(&add, &work);
    pool_shutdown();

    return 0;
}
```

## Архитектура

```
Клиент
  │  pool_submit(fn, data)
  ▼
Очередь задач (QUEUE_SIZE)
  │  sem_post (сигнал рабочим)
  ▼
Рабочие потоки (NUMBER_OF_THREADS)
  │  sem_wait → dequeue → execute
  ▼
Выполнение задачи fn(data)
```

Синхронизация реализована через **мьютекс** (защита очереди) и **семафор** (пробуждение потоков при появлении задачи).
