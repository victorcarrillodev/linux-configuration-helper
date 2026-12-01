# Guía de uso

Referencia completa de **LINUX CONF**: cómo está organizado, qué hace cada opción, cómo se ejecuta
una instalación, cómo interpreta los fallos y cómo volver a ejecutarlo sin romper nada.

Para la primera instalación, empieza por [INICIO-RAPIDO.md](INICIO-RAPIDO.md).
Para saber qué se instala en cada distro, consulta [INSTALACIONES.md](INSTALACIONES.md).

---

## 1. Modelo de ejecución

Todo el instalador gira alrededor de tres conceptos.

**Ítem.** Cada programa o configuración es un ítem con un `id` (`docker`, `nvm-node`, `wave`…),
una etiqueta legible, una función de **verificación** y una función de **instalación**.

**Sección.** Los ítems se agrupan en módulos numerados (`01` SISTEMA, `02` NAVEGADORES, …). El
contenido de cada módulo depende de la distro; los ids compartidos se comportan igual en ambas.

**Dependencia.** Un ítem puede depender de otro (`pnpm` depende de Node, todo paquete de AUR depende
de `yay`). Si la dependencia no está disponible, el ítem se **omite con un aviso**, nunca se fuerza.

Estados posibles de un ítem durante la ejecución:

| Estado | Significado |
|---|---|
| `ok` | Instalado y verificado en esta ejecución. |
| `present` | Ya estaba instalado y verificado: se omitió. |
| `skipped` | No aplica a este equipo o le falta una dependencia. |
| `simulated` | `--simular`: se habría instalado. |
| `failed` | No pasó la verificación tras agotar los reintentos. |

El **código de salida** es `0` si ningún ítem quedó en `failed`, y distinto de `0` si alguno falló.

## 2. Ejecución interactiva

```bash
./init.sh
```

1. **Banner** y comprobación de que no eres root.
2. **PASO 1 · Sistema**: `1` Manjaro o `2` Ubuntu, con el actual propuesto por defecto. Si eliges una distro
   cuyo gestor de paquetes no existe en el equipo, vuelve a preguntar (con `--sistema` aborta y pide
   corregir la opción).
