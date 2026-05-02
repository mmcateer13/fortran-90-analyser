# Quick Wins - FORTRAN 90 Analyser

**Purpose:** Low-risk, high-visibility improvements to ease back into the project  
**Last Updated:** May 2, 2026

These tasks are ordered from easiest to slightly more involved, perfect for getting reacquainted with the codebase after a break.

---

## 🟢 **Super Quick (30 mins - 2 hours)**

### 1. Add `uv` as primary dependency manager

You already have `uv` mentioned in README but not fully integrated.

**Tasks:**
```bash
# Add pyproject.toml [tool.uv] section
# Replace pip commands in README with uv equivalents
# Add uv.lock file to .gitignore if using uv pip compile
```

**Why:** Faster installs, better for contributors  
**Effort:** 30 minutes

---

### 2. Add project badges to README

Add badges at the top of README.md:

```markdown
[![CI](https://github.com/.../workflows/ci/badge.svg)](...)
[![Python 3.13](https://img.shields.io/badge/python-3.13-blue.svg)](...)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](...)
[![Code style: ruff](https://img.shields.io/badge/code%20style-ruff-000000.svg)](...)
```

**Why:** Makes project look more professional  
**Effort:** 15 minutes

---

### 3. Add SECURITY.md

Create `SECURITY.md` in project root:

```markdown
# Security Policy

## Reporting a Vulnerability

Email: your-email@example.com

Please do not open public issues for security vulnerabilities.

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 0.1.x   | :white_check_mark: |

## Security Update Process

Security updates will be released as patch versions and announced via GitHub releases.
```

**Why:** Required for open source, takes 5 minutes  
**Effort:** 5 minutes

---

### 4. Add CHANGELOG.md

Create `CHANGELOG.md` in project root:

```markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Initial public release preparation

## [0.1.0] - 2024-03-28

### Added
- Basic FORTRAN 90 parsing
- CLI interface with Click
- JSON/YAML output serializers
- Code block detection (modules, functions, subroutines, etc.)
- Variable declaration parsing
- Comment detection
- Integration tests with real FORTRAN codebases
```

**Why:** Good practice, easy to start, helps track changes  
**Effort:** 30 minutes

---

## 🟡 **Quick (2-4 hours)**

### 5. Update dependencies

Check for outdated packages and update:

```bash
# Check for outdated packages
uv pip list --outdated

# Update in requirements.in
click>=8.1.0  # Check latest version
pyyaml>=6.0.0
# etc.

# Recompile
uv pip compile requirements.in -o requirements.txt
uv pip compile requirements-dev.in -o requirements-dev.txt

# Test that everything still works
pytest src/python/tests/
```

**Why:** Security, bug fixes, good hygiene  
**Effort:** 1-2 hours (including testing)

---

### 6. Add `ruff format` (replace Black if you're using it)

You already have ruff for linting. Add formatting:

```toml
# pyproject.toml
[tool.ruff.format]
quote-style = "double"
indent-style = "space"
line-ending = "auto"
```

```bash
# Format all code
ruff format src/python/

# Add to pre-commit config
# .pre-commit-config.yaml
- repo: https://github.com/astral-sh/ruff-pre-commit
  rev: v0.8.1
  hooks:
    - id: ruff-format
```

**Why:** One tool instead of two (ruff does lint + format)  
**Effort:** 1 hour

---

### 7. Add `.editorconfig`

Create `.editorconfig` in project root:

```ini
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true

[*.py]
indent_style = space
indent_size = 4
max_line_length = 120

[*.{yml,yaml}]
indent_style = space
indent_size = 2

[*.{md,markdown}]
trim_trailing_whitespace = false

[Makefile]
indent_style = tab
```

**Why:** Consistent formatting across editors  
**Effort:** 15 minutes

---

### 8. Add `Makefile` for common tasks

Create `Makefile` in project root:

```makefile
.PHONY: help install test lint format clean run

help:
	@echo "Available commands:"
	@echo "  make install    - Install dependencies"
	@echo "  make test       - Run tests"
	@echo "  make lint       - Run linters"
	@echo "  make format     - Format code"
	@echo "  make clean      - Clean cache files"
	@echo "  make run        - Run CLI with example"

install:
	uv pip sync requirements.txt requirements-dev.txt

test:
	pytest src/python/tests/ -v

lint:
	ruff check src/python/
	mypy src/python/

format:
	ruff format src/python/

clean:
	find . -type d -name __pycache__ -exec rm -rf {} + 2>/dev/null || true
	find . -type f -name "*.pyc" -delete
	rm -rf .pytest_cache .mypy_cache .ruff_cache .coverage

run:
	@echo "Example: Parse a FORTRAN file"
	python3 src/python/fortran_cli.py --help
```

