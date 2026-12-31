# Mangayomi 0.9.97 para Windows con el login corregido

Compila el código original de Mangayomi 0.9.97 (copia archivada en
`mangayomi-forked/mangayomi-lastwords`) con un único cambio funcional:
en Windows el inicio de sesión se hace en el navegador del sistema, porque
la ventana integrada nunca reconoce la vuelta a `http://localhost:48765`.

También sustituye la dependencia `m_extension_server`, cuyo repositorio original
ya no existe, por la copia de `mangayomi-forked` en el último commit anterior a 0.9.97.

El resultado queda en la rama `compilado` (troceado) junto con el registro.
Mangayomi se distribuye bajo licencia Apache 2.0.
