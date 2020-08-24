* String mit mehreren komma-getrennten Werten trennen und Leerzeichen entfernen:

```Python
items = [i.strip() for i in line.split(",")]
```

* Liste mit Integern als Hex-Zahlen ausgeben:
```Python
def print_hex(liste):
    out = ""
    for item in liste:
        out += "{:02X} ".format(item)
    print(out)
```

* [Logging](https://docs.python.org/3/howto/logging-cookbook.html)

* [Switch-Case in Python](https://entwickler.de/online/python/switch-case-statement-python-tutorial-579894245.html)