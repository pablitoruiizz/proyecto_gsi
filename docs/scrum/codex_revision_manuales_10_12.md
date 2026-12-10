# Revisión del documento único de manuales antes de la entrega (10/12/2026)

Revisión de SOLO LECTURA: no edites ni borres archivos, no hagas commit ni push, no cambies nada en GitHub, Teams, SharePoint ni WordPress, no ejecutes generadores ni scripts que escriban, y no toques `cms-wordpress/.htaccess` ni los `.sql`. No leas ni cites `tests/cuentas-de-prueba-local.md`. **No muestres ninguna contraseña** (ni la de `cms-wordpress/backup-db/LEEME-volcado-demo.md`, ni la de la carpeta `docs/dms/entrega/paquete/`): si la ves, di solo si coincide o no. Responde en español, con hallazgos por gravedad (alta, media, baja), cada uno con la frase exacta que está mal, la evidencia del repositorio y cómo corregirla. Al final di si se puede entregar tal cual y, si no, qué hay que cambiar antes.

## Qué se entrega

Un único PDF con los seis manuales (usuario y administrador del portal CMS, del DMS en SharePoint y de la red social en Teams) más anexos A a E. Se entrega **por separado el 14/12/2026** y no es necesario para la defensa. El zip del 29/11 (CMS, DMS y red social) es otra entrega distinta y ya está hecho.

Fuentes (la copia versionada del PDF no lleva contraseñas; la copia que se entrega añade solo la contraseña de las tres cuentas de demostración, y no está en Git):
- `docs/manuales/01-…06-*.md`: los seis manuales.
- `scripts/entrega/build_manual_completo.py`: la portada, la introducción y los anexos A a E (en la función `anexos`).
- `docs/manuales/entrega/Manuales-CADUS-completo.pdf`: el resultado versionado.

## Cambios de hoy que hay que revisar con especial cuidado

1. **Anexo C.2 (cuentas de prueba del portal):** tres cuentas de demostración (`demo-ejecutiva`, `demo-delegado`, `demo-admin`) que existen solo al restaurar `CMS/bd_cadus_v1_sprint3.sql` del zip. Comprueba contra `cms-wordpress/backup-db/LEEME-volcado-demo.md`, `docs/dms/entrega/paquete/Entrega-29-11-CADUS-CMS-DMS-RSI-v2/CMS/LEEME-volcado.md` y `cms-wordpress/wp-content/plugins/cadus-portal/includes/roles.php` que lo que se dice de cada rol es cierto (qué puede y qué no puede hacer cada uno).
2. **Anexo C.3 (DMS y Teams):** el profesor entra por invitación con su cuenta de la Universidad, como visitante en SharePoint y como miembro en Teams. Comprueba contra `docs/dms/REM-DMS.md` (apartado 11), `docs/dms/casos-de-uso/CU-*.md` y `docs/redsocial/configuracion-teams.md` que lo que se dice que ve y no ve es coherente, y que no se promete nada que no exista.
3. **Anexo D:** tres filas nuevas marcadas «10/12» (cuentas de demostración comprobadas restaurando el volcado del zip en una base nueva, dónde atiende los tickets la Ejecutiva, acceso del profesor pendiente de invitación). Comprueba que las filas antiguas siguen siendo ciertas contra `tests/E3-04-pruebas-de-aceptacion.md`, `docs/scrum/sprints/sprint-03.md` y `docs/redsocial/`.
4. **Apartado 7.6 del manual de usuario del portal:** los tickets y las mediaciones se atienden en `/wp-admin/`, no en la página «Gestión». Comprueba contra `includes/gestion.php`, `includes/escritorio.php` y `includes/admin.php` que es cierto, y que el resto del apartado 7 (7.1 dice que «Gestión» evita el panel de WordPress para las tareas habituales) no se contradice.

## Además

5. **Cualquier afirmación falsa, exagerada o desactualizada** en los seis manuales y los anexos (versiones, cifras, rutas de menú, nombres de botones, plazos, reglas RN-01 a RN-05 y RN-D01 a RN-D05).
6. **Datos que no deberían estar en un PDF entregado**: contraseñas, claves, correos personales reales, identificadores de tenant, enlaces de invitación o de conexión.
7. **Referencias cruzadas** («Parte I, Manual de administrador, apartado 4», etc.): que el apartado citado exista y trate lo que se dice.
8. **Atribuciones y fechas**: que se diga quién hizo cada comprobación («Claude en nombre de Pablo», «según Pablo», «según Álvaro») sin atribuir a otra persona lo que no hizo.

Termina con la lista corta y ordenada de lo que hay que cambiar antes de entregar y con tu veredicto: ¿se puede entregar hoy?
