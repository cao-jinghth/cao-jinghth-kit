# cao-jinghth-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m cao_jinghth_kit.cli --help
```

```python
from cao_jinghth_kit.core import CaoJinghthTool

tool = CaoJinghthTool()
print(tool)
```

## Layout

```
cao_jinghth_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 cao-jinghth
