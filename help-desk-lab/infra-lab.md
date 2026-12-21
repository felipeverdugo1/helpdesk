================================================================================

01. INFRAESTRUCTURA Y RED DEL LABORATORIO

================================================================================



Equipos y roles:

- Domain Controller: BA-DC01 (Buenos Aires - Domain Controller 01)

- Dominio:           felipe.com

- Cliente:           BA-01 (Windows 11 / Intune)



Especificaciones del servidor (resumen de systeminfo):

- Host Name:         BA-DC01

- OS Name:           Microsoft Windows Server 2022 Standard Evaluation

- OS Version:        10.0.20348 Build 20348

- OS Configuration:  Primary Domain Controller

- System Model:      VirtualBox

- Time Zone:         (UTC-03:00) City of Buenos Aires

- Total RAM:         4.096 MB

- Logon Server:      \\BA-DC01



Configuración de Red (Host-Only Adapter en VirtualBox):



[Servidor - BA-DC01]

- IPv4 Address:      10.1.10.2

- Subnet Mask:       255.0.0.0

- Default Gateway:   10.1.10.1

- DNS Preferido:     10.1.10.2

- DNS Alternativo:   10.1.10.1



[Cliente - BA-01]

- IPv4 Address:      10.1.10.3

- Subnet Mask:       255.0.0.0

- Default Gateway:   10.1.10.1

- DNS Preferido:     10.1.10.2 (IP del DC para resolver el dominio)



Notas de unión al dominio:

- Se puede unir el equipo cliente al dominio desde la configuración de Windows usando una cuenta con permisos de administrador del dominio.

