# Python Что такое декоратор?
- которая принимает другую функцию, оборачивает её и возвращает новую функцию с расширенным поведением, не меняя исходный код.
- например роуты в flask
- можно для простого примера описать логгер, таймер, retry, кэш
```python
import functools, time

def timed(f):
    @functools.wraps(f)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        try:
            return f(*args, **kwargs)
        finally:
            print(f"{f.__name__} took {time.perf_counter() - start:.3f}s")
    return wrapper

@timed
def slow():
    time.sleep(0.5)

slow()
# slow took 0.500s
```
