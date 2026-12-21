================================================================================

04. CHEAT SHEET DE COMANDOS (TUS NOTAS + EXTRAS ÚTILES)

================================================================================



--- Apagado y reinicio ---

shutdown /?                    -> Ayuda y lista de parámetros

shutdown -i                    -> Interfaz gráfica para apagar/reiniciar equipos remotos

shutdown -r                    -> Reiniciar el equipo

shutdown -s -t 0               -> Apagar inmediatamente

shutdown -r -t 0               -> Reiniciar inmediatamente



--- Identidad y sistema ---

whoami                         -> Muestra dominio\usuario actual

whoami /fqdn                   -> Muestra el Distinguished Name (DN) en Active Directory

whoami /groups                 -> Muestra todos los grupos y privilegios de tu sesión actual

hostname                       -> Muestra el nombre exacto del equipo

systeminfo                     -> Resumen completo de hardware, OS, RAM, red y hotfixes



--- Red y DNS (clave para troubleshooting de dominio) ---

ipconfig                       -> Muestra IP, máscara y gateway

ipconfig /all                  -> Muestra info completa: DNS, DHCP, MAC Address, sufijo DNS

ipconfig /flushdns             -> Limpia la caché DNS local

ipconfig /release              -> Libera la IP actual (DHCP)

ipconfig /renew                -> Pide una IP nueva al DHCP

ping <ip-o-dominio>            -> Verifica conectividad básica

nslookup felipe.com            -> Verifica que el DNS resuelva correctamente tu Domain Controller

net use                        -> Lista las unidades de red mapeadas y sus rutas UNC

netstat -ano                   -> Muestra puertos abiertos/en escucha y el PID del proceso



--- Usuarios y grupos en Active Directory (CMD) ---

net user <usuario> /domain            -> Info detallada de un usuario en AD (estado, expiración, grupos)

net user <usuario> <pass> /domain     -> Cambia/resetea la contraseña de un usuario de dominio

net user <usuario> /domain /active:yes -> Desbloquea / habilita una cuenta deshabilitada

net group /domain                     -> Lista todos los grupos globales del dominio

net group "Domain Admins" /domain     -> Lista quiénes son administradores del dominio

net accounts /domain                  -> Muestra la política de contraseñas y bloqueo del dominio



--- Group Policy (GPO) ---

gpupdate /force                -> Fuerza la actualización inmediata de todas las GPOs en el equipo

gpresult /r                    -> Muestra un resumen en consola de las GPOs aplicadas (RSOP)

gpresult /h C:\reporte.html    -> Genera un reporte visual completo en HTML de las GPOs aplicadas



--- Consolas rápidas (tecla Win + R) ---

dsa.msc                        -> Active Directory Users and Computers

gpmc.msc                       -> Group Policy Management

dnsmgmt.msc                    -> Administrador de DNS

ncpa.cpl                       -> Conexiones de red (adaptadores IPv4)

sysdm.cpl                      -> Propiedades del sistema (nombre de equipo / unir al dominio)

services.msc                   -> Servicios de Windows

eventvwr.msc                   -> Visor de eventos (logs de errores y auditoría)

compmgmt.msc                   -> Administración de equipos

mstsc                          -> Escritorio Remoto (RDP)