**Why:** Easier for contributors, documents common commands  
**Effort:** 30 minutes

---

## 🟠 **Medium (4-8 hours)**

### 9. Add `--version` flag to CLI

```python
# fortran_cli.py
import importlib.metadata

@click.group()
@click.version_option(
    version=importlib.metadata.version("fortran-90-analyser"),
    prog_name="fortran-90-analyser"
)
def cli(...):
    ...
```

You'll also need to add version to `pyproject.toml`:

```toml
[project]
name = "fortran-90-analyser"
version = "0.1.0"
```

**Why:** Professional touch, useful for bug reports  
**Effort:** 1 hour

---

### 10. Add progress bars with `rich`

```bash
# Add to requirements.in
rich>=13.0.0

# Recompile
uv pip compile requirements.in -o requirements.txt
```

```python
# In file_parser.py
from rich.progress import track

def build_directory_tree(self, dir_path, fortran_only=True):
    # ... existing code to collect files ...
    
    for file_path in track(all_files, description="Parsing files..."):
        self.parse_file(file_path)
```

**Why:** Better UX, easy to add, looks professional  
**Effort:** 2-3 hours

---

### 11. Extract duplicate `_split_outside_quotes()` to utils

Currently duplicated in both `CodeBlock` and `FortranFile`.

**Step 1:** Create utility function

```python
# utils/string_utils.py

from typing import List

def split_outside_quotes(string_to_split: str, delimiter: str) -> List[str]:
    """Splits a string, ignoring delimiters inside quotes.
    
    Args:
        string_to_split: The string to split.
        delimiter: The delimiter to split on.
    
    Returns:
        A list of string parts split by the delimiter, with
        delimiters inside quotes ignored.
    
    Examples:
        >>> split_outside_quotes('a,b,"c,d",e', ',')
        ['a', 'b', '"c,d"', 'e']
    """
    split_parts = []
    active_quote_char = None
    quote_chars = ("'", '"')
    start_of_slice = 0

    for i in range(len(string_to_split)):
        current_str = string_to_split[start_of_slice:i]
        reverse = current_str[::-1]

        if delimiter == reverse[: len(delimiter)] and active_quote_char is None:
            split_parts.append(string_to_split[start_of_slice : (i - len(delimiter))])
            start_of_slice = i

        if string_to_split[i] in quote_chars and active_quote_char is None:
            active_quote_char = string_to_split[i]
        elif active_quote_char is not None:
            if string_to_split[i] == active_quote_char:
                active_quote_char = None

    if string_to_split[start_of_slice:][-1] in quote_chars or start_of_slice == 0:
        split_parts.append(string_to_split[start_of_slice:])
    else:
        split_parts.extend(string_to_split[start_of_slice:].split(delimiter))

    return split_parts
```

**Step 2:** Replace in `CodeBlock` and `FortranFile`

```python
# In code_data_models/code_block.py
from utils.string_utils import split_outside_quotes

class CodeBlock(ABC):
    # Remove _split_outside_quotes method
    # Replace self._split_outside_quotes(...) with split_outside_quotes(...)
```

```python
# In file_data_models/fortran_file.py
from utils.string_utils import split_outside_quotes

class FortranFile(DigitalFile):
    # Remove _split_outside_quotes method
    # Replace self._split_outside_quotes(...) with split_outside_quotes(...)
```

**Step 3:** Add tests

```python
# tests/unit/utils/test_string_utils.py

from utils.string_utils import split_outside_quotes

class TestSplitOutsideQuotes:
    def test_simple_split(self):
        result = split_outside_quotes("a,b,c", ",")
        assert result == ["a", "b", "c"]
    
    def test_split_with_quotes(self):
        result = split_outside_quotes('a,b,"c,d",e', ",")
        assert result == ["a", "b", '"c,d"', "e"]
    
    def test_split_with_single_quotes(self):
        result = split_outside_quotes("a,b,'c,d',e", ",")
        assert result == ["a", "b", "'c,d'", "e"]
```

**Why:** DRY principle, easy refactor, good practice  
**Effort:** 2-3 hours

---

### 12. Add `--verbose` flag for debugging

```python
# fortran_cli.py
import logging

@click.group()
@click.option('--verbose', '-v', is_flag=True, help='Enable verbose output')
@click.pass_context
def cli(ctx, verbose, code_path, ...):
    if verbose:
        logging.basicConfig(
            level=logging.DEBUG,
            format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
        )
    else:
        logging.basicConfig(level=logging.WARNING)
    
    # Rest of existing code...
```

