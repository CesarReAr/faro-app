# FARO · Pendientes y decisiones

Al día a 05/11/2026. Documento hermano de `FUNCIONAMIENTO.md`, que explica cómo trata los datos.
La lista del 06/09 (ocho pestañas, recortes del rapport, orden de tiendas) está superada y se ha
quitado: lo que quedaba vivo está aquí.

---

## 0. Funcional prioritario (01/12/2026)

1. **Ajustar el PDF Rapport para tiendas.**
2. **Ajustar el PDF Rapport para gerencia.**

Hecho en local el 01/12/2026, sin publicar (falta que César lo vea con datos reales en la vista previa de impresión):
A4 vertical en varias páginas legibles, en una pestaña limpia («Guardar como PDF»), con la cabecera de las tablas
repetida y «Página X de Y». Rapport FARO (área): botón nuevo «Descargar PDF» con palancas del Q4, evolución de
6 semanas, objetivos y FOCO, detalle por tienda y el resto del rapport. Reunión del martes: gerencia añade mes y
previsión por tienda, palancas ampliadas, evolución y conclusiones y acciones; tiendas solo pasa a A4. El rapport
individual de cada tienda no cambia. Ofertas fuera de Club: sin dato en FARO. Prueba: `test_a4_informes`.

3. **Cierre del mes en A4, como la reunión del martes** (01/12/2026, en local, sin publicar). Informes → Cierre de
   mes → «PDF gerencia» y «PDF tiendas» del mes elegido. Gerencia: cifras y palancas del mes, lectura (las frases del
   cierre, ahora en `_cierreFrases`), tabla por tienda, semana a semana, palancas del Q4, FOCO de cada semana y si
   funcionó, foco por división, lo que suma y resta, dónde se ha dejado venta, y conclusiones y acciones para el mes
   que viene (con el objetivo del mes siguiente si está cargado). Tiendas: colectiva, nombra solo a las que van bien.
   El cierre en pantalla y el de una página por tienda no cambian. El FOCO semanal solo se lee del coordinador que
   entra en FARO (la tabla del plan es privada por usuario).

---

## 1. Decisiones tomadas

1. **Orden de las tiendas** (12/10/2026): peor primero, fijo. Fichas de Mi Área por % de ventas
   vs LY, de menor a mayor; sin % comparable, al final. El Rapport ordena por nivel de riesgo y,
   a igual nivel, la que más cae. El Ranking sigue de mejor a peor.
2. **Oferta de la semana:** tipo propio «Oferta semanal» en Promociones, con bloque aparte en
   Mi Área y Rapport, una por semana.
3. **Archivos** (12/10/2026): los datos no se borran nunca. Del listado de Ficheros salen solas
   las cargas anteriores a los tres meses previos al actual; la casilla «Ver cargas antiguas y de
   meses cerrados» las enseña.
4. **Mi Posición:** pestaña oculta desde el lanzamiento multiusuario.
5. **Calculadora de Foco** (13/10/2026): se queda aparte, sin enlace desde FARO.
6. **Entradas y conversión** (14/10/2026): solo del comparativo, nunca del KPIS.
7. **Campañas** (24/10/2026): se archivan en vez de borrarse; el historial se descarga en Excel.

---

## 2. Mejoras propuestas (revisión del 25/10/2026)

Hecho desde entonces: el **semáforo de carga** antes de cerrar la semana o el mes (02/11/2026) y,
del punto 6, que el FOCO de la tienda sustituya al propuesto (26/10/2026).

Por impacto:

1. **Evaluar el foco al cerrar la semana.** Publicado el 05/11/2026: en el
   Plan Semanal, cada tienda dice si el foco atacaba el KPI más flojo de la semana en la que se
   eligió, si ese KPI se movió y si la autoevaluación de la tienda cuadra con su objetivo de
   venta (`_planRevisionFoco`, prueba `test_revision_foco`). Se guarda en
   `plan_semanal_faro.revision_foco` (jsonb, creada el 05/11/2026) al guardar el plan, para sacar
   conclusiones con IA más adelante. Falta:
   - el campo de evidencia en el FOCO (visita, tickets revisados): cambia la plantilla de Drive
     que rellenan las tiendas y la unión de NEXO.
2. **Conclusiones con IA (objetivo a futuro).** Que FARO saque conclusiones del histórico de
   focos, revisiones y resultados. Requisito: guardar datos estructurados, no solo texto.
3. **Importación sin guardar:** avisar al cambiar de pestaña o dejar un aviso fijo cuando hay una
   importación de objetivos leída y sin guardar.
4. **Cifras raras en objetivos:** avisar si un objetivo se separa mucho del de la semana anterior
   o del resto de tiendas.
5. **Festivos en la base del año pasado:** avisar cuando la semana del año pasado que da la base
   del objetivo tenía un festivo y la de este año no (o al revés).
6. **Focos nuevos en Drive:** avisar si hay focos nuevos en Drive después de la última importación.
7. **Base técnica:**
   - arreglar las pruebas que fallan desde hace tiempo (lista en la skill de pruebas), y poner al
     día `test_kpis_faro`, que se salta porque le falta un fichero y, con él, da 17 fallos por la
     regla de entradas del 14/10;
   - borrar las funciones que nadie llama (unas 22, ~460 líneas), comprobando una a una;
   - más adelante, partir `index.html` en ficheros (CSS y un script por pestaña), adaptando antes
     la extracción de las pruebas.

---

## 3. Formación + reto · fase 2

Fase 1 (24/10/2026): en Promociones, una formación con uno o varios retos por tienda y resultado
tecleado a mano. Se guarda en `promociones_faro` con tipo `formacion_reto` y la columna jsonb
`reto`. La tienda cumple solo si cumple todos los retos.

Pendiente:

1. **Resultado automático.** FARO no tiene venta por SKU ni por categoría de marca. Hace falta un
   fichero que la traiga; el importador añadiría filas con `fuente:'auto'` y el manual seguiría
   ganando.
2. **Impacto de la formación.** Unidades 7 días antes frente a 7 días después, para responder qué
   formaciones generan resultado. Depende del punto 1.
3. **Vista de empresa y Dirección.** Hoy cada coordinador ve solo las que da de alta y sus tiendas.
4. ~~**Objetivo distinto por tienda.**~~ Hecho (05/11/2026): en el formulario, «Objetivo distinto
   por tienda (opcional)», una casilla por tienda y reto; vacía = el objetivo común.

---

## 4. Limitaciones conocidas

- **`dias_incluidos` solo lo usan los bloques.** Una media diaria tendría que contar los días del
  bloque, no las filas.
- **Mi Área («Ayer») se construye con la fecha más alta del histórico.** Si las fuentes quedan en
  fechas distintas, la venta es la de la fecha más reciente.

---

## 5. Herramientas del área que no están en FARO

**Calculadora de Foco.** Dado un objetivo y el nivel de partida de la tienda, calcula las tres
vías (solo tickets, solo ticket medio o las dos) y dice cuál cabe dentro del techo real de la
tienda. No está en GitHub por decisión del 04/09/2026.
