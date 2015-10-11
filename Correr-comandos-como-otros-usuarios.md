[Referencia](http://stackoverflow.com/questions/6905697/how-to-run-script-as-another-user-without-password)

Call visudo and add this:

``
user1 ALL=(user2) NOPASSWD: /home/user2/bin/test.sh
``

The command paths must be absolute! Then call sudo -u user2 /home/user2/bin/test.sh from a user1 shell. Done.

# Aplicación?
El usuario de la aplicacion web puede levantar escenarios corriendo como usuarios -> N usurios = N escenarios (N osrm-datastore) = N procesos distintos.
 