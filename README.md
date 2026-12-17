# nhopkg-extras

Herramientas para convertir paquetes `.deb` y `.rpm` a `.nho` e instalarlos
con nhopkg.

Estado actual: **fase 3** (dependencias con mapas y `Provides`). Ver
[PLAN.md](PLAN.md).

## Requisitos

- Bash.
- nhopkg instalado y en `PATH` para resolver dependencias e instalar.
- Librerías de nhopkg (`/usr/lib/nhopkg`) y repositorios sincronizados
  (`nhopkg --update`) para resolver dependencias. Si no están y se usa
  `--no-install`, se guardan los nombres traducidos sin resolver.
- busybox de nhopkg para `dpkg-deb`, `rpm`, `rpm2cpio` y `cpio` (obligatorio).
- Herramientas del sistema (`tar`, `zstd`, `sha256sum`, `awk`, `od`, `tail`).
  Si faltan, se usa la versión de busybox como respaldo.
- Para `.rpm` con payload zstd (Fedora, RHEL 9+, AlmaLinux 9+), `zstd` es
  obligatorio: el `rpm2cpio` de busybox solo lee gzip, bzip2 y xz.

Rutas de busybox:

1. Variable `EXTRAS_BUSYBOX` (ruta al binario `busybox`).
2. `NHOPKG_BB_DIR/busybox` o `/usr/lib/nhopkg/bin/busybox`.
3. `busybox` en `PATH`.

`rpm`, `rpm2cpio`, `dpkg` y `dpkg-deb` siempre se ejecutan desde busybox.
Las demás herramientas usan primero la del sistema y luego busybox.

## bindeb2nho

Convierte un `.deb` a `.nho` y lo instala con `nhopkg -R -i`.

```sh
./bindeb2nho [opciones] paquete.deb
```

Opciones:

- `-o, --output <dir>`: directorio del `.nho` (por defecto, el actual).
- `--nodeps`: omite la resolución de dependencias y pasa `--no-check-deps`
  a nhopkg al instalar.
- `--noconfirm`: sin preguntas (reservado para fases siguientes).
- `--no-install`: resuelve dependencias y crea el `.nho`, pero no instala
  el paquete ni las dependencias faltantes.
- `-h, --help`: ayuda.

Ejemplo:

```sh
./bindeb2nho -o salida hello-deb_1.2-3_all.deb
```

## binrpm2nho

Convierte un `.rpm` a `.nho` y lo instala con `nhopkg -R -i`.

```sh
./binrpm2nho [opciones] paquete.rpm
```

Opciones:

- `-o, --output <dir>`: directorio del `.nho` (por defecto, el actual).
- `--nodeps`: omite la resolución de dependencias y pasa `--no-check-deps`
  a nhopkg al instalar.
- `--noconfirm`: sin preguntas (reservado para fases siguientes).
- `--no-install`: resuelve dependencias y crea el `.nho`, pero no instala
  el paquete ni las dependencias faltantes.
- `-h, --help`: ayuda.

Ejemplo:

```sh
./binrpm2nho -o salida hello-2.12.1-1.fc41.x86_64.rpm
```

## update-maps

Actualiza `maps/deb.map` y `maps/rpm.map` con los paquetes de los
repositorios de nhopkg.

```sh
./update-maps [opciones]
```

Opciones:

- `--repo-root <dir>`: raíz del sistema nhopkg (por defecto, `NHOPKG_ROOT` o `/`).
- `--deb-contents <ruta|url>`: índice Contents de Debian (archivo local o URL).
  Por defecto descarga `Contents-amd64.gz` de Debian stable.
- `--only-deb`: actualiza solo `maps/deb.map`.
- `--only-rpm`: actualiza solo `maps/rpm.map`.
- `--dry-run`: muestra las entradas nuevas sin escribir los mapas.
- `-h, --help`: ayuda.

Cómo funciona:

1. Lee los archivos de los paquetes de nhopkg
   (`/var/nhopkg/repo/<repo>/files`). Si faltan, descarga
   `core.files.tar.zst` y `core.packages.tar.zst` desde la URL del
   repositorio en `nhopkg.conf`.
