<!--
  GitHub Profile README
  Instrucciones rápidas:
  1. Crea un repo PÚBLICO con el mismo nombre que tu usuario de GitHub (ej. siglinde/siglinde)
  2. Sube este archivo como README.md en la raíz del repo
  3. Reemplaza TU_USUARIO_GITHUB por tu usuario real (Ctrl+H)
  4. Ajusta links de contacto y los repos destacados al final
-->

<h1 align="center">Hola, soy Siglinde 👋</h1>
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

Llevo **+10 años** implementando Odoo en sectores tan distintos como distribución de motocicletas, cerámica, cartón industrial, cumplimiento normativo Anexo 30 y e-commerce. Mi enfoque combina **arquitectura funcional sólida** con **scripts ORM defensivos** que sobreviven a entornos productivos reales.

- 🏍️ Actualmente liderando la implementación de **Odoo 19 Enterprise** para un distribuidor Piaggio/Shineray
- 🧱 Multi-almacén, CRM, ventas, inventario, contabilidad y desarrollo a la medida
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
Otros      Bash · Markdown · ReST
```

---

### 🚀 En qué estoy trabajando

- ⚙️ Scripts ORM idempotentes con **detección defensiva de campos** vía `_fields` introspection
- 🏬 Configuración de **108 almacenes** con rutas de reabasto inter-almacén y cross-docking
- 💸 Carga masiva de pricelists, categorías contables y posiciones fiscales
- 📦 Flujos de consignación, distribuidor y garantía con CFDI Tipo Traslado/Ingreso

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
  <img src="https://github-readme-stats.vercel.app/api?username=TU_USUARIO_GITHUB&show_icons=true&theme=midnight-purple&hide_border=true&count_private=true" height="165" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=TU_USUARIO_GITHUB&layout=compact&theme=midnight-purple&hide_border=true" height="165" />
</p>

---

### 📫 Contacto

- 💼 LinkedIn: [linkedin.com/in/TU_PERFIL](https://linkedin.com/in/TU_PERFIL)
- ✉️ Email: tu.correo@dominio.com
- 🌐 Portfolio: [tudominio.com](https://tudominio.com)

---

<p align="center">
  <em>“In Odoo, defensive scripting is not paranoia — it's professionalism.”</em>
</p>
