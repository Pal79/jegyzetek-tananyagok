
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

# Saját project felépítése

> egy egyszerű nodejs webszerver felépítése

- index.js

```
const express = require('express');

const app = express();

app.get('/', (req, res) => {
  res.send('Szevasz Gyula!');
});

app.listen(8888, () => {
 console.log('A szerver elindult a 8888 porton.');
});
```

- package.json

```
{
 "depencies" : {
   "express" : "*"
 },
 "scripts":{
  "start": "node index.js"
 }
}
```

- Dockerfile

```
# legalapabb node kiválasztása
FROM node:alpine

# munkakönyvtár kijelölése
WORKDIR /home/webserver

# másolás a gépről, ahová szeretném (jelen esetben a WORKDIR-re mutat)
COPY ./ ./

# függőségek telepítése
RUN npm install express
RUN npm install

# futtatás
CMD ["npm","start"]
```

> ha most elindítjuk, nem tudjuk elérni a megadott porton, mert csak a container-en belül indult el

> a következőt kell tennünk

- elindítjuk 8881-es portot, amely a 8888-as portra fog mutatni:

```
docker run -p 8881:8888 username/imagename
``` 

- majd így érjük el:

```
ip_address:8881
```

---

[Vissza](./main.md)

---
