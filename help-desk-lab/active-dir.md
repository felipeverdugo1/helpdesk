================================================================================

02. ACTIVE DIRECTORY: USUARIOS Y ACCESOS

================================================================================



Crear un nuevo usuario:

- Tools -> Active Directory Users and Computers (dsa.msc) -> felipe.com -> Users -> New -> User



Verificación de cuenta de administrador:

- whoami

  felipe\administrator -> Domain Controller

- whoami /fqdn

  CN=Administrator,CN=Users,DC=felipe,DC=com



Ejemplo de salida: net user administrator /domain

- User name:                 Administrator

- Account active:            Yes

- Account expires:           Never

- Password expires:          Never

- Local Group Memberships:   *Administrators

- Global Group memberships:  *Group Policy Creator Owners, *Enterprise Admins,

                             *Domain Admins, *Domain Users, *Schema Admins



Ejemplo de salida: net user marc /domain

- User name:                 Marc

- Account active:            Yes

- Account expires:           Never

- Password last set:         19/12/2026 18:49:01

- Password expires:          30/1/2027 18:49:01

- Password changeable:       20/12/2026 18:49:01

- Password required:         Yes

- User may change password:  Yes

- Last logon:                Never

- Global Group memberships:  *Domain Users



Restricciones y control de usuarios en el dominio:

- Por uso horario (Logon Hours).

- Cuenta deshabilitada (Account disabled).

- Cuenta expirada (Account expires).



Acceso remoto:

- Un usuario administrador se puede conectar de forma remota al servidor (RDP), pero esa cuenta debe pertenecer al grupo de administradores correspondiente.

