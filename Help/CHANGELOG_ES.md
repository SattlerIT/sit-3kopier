# Registro de cambios — S-IT-3Kopier

Todos los cambios notables en S-IT-3Kopier, los más recientes primero.

## v3.5.1 — Diciembre 2026 · Mover con seguridad

Actualización recomendada para todos los que usan «Mover».

- **Corregido:** Al mover, un archivo de origen solo se elimina cuando está completo en el destino. Si en el destino ya hay un archivo con el mismo nombre y distinto contenido que no se sobrescribe, el archivo de origen se conserva y el registro indica el motivo.
- **Corregido:** Si una ejecución se interrumpe, por ejemplo por falta de espacio en el destino, no queda ningún archivo incompleto en el destino. Un archivo de destino existente no se modifica.
- **Corregido:** Las tareas en las que origen y destino son la misma carpeta, o en las que el destino está dentro del origen, no se ejecutan y se notifican como error.
- **Corregido:** Los nombres de archivo largos acortados ahora son únicos. Los archivos que ya se acortaron con una versión anterior se guardan una vez con el nuevo nombre.
- **Corregido:** Una nueva programación diaria o semanal ya no se inicia de inmediato si la hora configurada ya ha pasado hoy, sino en la próxima ejecución indicada.
- Los perfiles, filtros y ajustes existentes no cambian.

## v3.5 — Diciembre 2026 · Modo oscuro y copias a NAS más rápidas

- **Nuevo:** Modo oscuro – una casilla en ⚙ cambia todas las ventanas, incluido el programador, a fondos oscuros y texto claro. Más descansado para la vista en trabajos largos ante la pantalla; la disposición y los botones no cambian.
- **Mejorado:** Las copias a un NAS o unidad de red son bastante más rápidas cuando la mayoría de los archivos ya están en el destino: los archivos sin cambios se reconocen ahora mucho antes. La copia en sí no cambia.
- **Corregido:** Un perfil no se podía eliminar y «Nuevo» con un nombre ya usado sobrescribía el perfil existente. Ahora se elimina y un nombre ya usado muestra un aviso.
- **Corregido:** Correcciones de textos en varios idiomas.
- Los perfiles, filtros y ajustes existentes no cambian.

## v3.3.2.15 — Septiembre 2026 · Dieciocho idiomas y directorio del programa ordenado

- **Nuevo:** Doce idiomas más – **Croata, Esloveno, Serbio, Bosnio, Montenegrino, Búlgaro, Macedonio, Albanés, Rumano, Turco, Polaco y Danés**. La herramienta habla ahora dieciocho idiomas. El nombre del programa cambia también: 3Kopiraj, 3Copiază, 3Kopyala, 3Kopiuj.
- Como es habitual, la interfaz, los diálogos, los mensajes, el programador y los registros están traducidos; cada idioma tiene su propia página de ayuda.
- **Nuevo:** El directorio del programa está ahora ordenado. Los archivos de idioma, páginas de ayuda, configuraciones y perfiles residen ahora en sus propias carpetas (`Lang`, `Help`, `Config`, `Profile`); solo el programa y `_internal` permanecen en la raíz. Las instalaciones existentes se reorganizan al primer inicio – los perfiles, horarios y configuraciones se conservan y no necesitan ser modificados.
- **Nuevo:** El instalador también habla dieciocho idiomas. Sus archivos de idioma ahora se encuentran junto al archivo de instalación en lugar de dentro, permitiendo añadir más idiomas sin una nueva versión del programa.
- **Mejorado:** La selección de idioma en ⚙ se ajusta al número de idiomas encontrados – dos, tres o cuatro columnas. Las banderas están alineadas a la izquierda, proporcionando una visualización ordenada incluso con dieciocho entradas.
- **Mejorado:** Las páginas de ayuda ya no se enlazan entre sí. En su lugar, la ayuda sigue el idioma configurado en ⚙ – de modo que ningún enlace queda vacío si un paquete no contiene todos los idiomas.
- El conjunto de funciones no ha cambiado – los perfiles, filtros y configuraciones existentes permanecen inalterados.

## v3.3.2.10 — Septiembre 2026 · Neerlandés e Italiano

- **Nuevo:** Dos idiomas más – **Neerlandés** e **Italiano**. La herramienta habla ahora seis idiomas. El nombre del programa cambia también: 3Kopieer y 3Copia.
- Como es habitual, la interfaz, los diálogos, los mensajes, el programador y los registros están traducidos; ambos idiomas tienen su propia página de ayuda.
- La barra de idiomas en todas las páginas de ayuda ahora muestra seis idiomas.
- El programa en sí no ha cambiado – los perfiles, filtros y configuraciones existentes permanecen inalterados.

## v3.3.2.9 — Agosto 2026 · Versión internacional

- **Nuevo:** La herramienta habla ahora cuatro idiomas – Alemán, Inglés, Francés y Español. El idioma se selecciona durante la instalación y se puede cambiar en cualquier momento en ⚙; la selección muestra la bandera correspondiente a cada idioma. El nombre del programa cambia también: 3Kopier, 3Copy, 3Copier, 3Copiar.
- La interfaz, todos los diálogos, los mensajes de copia, el programador y los registros están traducidos. Cada idioma tiene su propia página de ayuda; las páginas están enlazadas entre sí.
- Los nombres de archivo y la configuración permanecen iguales en todos los idiomas (`3Kopier.ini`, perfiles como `.3ko`, carpeta `Logs`) – cambiar de idioma no afecta a los perfiles, filtros o configuraciones existentes.
- **Mejorado:** La configuración (⚙) ahora se muestra en dos columnas – izquierda para idioma y escala, derecha para retención y detalle de registros. La ventana es significativamente más baja y cabe completamente en la pantalla incluso con alta escala.
- **Mejorado:** Los botones de la barra de perfiles se adaptan a la longitud de su etiqueta, asegurando suficiente margen para el texto en cada idioma.

