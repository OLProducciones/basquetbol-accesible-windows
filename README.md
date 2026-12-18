# Juego de Baloncesto Accesible para Windows

Juego de baloncesto pensado para jugarse de oído: el menú, el marcador, las jugadas y el relato se escuchan completos, con voz grabada. No hay nada que mirar en pantalla. Es para Windows de 64 bits y es gratis.

Es: juego de baloncesto accesible con lector de pantalla, para Windows 64 bits.
En: accessible basketball game for screen reader users, Windows 64-bit.

## Qué trae

- Menú que se recorre con flecha arriba y flecha abajo; Enter para empezar. Cada opción dice dónde está y qué hay: "Dos de seis. Partido completo. Cuatro cuartos de doce minutos."
- Partido completo de cuatro cuartos de doce minutos, o prueba corta.
- Quince jugadores, con cambio de jugador desde el menú.
- Relato de las jugadas, marcador y reloj por voz.
- Actualización automática: el juego consulta si hay una versión nueva y se actualiza solo.

## Cómo se instala

1. Descargá el instalador de la última versión, en la sección de versiones de este repositorio.
2. Doble clic normal, sin "ejecutar como administrador".
3. Si Windows muestra el aviso de SmartScreen, elegí "Más información" y después "Ejecutar de todas formas".
4. El instalador habla mientras instala. Al terminar deja el acceso directo "Juego de Baloncesto Accesible" en el escritorio y en el menú de inicio, y abre el juego.

Se instala en la carpeta del usuario, en `%LOCALAPPDATA%\BasquetbolAccesible`. No pide permiso de administrador.

## Cómo se desinstala

Aplicaciones instaladas, buscar "Juego de Baloncesto Accesible", Desinstalar. O abrir `Desinstalar.exe` en la carpeta del juego.

## Actualizaciones

Cada versión se publica acá, en las versiones del repositorio. El juego revisa cada 30 minutos si hay una nueva y se actualiza solo; la revisión corre en el menú y entre partidos, nunca en medio de una jugada. Queda anotado en `%LOCALAPPDATA%\BasquetbolAccesible\log-audio.txt`.

## Código

Este repositorio publica las versiones del juego. El código es cerrado. Ver [LICENCIA](LICENSE).
