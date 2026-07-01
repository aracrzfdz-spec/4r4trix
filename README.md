<!--
  GitHub Profile README — v2
  ★ Reemplaza URL_DEL_GIF por el link del gif de chispas que elijas.
    Cómo obtenerlo: entra a giphy.com, busca "sparkles" o "chispas",
    haz click en el gif, botón derecho → "Copiar dirección de la imagen".
    El link debe terminar en .gif
-->

<h1 align="center">Hola, soy 4r4trix ✨</h1>

<p align="center">
  <img src="URL_DEL_GIF_DE_CHISPAS" width="220" alt="" />
</p>

<p align="center">
  <em>Senior Odoo Consultant · ORM scripting · Functional architecture</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Odoo-19-714B67?style=for-the-badge&logo=odoo&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-15-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />
</p>

---

### 🧭 Sobre mí

Mi mayor experiencia ha sido en el **sector de hidrocarburos** — venta, transportación y logística — y posteriormente en **diversos sectores privados**.

- 🧪 Diagnóstico, migración y rescate de configuraciones rotas como deporte favorito
- 📚 Comparto hallazgos de la API de Odoo 19 conforme los descubro en producción

---

### 🛠️ Stack

```text
ERP        Odoo 16 / 17 / 18 / 19 (Community & Enterprise)
Backend    Python · PostgreSQL · XML-RPC · Odoo ORM
DevOps     Odoo.sh · Git · Docker · Linux
Tooling    Jupyter · Odoo Shell · psql · VS Code
Frontend   QWeb · OWL · XML views
Otros      Bash · Markdown · ReST · JSON
```

---

### 📌 Notas de Odoo 19 que me han salvado la vida

> Comparto un par de los hallazgos más útiles. La lista completa la pongo en un repo aparte.

- `crm.stage.team_id` → ahora es `team_ids` (Many2many)
- `res.users.groups_id` → `group_ids`
- `ir.property` **desapareció**; los campos company-dependent ahora viven como JSONB con prefijo `specific_property_`
- `tax_map` en `account.fiscal.position` es **computado** — `.write()` se ignora silenciosamente
- El sandbox de Odoo bloquea closures de lambdas — hay que usar `for` loops explícitos
- `crm.stage` no tiene campo `active` (ni `utm.source` en muchas instancias) — siempre verificar con `_fields`

---

### 📊 Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=4r4trix&show_icons=true&theme=midnight-purple&hide_border=true&count_private=true" height="165" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=4r4trix&layout=compact&theme=midnight-purple&hide_border=true" height="165" />
</p>

---

<p align="center">
  <em>"In Odoo, defensive scripting is not paranoia — it's professionalism."</em>
</p>

