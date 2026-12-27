# picky

[![shitty tests](https://github.com/awkward-foundation/picky/actions/workflows/test.yml/badge.svg)](https://github.com/awkward-foundation/picky/actions/workflows/test.yml)

your JSON said the age was an integer. it lied

Put `picky.awkward` next to your program. Requires awkward 0.4.0

```awkward
import picky;

let User = { name: picky.string(), age: picky.int() };
let user = picky.parse_json(User, "{\"name\":\"Peter Parker\",\"age\":23}");
print(user.name);  # Peter Parker
```

Try `"age":"23"` and get `age: expected int, got string`

More examples in [the tests](tests/test_picky.awkward)
