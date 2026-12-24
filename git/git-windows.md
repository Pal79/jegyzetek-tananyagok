
<script>
  window.MathJax = {
    tex: {
      inlineMath: [['$', '$'], ['\\(', '\\)']]
    }
  };
</script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js"></script>

---

[Vissza](./telepites.md)

---

# Bevezetés
A Git egy verziókövető rendszer, amelyhez elérhető Linuxos és Windowos kliens egyaránt. Használható parancssoros és grafikus kliens egyaránt.

## Telepítés

![git-windows-001.png](../../.pictures/git-windows-001.png)

![git-windows-002.png](../../.pictures/git-windows-002.png)

![git-windows-003.png](../../.pictures/git-windows-003.png)

## Windowsos git shell

![git-windows-004.png](../../.pictures/git-windows-004.png)

A git parancsnak további alparancsai vannak. Ezekről tájékoztat minket a git help. Írjuk be ezt a Git shellbe.

A git shellben több unixos parancsot is megkapunk:

- awk
- cat
- cp
- curl
- cut
- date
- diff
- du
- echo
- env
- expr
- false
- find
- git
- gitk
- gpg
- grep
- gunzip
- iconv
- id
- kill
- less
- ls
- md5sum
- mkdir
- mv
- openssl
- patch
- perl
- ps
- pwd
- rm
- rmdir
- rxvt
- scp
- sed
- sh
- sleep
- sort
- split
- ssh
- ssh-add
- ssh-agent
- ssh-keygen
- ssh-keyscan
- start
- tail
- tar
- tclsh
- tee
- touch
- tr
- true
- uname
- uniq
- unzip
- vi
- vim
- wc
- which
- wish
- xargs

## Használat
A git parancssor fájlkezelésre is alkalmas. Lépjünk be a git shellben abba könyvtárba, ahol szeretnénk dolgozni.
```bash
cd projektek
```
Hozzuk létre a projekt könyvtárát, majd lépjünk be:
```bash
mkdir projekt1
cd projekt1
```
A projekt1 könyvtárat készítsük elő a git használatára.
```bash
git init
```
Ennek hatására létrejön egy .git nevű könyvtár.  
Készítsük el az első állományunkat:
```bash
touch.txt
```
Kérdezzük le a git státuszát:
```bash
git status
```
A git figyelmeztet, hogy van egy nem követett állomány:
```bash
On branch master

Initial commit

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	egy.txt

nothing added to commit but untracked files present (use "git add" to track)
```
Tegyük figyelt állapotba az ad alparanccsal:
```bash
git add egy.txt
```
Kérdezzük le újból a státuszt:
```bash
git status
```
Az eredmény:
```bash
On branch master

Initial commit

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)

	new file:   egy.txt
```

---

[Vissza](./telepites.md)

---
