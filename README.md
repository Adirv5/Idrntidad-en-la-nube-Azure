---

🧩 Módulo 1: ¿Qué es RBAC en Azure?

RBAC (Role-Based Access Control) permite asignar permisos granulares a identidades sobre recursos específicos en Azure. Se basa en tres conceptos clave:

- Ámbito (Scope): Suscripción, grupo de recursos o recurso individual.
- Rol: Conjunto de permisos (ej. Lector, Colaborador, Propietario).
- Asignación de rol: Vínculo entre una identidad, un rol y un ámbito.

---

👥 Módulo 2: Tipos de cuentas que pueden recibir roles

| Tipo de identidad | Ejemplo | ¿Requiere invitación? | Notas |
|-------------------|---------|------------------------|-------|
| Usuario interno   | juan@empresa.com | ❌ No | Usuario nativo de Entra ID |
| Usuario invitado  | maria@gmail.com | ✅ Sí | Agregado vía B2B |
| Grupo de seguridad | grupo-ti@empresa.com | ❌ No | Puede contener usuarios internos o invitados |
| Entidad de servicio | app-registro-api | ❌ No | Usada por apps para autenticarse |
| Identidad administrada | VM, App Service | ❌ No | Azure la crea automáticamente |

🔐 Las cuentas Gmail, Outlook, Yahoo, etc. deben ser invitadas como usuarios B2B para recibir roles.

---

🛠️ Módulo 3: Configuración paso a paso

🔹 Paso 1: Invitar usuario externo (si aplica)

1. Ir a Microsoft Entra ID.
2. Navegar a Usuarios > Nuevo usuario > Usuario invitado.
3. Ingresar el correo externo (ej. maria@gmail.com).
4. Enviar invitación.

🔹 Paso 2: Asignar rol RBAC en Azure

1. Ir al recurso (ej. grupo de recursos, VM).
2. Seleccionar Control de acceso (IAM).
3. Clic en Agregar > Asignación de rol.
4. Elegir el rol (ej. Lector).
5. Buscar y seleccionar el usuario o grupo.
6. Confirmar.

---

🧪 Módulo 4: Validación y auditoría

- Verifica asignaciones en IAM > Asignaciones de rol.
- Usa PowerShell o CLI para auditar:

`powershell
Get-AzRoleAssignment -SignInName "maria@gmail.com"
`

---

🧰 Módulo 5: Recursos útiles

- Documentación oficial de RBAC
- Invitar usuarios externos (B2B)

---# Idrntidad-en-la-nube-Azure
RBac_role
