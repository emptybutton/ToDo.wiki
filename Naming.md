Application verticals are identified by the same name, or a logically converted name for a specific element type in corresponding layers (`core`, `adapters`, `presentation`):
```py
authorization = val(...)  # rules

def authorize(...): ...  # cases

authorization = val(...)  # services

def authorized(...): ...  # controllers

authorization = val(...)  # ui
```

For functions that create or receive a value, the name of that value should be an unfinished sentence in the name of the function so that it is still not confused with ordinary values:
```py
# Bad
create_user(email)
get_user(email)
user(email)


# Good
user_of(email)
```

If a function is a logical transition of a value from one type to another (can be represented as a procedure), then such a function must be named with an adjective (adjectival names for values are invalid):
```py
# Bad
user = authorize(user)
user = authorize(not_authorized)


# Good
user = authorized(user)


# Procedural form
assert authorize(user) is None
```

Values that are created using `class` syntax must be named as values, i.e. a noun in `snake_case`. Exception if this is a module and its name, together with the names of its functions/procedures, form the name of the functions/procedures:
```py
# Bad
@val
class Authorize:
    ...

@obj
class IsRegistred:
    ...


# Good
@val
class authorization:
    ...

@namespace
class registration_marks:
    ...

@obj
class send:
    via_email = ...  # send.via_email
    to_phone = ...  # send.to_phone
```