## v3.3.2.8 — Agosto 2026

- **Nuevo:** Tolerancia de marca de tiempo contra la deriva en NAS y unidades de red – en modo "solo si es más reciente", los archivos sin cambios ya no se reconocen erróneamente como más recientes debido a diferencias de segundos y se vuelven a copiar en cada ejecución (tolerancia de 2 segundos, como Robocopy /FFT).
- **Nuevo:** Icono 🛡 por perfil (junto a 🚫) – establece esta tolerancia (Automático / Siempre / Desactivado); "Automático" solo afecta a las rutas de red `\\` y es el valor predeterminado, "Siempre" ayuda con unidades de red mapeadas (`X:`, `Y:` …).
- **Mejorado:** Las rutas en la vista general de trabajos ya no se cortan en el borde, sino que se muestran truncadas correctamente (inicio…fin); la ruta completa se muestra en la información sobre herramientas.
- **Corregido:** La ventana de acción no se podía minimizar al iniciar desde la ventana del programador abierta; el botón de cerrar (X) ahora actúa como ⏹ Stop y solo interrumpe limpiamente esa ejecución.

## v3.3.2 — Julio 2026

- **Nuevo:** Indicador de velocidad – la barra de estado muestra la velocidad de transferencia actual durante la copia (ej. `157.4 MB/s`), también en la ventana de progreso del programador.
- **Nuevo:** Filtros de trabajo (🔰) por trabajo – exclusiones adicionales solo para ese trabajo o una regla SOLO ("copiar solo ciertos tipos de archivo"), ej. Trabajo 1 solo `*.pdf`. El icono 🔰 se vuelve verde una vez que se establece una regla; las exclusiones a nivel de perfil siguen aplicándose adicionalmente.
- **Nuevo:** Nivel de detalle de registro seleccionable (⚙) – Compacto (predeterminado) con una línea de resumen por trabajo, Detallado con una línea por directorio; los errores siempre se enumeran completamente en el registro.
- **Nuevo:** Cola para el programador – las ejecuciones conflictivas ya no se pierden sino que se ejecutan secuencialmente; las ventanas de resultados no bloquean la siguiente ejecución, ⏹ Stop solo cancela la ejecución actual. La ventana de acción también aparece en modo Bandeja y se puede minimizar; las cancelaciones se registran como "RESULTADO (CANCELADO)".

## v3.3.1 — Julio 2026 · Cambio a Python

- Cambio completo de AutoIt a Python – el funcionamiento y el flujo de trabajo no cambian, los archivos de perfil `3Kopier.ini` y `.3ko` existentes funcionan sin ajustes.
- Las operaciones de copia se ejecutan en segundo plano – la interfaz sigue siendo receptiva incluso con muchos archivos o unidades de red lentas; copia por bloques, "Stop" actúa de inmediato.
- **Nuevo:** Programador automático – ejecutar perfiles según un horario en segundo plano, incluidos el modo silencioso y el modo Bandeja con inicio automático.
- **Nuevo:** Lista de exclusión – excluir archivos y carpetas completas (cachés de navegador, archivos temporales, grandes formatos de imagen) de la copia; con valores predeterminados listos para usar, ajustables por perfil.
- **Nuevo:** Modo de suspensión después de la copia como alternativa al apagado (ambas opciones son mutuamente excluyentes).
- Nuevos ajustes (⚙): Escala 90–200 %, retención de registros (1 día a ilimitado) con limpieza inmediata; los registros ahora son archivos separados por ejecución en la carpeta `Logs`.
- Ventana de resultados revisada (columna separada por trabajo); el menú desplegable de perfiles se carga inmediatamente sin botón "Cargar"; las rutas muy largas se muestran truncadas (inicio…fin), ruta completa en la información sobre herramientas.
- Rutas de red/NAS (UNC) mejoradas, cálculo del tamaño de datos sin congelamientos; el resumen de resultados ahora está en la parte superior; correcciones menores de diseño; `Lizenz.txt` incluido.

## v3.2.1 — Versión AutoIt

- Manejo automático de rutas largas (MAX_PATH): las rutas de destino de más de 260 caracteres se acortan automáticamente – primero el nombre del archivo, luego la última subcarpeta si es necesario. Los nombres acortados reciben la marca `-3k`.
- El tamaño de los datos se refleja correctamente en la visualización y la barra de progreso incluso con rutas largas.
- El tamaño del registro se limita automáticamente a 512 KB – las entradas más antiguas se eliminan, las ejecuciones recientes se conservan.

## v3.2.0 — Versión AutoIt

- Las opciones de sobrescritura/movimiento por trabajo ahora se guardan tanto en el INI como en los perfiles `.3ko`.
- Los directorios de destino se crean antes de la verificación; las rutas de red se omiten durante el cálculo del tamaño de datos sin congelamientos.
- Correcciones visuales: espaciado de encabezados, anchos de etiquetas y posiciones de casillas de verificación revisados.

---

© 2026 Sattler IT-Service, Greifenstein · Autor: Hans Udo Sattler