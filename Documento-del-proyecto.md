El documento del proyecto debe ser un documento que sintetice los 
aspectos del proyecto elegido para su desarrollo con respecto a los 
temas vistos en clases.

Debe tener claramente identificados los nombres y apellidos de cada 
componente, grupo al que pertenecen (1, 2, o 3 mañana o tarde), curso 
académico, nombre del proyecto (seguir la política de nombres). Use este
 <a class="internal present" href="https://github.com/EGCETSII/Entregables/wiki/Modelo-de-portada">modelo de portada</a>
 para el documento del proyecto y alójelo en su repositorio o en otro 
sitio accesible y que tenga posibilidad de verse el último momento de 
edicación. Puede usar el repositorio del proyecto usando para ello el 
lenguaje de <a href="https://guides.github.com/features/mastering-markdown/">markdown</a> que ofrece github. En todo caso, debe ser un documento elaborado en formato [wiki].</p>

Será un documento presentado de manera profesional guardando la forma
 en los estilos y contenidos y con el máximo nivel de rigor académico y 
profesional.

Tenga en cuenta los siguientes aspectos:
<ul>
<li>Siempre diferencie claramente las secciones y subsecciones y para 
ello use etiquetas de encabezado como las que se disponen en los 
lenguajes tipo <em>markdown</em>
</li>
</ul>

# Apartados del documento

El documento del proyecto tendrá (al menos) que sintetizar los siguientes apartados:

## Indicadores del proyecto(<em>debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces</em>)

Miembro del equipo | Horas | Commits | LoC | Test | Issues | Work Item | Dificultad
-- | -- | -- | -- | -- | -- | -- | --
Apellidos, nombre | HH | XX | YY | ZZ | II | Descripción breve | H/M/L
Apellidos, nombre | HH | XX | YY | ZZ | II | Descripción breve | H/M/L
Apellidos, nombre | HH | XX | YY | ZZ | II | Descripción breve | H/M/L
TOTAL | tHH | tXX | tYY | tZZ | tII | Descripción breve | H (X)/M(Y)/L(Z)


La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:
<ul>
<li>Horas: número de horas empleadas en el proyecto</li>
<li>Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos</li>
<li>LoC (líneas de código): solo contar las líneas producidas por el 
equipo y no las que ya existían o las que se producen al incluir código 
de terceros</li>
<li>Test: solo contar los test realizados por el equipo nuevos</li>
<li>Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo</li>
<li>Work Item: principal WI del que se ha hecho cargo el miembro del proyecto</li>
<li>Dificultad: señalar el grado de dificultad en cada caso. Además, en 
los totales, poner cuántos se han hecho de cada grado de dificultad 
entre paréntesis.</li>
</ul>

# Integración con otros equipos

Durante el desarrollo del proyecto se ha llevado a cabo una integración activa con otros equipos de trabajo, con el objetivo de fomentar la coherencia funcional del sistema, la reutilización de trabajo y la alineación en criterios de calidad, especialmente en lo relativo a Working Items (WI) y pruebas asociadas.

## [Weather-Hub-2](https://github.com/weather-hub/weather-hub-2)

### Descripción de la integración

El equipo **weather-hub-1** (nuestro equipo) ha mantenido una integración directa y continua con el equipo **weather-hub-2**. Esta integración se ha basado en el intercambio y compartición de Working Items (WI) entre ambos equipos.

Ambos grupos han trabajado sobre un conjunto común de WI, lo que ha implicado que:

- Los requisitos funcionales definidos en los WI fueran compartidos y entendidos de forma homogénea por ambos equipos.
- Los criterios de aceptación y los escenarios de uso estuvieran alineados.
- Los tests asociados a dichos WI fueran también compartidos, reutilizados o adaptados entre ambos repositorios, garantizando así un nivel de calidad consistente en las distintas implementaciones.

### Motivo de la integración

El principal motivo de esta integración ha sido **ampliar las funcionalidades de Weather Hub** mediante una colaboración estrecha entre equipos, asegurando a su vez la coherencia funcional y de calidad entre las distintas partes del sistema desarrolladas por equipos diferentes, evitando duplicidades, divergencias en los requisitos y discrepancias en el comportamiento esperado.
### Lugar en el que se ha dado la integración

La integración se ha materializado principalmente en:

- La definición y seguimiento de los **Working Items compartidos**.
- El uso coordinado de los **repositorios Git** y sus respectivas **issues**.
- La alineación en los **tests automatizados**, de manera que un WI validado por un equipo pudiera ser considerado válido también para el otro.

Esta forma de trabajo ha permitido una **colaboración efectiva entre equipos**, favoreciendo una visión global del sistema y facilitando la integración futura de componentes en un entorno común de producción.

 ##  Resumen ejecutivo (800 palabras aproximadamente)

Se sintetizará de un vistazo lo hecho en el trabajo y los datos fundamentales. Se usarán palabras para resumir el proyecto presentado.

##  Descripción del sistema (1.500 palabras aproximadamente)

Se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto.

##  Visión global del proceso de desarrollo (1.500 palabras aproximadamente)

Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente.

###  Entorno de desarrollo (800 palabras aproximadamente)

Debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí.

###  Ejercicio de propuesta de cambio

Se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto.

### Conclusiones y trabajo futuro

Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega