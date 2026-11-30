# Жизненный цикл linux процесса
1. Создание: fork() / clone() → копия через COW, новый PID.
2. Замена образа: exec() → новая программа, PID сохраняется.
3. Выполнение: R (running/runnable).
4. Ожидание: S (interruptible), D (uninterruptible I/O).
5. Остановка: T (SIGSTOP / Ctrl+Z), SIGCONT возобновляет.
6. Завершение: exit() → Z (zombie), SIGCHLD родителю.
7. Пожинание: wait()/waitpid() → X (dead), запись удалена.
- Состояния:
  - R — running / runnable
  - S — sleeping (interruptible)
  - D — uninterruptible sleep (I/O), kill -9 не работает
  - T — stopped (SIGSTOP, Ctrl+Z)
  - Z — zombie (завершён, не пожали)
  - X — dead (почти не видно)
- Сигналы
 - SIGTERM (15) — graceful, перехватывается
 - SIGKILL (9) — жёстко, НЕ перехватывается
 - SIGINT (2) — Ctrl+C
 - SIGSTOP — остановка, НЕ перехватывается
 - SIGCONT — продолжить
 - SIGCHLD — ребёнок завершился
 - SIGHUP (1) — reload / терминал закрыт
