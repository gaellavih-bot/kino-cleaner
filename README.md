# Kino Cleaner

**Kino Cleaner** es una utilidad de mantenimiento para terminal, escrita en Bash, orientada a Arch Linux y distribuciones derivadas. No tiene interfaz gráfica ni depende de un entorno de escritorio.

> Estado: versión inicial 1.0.0. Probada mediante verificaciones estáticas y pruebas básicas; todavía requiere validación en distintas distribuciones derivadas.

## Características

- Menú interactivo de terminal y opciones para scripting.
- Diagnóstico de almacenamiento, cachés, paquetes huérfanos, journal y runtimes Flatpak.
- Limpieza de caché de Pacman mediante `paccache`, conservando dos versiones por paquete.
- Limpieza opcional de cachés conocidas de Firefox, Chromium y Spotify, únicamente con la aplicación cerrada.
- Limpieza opcional de runtimes Flatpak que el propio Flatpak considera no utilizados.
- Reducción opcional del journal de systemd.
- Los paquetes huérfanos se muestran, pero nunca se eliminan automáticamente.

## Seguridad y límites

Kino Cleaner está diseñado para ser conservador:

- No borra documentos, descargas, partidas, proyectos ni configuraciones.
- No elimina perfiles, cookies ni datos de usuario de navegadores.
- En Spotify solo contempla `~/.cache/spotify/Browser/Cache`. No toca `Data`, `Users`, almacenamiento sin conexión ni otros directorios.
- No limpia automáticamente cachés de AUR (`yay`/`paru`), Go, Bun, Puppeteer o NVIDIA.
- No ejecuta actualizaciones del sistema ni elimina paquetes huérfanos.
- Las operaciones destructivas requieren confirmación interactiva.

La limpieza de cachés puede hacer que algunas aplicaciones tarden más en iniciar o vuelvan a descargar recursos. Revisá cada confirmación antes de aceptarla.

## Compatibilidad

- Arch Linux
- Distribuciones derivadas que se identifiquen como Arch mediante `/etc/os-release` o dispongan de `pacman` (por ejemplo, CachyOS, EndeavourOS, Manjaro y Garuda).
- Bash 4 o superior.

Algunas funciones son opcionales y se omiten si falta su herramienta correspondiente. Para limpiar la caché de paquetes se recomienda `pacman-contrib` (`paccache`). Flatpak y systemd-journald son opcionales.

## Instalación

Cloná el repositorio y ejecutá:

```bash
git clone https://github.com/USUARIO/kino-cleaner.git
cd kino-cleaner
chmod +x install.sh
./install.sh
```

Si usás Fish y `~/.local/bin` todavía no está en tu `PATH`:

```fish
fish_add_path -U ~/.local/bin
```

Después:

```bash
kino-cleaner
```

Para instalar `paccache` si no está disponible:

```bash
sudo pacman -S pacman-contrib
```

## Uso

```bash
kino-cleaner                 # menú interactivo
kino-cleaner --diagnose      # diagnóstico de solo lectura
kino-cleaner --clean-pacman  # limpieza de caché Pacman, con confirmación
kino-cleaner --clean-user    # cachés compatibles, con confirmación
kino-cleaner --flatpak       # runtimes Flatpak no utilizados
kino-cleaner --orphans       # listar huérfanos, sin eliminarlos
kino-cleaner --all           # mantenimiento completo, con confirmaciones
kino-cleaner --help
kino-cleaner --version
```

`--all` no es un modo silencioso: las acciones que modifican el sistema siguen pidiendo confirmación. En entornos sin terminal interactiva, esas acciones se omiten.

## Desinstalación

Desde la carpeta del repositorio:

```bash
./uninstall.sh
```

Esto elimina únicamente el ejecutable instalado en `~/.local/bin/kino-cleaner` (o en `KINO_CLEANER_INSTALL_DIR` si se configuró).

## Pruebas

```bash
bash tests/test-kino-cleaner.sh
```

También se puede verificar la sintaxis con:

```bash
bash -n kino-cleaner install.sh uninstall.sh
```

## Contribuir

Los reportes de errores y mejoras son bienvenidos. Antes de agregar una operación de limpieza, documentá exactamente qué rutas modifica, cómo detecta que son seguras y qué confirmación requiere.

## Licencia

MIT. Ver [LICENSE](LICENSE).
