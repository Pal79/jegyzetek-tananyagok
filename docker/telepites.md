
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

# Telepítés

## Telepítés ubuntu-ra

### régi verzió törlése.
```bash
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do sudo apt-get remove $pkg; done
```

### Docker repository beállítás:
Hivatalos Docker GPG kulcs:
```bash
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

### Repository hozzáadása az apt forrásokhoz:
```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```

### legfrissebb verzió telepítése:
```bash
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### verzió ellenőrzése:
```bash
docker version
```

vagy

```bash
docker --version
```

vagy

```bash
docker -v
```

## első image futtatása:
```bash
sudo docker hello-world
```

## sudo használatának kikapcsolása:
csoport létrehozása:
```bash
sudo groupadd docker
```
felhasználó hozzáadása a csoporthoz:
```bash
sudo gpasswd -a $USER docker
```
majd teszt:
```bash
docker run hello-world
```
lehetséges, hogy újra kell indítani a rendszert:
```bash
sudo shutdown -r now
```

---

[Vissza](./main.md)

---
