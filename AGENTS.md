# AGENTS.md

Guía para agentes que trabajan en este repositorio.

## Propósito

`nhopkg-extras` convierte paquetes `.deb` y `.rpm` al formato `.nho` y los instala con `nhopkg`. Solo cubre conversión/instalación de paquetes binarios (no compila desde fuentes).

Herramientas principales:

- `bindeb2nho`: convierte e instala un `.deb`.
- `binrpm2nho`: convierte e instala un `.rpm`.
- `update-maps`: actualiza los mapas de dependencias.

## Estructura

- `bindeb2nho`, `binrpm2nho`, `update-maps`: scripts Bash de entrada.
- `lib/libextracommon`: lógica compartida (logs, selección de herramientas, carga de libs nhopkg, mapas de dependencias, resolución/instalación de dependencias, creación/instalación de `.nho`).
- `maps/deb.map`, `maps/rpm.map`: diccionarios TSV de dependencias (`deb|rpm<TAB>nombre-origen<TAB>candidato[,candidato...]`).
- `README.md`: uso para usuarios.
- `AGENTS.md`: esta guía y el estado del trabajo.

No hay suite de pruebas automatizadas (`tests/` aún no existe).

## Comandos útiles

```sh
./bindeb2nho --help
./binrpm2nho --help
./update-maps --help

# Conversión (ejemplos)
./bindeb2nho -o salida paquete.deb
./binrpm2nho -o salida paquete.rpm
./bindeb2nho --no-install -o salida paquete.deb

# Actualizar mapas
./update-maps --dry-run
./update-maps --only-deb
./update-maps --only-rpm
```

Validación manual cuando se cambie lógica: probar con al menos un `.deb` y un `.rpm` reales (idealmente en sandbox), revisando conversión, resolución de dependencias y el caso `--no-install`. No hay lint/test automatizado configurado en el repo.

## Convenciones y decisiones técnicas

- Mantener scripts en Bash y el estilo simple del proyecto (funciones pequeñas, `extra_*` para utilidades comunes).
- Regla de herramientas:
  - `rpm`, `rpm2cpio`, `dpkg`, `dpkg-deb` se ejecutan **siempre** desde busybox de nhopkg.
  - Para el resto (`tar`, `zstd`, `sha256sum`, `awk`, etc.) usar primero la herramienta del sistema; si no existe, usar busybox como respaldo.
- Busybox se localiza por `EXTRAS_BUSYBOX`, luego `NHOPKG_BB_DIR/busybox` o `/usr/lib/nhopkg/bin/busybox`, luego `busybox` en `PATH`.
- Las libs de nhopkg se cargan desde `/usr/lib/nhopkg` (con respaldo local `lib/nhopkg/` si existiera). La resolución de dependencias usa la semántica de nhopkg (nombre instalado/repo y `# Provides:`).
- El `.nho` se arma como nhoid (formato 0.5) + `data.tar.zst` + hooks; nombre `<nombre>-<pkgver>-<pkgrel>.linux-<arch>.nho`.
- Normalización de versiones/arquitecturas:
  - Debian `[epoch:]upstream-revision` -> `pkgver`/`pkgrel` (sin revisión => `pkgrel=1`; epoch se avisa y se descarta).
  - RPM `[epoch:]version-release` -> `pkgver`/`pkgrel` (epoch se avisa y se descarta).
  - Arquitecturas: `amd64/x86_64`, `arm64/aarch64`, `i386/i686`, `armhf/armv7h`, `all/noarch -> any`.

## Dependencias y mapas

- `.deb`: `Depends`/`Pre-Depends` son obligatorias; `Recommends`/`Suggests` opcionales. Alternativas `a | b` se prueban en orden; se quitan restricciones de versión y calificadores (`:any`, `:amd64`).
- `.rpm`: `Requires` obligatorias; `Recommends`/`Suggests` opcionales. Se omiten `rpmlib(...)`, `rtld(...)`, `config(...)`, `bundled(...)`, rutas absolutas y lo que el propio paquete proporciona. Sonames se limpian (`libc.so.6(GLIBC_2.34)(64bit)` -> `libc.so.6`).
- Orden de traducción/resolución: entrada exacta en mapa; soname sin versión; nombre sin restricción; si no hay mapa, intentar el nombre tal cual contra nhopkg. Luego resolver por nombre y por `# Provides:`.
- Si una dependencia obligatoria no resuelve, fallar con error claro indicando qué entrada falta en `maps/<tipo>.map`. Las opcionales no encontradas solo se avisan.
- `--nodeps` omite resolución y guarda dependencias solo traducidas. `--no-install` resuelve pero no instala paquete/dependencias faltantes. Las opcionales resueltas se listan pero no se instalan en ese paso.
- Al editar mapas, conservar entradas manuales y el bloque autogenerado `# BEGIN update-maps` / `# END update-maps` (lo regenera `update-maps`).

## Estado / hoja de ruta

1. `lib/libextracommon` + `bindeb2nho` con un `.deb` simple: hecho.
2. `binrpm2nho` con un `.rpm` simple: hecho.
3. Dependencias con mapas Arch/Alpine y `Provides:`: hecho (núcleo). Probado con paquetes reales en sandbox; faltan scripts de mantenimiento, `conffiles` y manejo de conflictos.
4. Documentación y pruebas automáticas: pendiente.

## Riesgos / cosas a cuidar

- Scripts de mantenimiento del paquete con rutas/supuestos de la distro de origen (traducción a hooks nhopkg incompleta).
- Conflictos de archivos con paquetes ya instalados.
- Nombres de dependencias ausentes en nhopkg: el error debe decir qué entrada falta en el mapa.
- `.rpm` con payload zstd: `rpm2cpio` de busybox 1.37 no lo soporta; se usa `zstd` + `cpio` y debe fallar con error claro si falta `zstd`.
- Diferencias de versión entre Arch y Alpine en una misma entrada de mapa.
- `--noconfirm` está reservado para fases siguientes (no implementado como flujo completo).
