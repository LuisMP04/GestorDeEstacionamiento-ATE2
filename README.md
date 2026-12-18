# GestorDeEstacionamiento-ATE2
Este es el repositorio del proyecto para la materia de Tecnologías Emergentes para el Desarrollo de Soluciones

## Problemática y objetivo
El estacionamiento de la FCQI de la UABC presenta problemas de saturación, llegando a ser complicado encontrar un lugar disponible en ciertos horarios, lo que provoca que los alumnos tengan que recurrir a buscar espacio disponible en otros estacionamientos lejos de su facultad.

El objetivo de este proyecto es desarrollar una solución apoyada en inteligencia y algoritmos de optimización que permita encontrar una distribución eficiente de los automóviles en el estacionamiento de la facultad.

### Justificación
Este proyecto busca solucionar una problemática cotidiana mediante el uso de tecnologías emergentes, a través de la combinación de algoritmos de optimización e inteligencia y visión artificial se busca analizar escenarios actuales y encontrar alternativas que mejoren la organización del estacionamiento para asi lograr una mejor experiencia universitaria para los alumnos, docentes y personal administrativo.

## Funcionalidades principales
| Nombre | Descripción | Usuario que la utilizará | Necesidad que atiende | Prioridad | Clasificación |
|---|---|---|---|---|---|
| Visualización del estacionamiento. | Mostrar un mapa visual con los espacios ocupados y disponibles. | Alumnos, docentes y personal administrativo. | Conocer la disponibilidad de espacios. | Alta. | Indispensable. |
| Asignación y guía hacia el cajón de estacionamiento. | Despliega el mapa del estacionamiento y muestra la ruta hacia el cajón disponible. | Alumnos, docentes y personal administrativo. | Reduce el tiempo perdido dando vueltas dentro del estacionamiento buscando un lugar libre. | Alta. | Indispensable. |
| Consulta de horarios con menor saturación de asistencia. | Permite revisar el pronóstico de afluencia por día y hora de la semana para saber en qué momentos habrá mayor o menor disponibilidad de lugares. | Alumnos, docentes y personal administrativo. | Planificar la hora de llegada a la facultad para evitar filas prolongadas, no tener que llegar demasiado temprano y prevenir retrasos en clases. | Alta. | Importante. |
| Alertas de cupo lleno y estacionamientos alternos. | Envía avisos automáticos al usuario cuando el estacionamiento alcanza su máxima capacidad y se encarga también de mostrar estacionamientos cercanos con disponibilidad. | Alumnos, docentes y personal administrativo. | Evitar esperas innecesarias afuera del estacionamiento que no cuenta con capacidad disponible. | Media. | Importante. |
| Filtrado de cajones por cercanía. | Filtra los espacios libres en el mapa según sea su distancia más cercana al aula que el usuario vaya a ingresar. | Alumnos, docentes y personal administrativo. | Encontrar el cajón más cercano al aula a atender. | Baja. | Complementaria. |

## Stack tecnológico
| Área | Stack inicial |
|---|---|
| Frontend | HTML + CSS + JavaScript |
| Diseño | Bootstrap |
| Mapa | SVG |
| Backend | Python + FastAPI |
| Base de datos | PostgreSQL + SQLAlchemy |
| Tiempo real | WebSockets |
| Simulación | SimPy |
| Gráficas | Chart.js |
| Versionamiento | GitHub |

## Arquitectura del sistema
La arquitectura inicial propuesta es la siguiente:
![Arquitectura del sistema](assets/Diagrama%20de%20componentes.jpeg)

## Integrantes y usuarios
El proyecto será desarrollado por:
  - González Sánchez Ricardo (**ricardogsz**)
  - Mellín Pineda Luis Ernesto (**LuisMP04**)
  - Moreno López Yamir Exel (**Excelmoreno**)

## Enlace al proyecto en Figma
https://www.figma.com/design/kweVb5XY6oCS7WAmTSqAg6/Sin-t%C3%ADtulo?node-id=0-1&t=q3AZuTWrS922gHhp-1
