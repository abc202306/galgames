---
up:
  - "[[Query]]"
viewsource: "[[GalGame]]"
ctime: 2024-08-06T10:55:14+08:00
mtime: 2025-11-19T15:13:01+08:00
---

# Game-Media

```dataviewjs
let ps=dv.pages(`"game-gal"`).sort(p=>p.file.ctime,"desc");
let linkls=ps.file.flatMap(f=>dv.func.reverse(f.outlinks))
let imgextls = ["jpg","png","webp"];
let imglinkls = linkls.filter(l=>imgextls.includes(l.path.split(".").pop())).distinct()
//console.log(imglinkls)
let embedimglinkls=dv.func.embed(imglinkls)
dv.table(["img"],embedimglinkls.map(l=>[l]))
```
