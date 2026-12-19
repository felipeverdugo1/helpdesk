# 🛠️ IT Helpdesk Lab 2026

Repositorio de documentación, prácticas y apuntes técnicos sobre soporte IT (N1/N2), administración de **Active Directory**, **Microsoft 365** y resolución de incidencias en entornos Windows.

---

## 💻 Arquitectura del Laboratorio

Entorno virtualizado local ejecutado en PC de escritorio (Intel Core i7-4770, 16 GB RAM):

| Componente | Sistema Operativo / Rol | Detalles |
| :--- | :--- | :--- |
| **Domain Controller (DC)** | Windows Server 2022 | AD DS, DNS, GPOs |
| **Cliente** | Windows 10 | Equipo unido al dominio |
| **Red** | Virtual (Interna / NAT) | Comunicación aislada DC ↔ Cliente |

---

## 🗺️ Temario y Progreso

### Fase 1: Active Directory (On-Premises)
- [ ] Instalación y promoción de Windows Server 2022 a Domain Controller
- [ ] Configuración de DNS y unión del cliente Windows 10 al dominio
- [ ] Gestión de Unidades Organizativas (OUs), usuarios y grupos en `dsa.msc` (ADUC)
- [ ] Reseteo de contraseñas, desbloqueo de cuentas y permisos NTFS / carpetas compartidas
- [ ] Creación y aplicación de Políticas de Grupo (GPOs) en `gpmc.msc`

### Fase 2: Microsoft 365 & Entornos Cloud
- [ ] Administración de usuarios y licencias
- [ ] Buzones compartidos (Shared Mailboxes) y reenvío de correo
- [ ] Configuración de MFA y conceptos básicos de Entra ID

### Fase 3: Soporte Diario y Herramientas
- [ ] Flujo de tickets y cumplimiento de SLAs
- [ ] Diagnóstico básico de red y conectividad

---

## 📝 Apuntes y Comandos Frecuentes

### PowerShell (Active Directory)
```powershell
# Ver información general del dominio
Get-ADDomain

# Desbloquear una cuenta de usuario
Unlock-ADAccount -Identity "usuario.prueba"

# Ver a qué grupos pertenece un usuario
Get-ADPrincipalGroupMembership -Identity "usuario.prueba" | Select-Object Name
```

### CMD (Red y Políticas)
```cmd
# Forzar actualización de GPOs en el cliente
gpupdate /force

# Limpiar caché DNS y verificar IP
ipconfig /flushdns
ipconfig /all

# Probar resolución DNS del controlador de dominio
nslookup dominio.local
```

### Consolas rápidas de Windows (`Win + R`)
| Comando | Herramienta |
| :--- | :--- |
| `dsa.msc` | Usuarios y equipos de Active Directory (ADUC) |
| `gpmc.msc` | Administración de directivas de grupo (GPO) |
| `dnsmgmt.msc` | Administrador de DNS |
| `compmgmt.msc` | Administración de equipos |
| `services.msc` | Servicios locales |

---

## 🔄 Flujo rápido de Git (Apuntes)
```bash
# Ver estado de los cambios
git status   # (o tu alias: gs)

# Agregar cambios y commitear
git add .
git commit -m "Agrego apuntes de GPO y DNS"

# Subir al repositorio
git push
```
