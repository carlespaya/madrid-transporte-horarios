# Horarios de Madrid Transporte

Dos veces al día, una tarea de GitHub Actions descarga los horarios abiertos de **EMT Madrid** y del
**Consorcio Regional de Transportes de Madrid** (Metro de Madrid, Metro Ligero y Cercanías), los
convierte al formato de la app, los revisa y, si han cambiado, los publica en la versión `horarios`
de este repositorio:

- `horarios.json`: hasta qué fecha llega cada red, su versión y los avisos de la revisión.
- `emt.json.gz`, `metro.json.gz`: los horarios comprimidos (~1,5 MB en total).

La app los descarga sola, también en segundo plano con la app cerrada.

Si la revisión encuentra algo raro (una línea sin viajes, una línea que desaparece, muchos menos
viajes que antes, datos que caducan), abre una incidencia.

Datos: EMT Madrid (datos abiertos) y Consorcio Regional de Transportes de Madrid, explotados por esta
app. **Powered by CRTM** (https://www.crtm.es). Proyecto no oficial.
