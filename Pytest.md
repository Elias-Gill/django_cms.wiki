# Pytest

Para el testing utilizaremos *pytest*:

[Documentacion](https://docs.pytest.org/en/stable/contents.html)

```
[pytest]
DJANGO_SETTING_MODULE= nombreproyecto.settings
python_files = test.py test_*.py *_tests.py
```

Contamos con una github action la cual se encarga de correr nuestros tests de manera automatica
al momento de realizar un Pull request. Por tanto es necesario que todos los tests esten
pasando al momento de hacer un PR.
