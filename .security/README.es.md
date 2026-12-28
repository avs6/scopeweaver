# Evitar commits con secretos y bases de datos

En cada clon nuevo, ejecuta `python .security/guard.py install-hook`. Se necesitan Python 3.10+ y Git. El instalador conserva los hooks existentes; si ya tienes uno, añade `python .security/guard.py staged`.

El hook examina el contenido preparado en el índice. CI revisa los archivos actuales, los commits intermedios del push/PR y los secretos en el historial. También rechaza SQLite y volcados de PostgreSQL aunque se renombren. Guarda los `.env` reales, configuraciones secretas, bases de datos, copias y claves privadas fuera de Git. Los ejemplos deben usar marcadores de posición.

Gitleaks 8.30.1 se verifica con un SHA-256 fijado y su salida oculta los secretos. `legacy.gitleaksignore` solo registra ubicaciones exactas de alertas anteriores; no excluye nuevas apariciones. No lo regeneres automáticamente. Ante una filtración, revoca o rota primero las credenciales y restablece las contraseñas afectadas. No vuelvas a fusionar el historial antiguo tras limpiarlo.

Consulta la [guía en inglés](README.md) para los comandos manuales y detalles. Ningún escáner detecta todas las contraseñas arbitrarias o archivos disfrazados.
