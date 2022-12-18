### Indicadores del proyecto
Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Cabezas Villalba, Juan Pablo](https://github.com/juacabvil) | 60 | 14 | 419+ 115- | 6 | 4 | Importación del Censo 
[Martínez Jaén, Javier](https://github.com/javmarjae) | 60 | 20 | 318+ 131- | 2\* | 0 | Autenticación por Correo Electrónico 
[Moreno Calderón, Álvaro](https://github.com/alvmorcal1) | 60 | 14 |  421+ 70- | 6 | 1 | Voto por Preferencia
[Soto Santos, Pedro Luis](https://github.com/plss12) | 60 | 13 |  690+ 244- | 9 | 2 | Ley D'Hont | 
**TOTAL** | 240  | 61 | 1848+ 560- | 23 | 7 |

### Integración con otros equipos
* [decide-part-villanueva-de-trabuco-1](https://github.com/Villanueva-del-Trabuco-EGC/decide-part-1): Los dos grupos tienen sus repositorios correspondientes villanueva del trabuco 1 y 2 donde desarrollarán las funcionalidades dentro de sus repositorios por ramas y luego subirán dichos cambios a los repositorios ya comentados y al repositorio general [villanueva del trabuco](https://github.com/Villanueva-del-Trabuco-EGC/decide). Los miembros del equipo trabajaremos en ramas individuales donde se desarrollarán las tareas que se han asignado.

## Resumen ejecutivo
Por parte del grupo decide-part-2: se ha añadido la opción de registrarse como usuario de decide, usuario que podrá votar si se añade al censo, vía correo electrónico; importar censo a través de ficheros de datos tales como csv, datos que se cargan automáticamente como usuarios que pueden votar; crear una votación con escaños y poder votar, visualizando finalmente los datos según la Ley D'Hont; y la posibilidad de crear una votación por preferencia, donde el votante no selecciona una opción, sino que establece una prioridad sobre ellas, pudiendo finalmente visualizarlas de una forma diferente a las votaciones al uso.

\* *En el incremento de Autenticación por Correo Electrónico hubo que cancelar diversos tests que se crearon con Locust. La idea era poder ver la capacidad de carga de la página de registro, pero tras consultarlo en el Seguimiento de Teoría del M3 se tuvo que descartar. El problema radicaba en la utilización de los servicios de Google, ya que tras realizar cierta cantidad de peticiones la dirección de email se bloqueaba y dejaba de funcionar. Por tanto, para solucionar este problema, nos veíamos obligados a pagar una mensualidad a Google para poder mandar una cantidad de peticiones razonable como para realizar pruebas sin que la dirección de correo fuera anulada.*

### Descripción del sistema
Decide está compuesto por varios subsistemas que pueden funcionar de manera aislada, estos subsistemas se conectan entre sí para crear el sistema Decide. El conjunto de subsistemas y el propio sistema principal tienen definida una API la cuál puede ser consumida.

A continuación se hablará de cómo el subsistema de Autenticación verifica que solo accedan los usuarios permitidos, el de Censo determina quién puede y quién no votar en cada votación, las votaciones se manejan con el subsistema de Votaciones, la Cabina de Votación permite votar usando una interfaz, estos votos se almacenan de forma cifrada usando el sistema de Almacenamiento de Votos, los recuentos se llevan a cabo con el sistema MixNet, estos votos se procesan con el sistema de PostProcesado, que transforma los resultados en algo más visual y por último estos resultados se muestran usando el subistema de Visualización de Resultados.

Finalmente se enumerarán los cambios realizados por el part 2.

#### Autenticación
Decide es una aplicación para votar de manera online, algo básico es la autenticación de los usuarios. Es fundamental ofrecer un buen servicio a la hora de iniciar sesión, pero a su vez es importante no poner las cosas especialmente difíciles, la aplicación por defecto permite iniciar sesión con un usuario y una contraseña.

Nuestro equipo además pensó adecuado facilitar la capacidad de registro del sistema, de esta forma se ha implementado un registro vía correo electrónico, un usuario introduce su correo, la contraseña que quiere en el sistema y el usuario, entonces recibe un correo electrónico con un enlace al cuál debe ir para verificar su cuenta, y a partir de entonces iniciar sesión con ella. De esta forma se añade un paso extra de seguridad pero a la vez simpleza al sistema.

#### Censo
Una vez que un usuario ha iniciado sesión, es importante determinar dónde puede y dónde no puede votar, es necesario un sistema que prohíba o permita el voto en una votación concreta, aquí entra el subsistema Censo, cada votación tiene un censo asociado, una cantidad de usuarios que pueden votar.

El sistema con el que se añade un censo a decide es muy rudimentario, a mano, dentro de la interfaz de administración de Django, se añade uno a uno el id del usuario e id de votación, si en una votación tienen que votar 1000 personas, hay que añadir las 1000 a mano. 

Nuestro equipo ha desarrollado la capacidad de importar, es decir, leer, ficheros de tipo csv y similares en los cuáles están los datos de los votantes. Accediendo a la funcionalidad, tras crear una votación y con varios golpes de ratón, se pueden agregar 1000, 10000, o la cantidad de usuarios que se necesiten a una votación concreta.

#### Votaciones
Una votación está compuesta por preguntas, y la relación usuarios/votación es lo que antes hemos denominado censo.

En un principio una votación era algo simple, con las adiciones del grupo part 2, ahora en una votación se pueden establecer un número de escaños y un mínimo de porcentaje de representación, que se usará para aplicar la ley D'Hont. Además se puede establecer que un conjunto de preguntas sean de tipo *multioption*, esto es, votación por preferencia.

Es decir, ahora en el sistema de votación también se guardan y se usan más adelante para votar y visualizar, datos extra que facilitan la aplicación de la Ley D'Hont y la votación por preferencia. La Ley D'Hont utiliza la votación clásica, y a los resultados les aplica una serie de cálculos para obtenerlos de una forma más similar a unas elecciones políticas. La votación por preferencia te permite establecer un orden a todas las respuestas de una pregunta, orden el cuál se tendrá en cuenta a la hora de sacar los resultados y determinar qué respuesta es más popular entre los votantes.

#### Cabina de Votación
La cabina de votación es una interfaz básica donde se elige la respuesta que mejor se adapta a tus gustos o, en caso de la votación por prioridad, se establece el orden de tus gustos.

No es más que una interfaz que hace uso de las votaciones, preguntas, censo y autenticación y las dota de sentido y coherencia.

#### Almacenamiento de Votos
Una vez se ha votado se puede decidir terminar la votación y almacenar estos votos, a la hora de almacenar entra en juego el subsistema Almacenamiento de Votos. Los votos además se almacenan cifrados, utilizando concretamente el algoritmo de ElGamal, cuando una persona vota, este voto se envía a la base de datos ya cifrado, nadie puede saber la elección del votante.

Un voto almacenado tiene un ID del votante, un ID de la votación, un valor a y un valor b, estos dos últimos valores se generan usando el algoritmo de cifrado y son números muy grandes que no dan información sobre la votación.

La tarea de Votación por Preferencia ha modificado de manera leve la forma en que se almacenan votos, ya que en lugar de guardar la opción correspondiente a lo que eligió el usuario, se guarda un número que determina el orden de prioridad de las respuestas, este número se cifra de igual forma que los votos tradicionales.

#### Recuento/MixNet
El Recuento se lleva a cabo usando la funcionalidad Tally de decide, como se ha comentado anteriormente, decide cifra los votos justo al votar, de forma que nadie puede ver los resultados de manera directa, ni siquiera robando la base de datos.

Al hacer un recuento de los resultados se necesitan los votos de vuelta, sin cifrar, aquí entra en juego el MixNet, este subsistema se puede entender como una red de ordenadores que generan una clave compartida a la hora de cifrar los datos y qué, a la hora de hacer el recuento se vuelven a poner de acuerdo para descifrarlos.

Estos datos sin cifrar nunca se guardan en la base de datos, más bien son tratados de forma directa por el siguiente subsistema, el Post-Procesado.

#### Post-Procesado
El Post-Procesado se encarga de recibir los datos sin cifrar y contarlos para obtener unos resultados. En una votación concreta se obtiene la cantidad de veces que fueron votadas cada una de las respuestas y de esa forma se calcula el total de esa respuesta.

Con la adición de la Ley D'Hont, el Post-Procesado detecta si la votación tiene más de 0 escaños, y en ese caso determina que hay que procesarla como una votación usando la implementación de la Ley D'Hont.

En el caso de las preguntas con prioridad, el sistema de Post-Procesado detecta si una pregunta es de tipo *multioption*, en caso afirmativo recibe los votos como una cadena de enteros, donde en cada posición hay un número, ese número representa a la respuesta homónima y la posición determina la prioridad, siendo la posición 0 la más prioritaria y la última la menos. A la hora de calcular los resultados, se suman las posiciones de cada respuesta en cada votación, de esta manera la respuesta más prioritaria es la que tiene un valor menor. Finalmente se crea un diccionario dónde las claves son las respuestas y los valores son la puntuación de cada una, se ordena el diccionario en base a los valores y se obtiene el orden de prioridad.

#### Visualización de Resultados
El subsistema de visualización de resultados utiliza el recuento del Post-Procesado y muestra los resultados en función del tipo de votación.

* Si la votación fue la básica de decide, no hace nada nuevo, muestra cada opción y la cantidad de veces que fue elegida.

* Si la votación fue usando la Ley D'Hont, muestra unos resultados diferentes fruto de aplicar dicha ley, los propios resultados comentan cómo deben ser interpretados, la cantidad de escaños y el porcentaje mínimo de representación.

* Si la votación fue usando Votación por Preferencia, se nos mostrará una tabla con cada respuesta y al lado el número correspondiente a la preferencia de esa respuesta.

#### Cambios Realizados
Los cambios realizados por decide-part-villanueva-del-trabuco-2 son:
 * Importación del Censo.
 * Autenticación por Correo Electrónico.
 * Voto por Preferencia.
 * Ley D'Hont.

### Visión global del proceso de desarrollo
A continuación, reflejamos todo el proceso de desarrollo descrito anteriormente mediante un ejemplo práctico de propuesta de cambio al sistema:

En primer lugar, al encontrar una propuesta de cambio al sistema, en principio por alguien perteneciente a alguno de los dos equipos de desarrollo, esta se debate entre ambas parts mediante la celebración de una reunión acordada previamente entre todos los miembros. Durante el debate se presenta el cambio, se discute su impacto en el proyecto y las ventajas/desventajas de su aplicación.

Una vez se apruebe mediante votación con mayoría simple, el cambio en sí deberá ser documentado y añadido a la primera de las herramientas que vamos a mencionar, GitHub Projects:

En GitHub Projects tenemos un tablero con las tareas a realizar con 4 secciones; “TO DO”, “IN PROGRESS”, “IN REVIEW”, “DONE”, en la que se asocia cada tarea a su responsable y se va actualizando el estado de esta según avanza. Esto ha facilitado al grupo tener una visión más amplia sobre el estado general del proyecto, tanto de su part como la del otro grupo. La nueva tarea se añade a la columna “TO DO” y se asocia a un desarrollador, que será el encargado de realizar la tarea en sí.

A continuación se crea la rama específica para la tarea, dentro del repositorio del part al que pertenezca el encargado de la tarea. Esta rama tendrá el nombre siguiente: tarea-nueva/uvus, cambiando ”tarea-nueva” por un nombre que represente bien el cambio y “uvus” por el uvus del encargado. En dicha rama solo debería trabajar dicho encargado, aunque en casos excepcionales, podrán hacerlo otros miembros del equipo.

A partir de entonces, el encargado debe desarrollar los cambios pertinentes en el sistema para satisfacer el cambio propuesto, subiendo sus cambios periódicamente a su rama e integrándose con la rama master del repositorio.

Para poder desarrollar una característica, el miembro del grupo descargará la rama correspondiente a su versión local del repositorio git. A continuación, abrirá el directorio de trabajo de la rama o bien mediante comandos git “git checkout” o bien, mediante la propia interfaz del VSCode.

Una vez se termine la funcionalidad, se procederá a hacer un commit “atómico”, donde se incluirá únicamente los cambios pertinentes para realizar el cambio que quiere realizar.

Alternativamente, si el cambio no es de código sino de archivos de configuración, se puede realizar el cambio sobre la rama desde VSCode en la web. para abrir VSCode en la web, simplemente se siguen los siguientes pasos:

1. Diríjase a la rama apropiada del repo.
2. En la página principal de la rama del repo, pulse sobre el botón “.” de su teclado.
3. A continuación, espere a que se cargue completamente la interfaz web.
4. Si se necesita de algún plugin de VSCode, puede buscar en la tienda de extensiones de code por si es compatible la que necesita.

Una vez finalizados los cambios necesarios en local, el encargado debe terminar de subir los últimos cambios a su rama y seguidamente crear una pull request hacia master, donde se integran sus cambios con las demás funcionalidades del sistema.

Desde master se van creando periódicamente pull requests para ir integrando los cambios con los del otro part. Los cambios desarrollados para satisfacer la nueva tarea deben pasar los workflows definidos en el repositorio.

Se han utilizado las GitHub Actions para poder realizar diversas tareas. En concreto, hemos definido dos archivos de workflow en el repositorio que realizan diversos jobs:

* El primer archivo ejecuta con varias versiones de Python y PostgreSQL los tests definidos en el proyecto DJango.

* Este archivo además analiza el código de forma estática con una herramienta web llamada Codacy. Este análisis en principio está configurado en la acción para que se ejecute en todas las ramas, pero en Codacy también podemos configurar las ramas en las cuales nos interesa conocer los tests.

* Finalmente el último está diseñado para que compile una imagen Docker siguiendo las instrucciones del Dockerfile incluido y que una vez lo compile satisfactoriamente lo suba a DockerHub, un repositorio oficial de imagenes Docker donde los usuarios podrán descargar cualquier imagen (incluida la subida anteriormente) ejecutando docker pull o docker run, por ejemplo.

Además, el encargado de la tarea debe generar tests que comprueben el correcto funcionamiento de la funcionalidad añadida. En función de la tarea que estemos tratando, el diseño de los tests debe seguir uno de los siguientes patrones:

* Particiones equivalentes (equivalent partitioning)
Se divide el espacio de prueba en clases equivalentes.
Las particiones deben ser disjuntas.
Inconveniente: rápida explosión.

* Valores límite (boundary analysis)
Según esta técnica los errores en los programas suelen estar en los valores límites de las entradas de un programa.
Se prueban los valores límite de las particiones equivalentes en caso de haberlas.

* Combinaciones: par-wise, n-wise
Pairwise testing (también 2-wise testing). Es un método dentro de los llamados “combinatorios” que propone hacer pruebas sobre todas las posibles combinaciones de 2 parámetros de entrada.
La hipótesis que maneja es que la mayoría de los errores son debidos a errores en un parámetro de entrada, la siguiente es la combinación de pares de parámetros de entrada, etc.

* Errores conocidos (error guessing)
Errores comunes según nuestra experiencia.
Ejemplo: cuándo se almacena un voto se puede almacenar con el mismo ID.

* Cobertura CRUD
Para cada elemento persistente, se prueban todas sus operaciones CRUD.
Cada caso de prueba comienza por una C, seguida por todas las U y se termina por una D.
Tras cada C, U o D, se ejecuta una R que nos sirve de oráculo.

Estos tests podrán ser tests unitarios, tests de carga, tests de vistas o tests de modelos.

### Entorno de desarrollo
Para el desarrollo de este proyecto se usarán las siguientes herramientas:

##### SISTEMA OPERATIVO:
Linux

##### ENTORNO DE DESARROLLO INTEGRADO:
Microsoft Visual Studio Code

##### LENGUAJES DE PROGRAMACIÓN:
Python 3.8 y JavaScript

##### LENGUAJE DE MARCADO:
HTML

##### BASE DE DATOS:
Postgres

##### FRAMEWORKS:
Django 2 y Bootstrap 4

##### TESTING:
Selenium y Locust

##### NAVEGADORES WEB:
Chrome y Firefox

##### DESPLIEGUE:
Docker y Vagrant

En principio, como se recomienda en la asignatura, hemos decidido usar Linux como sistema operativo para el desarrollo de este proyecto, ya que es compatible con todos los programas y herramientas necesarios para esto, sobre todo con programas de despliegue como Docker o Vagrant.

Como entorno de desarrollo se decidió por unanimidad hacer uso del IDE de Microsoft Visual Studio Code, el cual por experiencias anteriores ha sido el más cómodo y el que menos problemas ha provocado.

Principalmente Decide es un proyecto basado en el framework de python, Django, el cual es un framework de código abierto centrado en el desarrollo web a través, basandose en el patrón Modelo-Vista-Controlador. Esta tecnología permitió a los creadores de Decide crear los módulos anteriormente descritos y poder unificar e integrar estos en una web, por ello la mayoría de nuestros incrementos son funcionalidades desarrolladas en Python. 

Como base de datos para guardar todos los objetos de los modelos de este proyecto se usa postgres.

Por otro lado, en la parte web se usa HTML para crear las diferentes páginas de la web, acompañado del framework de Bootstrap el cual le proporciona funcionalidades esenciales, además de usar pequeños scripts dentro de este HTML para seleccionar el contenido que deseamos mostrar, para ello se hace uso del lenguaje de programación JavaScript.

Para el testeo del proyecto, además de pruebas unitarias, se usará Selenium, el cual es un conjunto de herramientas de automatización de pruebas software para navegadores web, estas se han usado para testear las vistas de las páginas web y comprobar el correcto funcionamiento de estas. También se ha usado Locust, el cual es una herramienta de pruebas de carga.

En cuanto a navegadores web, se usan Chrome y Firefox, los desarrolladores usan Firefox como navegador principal para la navegación por la web y Chrome está ligado a Selenium, el cual hace uso de este navegador para llevar a cabo sus pruebas de visualización y navegación.

A continuación se darán las instrucciones para descargar el proyecto decide y para saber como configurar y arrancar decide, todo esto desde el sistema operativo Linux.

* Descargue este proyecto ya sea desde él .zip de GitHub o clonándolo desde la terminal de Linux, en caso de tener instalado git, con git clone.

* Instale python con: sudo apt update && sudo apt upgrade -y sudo add-apt-repository ppa:deadsnakes/ppa -y sudo apt update sudo apt install python3.8 python3.8-dev python3.8-venv python3-pip postgresql libpq-dev -y

* Instale Chromium y sus drivers para el correcto funcionamiento de los tests con: sudo apt install chromium-browser chromium-chromedriver

* Crea un entorno virtual e instale las dependencias necesarias para el arranque de decide: python3.8 -m venv pyEnv source pyEnv/bin/activate cd decide python3.8 -m pip install -r requirements.txt

* Despues creamos y configuramos la base de datos de postgres con: sudo su - postgres -c /etc/init.d/postgresql restart sudo su - postgres -c psql -c "create user decide with password 'decide'" sudo su - postgres psql -c "create database decide owner decide"

* Se crea un local_settings local con: cd decide cp local_settings.gactions.py local_settings.py

* Se hace las migraciones necesarias para aplicar los cambios con: python3.8 ./manage.py migrate

* Se crea un superusuario para actuar como admin de la web con: python3.8 ./manage.py createsuperuser

* Se cargan los archivos de traducción con: django-admin compilemessages && django-admin makemessages

* Y ya estaría configurado todo para poder iniciar decide con: python3.8 ./manage.py runserver

### Ejercicio de propuesta de cambio
Para este apartado vamos a usar un ejemplo de propuesta de cambio.

* Propuesta de cambio: Cambiar base de datos de postgres a sqlite

Antes de empezar a desarrollar este cambio, se acuerda una reunión en la que deben asistir todos los parts, para en ella, la persona o personas que han encontrado esta posible propuesta de cambio, la presenten y cuenten las ventajas y desventajas que podría tener, después se discuten los impactos en el proyecto con las demás funcionalidades para ver si se puede implementar sin problema, tras esto se acepta o no se acepta el desarrollo de este cambio entre todos los integrantes de ambos parts.

Si el resultado es positivo para la realización de este cambio se empieza a documentar el cambio y se añade al tablero del proyect en la columna "TO DO" y se asocia al desarrollador responsable de realizar e implementar este cambio.

Tras tener un desarrollador asociado, se crea la rama a partir de master del repositorio del part al que pertenezca para el desarrollo de la tarea, nombrada siguiendo lo definido en los documentos de gestión de código, en este caso quedaría así:

* cambiar-BD/miembro

Siendo miembre el UVUS del desarrollador al que se le asocia a tarea. Tras esto el miembro desarrollará la tarea cumpliendo los requisitos necesarios para el buen funcionamiento de la tarea, pero primero deberá clonar el repositorio con "git clone" y moverse a su rama con "git checkout cambiar-BD/miembro". Cuando tenga cambios para subir utilizará "git add .", "git commit -m '[LABEL] Título \n\n Descripción de los cambios" y "git push origin cambiar-BD/miembro". Tras esto estarán los cambios en el repositorio en su rama y para subirlos al master se deberá hacer una pull request asociando un reviewer para comprobar que todo esta bién antes de juntarlo, este revisor será uno de los miembros del part al que corresponda la tarea. Una vez acabada la tarea se actualizará su estado en el tablero del proyecto. Si surge alguna incidencia con la tarea, cualquier miembro esta abierto a iniciar una issue y asociarla a la tarea, siguiendo los pasos que se explican en la gestión de incidencias del proyecto.

### Conclusiones y trabajo futuro
El equipo ha adquirido y desarrollado nuevas habilidades de cara a trabajar en proyectos de mayores dimensiones a los previamente vistos. La utilización de una tecnología no vista previamente ha supuesto una mejora en la capacidad de adaptación individual de cada miembro.

A continuación se enuncian algunas mejoras a tener en cuenta para futuros cursos.

* DJango 4

Vemos primordial la actualización del proyecto a la versión 4 de DJango. Consideramos que la utilizada en Decide es algo antigua y una actualización de la tecnología supondría una mejora en rendimiento, facilidad de adaptación y programación, y una menor cantidad de incompatibilidades con librerías externas.

* Mejora visual de Decide

La propia aplicación de Decide debería ser más fácil de utilizar para un usuario. Por una parte vemos esto como algo positivo, ya que supone un reto para el equipo, pero acaba siendo algo más tedioso que beneficioso para el desarrollo y el trabajo común. Proponemos la creación de una interfaz general, básica, para mejorar la navegación a través de la propia página decide y hacerla más visual.

* Utilización de otra base de datos

Para mayor compatibilidad con el despliegue online se podría proponer la utilización de otra base de datos diferente a sqlite, como MySQL o similares. Esta proposición nos parece de vital importancia ya que la base de datos actual nos ha dado una gran cantidad de problemas con el despliegue online, ya que una gran cantidad de servicios nos daban error por la utilización de sqlite.