2. Construye un índice de bibliotecas: nombre de `.so` → paquete nhopkg.
3. Para RPM, cada biblioteca del índice genera una entrada
   `rpm<TAB>soname<TAB>paquete`. Primero se prueban paquetes nativos y
   después los `lib32-*`.
4. Para Debian, descarga el índice Contents y relaciona cada paquete Debian
   con el paquete nhopkg que contiene sus bibliotecas versionadas.
5. Conserva las entradas manuales y escribe las nuevas en un bloque entre
   `# BEGIN update-maps` y `# END update-maps`. Al repetir la ejecución, ese
   bloque se regenera y las entradas manuales no se tocan.

Si un paquete Debian no comparte bibliotecas con nhopkg (por ejemplo
`ibus-m17n`), no se genera entrada y hay que añadirla a mano.

## Qué hace la fase 1

1. Lee el control del `.deb` con `dpkg-deb -e` (busybox) y extrae el
   contenido con `dpkg-deb -x` (busybox).
2. Toma del `control`: `Package`, `Version`, `Architecture`, `Maintainer`,
   `Description`, `Homepage`, `Provides`, `Conflicts`, `Breaks`, `Replaces`.
3. Convierte la versión Debian `[epoch:]upstream-revision` a `pkgver` y
   `pkgrel` (si no hay revisión, `pkgrel=1`). El epoch se avisa y se
   descarta.
4. Convierte la arquitectura: `amd64`→`x86_64`, `arm64`→`aarch64`,
   `i386`→`i686`, `armhf`→`armv7h`, `all`/`noarch`→`any`.
5. Crea `data.tar.zst` con el contenido y un `nhoid` formato 0.5 con
   nombre, versión, release, arquitectura, SO, tamaño, descripción, URL,
   SHA256, Provides, Conflicts y Replaces.
6. Guarda el `.nho` como `<nombre>-<pkgver>-<pkgrel>.linux-<arch>.nho`
   y lo instala con `nhopkg -R -i`.

## Qué hace la fase 2

1. Lee la cabecera con `rpm -qpi` (busybox): `Name`, `Version`, `Release`,
   `Epoch`, `Group`, `License`, `URL`, `Summary`, `Description`.
2. La versión RPM `version-release` pasa directa a `pkgver` y `pkgrel`. El
   epoch se avisa y se descarta.
3. Deduce la arquitectura del nombre del `.rpm` (`noarch`→`any`,
   `x86_64`, `i686`, `aarch64`, `armv7hl`→`armv7h`, etc.). Si no puede,
   avisa y usa la arquitectura de la máquina.
4. Extrae el payload:
   - Payload gzip, bzip2 o xz: `rpm2cpio` (busybox) + `cpio`.
   - Payload zstd: `rpm2cpio` de busybox no lo soporta; se localiza el
     payload en la cabecera y se descomprime con `zstd` + `cpio`.
   - Paquete sin archivos: avisa y crea el `.nho` vacío.
5. Crea el `.nho` igual que en la fase 1 y lo instala con `nhopkg -R -i`.

La descripción del `.nho` toma `Summary`; si falta, la primera línea de
`Description`. `License` y `Group` van al `nhoid`.

## Dependencias (fase 3)

### Lectura

- **`.deb`**: `Depends` y `Pre-Depends` son obligatorias; `Recommends` y
  `Suggests` son opcionales. Se separan por comas; las alternativas `a | b`
  se prueban en orden. Se quitan restricciones de versión y calificadores de
  arquitectura (`:any`, `:amd64`).
- **`.rpm`**: se leen de la cabecera RPM `Requires` (obligatorias),
  `Recommends` y `Suggests` (opcionales). Se omiten `rpmlib(...)`,
  `rtld(...)`, `config(...)`, `bundled(...)`, rutas absolutas y lo que el
  propio paquete ya proporciona (`Provides` propios). Los nombres de soname
  se limpian: `libc.so.6(GLIBC_2.34)(64bit)` → `libc.so.6`.

### Mapas

`maps/deb.map` y `maps/rpm.map` son TSV:

