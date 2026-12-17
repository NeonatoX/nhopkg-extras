# Plan: nhopkg-extras

Proyecto para convertir e instalar paquetes `.deb` y `.rpm` en nhopkg usando
las librerías de nhopkg y las herramientas de busybox. Solo conversión e
instalación, sin compilar desde fuentes.

La idea es convertir cada paquete a `.nho` antes de instalarlo en un sistema
con nhopkg. El `.nho` se guarda en el directorio actual o en la ruta de
`--output`, y luego se instala con `nhopkg -R -i`.

Herramientas: `bindeb2nho` y `binrpm2nho`.

## Estructura

- `bindeb2nho` y `binrpm2nho`: dos scripts Bash, misma convención que
  `neonatox-makepkg`.
- `lib/common.sh`: carga de libs de nhopkg, cabecera nhoid, creador de `.nho`
  (reutiliza la lógica de `makepkg`), resolución de dependencias con
  `dep_resolve_from_nhoid` y llamada a `nhopkg -R -i`.
- `lib/deb.sh` y `lib/rpm.sh`: lectura de cada formato y extracción.
- `maps/deb.map` y `maps/rpm.map`: diccionario de dependencias.
- `tests/` y `README.md`.

## Herramientas: sistema, busybox y excepciones

- Regla general: usar la herramienta del sistema si existe; si no existe,
  usar la de busybox como respaldo. Ejemplos: `ar`, `tar`, `cpio`, `gzip`,
  `xz`, `bzip2`, `zstd`, hashes.
- Excepción: `rpm` y `dpkg` siempre son los de busybox. Ahí se usa todo lo
  necesario de esos applets (`rpm`, `rpm2cpio`, `dpkg`, `dpkg-deb`).
- El busybox de nhopkg se invoca con el helper `nhopkg_bb`.
- Las libs se buscan en `/usr/lib/nhopkg`, con respaldo en `lib/nhopkg/` del
  repo, igual que en makepkg.

## Flujo común

1. Extraer metadatos y contenido a un directorio temporal.
2. Normalizar nombre, versión, release, arquitectura, licencia, descripción y
   URL al formato de nhopkg.
3. Convertir dependencias con los mapas de Arch/Alpine (ver sección
   Dependencias). Separar obligatorias de recomendadas.
4. Resolver e instalar faltantes con `nhopkg -R -S`. Opciones `--nodeps` y
   `--noconfirm`.
5. Convertir scripts del paquete a hooks de nhopkg (`npostinstall`,
   `npostremove`, etc.). Si un script no se puede traducir, avisar y no
   ejecutarlo.
6. Armar el `.nho` (mismo formato que makepkg: nhoid + `data.tar.zst` +
   hooks) y guardarlo en el directorio actual o en `--output`.
7. Instalar el `.nho` con `nhopkg -R -i`.
8. Avisar de archivos de configuración (`conffiles`) y de conflictos con
   paquetes ya instalados.

## Específico de cada formato

### `.deb`

- `ar` extrae `control.tar.*` y `data.tar.*`.
- Leer `control`, `conffiles` y scripts `preinst/postinst/prerm/postrm`.
  `dpkg` y `dpkg-deb` de busybox se usan cuando aportan (por ejemplo, salida
  de control), sin depender de los de la distro.
- Versión Debian `epoch:upstream-revision` → `pkgver`/`pkgrel`.
- `Depends`/`Pre-Depends` → obligatorias.
- `Recommends`/`Suggests` → opcionales.

### `.rpm`

- Leer cabecera con `rpm -qp` (busybox) y el payload con `rpm2cpio` (busybox)
  + `cpio`.
- `Requires` → obligatorias.
- `Recommends`/`Suggests` → opcionales.
- `Provides`/`Obsoletes`/`Conflicts` → conflictos.
- Versión `epoch:version-release` → `pkgver`/`pkgrel`.

## Dependencias: Arch/Alpine primero, luego PROVIDES

- Los mapas manuales `maps/deb.map` y `maps/rpm.map` traducen el nombre de la
  distro a un nombre de paquete de Arch Linux o Alpine Linux siempre que sea
  posible.
- Formato TSV: `deb<TAB>nombre-raro<TAB>nombre-arch[,nombre-alpine]` y
  `rpm<TAB>nombre-raro<TAB>nombre-arch[,nombre-alpine]`.
- Cubre nombres de distro (`libc6` → `glibc`), sonames
  (`libc.so.6()(64bit)` → `glibc`) y virtuales (`libGL.so.1` → `mesa`).
- Orden de búsqueda:
  1. Entrada exacta en el mapa.
  2. Soname sin versión.
  3. Nombre sin restricción de versión.
  4. Si el nombre no está en el mapa, se intenta igual contra nhopkg.
- Después de traducir, nhopkg resuelve: primero por nombre de paquete y si no
  existe, por `# Provides:` de los paquetes (como ya hace
  `resolve_virtual_package` en `libnhopkg_udepsys`). Para evitar el recorrido
  lento de `resolve_virtual_package`, la resolución usa un índice de
  `Provides` construido una vez por ejecución con la misma semántica.
- Si nada resuelve, se reporta como dependencia no encontrada y se dice qué
  entrada falta en el mapa.
- Paquetes reales probados: Debian `libffi8`, `samba-libs`; Fedora `popt`,
  `openldap`. Algunos fallan por librerías ausentes en el repositorio de
  nhopkg (`cyrus-sasl`, `libbsd`, `talloc`, `tdb`, `tevent`), no por el mapa.

## Fases

1. `lib/libextracommon` + `bindeb2nho` con un `.deb` simple (hecho).
2. `binrpm2nho` con un `.rpm` simple. (hecho)
3. Dependencias con mapas Arch/Alpine y PROVIDES: hecho. Pruebas con
   paquetes reales en sandbox; faltan scripts, conffiles y conflictos.
4. Documentación y pruebas automáticas.

## Riesgos

- Scripts de mantenimiento con rutas fijas o supuestos de la distro.
- Conflictos de archivos con paquetes ya instalados.
- Nombres de dependencias que no existen en nhopkg; los mapas deben ser
  fáciles de editar y el error debe decir qué entrada falta.
- Compresión zstd en `.rpm` modernos: el `rpm2cpio` de busybox 1.37 no
  soporta zstd. `binrpm2nho` localiza el payload en la cabecera y usa `zstd`
  + `cpio` del sistema; si falta `zstd`, falla con un error claro.
- Diferencias de versión entre Arch y Alpine en una misma entrada.
