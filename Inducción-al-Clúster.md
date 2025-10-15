## ¿Cómo acceder al clúster?

Si no sabes cómo acceder al clúster, por favor revisa la página de [Instrucciones SSH](https://github.com/rconcenia/documentacion-cenia/wiki/Uso-de-SSH)

## Arquitectura del clúster

El clúster cuenta con un nodo front-end que cumple funciones administrativas llamado kraken (`kraken.ing.puc.cl`). Idealmente deberías ser capaz de realizar el 100% de tus tareas en CENIA desde este nodo sin necesidad de acceder por SSH a otros nodos.

Es de suma importancia mencionar que **no está permitido correr código o workloads de IA en kraken.** Hacer esto podría resultar en la suspensión o revocación de tu acceso al clúster.

El clúster actualmente cuenta con 5 nodos de cómputo (ahsoka, hydra, scylla, ventress, yodaxico). Estos nodos cuentan con GPUs y procesadores destinados a tareas de entrenamiento de IA.

Para saber cómo utilizarlos puedes seguir las instrucciones presentes en la sección SLURM.

## Almacenamiento

Este cluster proporciona múltiples opciones de almacenamiento con diferentes características de rendimiento y propósitos de uso.

## Especificaciones de Almacenamiento

| Ruta | Variable de Entorno | Rendimiento | Uso | Cuota | Cuota Suave |
|------|---------------------|-------------|-----|-------|-------------|
| `/home/<pi>/<username>/` | `$HOME` | Bajo | Código + Entornos | 50GB | 55GB |
| `/scratch/<pi>/<username>/` | `$SCRATCH` | Bajo | Resultados temporales | 500GB | 510GB |
| `/archive/<pi>/<username>/` | `$ARCHIVE` | Bajo | Almacenamiento a largo plazo | 200GB | 210GB |
| `/workspace/<pi>/<username>/` | `$WORKSPACE` | Alto | Disco de alta velocidad para datos y resultados de jobs | 200GB | 210GB |

## Referencia Rápida

### Directorio Home
- **Propósito**: Almacenar código, archivos de configuración y entornos de software
- **Ideal para**: Código fuente, archivos de configuración, entornos conda, scripts pequeños
- **Evitar**: Archivos de datos grandes, salidas de jobs, archivos temporales

### Directorio Scratch
- **Propósito**: Almacenamiento temporal para resultados intermedios
- **Ideal para**: Salidas de jobs que necesitan almacenamiento a corto plazo
- **Nota**: Limpiar regularmente

### Directorio Archive
- **Propósito**: Almacenamiento a largo plazo para resultados importantes
- **Ideal para**: Resultados finales, datos de publicaciones, backups importantes

### Directorio Workspace
- **Propósito**: Almacenamiento de alto rendimiento para jobs activos
- **Ideal para**: Datos de entrada/salida de jobs que requieren I/O rápido
- **Nota**: Es Responsabilidad de cada usuario eliminar los datos y liberar el espacio utilizado

## Consejos de Uso

1. **Durante jobs**: Usar `$WORKSPACE` para mejor rendimiento
2. **Desarrollo**: Usar `$HOME` para scripts y entornos
3. **Temporal**: Usar `$SCRATCH` para resultados intermedios
4. **Largo plazo**: Usar `$ARCHIVE` para resultados finales

## Verificar Uso Total de los directorios

`du -hsH $HOME` **(SOLO PARA HOME AÑADIR -H)**

`du -hs $WORKSPACE`

`du -hs $SCRATCH`

`du -hs $ARCHIVE`

`du -hs /workspaces/$NODO-workspaces1/$PI/$USER` **(SOLO EN KRAKEN)**

`du -hs /workspaces/*/` **(SOLO EN KRAKEN)**

## Verificar el Uso por Archivo.
`ncdu ~`

`ncdu ~/archive`

`ncdu ~/scratch`

`ncdu /workspaces/<NODO-workspaces1>/<PI>/<USERNAME>` **(SOLO EN KRAKEN)**

`ncdu $WORKSPACE` Dentro de otro nodo 

### **Home** 

Tiene como ruta absoluta `/home/<PI>/<username>/` y también es accesible por `~/`. Es el directorio en el que te situas por defecto al conectarte al clúster.

Es compartido entre todos los nodos del clúster. Es decir, todos los nodos (kraken y nodos de cómputo) verán los mismos archivos en la ruta de su home.

Está destinado al almacenamiento de archivos pequeños como scripts y workspaces de VS Code, por ejemplo.

El home de cada usuario tiene una cuota de 50GB. Si la sobrepasas no podrás escribir más datos a tu home y posiblemente tengas dificultades para conectarte al clúster por SSH. Puedes ver qué archivos usan almacenamiento en tu home con el comando

`ncdu ~`

Para salir de este modo puedes utilizar la letra Q

### Workspaces

Los workspaces son discos de almacenamiento locales a los nodos de cómputo y son el único almacenamiento que se tiene permitido usar para la carga de datos (datasets, pesos) en tareas de entrenamiento.

Puedes acceder a ellos remotamente desde kraken en el directorio `/workspaces`

Los workspaces de cada nodo se pueden identificar como `/workspaces/<nodo>-workspaceN`

Por ejemplo, si la ruta de un workspace en kraken es `/workspaces/ahsoka-workspace1`

Su ruta local en el nodo ahsoka sería `/workspace1`

**Importante:** Una vez que termines de usar un workspace, ya sea porque terminaste de entrenar un modelo, un experimento, magíster o doctorado es TU responsabilidad eliminar los datos y liberar el espacio utilizado.

### Scratch y Archive

Dentro de tu directorio home encontrarás dos carpetas especiales llamadas scratch y archive. Cada una tiene un propósito distinto y cuotas de almacenamiento diferentes:

`scratch` → Espacio de trabajo temporal, con una cuota ampliada de `500 GB`.
Úsalo para almacenar resultados intermedios, archivos generados durante ejecuciones de pruebas o simulaciones.

`archive` → Espacio para almacenamiento permanente, con una cuota de `200 GB`.
Está pensado para resultados finales, respaldos y datos importantes que necesites conservar a largo plazo.

Buenas prácticas de uso

No almacenes datos críticos en scratch.

Organiza tu información en subcarpetas claramente nombradas (por ejemplo, por proyecto o fecha).

Evita saturar archive con resultados repetidos o archivos fácilmente regenerables; úsalo sólo para lo esencial.

Libera espacio cuando termines una simulación o análisis moviendo únicamente lo necesario a archive o descargándolo a tu propio equipo.

Mantener un uso ordenado de estos directorios es clave para la convivencia y el rendimiento general del clúster. Recuerda que el almacenamiento compartido es un recurso común: ¡tu organización beneficia a todo el equipo!



## **Comandos útiles**

- `df -h`: Muestra el espacio disponible en los sistemas de archivos `-h` indica que sea legible para humanos (MB GB).
- `du <ruta>`: Consultar peso de un directorio o archivo si se aplica el `-s` mostrará el summary de este.
- `btop`: Administrador de tareas con interfaz de terminal.
- `nvtop`: Muestra el uso de la GPU, memoria, temperatura y los procesos que la están utilizando.
- `tmux`: Facilita el trabajo multi terminal dentro del directorio base en el que aplicas el comando.
- `scp`: permite realizar copias a traves de ssh a otra maquina.
- `mv`: permite mover archivos dentro de los directorios deseados.
- `cp`: permite copiar archivos dentro de los directorios deseados.
- `rm`: permite eliminar algun archivo.
- `rm -rf`: permite eliminar un directorio y su contenido.

**SLURM**

¿Qué es? y ¿para qué se usa?

En palabras simples Slurm es un administrador de recursos, de codigo abierto y altamente escalable,es el quien te permitirá lanzar los trabajos dentro de los nodos de computo.

Se usa para la gestion y planificación de trabajos. Cuenta con 3 funciones claves:

 -1. Asignar Recursos a los trabajos de los usuarios por un periodo de tiempo.

 -2. Proporcionar un ambiente para ejecutar trabajos (ejecutar, supervisar y finalizar tareas en los nodos).

 -3. Gestiona una cola de trabajos pendientes para determinar cuando se ejecutará un trabajo.


# Comandos Útiles del Cluster

| Comando | Descripción | Uso |
|---------|-------------|-----|
| `squeue` | Obtiene información sobre trabajos en la cola de Slurm | `squeue -u $USER` |
| `sinfo` | Estado de particiones y nodos del cluster | `sinfo` |
| `sq` | Información detallada de memoria, GPU y CPUs asignados | `sq` |
| `sfree` | Disponibilidad de nodos (CPUs, RAM, GPUs) | `sfree` |
| `stail` | Muestra últimas líneas del archivo de salida de un job | `stail <JOBID>` |
| `sshow + JOBID` | Información detallada de asignación de recursos y tiempo restante | `sshow <JOBID>` |
| `sshow + Nodo` | Estado y capacidad de hardware de un nodo específico | `sshow <nodo>` |
| `serror + JOBID` | Muestra últimas 1000 líneas del archivo de error de un job | `serror <JOBID>` |

Modo de uso

- Cómo armar el script de slurm
- Cómo crear un virtualenv y usarlo para mi job
- Buenas y malas prácticas
- Cómo enviar la tarea

**Bonus: Algunos tips de cómo yo trabajo**

- La utilidad de usar un archivo `sync.sh`
- Comportamiento diferenciado segun nodo, dentro de SLURM
- Cómo correr varios scripts en una misma GPU
- Configurar alias para simplificar comandos típicos
- Vaciar caché en el home del cluster