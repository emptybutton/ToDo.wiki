Use `type` and `struct` from the [act](https://github.com/TheArtur128/Act) library instead of `dataclass` if possible:
```py
# Bad
@dataclass
class Box:
    width: int
    height: int


# Good
Box = type(width=int, height=int)
```
