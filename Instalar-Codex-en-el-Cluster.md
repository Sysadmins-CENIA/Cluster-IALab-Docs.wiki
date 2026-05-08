# Instalación de Codex CLI en el Clúster

Este tutorial describe cómo instalar y ejecutar `Codex CLI` utilizando `Node.js` administrado mediante `nvm` (Node Version Manager).
Se recomienda este método en entornos de clúster debido a que las versiones de `node` disponibles vía `apt` suelen estar desactualizadas.

---

# Requisitos

* Acceso a una terminal Linux
* Usuario con permisos de instalación en su `$HOME`
* Acceso a internet desde el nodo donde se realizará la instalación

---

# Paso 1: Instalar NVM (Node Version Manager)

`nvm` permite instalar y manejar múltiples versiones de Node.js sin requerir privilegios de administrador.

Ejecutar:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash
```

---

# Paso 2: Recargar la sesión de shell

Luego de instalar `nvm`, recargar la configuración del shell:

```bash
source ~/.bashrc
```

> En algunos sistemas puede ser necesario usar:
>
> ```bash
> source ~/.profile
> ```
>
> o el siguiente comando si utilizas zsh
>
> ```bash
> source ~/.zshrc
> ```
>
> o abrir una nueva terminal.

---

# Paso 3: Instalar Node.js (versión LTS recomendada)

Instalar la versión estable más reciente (`LTS`):

```bash
nvm install --lts
```

Activar la versión instalada:

```bash
nvm use --lts
```

Opcionalmente, definirla como versión por defecto:

```bash
nvm alias default 'lts/*'
```

---

# Paso 4: Verificar instalación

Comprobar que `node` y `npm` quedaron correctamente instalados:

```bash
node -v
npm -v
```

Ejemplo de salida esperada:

```text
v22.x.x
10.x.x
```

---

# Paso 5: Instalar Codex CLI

Instalar globalmente el cliente de Codex:

```bash
npm install -g @openai/codex
```

Verificar la instalación:

```bash
codex --help
```

---

# Paso 6: Ejecutar Codex

Iniciar Codex CLI:

```bash
codex
```

---

# Recomendaciones para entornos de clúster

## Uso dentro de sesiones interactivas

Si el clúster utiliza Slurm u otro scheduler, se recomienda ejecutar Codex dentro de una sesión interactiva:

```bash
srun --pty bash
```

o

```bash
salloc
```

---

## Persistencia de entorno

Agregar `nvm` al archivo `~/.bashrc` para asegurar que esté disponible automáticamente en futuras sesiones.

Verificar que existan líneas similares a:

```bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```

---

# Solución de problemas

## `nvm: command not found`

Recargar el shell:

```bash
source ~/.bashrc
```

o reiniciar la terminal.

---

## `codex: command not found`

Verificar que el binario global de npm esté en el `PATH`:

```bash
npm config get prefix
```

Agregar el directorio `bin` correspondiente al `PATH` si es necesario.

---

## Verificar instalación completa

```bash
which node
which npm
which codex
```

---

# Actualizar Codex CLI

Para actualizar a la última versión:

```bash
npm update -g @openai/codex
```

---

# Desinstalar Codex CLI

```bash
npm uninstall -g @openai/codex
```
