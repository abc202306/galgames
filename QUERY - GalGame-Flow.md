---
up:
  - "[[Query]]"
viewsource: "[[GalGame]]"
ctime: 2024-08-06T09:30:07+08:00
mtime: 2025-11-19T15:13:01+08:00
---

# Game-Flow

```dataviewjs
let ps = dv.pages(`"game-gal"`).sort(p=>p.file.ctime,"desc")
for (let p of ps){
	dv.header(1,p.file.link+" &nbsp;&nbsp;<span style='font-size:0.8rem;color:dimgrey'>"+dv.func.dateformat(p.file.ctime,"(yyyy-MM-dd HH:mm:ss)")+"</span>")
	dv.paragraph("---")
	dv.paragraph(dv.func.embed(p.file.link))
}
```
