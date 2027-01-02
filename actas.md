# Actas de reuniones semanales

**Proyecto:** Travelwrap  
**Periodicidad:** miércoles, de 19:00 a 20:00  
**Participantes:** Daniel Blasco Labarta, Berta Castillo Crespo y Adriana Sainz Sampedro  

## Calendario

| Fecha | Hito de referencia |
| --- | --- |
| [5 de octubre de 2026](#acta-2026-10-05) | Seguimiento de S1 (práctica 2, entrega el 22 de octubre) |
| [21 de octubre de 2026](#acta-2026-10-21) | Revisión final de S1 (entrega el 22 de octubre) |
| [23 de octubre de 2026](#acta-2026-10-23) | Cierre de S1 e inicio de S2 |
| [27 de octubre de 2026](#acta-2026-10-27) | Seguimiento de S2 (práctica 3, entrega el 5 de noviembre) |
| [4 de noviembre de 2026](#acta-2026-11-04) | Revisión final de S2 (entrega el 5 de noviembre) |
| [11 de noviembre de 2026](#acta-2026-11-11) | Seguimiento de S3 (práctica 4, entrega el 19 de noviembre) |
| [18 de noviembre de 2026](#acta-2026-11-18) | Revisión final de S3 (entrega el 19 de noviembre) |
| [19 de noviembre de 2026](#acta-2026-11-19) | Cierre de S3 y planificación de S4 |
| [25 de noviembre de 2026](#acta-2026-11-25) | Seguimiento de S4 (práctica 5, entrega el 3 de diciembre) |
| [2 de diciembre de 2026](#acta-2026-12-02) | Revisión final de S4 (entrega el 3 de diciembre) |
| [9 de diciembre de 2026](#acta-2026-12-09) | Cierre y retrospectiva de S4 |

## Plantilla de cada reunión

Copiar esta sección para añadir reuniones posteriores al calendario. En cada reunión, actualizar los apartados de riesgos, requisitos, issues y objetivos.

### [Fecha] — 19:00–20:00
  
**Ausencias y justificación:**  
**Hito o sprint en seguimiento:**  

#### Orden del día

1. Asuntos de trámite.
2. Monitorización de riesgos.
3. Seguimiento de requisitos e issues completadas y pendientes.
4. Marcaje de objetivos para la semana siguiente.

#### 1. Asuntos de trámite

- **Temas tratados:**
- **Decisiones:**

#### 2. Riesgos

| Riesgo | Probabilidad / impacto | Estado y medidas |
| --- | --- | --- |
|  |  |  |

#### 3. Requisitos e issues

- **Requisitos completados:**
- **Requisitos pendientes o bloqueados:**
- **Issues completadas:**
- **Issues pendientes o bloqueadas:**
- **Bloqueos o dependencias:**

#### 4. Objetivos para la semana siguiente

| Objetivo / tarea | Responsable | Fecha objetivo |
| --- | --- | --- |
|  |  |  |

#### Acuerdos y cierre

- **Acuerdos:**
- **Próxima reunión:** miércoles, [fecha], de 19:00 a 20:00.

---

## Actas

<a id="acta-2026-10-05"></a>
### Lunes, 5 de octubre de 2026 — 19:00–20:00

**Asistentes:** Adriana Sainz Sampedro, Berta Castillo Crespo y Daniel Blasco Labarta
**Ausencias y justificación:** ninguna.
**Hito:** Seguimiento de S1 — práctica 2 (inicio del sprint; entrega: 22 de octubre)

#### Orden del día

1. Asuntos de trámite.
2. Monitorización de riesgos.
3. Seguimiento de requisitos e issues completadas y pendientes.
4. Marcaje de objetivos para la semana siguiente.

#### 1. Asuntos de trámite

- **Temas tratados:**
  - Arranque del Sprint 1 (del 5 al 22 de octubre). Objetivo del sprint: prototipo refinado, entorno listo y acceso a la app con gestión básica de viajes.
  - Se recuerdan las herramientas del proyecto: PWA en React + TypeScript, Supabase (base de datos, autenticación y RLS), backend en Express con Socket.io, GitHub (repositorios Backend, Frontend y Gestion, e issues para el seguimiento), integración continua con GitHub Actions y SonarQube, pruebas con Cucumber y Playwright, y Figma Make para el prototipo.
  - Adriana avisa de que estará fuera una semana durante el sprint y de que tiene otros compromisos académicos y de trabajo, por lo que no podrá entregar sus tareas hasta el día 22, se le deja mayoritariamente frontend para que no haya dependencias.
- **Decisiones:**
  - Se planifican menos horas para Adriana que para el resto del equipo y sus tareas se concentran al final del sprint.

#### 2. Riesgos

| Riesgo | Probabilidad / impacto | Estado y medidas |
| --- | --- | --- |
| Retraso en las entregas de Adriana por su ausencia y otros compromisos | Alta / medio | Abierto. Se le asigna menos carga; Adriana se compromete a entregar sus tareas antes del cierre del sprint (22 de octubre) |

#### 3. Requisitos e issues

- **Requisitos completados:** ninguno (inicio del sprint).
- **Requisitos pendientes o bloqueados:** todos los del Sprint 1, pendientes de empezar.
- **Issues completadas:** ninguna.
- **Issues pendientes o bloqueadas:** las del Sprint 1, ya repartidas en el plan.
- **Bloqueos o dependencias:** las pantallas de viajes dependen de la base de la PWA y del esquema inicial de Supabase (PB-01).

#### 4. Objetivos para la semana siguiente

| Objetivo / tarea | Responsable | Fecha objetivo |
| --- | --- | --- |
| Pipeline CI/CD y servidor Socket.io (PB-02) | Berta | 7 de octubre |
| Proyecto Supabase, esquema inicial y políticas RLS (PB-01.1.2) | Berta | 8 de octubre |
| Iniciar sesión con email y con Google (PB-04 y PB-05) | Daniel | 13 de octubre |
| Esqueleto PWA, rutas y barra inferior (PB-01.1.1) | Adriana | Antes del 22 de octubre |

#### Acuerdos y cierre

- **Acuerdos:** se aprueba la planificación del Sprint 1, con menos carga para Adriana.
- **Próxima reunión:** miércoles, 21 de octubre de 2026, de 19:00 a 20:00.

<a id="acta-2026-10-21"></a>
### Miércoles, 21 de octubre de 2026 — 19:00–20:00

**Asistentes:** Adriana Sainz Sampedro, Berta Castillo Crespo y Daniel Blasco Labarta
**Ausencias y justificación:** ninguna.
**Hito:** Revisión final de S1 — práctica 2 (entrega: 22 de octubre)

#### Orden del día

1. Asuntos de trámite.
2. Monitorización de riesgos.
3. Seguimiento de requisitos e issues completadas y pendientes.
4. Marcaje de objetivos para la semana siguiente.

#### 1. Asuntos de trámite

- **Temas tratados:**
  - Revisión final del Sprint 1 antes de la entrega del 22 de octubre.
  - Adriana comunica que se ha retrasado con subir los cambios GitHub: su trabajo del sprint aún no está subido a los repositorios y sus issues siguen abiertas.
  - Preparación del Sprint 2 (del 23 de octubre al 5 de noviembre).
- **Decisiones:**
  - Adriana pondrá GitHub en orden esa misma noche: subirá su código al Backend y al Frontend (le faltan algunos tests) y cerrará sus issues antes de la entrega.
  - Se mantiene el reparto del Sprint 2 previsto en el plan.

#### 2. Riesgos

| Riesgo | Probabilidad / impacto | Estado y medidas |
| --- | --- | --- |
| Retraso en las entregas de Adriana | Alta / medio | Se materializa, pero se mitiga: Adriana sube su trabajo y cierra sus issues la noche del 21 de octubre, dentro del plazo de entrega |
| Las políticas de seguridad (RLS) nuevas no estén aplicadas en Supabase | Media / alto | Abierto. Hay que ejecutar el script de políticas en Supabase tras subir el código |
| Poco margen antes de la entrega del 22 de octubre | Media / alto | Abierto. Adriana asegura que llega a tiempo; se revisará todo la mañana del 22 |
| Carga del Sprint 2 concentrada en pocos días | Media / medio | Abierto. Se hará seguimiento en la reunión del 27 de octubre |

#### 3. Requisitos e issues

- **Requisitos completados en S1:**
  - Berta: pipeline CI/CD y servidor Socket.io (PB-02), diseño del botón de Google (PB-03), crear un viaje (PB-07) y diseño de «Unirse a viaje» (PB-09).
  - Daniel: login con email (PB-04), login con Google (PB-05), registro (PB-06) y cerrar sesión (PB-11).
  - Adriana (subidos la noche del 21): barra inferior (PB-01.1.1), ver mis viajes junto con Berta (PB-08), editar viaje (PB-10), archivar viaje (PB-12) y eliminar viaje (PB-13).
- **Issues completadas:** las de PB-02 a PB-07, PB-09 y PB-11; las de Adriana y las restantes se cierran entre esa noche y la mañana del 22.
- **Bloqueos o dependencias:** ninguno.

#### 4. Objetivos para la semana siguiente (Sprint 2)

| Objetivo / tarea | Fecha objetivo |
| --- | --- |
| Añadir actividad (PB-17) | 27 de octubre |
| Crear una votación (PB-18) | 29 de octubre |
| Registrar un gasto (PB-23) | 3 de noviembre |
| Ver historial de gastos (PB-24) |  4 de noviembre |
| Unirse a un viaje con enlace o QR (PB-15) |  4 de noviembre |
| Votar y ver resultados en tiempo real (PB-19) | 28 de octubre |
| Cerrar una votación (PB-20) | 29 de octubre |
| Fijar destino ganador en el viaje (PB-21) | 2 de noviembre |
| Geolocalizar la dirección de una actividad (PB-26) |  4 de noviembre |
| Ver la agenda del día (PB-16) | 29 de octubre |
| Editar y eliminar actividad (PB-22) |  2 de noviembre |
| Ver balance de cada miembro (PB-25) |  4 de noviembre |

#### Acuerdos y cierre

- **Acuerdos:** Adriana sube su trabajo y cierra sus issues esa noche; el Sprint 1 se entrega el 22 de octubre; el Sprint 2 empieza el 23 de octubre con el reparto del plan.
- **Próxima reunión:** viernes, 23 de octubre de 2026 (cierre del Sprint 1).

<a id="acta-2026-10-23"></a>
### Viernes, 23 de octubre de 2026 — 17:00-18:00

**Asistentes:** Adriana Sainz Sampedro, Berta Castillo Crespo y Daniel Blasco Labarta  
**Ausencias y justificación:** ninguna.  
**Hito:** Cierre de S1 — práctica 2 (entregada el 22 de octubre) e inicio de S2

#### Orden del día

1. Asuntos de trámite.
2. Monitorización de riesgos.
3. Seguimiento de requisitos e issues completadas y pendientes.
4. Retrospectiva de S1 y objetivos de S2.

#### 1. Asuntos de trámite

- **Temas tratados:**
  - Cierre del Sprint 1, entregado el 22 de octubre.
  - Arranque del Sprint 2 (del 23 de octubre al 5 de noviembre). Objetivo del sprint: viajar en grupo (invitar, unirse, votar y planificar la agenda) y empezar con los gastos compartidos.
- **Decisiones:**
  - Se mantiene el reparto del Sprint 2 previsto en el plan.


#### 2. Riesgos

| Riesgo | Probabilidad / impacto | Estado y medidas |
| --- | --- | --- |
| Retraso en las entregas de Adriana | Alta / medio | Cerrado. Su trabajo se subió y sus issues se cerraron antes de la entrega |
| Las políticas de seguridad (RLS) nuevas no estén aplicadas en Supabase | Media / alto | Abierto. Cada vez que cambien los scripts SQL hay que ejecutarlos en Supabase |
| Carga del Sprint 2 concentrada en pocos días | Media / medio | Abierto. Se revisa en la reunión de seguimiento |

#### 3. Requisitos e issues

- **Requisitos completados en S1:** PB-01 a PB-14.
- **Requisitos pendientes o bloqueados:** PB-15, que no se podía comprobar sin la aplicación desplegada.
- **Issues completadas:** todas las del milestone S1 salvo las de PB-15.
- **Bloqueos o dependencias:** ninguno.

#### 4. Retrospectiva de S1 y objetivos de S2

- **Qué ha ido bien:** La gestión de Github, la comunicación y mitigación de riesgos.
- **Qué mejorar:** subir el trabajo a GitHub y cerrar las issues a medida que se termina cada tarea, y no al final del sprint. Arreglar los fallos de SonarQube de la CI
- **Qué mejorar:** estimar mejor las horas, porque se han sobreestimado, y evitar los «mini waterfalls» dentro de cada PBI.
- **Grooming:** se añaden PB-48, PB-49 y PB-50.

| Objetivo / tarea | Responsable | Fecha objetivo (max) |
| --- | --- | --- |
| Añadir actividad (PB-17) | Daniel | 27 de octubre |
| Votar y ver resultados en tiempo real (PB-19) | Berta | 28 de octubre |
| Ver la agenda del día (PB-16) | Daniel | 29 de octubre |
| Crear una votación (PB-18) | Berta | 29 de octubre |
| Cerrar una votación (PB-20) | Berta | 29 de octubre |
| Fijar destino ganador en el viaje (PB-21) | Berta | 2 de noviembre |
| Editar y eliminar actividad (PB-22) | Daniel | 2 de noviembre |
| Registrar un gasto (PB-23) | Adriana | 3 de noviembre |
| Ver historial de gastos (PB-24) | Adriana | 4 de noviembre |
| Ver balance de cada miembro (PB-25) | Adriana | 4 de noviembre |
| Geolocalizar la dirección de una actividad (PB-26) | Daniel | 4 de noviembre |
| Compilar la app y desplegarla (PB-48) | Adriana | 4 de noviembre |
| Actualizar GitHub y documentación del proyecto (PB-49 y PB-50) | Berta y Adriana | 4 de noviembre |

#### Acuerdos y cierre

- **Acuerdos:** se da por cerrado el Sprint 1 y empieza el Sprint 2 con el reparto del plan.
- **Próxima reunión:** martes, 27 de octubre de 2026, de 22:00 a 23:00.

<a id="acta-2026-10-27"></a>
### Martes, 27 de octubre de 2026 — 22:00–23:00

**Asistentes:** Adriana Sainz Sampedro, Berta Castillo Crespo y Daniel Blasco Labarta  
**Ausencias y justificación:** ninguna.  
**Hito:** Seguimiento de S2 — práctica 3 (entrega: 5 de noviembre)

#### Orden del día

1. Asuntos de trámite.
2. Marcaje de objetivos para la semana siguiente.

#### 1. Asuntos de trámite

- **Temas tratados:**
  - Adriana propone reestructurar el Sprint 2: adelantar al Sprint 2 el resto de los gastos (PB-28, PB-29 y PB-37) y reequilibrar los puntos de historia entre los tres.
  - Se acuerdan unas plantillas para la descripción y el cierre de las issues y sub-issues.
  - Se plantea un flujo para generar automáticamente los diagramas de seguimiento (burndown y burnup).
  - La comprobación de SonarQube de la integración continua está fallando.
- **Decisiones:**
  - Se mantiene la planificación inicial del Sprint 2: el equipo tiene poca experiencia estimando con puntos de historia y la disponibilidad es limitada. PB-28, PB-29 y PB-37 siguen en el Sprint 3, y sus issues vuelven al milestone S3.
  - Las issues se describen y se cierran con las plantillas de `.github/ISSUE_TEMPLATE/` y `calidad/plantilla_cierre_issues.md`.

#### 2. Requisitos e issues

Situación en GitHub al final del 27 de octubre:

- **Requisitos completados:**
  - Daniel: añadir actividad (PB-17).
  - Berta: actualizar la documentación del proyecto (PB-50).
- **Requisitos en curso:**
  - Daniel: ver la agenda del día (PB-16), editar y eliminar actividad (PB-22) y geolocalizar la dirección de una actividad (PB-26) tienen el código, la documentación y las pruebas subidos al Backend y al Frontend; falta cerrar sus issues. Además ha subido mejoras del itinerario y de las actividades fuera del plan (MEJ-01 a MEJ-18).
  - Berta: crear una votación (PB-18), votar y ver resultados en tiempo real (PB-19), cerrar una votación (PB-20) y fijar el destino ganador (PB-21) tienen subidos las pantallas, el WebSocket de votaciones y sus pruebas; las votaciones solo se pueden cerrar cuando han votado todos los miembros.
  - Adriana: registrar un gasto (PB-23) tiene en el Backend las tablas, las políticas RLS y el endpoint para crear un gasto; faltan la pantalla, la documentación y las pruebas.
- **Requisitos sin empezar:** ver historial de gastos (PB-24), ver balance de cada miembro (PB-25), compilar y desplegar la app (PB-48) y actualizar GitHub (PB-49).
- **Issues completadas:**
  - PB-17 (#82) y sus sub-issues #253, #254, #255, #256 y #257.
  - PB-23.1.2 (#279).
  - PB-50 (#324).
- **Issues pendientes:** el resto de las PBI del Sprint 2 y sus sub-issues. La sub-issue PB-17.1.4 está duplicada (#256 y #257).
- **Bloqueos o dependencias:** el Quality Gate de SonarQube falla en la CI del Backend porque no recibía el informe de cobertura y por el CORS abierto. El arreglo se sube esa misma noche; falta que pasen los tests de gastos.


#### Acuerdos y cierre

- **Acuerdos:** se conserva la planificación inicial del Sprint 2; se adoptan las plantillas de issues y sub-issues; se analizará el fallo de SonarQube en la CI.
- **Próxima reunión:** miércoles, 4 de noviembre de 2026, de 19:00 a 20:00.

<a id="acta-2026-11-04"></a>
### Miércoles, 4 de noviembre de 2026 — 19:00–20:00

**Asistentes:** Adriana Sainz Sampedro, Berta Castillo Crespo y Daniel Blasco Labarta 
**Hito:** Revisión final de S2 — práctica 3 (entrega: 5 de noviembre)

#### Orden del día

1. Asuntos de trámite.
2. Monitorización de riesgos.
3. Seguimiento de requisitos e issues completadas y pendientes.
4. Retrospectiva de S2 y objetivos de S3.

#### 1. Asuntos de trámite

- **Temas tratados:**
  - Revisión final del Sprint 2 antes de la entrega del 5 de noviembre.
  - El burndown de S2 llega a cero y se ha mejorado: 58 de 58 puntos de historia completados.
  - La app queda compilada y desplegada (PB-48) y GitHub actualizado con criterios, capturas y tareas (PB-49).
- **Decisiones:**
  - Se entrega el Sprint 2 con todas sus historias cerradas.
  - El Sprint 3 empieza el 6 de noviembre con el reparto del plan.

#### 2. Riesgos

| Riesgo | Probabilidad / impacto | Estado y medidas |
| --- | --- | --- |
| Carga del Sprint 2 concentrada en pocos días | Media / medio | Cerrado. Las historias se han terminado antes de la entrega |
| Fallo del Quality Gate de SonarQube en la CI | Alta / medio | Cerrado. La CI del Backend está en verde desde el 27 de octubre |
| Las políticas RLS nuevas no estén aplicadas en Supabase | Media / alto | Abierto. Ejecutar los scripts SQL en Supabase cada vez que cambien |

#### 3. Requisitos e issues

- **Requisitos completados en S2:** PB-16 a PB-26 y PB-48 a PB-50 (agenda, actividades, votaciones, gastos, balance, geolocalización, despliegue y documentación).
- **Requisitos pendientes o bloqueados:** ninguno del Sprint 2.
- **Issues completadas:** todas las del milestone S2.
- **Bloqueos o dependencias:** ninguno.

#### 4. Retrospectiva de S2 y objetivos de S3

- **Qué ha ido bien:** se han cumplido las mejoras de la retrospectiva anterior: el trabajo se sube y se cierra por tareas, el Quality Gate está en verde desde el 27 de octubre y las estimaciones se han acercado mucho a la realidad.
- **Qué mejorar:** automatizar los criterios de PB-15, PB-19, PB-20 y PB-21 y cambiar el icono del camión.
- **Decisiones:** adelantar al Sprint 3 el chat, las tareas, la galería con resumen, los sellos, la ruta sugerida y reordenar actividades; llevar al Sprint 4 el OCR y las notificaciones.
- **Grooming:** se reordena y reestima la pila (detalle en el apartado 4.1.1 del informe).

| Objetivo / tarea | Responsable | Fecha objetivo |
| --- | --- | --- |
| Mapa de actividades y ruta del día (PB-27, PB-38 y PB-43) | Daniel | 11 de noviembre |
| Plan de transferencias mínimo (PB-28) | Adriana | 11 de noviembre |
| Subir, abrir y previsualizar documentos (PB-30 y PB-31) | Berta | 11 de noviembre |

#### Acuerdos y cierre

- **Acuerdos:** se da por cerrado el Sprint 2 y se prepara el Sprint 3.
- **Próxima reunión:** miércoles, 11 de noviembre de 2026, de 19:00 a 20:00.

<a id="acta-2026-11-11"></a>
### Miércoles, 11 de noviembre de 2026 — 19:00–20:00

**Asistentes:** Adriana Sainz Sampedro, Berta Castillo Crespo y Daniel Blasco Labarta
**Hito:** Seguimiento de S3 — práctica 4 (entrega: 19 de noviembre)

#### Orden del día

1. Asuntos de trámite.
2. Monitorización de riesgos.
3. Seguimiento de requisitos e issues completadas y pendientes.
4. Marcaje de objetivos para la semana siguiente.

#### 1. Asuntos de trámite

- **Temas tratados:**
  - Seguimiento del Sprint 3 (26 de 85 puntos de historia completados).
  - Se ha añadido al sprint una historia nueva, desarchivar un viaje (PB-51).
  - Han aparecido fallos en las pruebas de la CI del Frontend.
- **Decisiones:**
  - PB-51 se incorpora al Sprint 3.
  - Los fallos de la CI se corrigen antes de seguir integrando.

#### 2. Riesgos

| Riesgo | Probabilidad / impacto | Estado y medidas |
| --- | --- | --- |
| El Sprint 3 es el de más puntos (85) y queda algo más de una semana | Media / alto | Abierto. Seguimiento del burndown y prioridad a las historias grandes (PB-29, PB-40 y PB-42) |
| Pruebas E2E inestables en la CI, sobre todo en WebKit | Media / medio | Abierto. Arreglar las pruebas que fallan |
| Las políticas RLS nuevas no estén aplicadas en Supabase | Media / alto | Abierto. Ejecutar los scripts SQL tras cada cambio |

#### 3. Requisitos e issues

- **Requisitos completados:** ver actividades en el mapa (PB-27), plan de transferencias (PB-28), subir documentos (PB-30), previsualizarlos (PB-31), mapa actualizado (PB-38) y ruta sugerida (PB-43).
- **Requisitos pendientes:** PB-29, PB-32, PB-36, PB-40, PB-41, PB-42, PB-44, PB-45, PB-46 y PB-51.
- **Issues completadas:** las de las historias anteriores y sus subtareas.
- **Bloqueos o dependencias:** ninguno.

#### 4. Objetivos para la semana siguiente

| Objetivo / tarea | Responsable | Fecha objetivo |
| --- | --- | --- |
| Gestionar un gasto y abandonar un viaje (PB-29 y PB-32) | Adriana | 18 de noviembre |
| Galería, resumen de fin de viaje y reordenar actividades (PB-42 y PB-45) | Daniel | 18 de noviembre |
| Perfil, tareas, sellos, documentos y desarchivar (PB-36, PB-41, PB-44, PB-46 y PB-51) | Berta | 18 de noviembre |
| Chat del grupo (PB-40) | Adriana | 19 de noviembre |

#### Acuerdos y cierre

- **Acuerdos:** se mantiene el objetivo del Sprint 3 con PB-51 incluida.
- **Próxima reunión:** miércoles, 18 de noviembre de 2026, de 19:00 a 20:00.

<a id="acta-2026-11-18"></a>
### Miércoles, 18 de noviembre de 2026 — 19:00–20:00

**Asistentes:** Adriana Sainz Sampedro, Berta Castillo Crespo y Daniel Blasco Labarta 
**Hito:** Revisión final de S3 — práctica 4 (entrega: 19 de noviembre)

#### Orden del día

1. Asuntos de trámite.
2. Monitorización de riesgos.
3. Seguimiento de requisitos e issues completadas y pendientes.
4. Marcaje de objetivos para la semana siguiente.

#### 1. Asuntos de trámite

- **Temas tratados:**
  - Revisión final del Sprint 3 antes de la entrega (72 de 85 puntos de historia completados).
  - Solo queda el chat del grupo (PB-40), de 13 puntos.
  - Se han hecho mejoras fuera del plan: finalizar un viaje, archivado por usuario, tareas sin asignar y saldar un gasto.
- **Decisiones:**
  - El chat se termina y se cierra antes de la entrega del 19 de noviembre.

#### 2. Riesgos

| Riesgo | Probabilidad / impacto | Estado y medidas |
| --- | --- | --- |
| No terminar el chat del grupo antes de la entrega | Media / alto | Abierto. El servicio está subido; faltan cerrar la pantalla, la documentación y las pruebas |
| Las mejoras fuera del plan quitan tiempo a las historias comprometidas | Media / medio | Abierto. Priorizar lo comprometido |
| Pruebas E2E inestables en la CI | Media / medio | Abierto. Se han ido corrigiendo y la CI está en verde |

#### 3. Requisitos e issues

- **Requisitos completados:** PB-27 a PB-32, PB-36, PB-38, PB-41 a PB-46 y PB-51.
- **Requisitos pendientes:** chat del grupo (PB-40).
- **Issues completadas:** todas las del milestone S3 salvo las del chat.
- **Bloqueos o dependencias:** ninguno.

#### 4. Objetivos para la semana siguiente

| Objetivo / tarea | Responsable | Fecha objetivo |
| --- | --- | --- |
| Terminar y cerrar el chat del grupo (PB-40) | Adriana | 19 de noviembre |
| Definir las historias y capturas del Sprint 4 | Todos | 22 de noviembre |

#### Acuerdos y cierre

- **Acuerdos:** se entrega el Sprint 3 cuando quede cerrado el chat.
- **Próxima reunión:** jueves, 19 de noviembre de 2026, de 17:00 a 19:00.

<a id="acta-2026-11-19"></a>
### Jueves, 19 de noviembre de 2026 — 17:00-19:00

**Asistentes:** Adriana Sainz Sampedro, Berta Castillo Crespo y Daniel Blasco Labarta
**Hito:** Cierre de S3 — práctica 4 (entrega: 19 de noviembre) y planificación de S4

#### Orden del día

1. Asuntos de trámite.
2. Monitorización de riesgos.
3. Seguimiento de requisitos e issues completadas y pendientes.
4. Retrospectiva de S3 y objetivos de S4.

#### 1. Asuntos de trámite

- **Temas tratados:**
  - Cierre del Sprint 3, con 85 de 85 puntos de historia completados.
  - Planificación del Sprint 4: se empieza el grooming de la pila.
- **Decisiones:**
  - Las historias nuevas del Sprint 4 se terminan de añadir el 20 de noviembre.

#### 2. Riesgos

| Riesgo | Probabilidad / impacto | Estado y medidas |
| --- | --- | --- |
| No terminar el chat del grupo antes de la entrega | Media / alto | Cerrado. El chat (PB-40) queda terminado y cerrado |
| Las mejoras fuera del plan quitan tiempo a las historias comprometidas | Media / medio | Abierto. Limitar las mejoras fuera del plan en el Sprint 4 |
| Pruebas E2E inestables en la CI | Media / medio | Abierto. Estabilizarlas en el Sprint 4 |

#### 3. Requisitos e issues

- **Requisitos completados en S3:** PB-27 a PB-32, PB-36, PB-38, PB-40 a PB-46 y PB-51.
- **Requisitos pendientes o bloqueados:** ninguno del Sprint 3.
- **Issues completadas:** todas las del milestone S3.
- **Bloqueos o dependencias:** ninguno.

#### 4. Retrospectiva de S3 y objetivos de S4

- **Qué ha ido bien:** se ha completado el compromiso más grande hasta la fecha (85 de 85 puntos), el trabajo ha avanzado de forma continua y el Quality Gate se ha mantenido en verde.
- **Qué mejorar:** cerrar la historia de mayor tamaño antes del último día, estabilizar las pruebas E2E y limitar las mejoras fuera del plan.
- **Acciones para S4:** definir las historias y las capturas antes de empezar y repartirlas entre las tres personas.

| Objetivo / tarea | Responsable | Fecha objetivo |
| --- | --- | --- |
| Añadir las historias nuevas del Sprint 4 | Todos | 20 de noviembre |
| Definir las capturas del Sprint 4 y repartir las historias | Todos | 22 de noviembre |

#### Acuerdos y cierre

- **Acuerdos:** se da por cerrado el Sprint 3 y se prepara el Sprint 4.
- **Próxima reunión:** miércoles, 25 de noviembre de 2026, de 19:00 a 20:00.

<a id="acta-2026-11-25"></a>
### Miércoles, 25 de noviembre de 2026 — 19:00–20:00

**Asistentes:** Adriana Sainz Sampedro, Berta Castillo Crespo y Daniel Blasco Labarta 
**Hito:** Seguimiento de S4 — práctica 5 (entrega: 3 de diciembre)

#### Orden del día

1. Asuntos de trámite.
2. Monitorización de riesgos.
3. Seguimiento de requisitos e issues completadas y pendientes.
4. Marcaje de objetivos para la semana siguiente.

#### 1. Asuntos de trámite

- **Temas tratados:**
  - El Sprint 3 se entregó con sus 85 puntos completados.
  - El 20 de noviembre se añadieron al Sprint 4 las historias nuevas (PB-57 a PB-70). El sprint incluye además el escaneo de tickets con OCR (PB-55), anotado anteriormente.
  - Seguimiento del Sprint 4: 23 de 79 puntos de historia cerrados, con bastante trabajo ya subido pendiente de cerrar.
  - Se han reducido las pruebas a lo esencial (PB-70).
- **Decisiones:**
  - Cualquier miembro puede gestionar el viaje, sin privilegios del creador (PB-62).
  - Cerrar las issues según se comprueba cada historia.

#### 2. Riesgos

| Riesgo | Probabilidad / impacto | Estado y medidas |
| --- | --- | --- |
| El Sprint 4 ha crecido con muchas historias nuevas | Alta / alto | Abierto. Reparto entre los tres y seguimiento del burndown |
| El OCR no lea bien fotos reales de tickets | Media / alto | Abierto. Preprocesado de la foto, aviso si no hay texto legible y pruebas con tickets reales |
| Al reducir las pruebas baje demasiado la cobertura | Media / medio | Mitigado. Sigue por encima del 75 % exigido |
| Las políticas RLS nuevas no estén aplicadas en Supabase | Media / alto | Abierto. Ejecutar los scripts SQL nuevos |

#### 3. Requisitos e issues

- **Requisitos completados:** portada del viaje (PB-53), notificaciones (PB-54), exportar la ruta (PB-58), pantalla de carga (PB-60), presupuesto restante (PB-61), permisos de los miembros (PB-62) e iconos de los sellos (PB-67).
- **Requisitos pendientes:** PB-47, PB-55 a PB-57, PB-59, PB-63 a PB-66 y PB-68 a PB-70.
- **Issues completadas:** las de las historias anteriores y sus subtareas.
- **Bloqueos o dependencias:** ninguno.

#### 4. Objetivos para la semana siguiente

| Objetivo / tarea | Responsable | Fecha objetivo |
| --- | --- | --- |
| Cerrar OCR, playlist, visualización y siguiente actividad (PB-55, PB-56, PB-68 y PB-69) | Adriana | 2 de diciembre |
| Cerrar eliminar cuenta, tareas pendientes y reabrir viaje (PB-47, PB-63 y PB-65) | Berta | 2 de diciembre |
| Cerrar mapa, galería, compartir, Wrap y pruebas (PB-57, PB-59, PB-64, PB-66 y PB-70) | Daniel | 2 de diciembre |

#### Acuerdos y cierre

- **Acuerdos:** terminar y cerrar todo el Sprint 4 antes de la entrega.
- **Próxima reunión:** miércoles, 2 de diciembre de 2026, de 19:00 a 20:00.

<a id="acta-2026-12-02"></a>
### Miércoles, 2 de diciembre de 2026 — 19:00–20:00

**Asistentes:** Adriana Sainz Sampedro, Berta Castillo Crespo y Daniel Blasco Labarta
**Hito:** Revisión final de S4 — práctica 5 (entrega: 3 de diciembre)

#### Orden del día

1. Asuntos de trámite.
2. Monitorización de riesgos.
3. Seguimiento de requisitos e issues completadas y pendientes.
4. Marcaje de objetivos para la semana siguiente.
5. Presentación.

#### 1. Asuntos de trámite

- **Temas tratados:**
  - Revisión final del Sprint 4 antes de la entrega del 3 de diciembre.
  - El burndown de S4 llega a cero: 79 de 79 puntos de historia completados.
  - La CI de Backend y Frontend está en verde.
  - Adriana no va a estar presencialmente en la presentación
- **Decisiones:**
  - Se entrega el Sprint 4 con todas sus historias cerradas.
  - Se acuerda que se conecte de forma telemática.

#### 2. Riesgos

| Riesgo | Probabilidad / impacto | Estado y medidas |
| --- | --- | --- |
| Quedar historias del Sprint 4 sin cerrar | Media / alto | Cerrado. No quedan issues abiertas |
| Fallos que solo aparecen en un móvil real | Media / medio | Abierto. Pasar la prueba de humo en Android con la versión desplegada |
| Scripts SQL sin aplicar en Supabase | Media / alto | Abierto. Comprobar que están todos ejecutados antes de la entrega |

#### 3. Requisitos e issues

- **Requisitos completados en S4:** PB-47, PB-53 a PB-70.
- **Requisitos pendientes o bloqueados:** ninguno.
- **Issues completadas:** todas las del milestone S4.
- **Bloqueos o dependencias:** ninguno.

#### 4. Objetivos para la semana siguiente

| Objetivo / tarea | Responsable | Fecha objetivo |
| --- | --- | --- |
| Preparar la presentación | Todos | 4 de diciembre |

#### 5. Presentación
Se hace una prueba de sonido, se ensaya la presentación en el aula en la que se hará y se comprueba que la comunicación telemática sea fluida.

#### Acuerdos y cierre

- **Acuerdos:** se da por terminado el desarrollo del Sprint 4. Se divide la presentación y se preparan las diapositivas.
- **Próxima reunión:** miércoles, 9 de diciembre de 2026, de 19:00 a 20:00.

<a id="acta-2026-12-09"></a>
### Miércoles, 9 de diciembre de 2026 — 19:00–20:00

**Asistentes:** Adriana Sainz Sampedro, Berta Castillo Crespo y Daniel Blasco Labarta
**Hito:** Cierre y retrospectiva de S4

#### Orden del día

1. Asuntos de trámite.
2. Monitorización de riesgos.
3. Seguimiento de requisitos e issues completadas y pendientes.
4. Marcaje de objetivos para la semana siguiente y retrospectiva de S4.

#### 1. Asuntos de trámite

- **Temas tratados:**
  - Cierre del Sprint 4, entregado el 3 de diciembre.
  - Retrospectiva del sprint y repaso del proyecto.
- **Decisiones:**
  - Se da por cerrado el Sprint 4.

#### 2. Riesgos

| Riesgo | Probabilidad / impacto | Estado y medidas |
| --- | --- | --- |
| Issues cerradas sin comentario de cierre | Media / medio | Abierto. Completar los comentarios con la plantilla de cierre |
| Fallos que solo aparecen en un móvil real | Media / medio | Abierto. Repetir la prueba de humo |

#### 3. Requisitos e issues

- **Requisitos completados:** todos los de los sprints S1 a S4.
- **Requisitos pendientes o bloqueados:** ninguno.
- **Issues completadas:** todas; no queda ninguna abierta.
- **Bloqueos o dependencias:** ninguno.

#### 4. Retrospectiva de S4 y objetivos siguientes

- **Qué ha ido bien:** se completaron los 79 puntos pese a las historias añadidas al empezar el sprint, la CI terminó en verde y las pruebas quedaron reducidas a lo esencial con la cobertura por encima del 75 %.
- **Qué mejorar:** cerrar las issues a medida que se termina cada historia y no juntas al final, escribir siempre el comentario de cierre y repartir el trabajo a lo largo del sprint.

| Objetivo / tarea | Responsable | Fecha objetivo |
| --- | --- | --- |
| Completar los comentarios de las issues cerradas | Todos | 16 de diciembre |


#### Acuerdos y cierre

- **Acuerdos:** se cierra el Sprint 4 y el equipo se centra en la documentación.