
# 💡 Guía de Eficiencia en Slurm: `seff` y `sacct`

Para que el clúster funcione de forma fluida, es vital que cada trabajo solicite **solo los recursos que realmente necesita**.  
Si pides **100 GB de RAM** pero solo usas **2 GB**, estás bloqueando a otros compañeros y haciendo que tus propios trabajos esperen más tiempo en la cola innecesariamente.

En esta guía te enseñamos cómo **medir y mejorar tu eficiencia**.

---

## 1. El comando `seff` (Resumen rápido)

El comando `seff` (*Slurm Efficiency*) es la forma más sencilla de ver un **resumen de un trabajo ya finalizado**.

### Uso

```bash
seff <JOBID>
```

Ejemplo de salida:
```bash
Job ID: 6563
State: COMPLETED (exit code 0)
CPU Efficiency: 12.50% of 00:00:32 core-walltime
Memory Efficiency: 0.02% of 20.00 GB
```
### ¿Cómo interpretar los resultados?

**CPU Efficiency**: Si es muy baja (menor al 50%), tu código quizás no está aprovechando todos los núcleos que pediste o pasa mucho tiempo leyendo archivos.

**Memory Efficiency**: ¡La más importante! Si tu eficiencia es menor al 50%, deberías reducir la memoria pedida (**--mem**) en tu próximo envío.

## 2. El comando sacct (Análisis detallado)

Si quieres ver más detalles, como en qué nodo corrió tu trabajo o cuál fue el pico exacto de memoria, usamos *sacct*.

**Ejemplo A: ¿Cuánta RAM usé realmente?**

Slurm registra el consumo máximo de memoria en el sub-paso .batch.

```bash
sacct -j <JOBID> --format=JobID,JobName,MaxRSS,Elapsed,ReqMem
```
* **MaxRSS**: Es el pico máximo de memoria RAM que tu trabajo consumió.

* **ReqMem**: Es lo que tú pediste en tu script de envío.

* **Consejo**: Si tu MaxRSS es mucho menor que ReqMem, ajusta tu script. Por ejemplo, si MaxRSS dice 2G y pediste 20G, cambia tu --mem=20G por --mem=4G (siempre deja un pequeño margen).

**Ejemplo B: ¿Por qué falló mi trabajo?**

A veces el trabajo dice FAILED o OUT_OF_MEMORY. Puedes ver el error exacto así:

```bash
sacct -j <JOBID> --format=JobID,State,ExitCode,DerivedExitCode,Comment -X
```
* **Comment**: Si te quedaste sin memoria, aquí suele aparecer el mensaje "Out Of Memory".

## 3. Ejemplo práctico: Ajustando tu script

Imagina que enviaste un trabajo con este script:
```bash
    #SBATCH --cpus-per-task=8
    #SBATCH --mem=64G
```
Luego ejecutas seff y ves:

* CPU Efficiency: 10%

* Memory Efficiency: 5%

**Análisis**: Estás desperdiciando el 90% de lo que pediste. **Acción**: Tu siguiente script debería ser:

```bash
#SBATCH --cpus-per-task=1  # Tu código no es paralelo, no pidas 8 núcleos.
#SBATCH --mem=8G           # 8G es más que suficiente para los 3.2GB que usaste.
```


🚀 Tips de Oro para Usuarios

* **Usa Alias**: Para no escribir tanto, añade esto a tu archivo **~/.bashrc**:

```bash
alias misjobs='sacct -X --format=JobID,JobName%20,State,MaxRSS,Elapsed,ExitCode'
```

Pruebas cortas: Antes de lanzar un trabajo de 2 días, lanza una prueba de 10 minutos y revisa seff para estimar cuánta memoria necesitarás realmente.

Menos es más: Los trabajos que piden menos recursos suelen saltar más rápido en la cola de prioridad (Backfill).