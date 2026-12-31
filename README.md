# lin-shanygt-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m lin_shanygt_kit.cli --help
```

```python
from lin_shanygt_kit.core import LinShanygtTool

tool = LinShanygtTool()
print(tool)
```

## Layout

```
lin_shanygt_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 lin-shanygt
