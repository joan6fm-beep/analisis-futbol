# Progreso de desarrollo · App Primer Toque C.F.

Rama de trabajo: `dev` (app de pruebas). `main` = producción (V15.12.84, etiqueta `v15.12.84`), sin cambios.

Antes de publicar: `python futbol_streamlit/validar_datos.py` y `python tests/smoke_test.py`
(incluye `tests/test_integridad.py`).

## Hecho
- Sistema de diseño oscuro (`ui_theme.py`), Plotly, portada con fotos completas.
- Equipo 360: tres niveles (resumen del partido, áreas, análisis avanzado) + temporada; datos Veo J2/J3/J5/J7.
- Rivales y Resumen de liga con J12 completa (8 de 8 partidos, 28-29/11, vídeo FFCV del 29/11); J8–J11 completas;
  porteros con atribución de goles por minutos.
- **Infantil D** (bloque completo, noviembre 2026):
  - Navegación propia: Inicio · Muro · Calendario · Resultados · Minutos · Seguimiento.
  - Resultados (data/infantil_d/resultados.csv y eventos.csv, mantenidos a mano): J2 3-2 (rival pendiente),
    J3 2-2 San Lorenzo; 5 goles y 1 asistencia confirmados, sin jornada ni minuto.
- Navegación: la URL raíz muestra siempre la portada; botón «Inicio / Cambiar equipo» en barra lateral,
  barra superior y menú móvil.
  - Datos en `futbol_streamlit/data/infantil_d/`, importados del Excel con
    `tools/importar_infantil_d.py` (ver `data/infantil_d/LEEME.md`).
  - Minutos: tabla con la estructura del Excel, tabla interactiva, 3 gráficos y comparador.
  - Seguimiento: el mismo editor de formaciones que Juvenil A, con J1 y J2 precargadas del Excel.
  - Muro y Calendario propios (archivos separados); el calendario del Infantil D permite editar y eliminar eventos.

