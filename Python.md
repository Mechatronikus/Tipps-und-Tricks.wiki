String mit mehreren komma-getrennten Werten trennen und Leerzeichen entfernen:

```Python
items = [i.strip() for i in line.split(",")]
```

Liste mit Integern als Hex-Zahlen ausgeben:
```Python
def print_hex(liste):
    out = ""
    for index, item in enumerate(liste):
        out += "{:02X} ".format(item)
    print(out)
```