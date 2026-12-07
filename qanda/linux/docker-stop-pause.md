# Docker контейнеры. В чем разница между docker stop и docker pause?
- stop корректно завершает процесс, ждёт grace period, при start - всё начнётся заново. SIGTERM(15) и SIGKILL(9)
- pause приостановит выполнение (аналог sleep) `cgroup freezer` полезно скорее для отладки
