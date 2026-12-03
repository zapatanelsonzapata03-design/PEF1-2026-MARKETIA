# MarketIA — análisis de viabilidad para emprendedores

> **En una frase:** MarketIA es una propuesta de herramienta digital que ayuda a emprendedores y microempresarios de Cochabamba a evaluar una idea de negocio mediante cálculos de costos y punto de equilibrio, análisis FODA y estimación de demanda, con resultados claros en español y bolivianos.

## El proyecto en 30 segundos

| Pregunta | Respuesta |
|---|---|
| ¿Qué problema atiende? | Muchos emprendedores toman decisiones sin un análisis sencillo de costos, demanda, riesgos y viabilidad. |
| ¿A quién ayuda? | A personas que planifican iniciar o evaluar un negocio de comercio o servicios en Cochabamba. |
| ¿Qué ofrece? | Un análisis organizado con datos del negocio, cálculos financieros básicos, FODA y estimación de demanda. |
| ¿Qué resultado entrega? | Un informe comprensible para apoyar la decisión de continuar, ajustar o revisar la idea de negocio. |
| ¿En qué contexto? | Cochabamba, Bolivia; idioma español y moneda bolivianos (BOB). |

## ¿Cómo funcionaría?

1. **Ingreso de información:** el emprendedor completa un formulario con datos de su idea de negocio.
2. **Cálculos:** el sistema estima costos, ingresos y punto de equilibrio mediante fórmulas definidas.
3. **Análisis:** organiza fortalezas, oportunidades, debilidades y amenazas (FODA), y presenta una estimación de demanda con sus supuestos identificados.
4. **Resultado:** muestra un informe que ayuda al usuario a comprender la situación de su negocio.

**Flujo resumido:** Datos del negocio → Cálculos → FODA y estimación de demanda → Informe de viabilidad.

## Objetivo general

Desarrollar una herramienta que genere para un negocio de Cochabamba un informe de viabilidad con FODA, demanda, costos y punto de equilibrio en menos de cinco minutos y a un costo accesible. Los indicadores se detallan en [objetivos del proyecto](docs/02-requisitos/objetivos.md).

## Alcance inicial (MVP v1.0)

**Incluye:**
- Formulario para registrar información del negocio.
- Cálculos fijos de costos y punto de equilibrio.
- Análisis FODA.
- Estimación de demanda con IA, identificando claramente los resultados generados y sus supuestos.
- Informe en pantalla.

**No incluye inicialmente:** cuentas e inicio de sesión, pagos, aplicación móvil nativa, cobertura fuera de Cochabamba, búsqueda automática de competencia, versión para asesores, historial, panel administrativo, otros idiomas ni generación propia de PDF. Los planes de pago del informe son una proyección futura.

Detalle: [alcance y requisitos del MVP](docs/02-requisitos/alcance-mvp-y-requisitos.md).

## Retroalimentación académica reciente

El equipo informa que el jueves 26 de noviembre de 2026 recibió en persona un visto bueno verbal del docente: señaló que el proyecto estaba interesante, aunque tenía algunas observaciones. También recomendó trabajar en dos aspectos: (1) analizar resultados de votaciones, como votos, participación y abstención; y (2) utilizar datos electorales de otros países o de elecciones departamentales como complemento contextual de la investigación.

**Cómo se incorporará:** se buscarán fuentes oficiales, se compararán procesos y territorios cuando los datos sean compatibles y se presentarán tablas, porcentajes y gráficos con su interpretación. Estos datos servirán como contexto territorial y estadístico; no se tomarán como una medición directa de la demanda de un negocio. Esta retroalimentación se registra como orientación verbal y no como autorización escrita ni aprobación final.

El registro detallado está en [Acta 01](docs/actas/acta-01-ratificacion.md).

## Problema y justificación

Mucha gente en Cochabamba inicia o evalúa un negocio sin saber cuánto necesita vender para cubrir sus costos o qué riesgos debería considerar. Un estudio profesional de viabilidad puede resultar costoso o demorar, por lo que MarketIA busca reunir análisis básicos en un solo informe accesible.

Las cifras de fracaso e informalidad citadas en el informe requieren revisión y delimitación. La cifra de microempresas informales atribuida a López Castro et al. (2026) no coincide con la fuente y queda pendiente de corrección. Ver [referencias](docs/01-proyecto/referencias.md).

## Tecnologías candidatas

Python + FastAPI, React, PostgreSQL y un modelo de lenguaje vía OmniRoute (piloto), sujetos a validación de viabilidad y autorizaciones correspondientes. Ver [arquitectura inicial](docs/03-arquitectura/arquitectura-inicial.md) y [diseño y viabilidad técnica](docs/03-arquitectura/seccion-6-diseno-viabilidad-tecnica.md).

