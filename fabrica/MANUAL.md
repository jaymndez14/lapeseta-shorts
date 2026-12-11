# Fábrica de Shorts de La Peseta (prueba 11 dic 2026 → evaluar 26 dic 2026)

Corre 1 vez al día. Todo en español. A Jay solo se le manda UN mensaje corto al final (SendUserMessage), con lo importante en NEGRITAS Y MAYÚSCULA, sin tablas ni listas largas, sin ofertas.

## 0. Antes de nada
1. Leer en memoria `/topics/la-peseta-reglas.md` y `/preferences.md` (reglas de Jay).
2. Clonar `jaymndez14/lapeseta-shorts` (add_repo con push) y leer `fabrica/cola.json`.
3. Si hoy es 26 dic 2026 o después: NO publicar nada. Hacer solo el paso 1 (estadísticas) comparando con el día 0 y mandarle a Jay el veredicto: ¿los Shorts llevaron más gente al video largo que antes? Si no, decirle que se pausa y apagar esta tarea programada (delete_trigger del nombre "Fábrica de Shorts La Peseta"). Si sí, preguntarle si sigue.

## 1. Estadísticas (Chrome, YouTube Studio canal UCUaKtZNzezBusYCaMqUBJdA)
- De los Shorts publicados: vistas y, sobre todo, cuánta gente fue al video largo (Estadísticas > Contenido > Shorts > "video relacionado"/tráfico desde Shorts). Jay solo quiere eso de los Shorts, no las vistas.
- Vistas del video largo M652f3lm7O8 y de dónde vienen.
- Anotar en `cola.json > reportes` una línea por día: fecha, vistas largo, gente que llegó desde Shorts, Short que más llevó.

## 2. Publicar 1 Short al día (solo si hay pendientes con fecha_minima <= mañana)
Tomar el primero de `pendientes`. Programarlo para el día siguiente a la hora fuerte (ver Estadísticas > Público > horarios; las fuertes del último chequeo: dom 2-4 PM, lun/mar/jue 7 PM, vie 4 y 7 PM, sáb 12-5 PM, hora de NY). Misma hora en las 3 redes. Nunca más de 1 por día.

Antes de subir en cualquier red: verificar la cuenta correcta. Mutear el video.

**YouTube (Chrome, extensión claude-in-chrome):**
- studio.youtube.com/channel/UCUaKtZNzezBusYCaMqUBJdA/videos/upload?d=ud
- Esperar el `ytcp-uploads-file-picker input[type=file]`, hacer `fetch` del raw de GitHub del video → File → DataTransfer → `change`.
- Título `#title-textarea #textbox`, descripción `#description-textarea #textbox` con execCommand insertText; "No es para niños"; etiquetas en `ytcp-free-text-chip-bar input`.
- Portada: `find` "hidden file-input for thumbnail" y `file_upload` con la portada (copiarla a /home/claude primero).
- Next x3, Programar: `#datepicker-trigger`, escribir fecha "16 dic 2026" + Enter, Escape; hora "7:00 p.m." en el input que termina en "m."; `#done-button`; si sale "Seguimos verificando" → Entendido.
- Luego en /video/ID/edit: "Video relacionado" → elegir "Chiperos: Cómo Roban Millones…" → Guardar.

**TikTok @lapesetadice y Facebook Jualbert Méndez (navegador interno de Claude):**
- El panel tiene que estar visible para que abra la ventana Abrir: escribir en `C:\Users\4Teen X\Videos\Ayudante PC\ordenes.txt` la línea `correr C:\Users\4Teen X\Videos\Ayudante PC\mostrar_navegador.py`.
- Para cada archivo: escribir la ruta del PC en `C:\Users\4Teen X\Videos\La Peseta\Ayudante\subir.txt` y dar clic (computer, ref) al botón de elegir archivo. El Ayudante llena la ventana (ver registro.txt).
- TikTok: tiktok.com/tiktokstudio/upload. Verificar cuenta con fetch `/tiktokstudio/api/web/user?` (NickName "La Peseta"). Caption en `[contenteditable=true]` (caption_tiktok, SIN links). Edit cover → Upload cover image → Save. Revisión de derechos de música ACTIVADA y "No issues". Schedule: radio value=schedule, `button.DatePicker__day`, `.TimePicker__column` (hora/minutos), botón Schedule.
- Facebook: facebook.com/professional_dashboard/content/content_library → Crear → Subida masiva de reels → Subir desde el ordenador. Pie: clic en el cuadro, ctrl+a, Delete y ESCRIBIR con computer type: primero caption_fb, luego shift+Enter x2, "Video completo: https://youtu.be/M652f3lm7O8", shift+Enter, "Suscríbete a La Peseta: https://www.youtube.com/@LaPesetaDice?sub_confirmation=1". (execCommand no sirve ahí: desordena el texto.) Publicar → Programar para más tarde → día → hora → Aplicar → Guardar. Confirmar en ?filter=SCHEDULED.
- Si un Short no pasa la revisión de derechos en una red, no subirlo ahí y seguir con las otras.

Mover el Short de `pendientes` a `hechos` con fecha e IDs, hacer commit y push de cola.json.

## 3. Cuando no queden pendientes
No inventar Shorts nuevos sin voz. Mandar a Jay: qué tema llevó más gente al video largo y 1 propuesta de tema para el próximo video (en una línea, para que lo apruebe; no escribir guion sin su visto bueno).

## 4. Al final
Cerrar todas las pestañas que se abrieron (menos Discord en el navegador interno). Mensaje a Jay de 2-4 líneas: qué se programó y cuándo, y el dato de cuánta gente llevaron los Shorts al video largo.
