# English Platform — instaladores para Windows

Este repositorio solo contiene los instaladores publicados en **Releases**. El código no está aquí.

## Instalar en un computador del colegio

1. Usa el **instalador completo** `English Platform Setup <versión>.exe` (~1,2 GB, incluye todo el
   contenido del curso). **No está publicado aquí**: lo entrega el equipo de desarrollo en memoria
   USB o por un enlace privado. Las versiones de este repositorio son actualizaciones livianas
   (~120 MB, sin contenido) que los equipos ya instalados descargan e instalan solos.
2. Ejecútalo con una cuenta de **administrador**. Si Windows muestra «Windows protegió su PC»,
   elige **Más información → Ejecutar de todas formas** (el instalador aún no tiene firma de código).
3. Abre **English Platform** y activa el equipo con un usuario de estudiante o con un código de
   activación del docente (necesita internet la primera vez).

Instalación silenciosa (sin ventanas): `"English Platform Setup <versión>.exe" /S`

## Actualizaciones automáticas

No hay que hacer nada en los equipos. La tarea programada **English Platform Updater** revisa
este repositorio al encender el equipo y cada 3 horas, y cuando hay una versión nueva la instala en
silencio **mientras la aplicación está cerrada**. Solo instala versiones firmadas por el equipo de
desarrollo. El progreso de los estudiantes se conserva.

- Registro: `C:\Program Files\EnglishPlatformUpdater\update.log`
- Forzar una revisión ahora (PowerShell como administrador):
  `Start-ScheduledTask 'English Platform Updater'`
