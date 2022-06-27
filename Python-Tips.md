# Tutorial

For a formal introduction to Python, check out [the tutorial](https://docs.python.org/3/tutorial/index.html) on the official Python documentation page.

# Examples

## Generators

Generators help conserve memory by only returning the next value when the caller is ready for it.

For example, `range()` is a generator.

```python
for i in range(10_000_000):
  print(i)
```

When you call `range(10_000_000)`, it returns one integer at a time, from 0 to 9,999,999. This is more memory-efficient than storing a list of ten million values and then looping over.

You can turn your own function into a generator by using the `yield` keyword. Every time `yield` is used, the function will wait for the caller to request the next value before generating more.

Here is a simple generator that counts up from 0 to `end`:

```python
def generate_integers(end):
  start = 0
  yield start
  while start < end:
    start += 1
    yield start
```

## Type Hints

Python does not enforce simple types on its own, but we can add "type hints" for documentation.

Tools like `mypy` can also check whether code makes sense based on the type hints.

```python
def add(a: int, b: int) -> int:
  return a + b
```

There is also a built-in module `typing` with more type hints.

```python
from typing import Dict, List

data: Dict[str, List[int]] = {
  "a": [1, 2, 3],
  "x"" [],
}
```