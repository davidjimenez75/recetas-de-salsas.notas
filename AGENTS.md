# Instrucciones para agentes: recetas de salsas

Recetario de salsas para Notas-Rust. Lo explica `readme.md`; este fichero
recoge solo las reglas para quien lo edite.

## Regla principal: las notas se generan

Las notas `.es.md` y `.en.md`, el `readme.md` y los `desktop.ini` los escribe
`tools/generar.py`. **No los edites a mano**: el siguiente `generar.py`
sobrescribe los cambios. Para corregir o añadir una salsa:

1. Edita o añade la entrada (`slug`, `es`, `en`, `tags_es`, `tags_en`) en el
   `tools/salsas_<n>.py` que corresponda.
2. Si necesita foto, busca candidatas con
   `python tools/buscar.py busquedas/consultas-NN.json busquedas/candidatos-NN.json`
   y apunta la elegida en `tools/fotos.txt`.
3. Ejecuta `python tools/descargar.py` y después `python tools/generar.py`.

## Contenido

- Cada salsa en `<letra>/<slug>`, por la primera letra de su nombre sin la
  palabra «salsa». Las extranjeras con nombre propio conocido lo conservan.
- `.es.md` en español de España y `.en.md` en inglés de EE. UU., con medidas
  americanas (tazas, onzas, °F). Las dos con `type: Recipe`.
- Solo fotos libres de Wikimedia Commons (dominio público, CC0, CC BY o
  CC BY-SA), con el autor y la licencia citados en la receta.
- Si no hay foto libre del plato, se usa la del ingrediente o la bebida, y la
  nota lo dice.

## Límites

- No subas fotos sin licencia libre, aunque se vean mejor.
- `tools/candidatos/` y `__pycache__/` no se versionan.
- Commits con mensajes que nombren las salsas («Salsas griegas: tzatziki…»).

Si trabajas desde la carpeta de Notas, la skill completa está en
`../../skills/recipes/SKILL.md`.