- **Cadete A** (Lliga Autonòmica Cadet, noviembre 2026):
  - Portada con tres equipos; navegación propia: Inicio · Resumen liga · Rivales · Equipo · Calendario · Muro.
  - Equipo (`cad.render_team`): puntos por jornada, puntos acumulados (con el líder), evolución de la clasificación, goles a favor/en contra,
    comparador y estadísticas propias. Resumen liga solo con la información general; `view=estadisticas` abre Equipo.
  - 79 actas FFCV transcritas de dos grabaciones del usuario (J1–J7 completas salvo Celtic–Roda; J8 completa; J9: 8 de 9, Kelme–Intangco suspendido)
    en `data/cadete_a/fuente/actas.txt`; `tools/importar_cadete_a.py` genera los CSV.
  - Cálculos en `league_core.py`, parametrizados por duración (`teams.py`: Juvenil 90', Cadete 80', Infantil 70').
  - Muro, calendario y adjuntos propios en `data/cadete_a/`.
  - Resumen de liga y Rivales del Cadete A = los del Juvenil A parametrizados por liga (`LEAGUES` en app.py:
    datos, 80', tramos de 10', sin vídeos/PDF). Comprobado que las 17 vistas del Juvenil A quedan idénticas.
  - Escudos compartidos en `crests.py` (16 del Juvenil A + 12 FFCV del Cadete A).
- **Rediseño visual v16** (noviembre 2026, Juvenil A y Cadete A):
  - `pt_viz.py`: tarjetas de jugador (podio + ranking), duelo entre equipos, radar, carrera de puntos, mapa ataque/defensa,
    vista 3D de la liga y goles decisivos (victoria / último empate; solo partidos con orden de goles completo).
  - `ui_theme.py`: plantilla Plotly por defecto `primer_toque` y estilos de tarjetas/pestañas/gráficos (móvil incluido).
  - Juvenil A · Temporada: «Quién marca / Quién decide / Quién sostiene». Cadete A · Equipo: mismas tarjetas en Minutos y
    Goleadores, porteros en tarjetas (tabla completa en desplegable), comparador con duelo + radar, escudos en clasificación.
  - Resumen de liga (ambos): carrera de puntos, ataque frente a defensa y vista 3D; goleadores, eficacia y porteros en
    tarjetas (tablas completas en desplegables). Sin fotos individuales en los datos: avatar con iniciales y dorsal.

- **SCOUTING FFCV** (noviembre 2026, Segona Infantil Castelló 2026/27): departamento propio en la portada (`?area=scouting`),
  navegación Equipos · Comparador · Ranking · Datos FFCV. Actas (formato del Cadete A) en `actas_jugadores`/`partidos`,
  separadas de los totales de temporada; escudos por club en `data/scouting/escudos/<club>.png`.
  - La FFCV publica **6 grupos** (no 7) para esta competición: 83 equipos transcritos de la publicación oficial del blog
    (03/10/2026) con `tools/importar_scouting_ffcv.py --estructura`. Datos en `data/scouting/` (temporadas, competiciones,
    grupos, equipos, jugadores, plantillas, estadísticas, jornadas; ids estables, sin duplicados).
  - Estadísticas de jugador: la FFCV solo las sirve por `/competiciones/api/`, prohibida en su robots.txt → no se descargan
    automáticamente. Importación de la página del equipo guardada (HTML) o CSV/XLSX desde la pestaña «Datos FFCV» o el script.
    «Actualizar FFCV» reprocesa copias locales y comprueba si cambió la publicación oficial de grupos. N/D = sin dato.
  - Menores: sin fotos ni fechas de nacimiento completas; año solo si la fuente lo publica.

## Pendiente / datos a revisar
- Scouting: 0 de 83 equipos con jugadores; actas y escudos (41 clubes) pendientes de aportar: la API de actas/escudos de la FFCV
  está prohibida a programas en su robots.txt. Validar el lector con una página real guardada.
- Cadete A: J7 Celtic Elche–Roda (10/11) y J9 Kelme–Intangco (suspendido); asistencias no registradas en actas;
  dos «C. Garcia» en Alboraya (tarjetas y cambios sin atribuir); fechas/horas no visibles en algunas actas.
- Penaltis (Juvenil A): Paterna 6 verificados en actas: J1 O. Rubio 29' y 45', J7 O. Rubio 47' y A. Jimenez 82', J9 O. Rubio 24'
  (a favor, gol) y J3 H. Perez 35' (Salgui, en contra, gol). Rivales y PDF muestran a favor (verde) / en contra (rojo) con rival,
  lanzador, resultado, portero (titular en el campo según minutos) y vídeo de la jornada. Dirección de tiro/portero: no consta.
- J6 Juvenil A: aplazados cargados (vídeo FFCV 17/11): Alboraya B 0–1 Manises (4/11), Paterna 1–2 Patacona B (11/11),
  Històrics 2–1 Torre Levante (11/11). Burriana 2–1 Massamagrell (18/11, vídeo FFCV 08/12): G. Gimenez 62', A. Sanfelix 65', P. Cabrera 86' (sin penaltis);
  roja S. Peco (Massamagrell, 90'); amarilla al delegado A. Orea no registrada. Clasificaciones J6–J12 recalculadas: todos con 12 PJ.
  Clasificaciones J6–J10 recalculadas con los resultados (J6–J7 sustituyen a las de la versión base; prueba ajustada con permiso).
  Tarjeta «J. A» (Manises, 48') sin jugador identificable: no registrada.
- J12 Juvenil A (vídeo FFCV 29/11): Patacona B 4–2 Primer Toque (Mois 83' y 89'), Villarreal C 4–0 Canet, Salgui 3–1 Alboraya B,
  Burriana 0–3 Bétera, Inter SJ B 1–2 Massamagrell, Cracks 2–2 Torre Levante, Històrics 0–3 Acero, Paterna 0–0 Manises.
  Penalti (icono de penalti): D. Garcia 41' (Patacona B, marcado, portero Jordi). Expulsión: J. Leroi (Paterna, doble amarilla 87').
  Dorsal 17 del Primer Toque = «Cristofer» (Cristofer Hugo Alves Vasconcelos, nuevo; confirmar nombre corto con el usuario).
  Tarjetas a técnicos (H. Moreno, I. Garcia) no registradas. Empate a 19 pts Paterna–Salgui (DG igual) ordenado por goles a favor.
  Sin enlaces de vídeo de J12 todavía.
- J11 Juvenil A (vídeo FFCV 22/11): Primer Toque 1–3 Paterna (Sebas 36'; dorsal 28 = Eli), Canet 2–3 Salgui,
  Manises 2–4 Villarreal C, Massamagrell 1–2 Patacona B, Torre Levante 1–1 Inter SJ B, Acero 2–4 Burriana,
  Bétera 2–2 Cracks (48' gol en propia de A. Alfonso), Alboraya B 1–2 Històrics. Penaltis (icono de penalti, todos marcados):
  O. Rubio 2' (Paterna), S. Del Olmo 61' (Canet), H. Perez 90' (Salgui), J. Agustina 78' (Burriana), S. Syniato 56' (Cracks).
  Tarjetas a técnicos (F. Ramon, J. Bellido, E. Altemir, «J. A», I. Laguia) no registradas. Burriana–Massamagrell (J6) sigue
  pendiente en los datos (no aparece en el vídeo). Sin enlaces de vídeo de J11 todavía.
- J10 Juvenil A: Villarreal C 3–1 Primer Toque (gol de Núñez 15'). Dorsal 28 del Primer Toque en J10 = «Eli» (indicado por
  el usuario); «Pau» conserva también el 28 en jornadas anteriores. Si Pau vuelve a jugar, revisar su dorsal.
  Gol de M. Garcia (Patacona 90') de penalti (confirmado por el usuario). Minuto 999 en el acta: roja de L. Cubells (Salgui),
  roja de Mois y amarilla de Irakli (Primer Toque), registradas en el 90'. Tarjetas a técnicos: no se registran (decisión del usuario).
  Estadísticas individuales y Veo de J10 (Primer Toque): pendientes de que el usuario las aporte.
- J9 Juvenil A: gol del 90' de Primer Toque anotado en el acta a «M. Gonzalez» (icono distinto); el usuario confirma que es de Pedro.
  Goles con icono distinto (¿penalti?) registrados como gol: S. Del Olmo (Canet 48'), O. Rubio (Paterna 24').
  Doble amarilla de A. Roselló (Patacona) con minuto 999 en el acta: registrada en el 90'. Tarjetas a técnicos no registradas.
  Estadísticas Veo de J9 (Primer Toque): pendientes de que el usuario las aporte.
- J8 Juvenil A: gol de A. Urbina (Inter SJ, 38') con icono distinto en el acta (¿penalti?), registrado como gol;
  tarjetas a técnicos (V. Felipe, R. Hervas) no registradas.
- J7 Juvenil A: ocasiones 14 frente a 13; zonas de pase 8/82/10 frente a 41/48/11.
- Paterna J5: «Oscar Rubio Montoro» duplicado (dorsales 7 y 8).
- Infantil D: rival de J2; marcador de J1 (Fomento Castellón); jornada y minuto de cada gol y de la asistencia.
- Infantil D (Excel):
  - J2 inicio: «SEBAS» no está en la plantilla (casilla I16, delantero centro). Puesto vacío.
  - J1 tiene fecha 17/10/2026 y J2 03/10/2026 (orden cronológico invertido).
  - J2: el texto del partido es «CD RODA C - 1 INFANTIL B - 1».
  - J3: solo sistema (sin jugadores colocados) y sin fecha ni rival.
  - J4: la hoja es una copia de J3 (título «JORNADA 3») y no tiene minutos.
  - J1: el portero final es Martin (65') aunque Alex jugó 5'; revisar quién terminó.
- Persistencia: Muro, Calendario y Seguimiento escriben CSV en el servidor de Streamlit Cloud,
  que se pierden al reiniciar o redesplegar. Opciones gratuitas a valorar con el usuario:
  guardar en GitHub mediante la API (token en `st.secrets`) o Google Sheets (cuenta de servicio).
- Iconos emoji en títulos; gráfico «Diferencia de goles y acumulado» de Rivales (dos escalas).