```
deb<TAB>nombre-deb<TAB>arch[,alpine]
rpm<TAB>nombre-rpm<TAB>arch[,alpine]
```

Cada línea lista uno o más candidatos separados por coma (por ejemplo
Arch y Alpine). Se usa el primero que nhopkg resuelva. Si el nombre exacto
no está en el mapa, para sonames se prueba también sin versión
(`libfoo.so.6` → `libfoo.so`). Si no hay entrada, se intenta el nombre tal
cual contra nhopkg.

### Resolución e instalación

1. Se traduce cada dependencia con el mapa.
2. Se resuelve con nhopkg en este orden: instalado por nombre, instalado
   por `# Provides:`, repositorio por nombre, repositorio por `# Provides:`.
   Se usa el mismo formato de estado y de repositorios de nhopkg
   (`/var/nhopkg`, `NHOPKG_ACTIVE_REPOS`). Dentro de la resolución se usa un
   índice de `Provides` con la misma semántica que
   `resolve_virtual_package`, para no recorrer el repositorio completo en
   cada dependencia.
3. Si una dependencia obligatoria no resuelve, se muestra el texto original
   y los candidatos probados, y se detiene con error. La indicación es
   revisar la entrada en `maps/<tipo>.map`.
4. Las dependencias opcionales no encontradas se avisan y se omiten.
5. Las dependencias obligatorias resueltas se escriben como `# Dep(post):`;
   las opcionales como `# OptionalDep(post):`.
6. Los paquetes faltantes de las dependencias obligatorias se instalan con
   `nhopkg -R -S <paquete>`. nhopkg resuelve las dependencias transitivas de
   esos paquetes.
7. Luego se crea el `.nho` y se instala con `nhopkg -R -i`.

`--nodeps` omite la resolución y guarda las dependencias solo traducidas.
`--no-install` resuelve pero no instala el paquete ni las dependencias
faltantes (solo avisa cuáles faltan). Las dependencias opcionales resueltas
se listan en el `.nho`, pero este paso no las instala.

### Pruebas realizadas con paquetes reales

- Debian `libffi8` (`.deb`): `libc6` → `glibc`; `glibc` faltaba y se
  instaló con `nhopkg -R -S`; luego se instaló el `.nho` y `libffi8` quedó
  registrado.
- Fedora `popt` (`.rpm`, payload zstd): requiere `libc.so.6` → `glibc`;
  dependencia ya instalada, `.nho` instalado con `nhopkg -R -i`.
- Debian `samba-libs` y Fedora `openldap`: se traducen y resuelven
  dependencias existentes. `samba-libs` informa faltantes que no están en
  el repositorio de nhopkg (`libbsd`, `talloc`, `tdb`, `tevent`); `openldap`
  informa faltante `libsasl2.so.3` → `cyrus-sasl`.
- Prueba de `Provides`: un `.deb` de prueba con `Depends: libwbclient0`
  resolvió `libwbclient` por `# Provides:` de `samba-libwbclient` y lo
  instaló con `nhopkg -R -S`.

## Pendiente (fases siguientes)

- Scripts de mantenimiento (`preinst/postinst/prerm/postrm` en `.deb`,
  scriptlets en `.rpm`) convertidos a hooks; `conffiles` y conflictos.
- Paquetes reales que usan librerías ausentes en el repositorio de nhopkg
  (`cyrus-sasl`, `libbsd`, `talloc`, `tdb`, `tevent`): faltan paquetes en el
  repositorio, no entradas en los mapas.
- Pruebas automáticas.

## Estructura

- `bindeb2nho`: conversor `.deb` → `.nho` + instalación.
- `binrpm2nho`: conversor `.rpm` → `.nho` + instalación.
- `update-maps`: actualiza `maps/deb.map` y `maps/rpm.map` con el repo de
  nhopkg y el índice Contents de Debian.
- `lib/libextracommon`: utilidades comunes (busybox, herramientas, mapas,
  resolución de dependencias, creación del `.nho`, instalación con nhopkg).
- `maps/deb.map`, `maps/rpm.map`: mapas de dependencias a Arch/Alpine.
- `PLAN.md`: plan del proyecto.
