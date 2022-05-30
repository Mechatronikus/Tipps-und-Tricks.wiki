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

* [Complex text formatting in Matplotlib using LaTeX](http://www.futurile.net/2016/03/13/complex-text-formatting-in-matplotlib-using-latex/)

* [Matplotlib: Anatomy of a figure](https://matplotlib.org/stable/gallery/showcase/anatomy.html)

* [ImportError: DLL load failed: The specified procedure could not be found.](https://github.com/spyder-ide/spyder/issues/10241)

* [Python to EXE](https://datatofish.com/executable-pyinstaller/)

* [Remove printed characters](https://stackoverflow.com/a/5291396)
```Python
import time

for i in range(0, 101):
    print("\r", "{:3d}%".format(i), end="")
    time.sleep(0.1)
```

* [Install packages in a certain venv](https://stackoverflow.com/a/43729857)
* [Install packages from Jupyter notebook](http://jakevdp.github.io/blog/2017/12/05/installing-python-packages-from-jupyter/index.html)
* Get the revision of a git repo and check if it is dirty:
```Python
from git import Repo  # Install with: pip install GitPython
import os

repo = Repo(os.getcwd())
print(repo.head.commit.hexsha)
print(repo.is_dirty())
```