## Equipo

| Integrante | Rol propuesto |
|---|---|
| Alex Vásquez Pérez | Coordinación del proyecto |
| Nelson Zapata Jiménez | Motor de cálculos y evaluación de IA |
| Cristián García Bustamante | Interfaz y calidad |

Horas, reuniones y flujo de trabajo: [roles y acuerdos](equipo/roles-y-acuerdos.md).

El [tablero de Trello de MarketIA](docs/07-evidencias/tablero-trello-marketia.md) incluye un [enlace de invitación para observarlo](https://trello.com/invite/b/6adae6323692211b8f10f761/ATTI14406b1bb31e10484325c7061f29c5d5B9A3E9FB/marketiaa) y una captura; la cobertura completa de tareas sigue pendiente.

## Estado y próximos pasos

Actualizado el **3 de diciembre de 2026**. El equipo ha informado un visto bueno verbal del docente y una recomendación de ampliar la investigación con datos electorales. El alcance exacto de cualquier autorización para desarrollar o realizar pruebas debe confirmarse por separado.

- [ ] Completar y validar el Acta 01 con los tres integrantes.
- [ ] Precisar las observaciones del docente y el alcance de su visto bueno verbal.
- [ ] Reunir datos oficiales de resultados de votación, participación y abstención.
- [ ] Analizar y comparar resultados electorales de procesos seleccionados, incluyendo elecciones departamentales y/o de otros países.
- [ ] Incorporar los hallazgos como contexto estadístico complementario, explicando sus límites y su relación con MarketIA.
- [ ] Corregir y revisar independientemente las referencias del informe.
- [ ] Completar fichas de entrevistas y consentimientos correspondientes.
- [ ] Obtener dos cotizaciones reales de proveedores.
- [ ] Revisar los 10 casos de fórmulas por una segunda persona.
- [ ] Validar la viabilidad de OmniRoute únicamente con la autorización correspondiente.
- [ ] Completar la cobertura de tareas, responsables, fechas y verificación de la protección de main.

**Importante:** el visto bueno verbal informado no se interpreta automáticamente como autorización para iniciar desarrollo, pruebas técnicas con servicios externos o entrevistas. Confirmar esos permisos antes de realizar las actividades que los requieran.

## Documentación del proyecto

1. [Resumen del problema y referencias](docs/01-proyecto/resumen-del-problema.md).
2. [Decisiones D1 a D16 y estado de ratificación](docs/decisiones.md).
3. [Requisitos, alcance del MVP y objetivos](docs/02-requisitos/alcance-mvp-y-requisitos.md).
4. [Arquitectura, datos, seguridad y pruebas](docs/03-arquitectura/arquitectura-inicial.md).
5. [Planificación, sprints y riesgos](docs/04-planificacion/plan-desarrollo-y-riesgos.md).
6. [Plan y resultados de validación estadística](docs/05-estadistica/plan-validacion.md).
7. [Evidencias: entrevistas, cotizaciones y organización](docs/07-evidencias/README.md).
8. [Auditoría: cuestionario de 52 preguntas](docs/06-auditoria/cuestionario-aprobacion.md), [respuestas razonadas](docs/06-auditoria/respuestas-cuestionario.md) y [revisión preliminar](docs/06-auditoria/revision-preliminar-2026-10-23.md).
9. [Diseño de interfaz](docs/03-arquitectura/wireframe-borrador.md), [revisión de fórmulas](docs/03-arquitectura/revision-formulas-borrador.md) y [viabilidad técnica](docs/03-arquitectura/seccion-6-diseno-viabilidad-tecnica.md).
10. [Acta 01](docs/actas/acta-01-ratificacion.md), [preparación](docs/09-preparacion.md) y [accesos y hosting](docs/09-accesos-y-hosting.md).

## Hitos registrados

| Fecha | Hito previsto |
|---|---|
| Sábado 24 de octubre de 2026 | Presentación en clase |
| Martes 24 de noviembre de 2026 | Sistema integrado |
| Sábado 19 de diciembre de 2026 | Entrega final prevista |

Las fechas anteriores deben actualizarse si el cronograma del curso cambió.

## Archivos para asistentes de IA

.clinerules y .github/copilot-instructions.md contienen instrucciones para asistentes de IA que trabajen con este repositorio. Las decisiones ratificadas se registran en docs/decisiones.md; una propuesta no ratificada no debe presentarse como acuerdo.
