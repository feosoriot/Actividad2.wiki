Disponibilidad 24/7
•	El sistema de base de datos "TorneoDeportivo" debe estar accesible y disponible las 24 horas del día, los 7 días de la semana, sin interrupciones.
•	Garantizar acceso ininterrumpido a la información del torneo deportivo y sus colecciones.
1.2. Replicación de la Base de Datos
•	Implementar un sistema de replicación para asegurar la disponibilidad y la redundancia de los datos.
Configuración de la replicación en tres nodos: "LAPTOP-GUF5QK8F:20000", " LAPTOP-GUF5QK8F :20001" y " LAPTOP-GUF5QK8F:20002".
1.3. Nodos y Permisos
•	Cada nodo tendrá los permisos necesarios para acceder, replicar y gestionar la información de la base de datos "TorneoDeportivo".
1.4. Failover y Redundancia
•	Implementación de failover automático para asegurar que un nodo secundario asuma el rol de maestro en caso de fallo del nodo primario.
1.5. Rendimiento y Agilidad
•	Garantizar un rendimiento óptimo en las operaciones de ingreso, consulta y modificación de datos.

2.	Estrategia de replicación
Para asegurar la disponibilidad y redundancia de la base de datos "TorneoDeportivo" se implementará una arquitectura de replicación maestro-esclavo (primario-secundario) siguiendo los lineamientos especificados. A continuación, se detallan los componentes y la configuración necesaria para implementar esta estrategia de replicación:
2.1. Configuración del Replica Set
Descripción: Configurar un Replica Set de MongoDB con un nodo primario (maestro) y dos nodos secundarios (esclavos) para asegurar la replicación de datos y alta disponibilidad.
Componentes:
Nodo Primario (Maestro): Gestiona todas las operaciones de escritura y puede aceptar lecturas.
Nodos Secundarios (Esclavos): Replican los datos del nodo primario de forma asincrónica y pueden configurarse para aceptar solo operaciones de lectura.
2.2. Failover Automático
Descripción: Configurar failover automático para asegurar que, en caso de falla del nodo primario, uno de los nodos secundarios sea promovido automáticamente a primario.
Mecanismo de Failover: Activamos el permiso para realizar operaciones de lectura sobre un nodo secundario, por medio del comando, para promover un nodo secundario a primario si el nodo primario falla.
2.3. Consistencia de Datos
Descripción: Asegurar la consistencia eventual mediante la replicación asincrónica.
Modo de Lectura y Escritura:
Escrituras: Solo el nodo primario acepta operaciones de escritura.
Lecturas: Los nodos secundarios pueden configurarse para aceptar operaciones de lectura, distribuyendo la carga de trabajo.
