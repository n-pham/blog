+++
title = 'Code Security Python Package'
date = 2026-01-23T17:52:39+07:00
draft = false
tags = ['python', 'security', ]
+++
# Code Security for Python Package

```
# audit
uv add --dev pip-audit
pip-audit

# available versions
pip index versions urllib3

# installed version
uv pip freeze | grep urllib3
poetry show urllib3

# why package is installed
uv tree --invert --package urllib3
poetry show --tree --why urllib3

# installs and adds to pyproject.toml
uv add urllib3~=1.2.3
poetry add urllib3~=1.2.3

# pyproject.toml: exclude packages newer than 7 days (avoid supply chain attacks)
[tool.uv]
exclude-newer = "7 days"

# pull security fix version ignoring age
uv add urllib3~=1.2.9 --no-exclude-newer

# to skip versions with known errors
uv add "urllib3>=1.2.3,<1.3.0,!=1.2.4"
poetry add "urllib3>=1.2.3,<1.3.0,!=1.2.4"

# requirements.txt if needed
uv export --no-hashes > requirements.txt
poetry export --without-hashes --format=requirements.txt > requirements.txt

# after git pull
uv sync
poetry install --sync
```
