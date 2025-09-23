### 🧩 Servicios que se habilitan al instalar Active Directory

1. **Active Directory Domain Services (AD DS)**  
   - Servicio principal que permite crear y administrar dominios, usuarios, grupos, equipos, etc.

2. **Kerberos Key Distribution Center (KDC)**  
   - Protocolo de autenticación seguro basado en tickets.

3. **Net Logon**  
   - Soporte para autenticación de usuarios y equipos en el dominio.

4. **DNS Server (si decides instalarlo junto con AD)**  
   - Requerido para la localización de controladores de dominio y servicios.

5. **Distributed File System (DFS)**  
   - Para replicación de SYSVOL entre controladores de dominio.

6. **Remote Procedure Call (RPC)**  
   - Utilizado para la comunicación entre servicios de AD.

7. **LDAP (Lightweight Directory Access Protocol)**  
   - Protocolo para acceder y modificar información en el directorio.

8. **Group Policy Service**  
   - Para aplicar políticas de seguridad y configuración a usuarios y equipos.



### 🔐 Puertos que se habilitan y deben estar abiertos

| Protocolo | Puerto | Descripción |
|----------|--------|-------------|
| LDAP     | 389 (TCP/UDP) | Comunicación con el directorio |
| LDAPS    | 636 (TCP) | LDAP seguro (SSL/TLS) |
| Kerberos | 88 (TCP/UDP) | Autenticación |
| DNS      | 53 (TCP/UDP) | Resolución de nombres |
| RPC      | 135 (TCP) | Comunicación entre servicios |
| SMB      | 445 (TCP) | Compartición de archivos (SYSVOL) |
| NetBIOS  | 137-139 (TCP/UDP) | Comunicación heredada |
| Global Catalog | 3268 (TCP) | Búsqueda en todo el bosque AD |
| Global Catalog SSL | 3269 (TCP) | Búsqueda segura en el bosque AD |
| W32Time  | 123 (UDP) | Sincronización de tiempo (NTP) |
| DFS Replication | 5722 (TCP) | Replicación de SYSVOL |
 

### 🛠️ Recomendaciones

- **Firewall**: Asegúrate de permitir estos puertos en el firewall del servidor y en la red.
- **DNS**: Es **obligatorio** tener un DNS configurado correctamente para que AD funcione.
- **Seguridad**: Si expones AD a internet, lo cual no se recomienda, debes reforzar la seguridad con firewalls, VPNs, y monitoreo constante.

---

## 🧩 **¿Qué es ADManager Plus?**

**ADManager Plus** es una herramienta web desarrollada por **ManageEngine** para la **administración centralizada de Active Directory (AD)**.

### 🔧 ¿Para qué sirve?
- Crear, modificar y eliminar cuentas de usuario en AD de forma masiva.
- Administrar propiedades de usuarios, grupos, equipos, Exchange y Terminal Services.
- Generar informes detallados sobre usuarios inactivos, grupos, permisos, etc.
- Delegar tareas administrativas sin dar acceso completo al AD.
- Automatizar tareas repetitivas como creación de cuentas con plantillas.

### 📌 Caso de uso típico:
Un administrador de TI puede usar ADManager Plus para **crear 500 cuentas de usuario nuevas** importando datos desde un archivo CSV, asignarles permisos, y generar un reporte de auditoría, todo desde una interfaz web sin usar PowerShell
