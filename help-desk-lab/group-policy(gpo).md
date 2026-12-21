================================================================================

03. GROUP POLICY (GPO) Y VERIFICACIÓN

================================================================================



Gestión de políticas:

- En Group Policy Management (gpmc.msc) se configura cómo se gestionan las cuentas de los usuarios (por ejemplo: cada cuántos días expira la contraseña, bloqueo de cuentas, etc.).

- Una vez hechos los cambios en una política crítica, se puede aplicar Enforce según corresponda.



Salida de referencia: gpresult /r (Logging Mode)

- RSOP data for FELIPE\Administrator on BA-DC01

- Site Name: Default-First-Site-Name

- Local Profile: C:\Users\Administrator



[COMPUTER SETTINGS]

- CN=BA-DC01,OU=Domain Controllers,DC=felipe,DC=com

- Applied GPOs: Default Domain Controllers Policy, Default Domain Policy

- Not Applied (Empty): Local Group Policy

- Security Groups destacados: BUILTIN\Administrators, Domain Controllers,

  NT AUTHORITY\ENTERPRISE DOMAIN CONTROLLERS, Authenticated Users



[USER SETTINGS]

- CN=Administrator,CN=Users,DC=felipe,DC=com

- Applied GPOs: N/A

- Not Applied (Empty): Local Group Policy

- Security Groups destacados: Domain Users, BUILTIN\Administrators,

  Domain Admins, Enterprise Admins, Schema Admins, Group Policy Creator Owners