3. **PASO 2 · Destino**: Escritorio o USB. Si detecta que `/` está en un dispositivo USB, propone USB.
4. **PASO 3 · Qué instalar**: una sola lista con casillas de todo el plan, **editores e IDEs
   incluidos**, agrupada en secciones (cada título con su color, en negrita y separado del resto),
   con `✔ ya instalado` donde corresponde y la descripción del ítem bajo el cursor. No aparece con
   `--solo`, `--yes`, `--sin-lista` ni cuando la entrada no es una terminal: en esos casos se
   instala todo el plan y los editores se preguntan aparte (`--yes` = los tres).

   Teclas de las listas: **↑/↓** o `j`/`k` mover · **RePág/AvPág** saltar página · **Inicio/Fin** ·
   **Espacio** marcar/desmarcar (sobre una sección: toda la sección; `[~]` = sección parcial) ·
   `a` todo · `n` nada · **Enter** confirmar · `q`/**Esc** cancelar sin tocar nada.

   Dependencias: marcar un ítem marca lo que necesita (si no está instalado); desmarcar algo no
   instalado desmarca lo que depende de ello. Al confirmar, si un editor necesita algo desmarcado
   (p. ej. `yay` en Manjaro) y no está instalado, se vuelve a añadir con un aviso.
5. **Auditoría** de solo lectura de lo que hay y lo que falta.
6. **Confirmación** («¿Continuar con la instalación?»).
7. `sudo` una vez y **ejecución del plan**.
8. **Resumen verificado**, **pasos manuales** y oferta de **borrar el instalador**.

## 3. Opciones de línea de comandos

| Opción | Argumento | Efecto |
|---|---|---|
| `--sistema`, `--distro` | `ubuntu` \| `manjaro` | Fija la distro y salta el PASO 1. |
| `--destino` | `escritorio` \| `desktop` \| `usb` | Fija el destino y salta el PASO 2. |
| `--solo`, `--only` | número de módulo o id | Ejecuta **solo** eso. Repetible. |
| `--omitir`, `--skip` | número de módulo o id | **Salta** eso. Repetible. |
| `--solo-usb`, `--only-optimize` | — | Destino USB y solo el módulo `00` (optimizaciones). |
| `--listar`, `--list`, `-l` | — | Muestra módulos e ítems y termina. |
| `--simular`, `--dry-run` | — | No instala, no pide `sudo`, no modifica nada. |
| `--sin-pausa` | — | Quita la pausa de 2 s tras cada ítem. |
| `--sin-lista`, `--todo` | — | No muestra la lista del PASO 3: instala todo el plan (editores aparte). |
| `--yes`, `-y`, `--si` | — | Acepta las respuestas por defecto. |
| `--ayuda`, `--help`, `-h` | — | Ayuda y salida. |

Detalles que conviene conocer:

- Las opciones se pueden combinar en cualquier orden; si repites una, gana la última.
- `--listar` funciona en cualquier equipo: no necesita el gestor de paquetes de la distro elegida.
- Con `--simular`, la elección de una distro «equivocada» solo produce un aviso.
- `--yes` implica: los **tres** editores, conservar los editores ya instalados, responder «sí» a la
  instalación y **no** borrar el instalador. Nunca desinstala nada por su cuenta.
- Los números de módulo de un dígito se normalizan: `--solo 3` equivale a `--solo 03`.

## 4. Elegir módulos e ítems

```bash
./init.sh --listar --sistema ubuntu          # ver ids y módulos
./init.sh --solo 04                          # solo el módulo DOCKER
./init.sh --solo docker --solo 06            # Docker + módulo TERMINAL (Ubuntu)
./init.sh --omitir wave --omitir multimedia  # todo menos Wave y el módulo 07
```

- Se aceptan ids (`docker`, `nvm-node`) y números de módulo (`04`, `06`).
- `--solo` y `--omitir` se aplican a la vez: primero se limita, después se descarta.
- Los editores se filtran con lo marcado en la lista (o con la pregunta de editores cuando no hay
  lista); si `--solo`/`--omitir` excluye el módulo de editores, no se pregunta nada.
- Si el plan queda vacío, el script avisa y sale sin hacer nada.
- Ejecutar un ítem aislado no instala sus dependencias: si la dependencia no está ya en el equipo,
  el ítem se omite con el motivo (`--solo playwright-cli` sin Node instalado, por ejemplo).

## 5. Destino: Escritorio y USB

El destino no cambia **qué** se instala, sino las optimizaciones del sistema (módulo `00`).

### Modo USB

| Optimización | Qué hace |
|---|---|
| `usb-sysctl` | `vm.swappiness=10`, `vfs_cache_pressure=50`, escrituras agrupadas (`dirty_bytes` 48 MB) en `/etc/sysctl.d/99-usb-optimize.conf`. |
| `usb-journald` | Logs en RAM (`Storage=volatile`, 64 MB) para no escribir en la USB. |
| `usb-bfq` | Regla udev que pone el planificador `bfq` en discos USB. |
| `usb-zram` | Swap comprimido en RAM (`ram/2`, zstd, prioridad 100). Instala `systemd-zram-generator` (Ubuntu) o `zram-generator` (Manjaro). |
| `usb-noatime` | Añade `noatime` a las entradas `ext4/btrfs/xfs/f2fs` de `/etc/fstab`; guarda copia en `/etc/fstab.bak-new-linux-conf` y revierte si `findmnt --verify` falla. |
| `usb-tmp` | `/tmp` en RAM habilitando `tmp.mount` (se aplica en el próximo arranque). |
| `usb-psd` | `profile-sync-daemon`: perfiles de navegador en RAM, sincronizados a disco. |

Los archivos que crea llevan la marca `Generado por new-linux-conf (modo USB)`: solo se revierten
esos, nunca archivos ajenos.

### Modo Escritorio

Registra un único ítem, `usb-revertir`, que elimina las configuraciones USB anteriores (si las
hubiera), recarga `sysctl`, reinicia `journald`, recarga `udev` y `systemd`. `zram` se desactiva al
reiniciar.

```bash
./init.sh --solo-usb --sistema ubuntu --destino usb   # solo aplicar optimizaciones
./init.sh --sistema ubuntu --destino escritorio        # revertirlas
```

## 6. Editores de código

Se eligen en la lista del PASO 3, en la sección **EDITORES E IDES**, junto a todo lo demás (uno,
varios o ninguno). Sin lista (`--sin-lista`, `--solo 05`, sin terminal) se pregunta aparte, y con
`--yes` se instalan los tres.

| Elección | Ubuntu | Manjaro |
|---|---|---|
| Antigravity IDE | repositorio apt de Google | AUR `antigravity-ide` |
| Cursor | `.deb` oficial (solo amd64) | AUR `cursor-bin` |
| VS Code | repositorio apt de Microsoft | AUR `visual-studio-code-bin` |

- Pregunta aparte (sin lista): en terminal, casillas con ↑/↓ y Espacio (al menos uno); sin
  terminal, modo texto: `1`, `2`, `3`, `1 3`, `1,3`, `13` o `todos`.
- Un editor instalado que **no** elegiste genera una pregunta: **conservarlo** o **desinstalarlo**.
  Si eliges desinstalar, el ítem `purga-<id>` se coloca justo antes de la sección de limpieza.
- Con `--omitir <editor>` no se toca ese editor en absoluto.
- En `--simular` solo se informa de lo que ocurriría.

## 7. Durante la instalación

### Permisos

El script pide `sudo` una vez al empezar y mantiene la sesión activa cada 50 s mientras dura la
ejecución. En `--simular` no se pide.

### Red

Antes de empezar comprueba la conexión (GitHub y, si falla, Google). Si no hay, espera 30 s; durante
las reparaciones espera hasta 90 s.

### Reintentos y reparación

Cada ítem se instala, se **vuelve a verificar** y, si no pasa, se diagnostica la causa por la salida
del intento:

| Causa | Detección | Reparación |
|---|---|---|
| Bloqueo | otro `apt`/`dpkg`/`pacman` en uso | espera hasta 2 min y, en Manjaro, elimina un `db.lck` huérfano |
| Red | DNS, timeout, descarga fallida | espera hasta 90 s a que vuelva la conexión |
| Claves | `NO_PUBKEY`, firmas, keyring | `pacman-key` (Manjaro) o refresco de índices (Ubuntu) |
| Disco | sin espacio | limpieza de caché y `df -h` |
| No encontrado | paquete inexistente o índice viejo | refresco de índices |
| Desconocido | — | reparación general del gestor |

- Hasta **3 intentos** por ítem; a partir del segundo se ejecuta además una reparación general
  (`dpkg --configure -a` + `apt -f install` en Ubuntu; desbloqueo + `pacman -Syu` en Manjaro).
- Lo que sigue fallando pasa por una **REVISIÓN final**: reparación general y **2 intentos** más.
- Si el instalador devuelve un código de error pero la verificación posterior pasa, se da por
  correcto con un aviso.
- Un instalador puede devolver `RC_SKIP` (10) para indicar «no aplica»: el ítem queda como omitido,
  no como fallo.

### Casos de «no aplica» previstos

| Ítem | Motivo |
|---|---|
| `cursor`, `chrome`, `brave`, `wallpapers` | paquete solo para `amd64` (o `.deb` inexistente para la arquitectura). |
| `wave` | no hay `.deb` para esa arquitectura. |
| `sin-firefox` (Manjaro) | otro paquete depende de Firefox. |

## 8. Resumen, registro y caché

Al terminar se re-verifica **todo** el plan, no solo lo recién instalado:

```
  N instalados ahora  ·  N ya estaban  ·  N omitidos  ·  N con fallos
```

| Recurso | Ruta |
|---|---|
| Registro de cada ejecución | `~/.local/state/new-linux-conf/instalacion-AAAAMMDD-HHMMSS.log` |
| Caché de la LTS de Node consultada | `~/.cache/new-linux-conf/node-lts` |
| Respaldo de `/etc/fstab` (modo USB) | `/etc/fstab.bak-new-linux-conf` |

`XDG_STATE_HOME` y `XDG_CACHE_HOME` se respetan si están definidos. `MAX_RETRIES` permite cambiar el
número de intentos (`MAX_RETRIES=1 ./init.sh`, útil con mala conexión para no esperar tanto).

## 9. Pasos manuales automáticos

La sección **PENDIENTE** se calcula con el estado real del sistema, así que también es correcta al
volver a ejecutar el instalador sin instalar nada nuevo:

| Condición | Paso que se muestra |
|---|---|
| Algún ítem falló | Volver a ejecutar `./init.sh` y revisar el log. |
| Kernel o componentes actualizados | Reiniciar el equipo. |
| Optimizaciones USB nuevas | Reiniciar para activarlas del todo. |
| «Docker sin sudo» aplicado y sin el grupo en la sesión | `newgrp docker` o cerrar sesión. |
| Espanso nuevo | Probar `:espanso`; en Wayland, repetir el `setcap` tras cada actualización. |
| Tailscale sin autorizar | `sudo tailscale up`. |
| Git sin identidad | `git config --global user.name` / `user.email`. |
| Node, pnpm, Bun, Rust, rutas nuevas | Abrir terminal nueva o `exec $SHELL`. |
| CLIs de IA recién instaladas | Ejecutar cada una para iniciar sesión. |
| Hermes nuevo | `hermes setup`. |
| `gh` nuevo | `gh auth login`. |
| Playwright CLI nuevo | `playwright-cli install-browser` (en Ubuntu con `--with-deps`). |
| herdr App nueva | Abrir **Herdr** desde el menú de aplicaciones (`herdr-app`). |
| Flutter nuevo | `flutter doctor`. |
| Editores, navegadores y apps nuevas | Abrirlos e iniciar sesión. |
| Terminal configurada | Elegir la fuente MesloLGS NF y ejecutar `p10k configure`. |

## 10. Volver a ejecutar

Es la forma prevista de recuperar lo que falló: lo instalado y verificado se omite, lo pendiente se
reintenta y las tareas (`actualizar`, `limpieza`) se ejecutan siempre.

```bash
./init.sh --sistema ubuntu --destino escritorio
./init.sh --sistema ubuntu --solo 03 --omitir flutter   # reintentar solo DESARROLLO sin Flutter
```

Son **tareas que siempre se ejecutan** (no tienen verificación previa): `actualizar` y `limpieza`.
El resto solo se omite si pasa su verificación real.

## 11. Borrar el instalador

Se pregunta al final y por defecto es **No**. `--yes` y `--simular` nunca borran.

Antes de borrar, el script comprueba que:

- la ruta no sea `/`, `$HOME` ni vacía, y que contenga `init.sh`;
- si es un repositorio git, avisa de cambios sin guardar y commits sin subir, y exige una segunda
  confirmación; si no tiene remoto, avisa de que el historial solo existe ahí.

## 12. Solución de problemas

| Situación | Causa y solución |
|---|---|
| «No ejecutes este script como root ni con `sudo ./init.sh`» | Vuelve a ejecutarlo con tu usuario normal. |
| «Elegiste X, pero este equipo no tiene su gestor de paquetes» | Estás configurando la distro equivocada, o `--sistema` no coincide con el equipo. |
| Un ítem se omite «depende de …» | Instala o arregla la dependencia primero (por ejemplo Node para `pnpm`/`playwright-cli`). |
| `flutter` falla en Ubuntu | Necesita `snapd`; el módulo instala antes las dependencias de escritorio (`clang`, `cmake`, `ninja-build`, `libgtk-3-dev`…). |
| El node activo no es LTS | El instalador consulta la LTS vigente en `nodejs.org`; sin conexión solo exige «que sea LTS». |
| Iconos rotos en la terminal | Falta la fuente: elige **MesloLGS NF** (Powerlevel10k) o **CascadiaCode Nerd Font**. |
| `zsh` no es el shell por defecto tras instalarlo | Hay que cerrar sesión y volver a entrar. |
| Docker pide `sudo` | Marca **Docker sin sudo** (`./init.sh --solo docker-sin-sudo`); el grupo se aplica en una sesión nueva: `newgrp docker`. |
| Espanso no expande en Wayland | Falta el permiso: `sudo setcap "cap_dac_override+p" $(which espanso)` y `espanso restart`. |
| `/tmp` sigue en disco tras el modo USB | `tmp.mount` se activa en el próximo arranque. |
| `zram` no aparece | Se activa al reiniciar; el instalador avisa si no pudo arrancarlo ahora. |

Si un ítem falla de forma reproducible, el registro de la ejecución contiene la salida completa del
instalador y la línea de error que se muestra en el resumen.

## 13. Claude Code: ahorrar tokens con Serena

Tres ítems de la lista del PASO 3 (en Manjaro, sección `06 · IA`; en Ubuntu, `03 · DESARROLLO`)
dejan Claude Code configurado para gastar menos tokens **en todos tus proyectos**, sin pasos manuales:

| Ítem | Qué deja configurado |
|---|---|
| `uv` | Gestor de Python de Astral. Serena se instala y actualiza con él. |
| `serena` | [Serena](https://github.com/oraios/serena) instalado con `uv tool install -p 3.13 serena-agent` y registrado en Claude Code **para todos los proyectos** (`claude mcp add --scope user`, contexto `claude-code`, `--project-from-cwd` y sin abrir el panel web). Añade a `~/.claude/settings.json` los hooks que recomienda Serena (`remind`, `activate`, `cleanup`) y `MCP_TIMEOUT=60000`. |
| `graphify` | [Graphify](https://github.com/Graphify-Labs/graphify) instalado con `uv tool install -p 3.13 graphifyy` y la skill `/graphify` para todos los proyectos. Crea un grafo de conocimiento del proyecto (código y documentación) para orientarse antes de leer archivos; complementa a Serena, que lee y edita símbolos concretos. No instala hooks. |
| `claude-ahorro` | En `~/.claude/settings.json`, reglas `permissions.deny` para que Claude no lea `node_modules`, `dist`, `.next`, `.venv`, `coverage`, `__pycache__`, minificados, `*.map` ni lockfiles. Añade un bloque con pautas de ahorro a `~/.claude/CLAUDE.md` e instala el comando `claude-proyecto`. |
| `claude-salida` | En `~/.claude/settings.json`, `verbose: false` y `outputStyle: "Concise"`: es lo que `/config` guarda al poner «Verbose output» en false y «Output style» en Concise. Se aplica en cada instalación y no toca el resto de ajustes. |

```bash
./init.sh --solo uv --solo claude-ahorro --solo serena --solo graphify    # solo esto
```

**Cómo se garantiza que siga funcionando.** Cada ítem tiene una verificación real: `serena --help`
responde, `serena-hooks` existe, el MCP `serena` está en `~/.claude.json` apuntando a un ejecutable
válido, y los hooks, las reglas y el bloque de `CLAUDE.md` están presentes. Si algo se rompe (por
ejemplo, si actualizas Claude Code y pierdes el registro, o borras un hook), vuelve a ejecutar
`./init.sh`: la auditoría lo marca como pendiente y lo repara. Tus otros ajustes nunca se borran, y
antes de cada cambio se guarda una copia `~/.claude/settings.json.bak-<fecha>`.

### Uso diario

1. **Una vez por proyecto**, dentro de su carpeta:

   ```bash
   cd ~/proyectos/mi-app
   claude-proyecto              # crea CLAUDE.md (plantilla) y el índice de Serena
   ```

   La primera vez Serena descarga el servidor de lenguaje del proyecto (Python, TypeScript, etc.).
   Algunos lenguajes necesitan el suyo instalado aparte: Go (`gopls`), Rust (`rust-analyzer`).
   Después, el índice **se actualiza solo** cuando cambian los archivos.
   `claude-proyecto --reindexar` lo reconstruye desde cero.

2. **Completa `CLAUDE.md`**: abre `claude` en la carpeta y ejecuta `/init`, o rellena la plantilla.
   Debe ser corto (50–150 líneas): qué es el proyecto, mapa de carpetas, comandos y convenciones.
   En proyectos grandes, añade `CLAUDE.md` pequeños en las subcarpetas principales: Claude los
   carga solo cuando trabaja en esa zona.

3. **Trabaja normal**: abre `claude` **dentro de la carpeta del proyecto** (no en `~`: Serena usa
   la carpeta actual como proyecto). Con `/mcp` compruebas que `serena` está conectado.
   Claude usará `find_symbol`, `get_symbols_overview` y `find_referencing_symbols` para leer solo la
   función o clase que necesita; el hook `remind` se lo recuerda si se pone a leer archivos enteros.

### Hábitos que más ahorran

| Hábito | Por qué |
|---|---|
| `/clear` al cambiar de tarea | Arrastrar el historial de otra tarea es el mayor gasto. |
| `/compact` en tareas largas | Resume la conversación y libera contexto. |
| `/context` y `/cost` | Ver qué ocupa el contexto y cuánto llevas gastado; mide antes de optimizar. |
| Pedidos concretos | «Arregla X en `archivo:línea`» gasta mucho menos que «revisa el proyecto». |
| Subagentes para explorar | «Usa un subagente para encontrar dónde se valida el pago»: la exploración no llena tu conversación. |
| Salidas cortas | Tests con `-q`/`--silent`, `\| tail -n 50`, `git diff --stat`. |
| Modelo adecuado | Tareas simples con un modelo más ligero (`/model`). |
| Pocos MCP activos | Desactiva los MCP que no uses en ese proyecto (`/mcp`). |

### Ajustes y solución de problemas

| Situación | Qué hacer |
|---|---|
| `serena` no aparece en `/mcp` | `claude mcp get serena`; si falta, `./init.sh --solo serena`. |
| Serena tarda en conectar la primera vez | Normal: descarga el servidor de lenguaje. `MCP_TIMEOUT=60000` ya da margen. |
| Quiero ver el panel de Serena | `http://localhost:24282/dashboard/index.html` mientras Claude está abierto. |
| Claude necesita leer algo bloqueado (p. ej. un lockfile) | Quita esa regla de `permissions.deny` en `~/.claude/settings.json` (las reglas `deny` tienen prioridad sobre `allow`). Si vuelves a ejecutar `./init.sh` con `claude-ahorro`, la regla se restaura. |
| Bloquear más carpetas en un proyecto | Añade reglas `deny` en `.claude/settings.json` del proyecto, p. ej. `"Read(./build/**)"`. `build/` y `target/` no se bloquean de forma global porque en algunos proyectos son código. |
| Actualizar Serena | `uv tool upgrade serena-agent` (o `./init.sh --solo serena`). |
| Generar o actualizar el grafo de un proyecto | `graphify update .` en la carpeta del proyecto (solo código, local y sin IA; deja `graphify-out/`). Para incluir la documentación, `/graphify .` dentro de Claude. Añade `graphify-out/` a `.gitignore` o a `.git/info/exclude`. |
| Actualizar o quitar Graphify | `uv tool upgrade graphifyy` (o `./init.sh --solo graphify`); para quitarlo, `graphify uninstall` y `uv tool uninstall graphifyy`. |
| Quitar Serena | `claude mcp remove --scope user serena`, `uv tool uninstall serena-agent` y borrar los hooks `serena-hooks` de `~/.claude/settings.json`. |

> **No se instalan «token optimizers» de terceros.** Prometen ahorros del 60–99%, pero miden contra
> «leer archivos completos», no contra lo que Claude Code ya hace (grep y lecturas parciales).
> Algunos instalan hooks globales en cada herramienta y pueden romper el prompt caching. Si quieres
> probar uno, mide con `/cost` las mismas tareas con y sin él.

## 14. Neovim como editor de código (LazyVim)

El ítem `nvim-config` deja Neovim con aspecto y funciones de editor de código usando
[LazyVim](https://www.lazyvim.org): pantalla de inicio «NEOVIM» con menú, árbol de archivos a la
izquierda con pestañas File / Buffers / Git, pestañas arriba, barra de estado, tema VS Code,
resaltado con treesitter, autocompletado, LSP, ESLint y Prettier para TypeScript/React y Tailwind.

- La configuración vive en `nvim/` de este repositorio (starter oficial de LazyVim). Los extras se
  activan en `nvim/lua/config/lazy.lua` y el aspecto se ajusta en `nvim/lua/plugins/aspecto.lua`.
- Si ya tenías otra configuración, se mueve a `~/.config/nvim.bak-<fecha>` (y los datos, estado y
  caché de Neovim a `~/.local/share/nvim.bak-<fecha>`, etc.). Para volver atrás, borra las carpetas
  nuevas y quita el sufijo `.bak-<fecha>` a las antiguas.
- La primera vez que abras archivos de un lenguaje, Mason descarga sus servidores (LSP) y se compila
  el resaltado: tarda un poco solo esa vez.
- El corrector ortográfico está en español e inglés (`spelllang = es,en`); el diccionario de
  español se descarga a `~/.local/share/nvim/site/spell`. Sin él, LazyVim subraya como error todo
  el texto en español de los Markdown.
- Si aparece «mason-lspconfig.nvim failed to install vtsls/eslint/tailwindcss/jsonls», falta `npm`:
  en Manjaro `sudo pacman -S npm` (o vuelve a ejecutar el ítem `nodejs`) y reabre `nvim`.
- El terminal debe usar una Nerd Font (JetBrainsMono en Manjaro, CaskaydiaCove en Ubuntu) para ver
  los iconos.

| Atajo | Acción |
|---|---|
| `Espacio e` | Mostrar u ocultar el árbol de archivos |
| `Espacio Espacio` | Buscar archivo |
| `Espacio /` | Buscar texto en el proyecto |
| `Shift+h` / `Shift+l` | Pestaña anterior / siguiente |
| `gd` · `gr` · `K` | Ir a definición · referencias · documentación |
| `Espacio gg` | lazygit |
| `Espacio` (y esperar) | Menú con todos los atajos |
| `:LazyExtras` | Activar más lenguajes y herramientas |

## 15. Alias de terminal (lg · nv · yz)

El ítem `atajos-terminal` añade un bloque con marcadores a `~/.zshrc` y `~/.bashrc` con un alias
por herramienta:

| Alias | Abre |
|---|---|
| `lg` | lazygit |
| `nv` | nvim |
| `yz` | yazi |

- Funciona en zsh y en bash (por eso está en los dos archivos).
- Se aplican al abrir una terminal nueva; en la sesión actual usa `source ~/.zshrc`
  (o `source ~/.bashrc` si usas bash).
- La instalación de los comandos la hacen los ítems `neovim`, `lazygit` y `yazi`; si aún no
  terminaron, el alias responderá «command not found».

## 16. Referencia rápida

```bash
./init.sh --ayuda                                  # todas las opciones
./init.sh --listar --sistema manjaro               # catálogo de Manjaro
./init.sh --simular --sistema ubuntu               # plan sin ejecutar
./init.sh --sistema manjaro --destino usb          # instalación desatendida de preguntas
./init.sh --solo docker --solo 06                  # módulos concretos
./init.sh --omitir wave                            # todo menos un ítem
./init.sh --solo-usb                               # solo optimizaciones USB
tail -f ~/.local/state/new-linux-conf/*.log        # seguir el registro
claude-proyecto                                    # preparar un proyecto para Claude + Serena
```
