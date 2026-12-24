
<script>
  window.MathJax = {
    tex: {
      inlineMath: [['$', '$'], ['\\(', '\\)']]
    }
  };
</script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js"></script>

---

[Vissza](./main.md)

---

# busybox

```bash
docker run busybox
```

## busybox fájlrendszerének megtekintése:

```bash
docker run busybox ls
```

eredmény:

```bash
bin
dev
etc
home
lib
lib64
proc
root
sys
tmp
usr
var
```

### parancs adása a container indításnál

string kiíratás busybox-al:

```bash
docker run busybox echo hello $USER
```

eredmény:

```bash
hello grunghar
```

a parancs nem írható felül a container újra használásánál:

- alap parancs:
   - docker create busybox echo teszt
- container indítás:
   - docker start -a ID
- container újrahasználás:
   - docker start -a ID echo barmi mas
- eredmény:
   - you cannot start and attach multiple containers at once

---

[Vissza](./main.md)

---
