# DevOps Static Deploy CI

Учебный проект с проверкой Python и сборкой документации MkDocs.

```sh
python -m pip install -r requirements.txt -r requirements-dev.txt
pylint --enable=W0612 --fail-on=W0612 src/calculator.py
mkdocs build --strict
```