**Why:** Helpful for debugging, easy to add  
**Effort:** 1 hour

---

## 🔵 **Slightly Bigger (1-2 days)**

### 13. Add example FORTRAN files to repo

Create `examples/` directory with sample files:

```
examples/
├── README.md
├── hello_world.f90
├── module_example.f90
├── function_example.f90
└── complex_example.f90
```

**examples/README.md:**
```markdown
# Example FORTRAN 90 Files

This directory contains example FORTRAN 90 files for testing and demonstration.

## Running Examples

```bash
# Parse a single file
python3 src/python/fortran_cli.py --code-path examples/hello_world.f90 get-raw-contents

# Get summary
python3 src/python/fortran_cli.py --code-path examples/module_example.f90 get-summary

# List all variables
python3 src/python/fortran_cli.py --code-path examples/ list-all-variables
```

## Files

- `hello_world.f90` - Simple hello world program
- `module_example.f90` - Module with functions and subroutines
- `function_example.f90` - Various function declarations
- `complex_example.f90` - Complex nested structures
```

**Why:** Makes README examples runnable, helps contributors test  
**Effort:** 4-6 hours

---

### 14. Add `--dry-run` mode

```python
# fortran_cli.py

@click.group()
@click.option('--dry-run', is_flag=True, help='Show what would be parsed without parsing')
@click.pass_context
def cli(ctx, dry_run, code_path, ...):
    ctx.ensure_object(dict)
    
    parser = FileParser()
    
    if os.path.isdir(code_path):
        # Collect files but don't parse if dry-run
        if dry_run:
            all_files = []
            for root, dirs, files in os.walk(code_path):
                for file in files:
                    if file.endswith('.f90'):
                        all_files.append(os.path.join(root, file))
            
            click.echo(f"\nDry run mode - would parse {len(all_files)} files:")
            for f in all_files:
                click.echo(f"  - {f}")
            ctx.exit(0)
        
        codebase = parser.build_directory_tree(code_path, fortran_only)
        collected_files = codebase.get_all_files()
    else:
        if dry_run:
            click.echo(f"\nDry run mode - would parse 1 file:")
            click.echo(f"  - {code_path}")
            ctx.exit(0)
        
        collected_files = [parser.parse_file(code_path)]
    
    # Rest of existing code...
```

**Why:** Useful for large codebases, easy to implement  
**Effort:** 2-3 hours

---

### 15. Add basic performance logging

```python
# fortran_cli.py
import time

@click.group()
@click.pass_context
def cli(ctx, code_path, ...):
    start_time = time.time()
    
    # ... existing parsing code ...
    
    elapsed = time.time() - start_time
    file_count = len(collected_files)
    
    click.echo()
    click.echo("Codebase parsed. \n")
    click.echo(f"# of files: {file_count}")
    click.echo(f"# of FORTRAN files: {fortran_file_count}")
    click.echo(f"# of FORTRAN files that failed parsing: {failed_parse_count}")
    click.echo(f"\nParsing completed in {elapsed:.2f}s")
    if file_count > 0:
        click.echo(f"Average: {elapsed/file_count:.3f}s per file")
    click.echo()
```

**Why:** Helps identify slow codebases, easy to add  
**Effort:** 1 hour

---

## 🎯 **Recommended Starting Point**

If you're just getting back into the project, start with these three:

### 1. **Add `uv` integration + update dependencies** (2 hours)
- Immediate benefit
- Good hygiene
- Gets you familiar with current state

### 2. **Add Makefile + badges** (1 hour)
- Makes project look professional
- Easier for you to work with
- Low risk

### 3. **Extract `_split_outside_quotes()` to utils** (2-3 hours)
- Easy refactor
- Gets you back into the codebase
- Sets good pattern for future refactoring
- Demonstrates clean code principles

**Total time:** ~5 hours for a solid foundation of improvements

---

## Checklist

Track your progress:

- [ ] Add `uv` as primary dependency manager
- [ ] Add project badges to README
- [ ] Add SECURITY.md
- [ ] Add CHANGELOG.md
- [ ] Update dependencies
- [ ] Add `ruff format`
- [ ] Add `.editorconfig`
- [ ] Add `Makefile`
- [ ] Add `--version` flag
- [ ] Add progress bars with `rich`
- [ ] Extract `_split_outside_quotes()` to utils
- [ ] Add `--verbose` flag
- [ ] Add example FORTRAN files
- [ ] Add `--dry-run` mode
- [ ] Add performance logging

---

**Next Steps:** After completing these quick wins, refer to the main architectural report for larger refactoring efforts.
