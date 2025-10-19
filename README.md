# 🚀 Azure Virtual Desktop - ARM Template Deployment

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#blade/Microsoft_Azure_CreateUIDef/CustomDeploymentBlade/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fjorgedvp%2Favd-arm-template%2Fmain%2Farmtemplate.json/uiFormDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2Fjorgedvp%2Favd-arm-template%2Fmain%2Fportal-ui-cliente.json)

> **🎯 Haz clic en el botón azul para desplegar AVD con interfaz en español y valores de ejemplo**

## 📋 Descripción

Este repositorio contiene los templates de ARM para desplegar una infraestructura completa de **Azure Virtual Desktop (AVD)** con una interfaz de usuario simplificada en **español** y valores de ejemplo precargados.

## ✨ Características

### 🎨 Interfaz Visual Organizada
- **7 pestañas temáticas** con emojis para fácil navegación
- Campos con **valores de ejemplo** (contoso.com, 10.20.0.0/16, etc.)
- **Tooltips explicativos** en español en cada campo
- **Validaciones en tiempo real** (FQDN, CIDR, contraseñas)

### ⚡ Despliegue Rápido
- **30-45 minutos** de tiempo total de despliegue
- Sin necesidad de escribir código
- Validaciones automáticas antes de crear recursos

### 📦 Recursos Creados
- ✅ Virtual Network y Subnets
- ✅ Network Security Groups
- ✅ Storage Account Premium (FSLogix)
- ✅ File Share para perfiles de usuario
- ✅ Host Pools (Pooled/Personal)
- ✅ Workspaces
- ✅ Application Groups (Desktop/RemoteApp)
- ✅ Log Analytics Workspace (opcional)
- ✅ Key Vault para secretos

---

## 🚀 Inicio Rápido

### Opción 1: Botón "Deploy to Azure"

Simplemente haz clic en el botón azul arriba ⬆️

### Opción 2: URL Directo

Copia y pega este URL en tu navegador:

```
https://portal.azure.com/#blade/Microsoft_Azure_CreateUIDef/CustomDeploymentBlade/uri/TU-URL-ENCODED-ARM/uiFormDefinitionUri/TU-URL-ENCODED-UI
```

---

## 📋 Prerequisitos

Antes de desplegar, asegúrate de tener:

### ✅ Infraestructura de Identidad
- [ ] **Active Directory Domain Services** (AD DS) operacional
- [ ] **Azure AD Connect** sincronizando usuarios
- [ ] Usuarios de AVD sincronizados a Azure AD
- [ ] Domain Controller accesible desde Azure

### ✅ Conectividad
- [ ] **VPN** o **ExpressRoute** configurado (o Azure VPN Gateway)
- [ ] Resolución DNS funcionando entre Azure ↔ On-premises
- [ ] Puertos requeridos abiertos:
  - TCP 443 (HTTPS)
  - UDP 3478 (TURN - para RDP Shortpath público)
  - TCP/UDP 3389 (RDP - opcional)

### ✅ Permisos en Azure
- [ ] Rol **Owner** o **Contributor** en la suscripción
- [ ] Rol **User Access Administrator** (para asignar roles RBAC)
- [ ] Permisos en **Azure AD** para crear service principals

### ✅ Cuotas
- [ ] Cuota suficiente de VMs en la región seleccionada
- [ ] Storage Account disponible en la región

---

## 🎯 Estructura de las Pestañas

Al abrir el despliegue, verás estas 7 pestañas:

### 1️⃣ Información Básica
- Prefijo de recursos (ej: `AVD1`)
- Ambiente: Producción / Test / Desarrollo
- Región de Azure
- **Valores por defecto**: `AVD1`, `production`, `East US`

### 2️⃣ Identidad y Dominio
- Tipo de identidad: AD DS / Azure AD DS / Entra ID
- Dominio corporativo
- Credenciales de Domain Join
- OU Path para Session Hosts
- **Valores por defecto**: `contoso.com`, OU path de ejemplo

### 3️⃣ Configuración de Red
- VNet nueva o existente
- Address space de VNet
- Subnets para Session Hosts
- DNS servers
- **Valores por defecto**: `10.20.0.0/16`, subnets `/24`

### 4️⃣ Host Pools y Workspaces
- Cantidad de Session Hosts (slider 1-50)
- Tipo: Pooled (multi-usuario) o Personal (1:1)
- Load Balancing: BreadthFirst / DepthFirst
- Max Session Limit
- **Valores por defecto**: 5 hosts, Pooled, BreadthFirst, 10 usuarios

### 5️⃣ Session Hosts (VMs)
- Tamaño de VM con capacidad de usuarios:
  - `Standard_D4s_v5`: 6-8 usuarios ligeros (Office)
  - `Standard_D8s_v5`: 4-6 usuarios medios
  - `Standard_E8s_v5`: 2-4 usuarios pesados (CAD/Diseño)
- Sistema operativo: Windows 10/11 Multi-Session
- Tipo de disco: Premium SSD / Standard SSD
- **Valores por defecto**: `D4s_v5`, Windows 11 22H2, Premium SSD

### 6️⃣ Storage (FSLogix)
- Premium vs Standard
- Tamaño del File Share (con cálculo automático)
- **Valores por defecto**: Premium, 500GB (para ~10 usuarios)

### 7️⃣ Monitoreo y Seguridad
- Habilitar Log Analytics
- Data Collection Rules
- Expiración de keys de cifrado
- **Valores por defecto**: Log Analytics habilitado, 30 días retención

---

## ⏱️ Tiempo de Despliegue

| Fase | Duración |
|------|----------|
| Validación de formulario | 2-3 min |
| Creación de infraestructura | 20-30 min |
| Configuración de Storage | 5-10 min |
| **Total** | **30-45 min** |

---

## 📊 Comparación con Otras Opciones

| Aspecto | ARM Template + UI | Terraform | 100% Manual |
|---------|-------------------|-----------|-------------|
| **Interfaz** | ✅ Pestañas visuales | CLI/código | Múltiples clicks |
| **Tiempo** | 30-45 min | 20-30 min | 8-12 horas |
| **Curva aprendizaje** | ⭐ Baja | ⭐⭐⭐ Alta | ⭐⭐ Media |
| **Valores ejemplo** | ✅ Precargados | tfvars file | ❌ Manual |
| **Validaciones** | ✅ En tiempo real | ✅ | ❌ |
| **Replicabilidad** | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐ |
| **Recomendado para** | Click-click users | Equipos DevOps | Aprendizaje |

---

## 📖 Configuraciones Post-Despliegue

Después del despliegue automático, necesitarás configurar **manualmente**:

### 1. Crear Imagen Gold (3-5 horas)
- Desplegar VM temporal
- Instalar aplicaciones corporativas
- Instalar FSLogix Agent
- Optimizar Windows
- Sysprep y capturar imagen

### 2. Configurar FSLogix (1-2 horas)
- Permisos NTFS en File Share
- GPO para FSLogix
- Azure AD Kerberos (opcional)

### 3. Desplegar Session Hosts (30-60 min)
- Crear VMs desde imagen gold
- Unir al dominio
- Registrar en Host Pool

### 4. Configurar RDP Shortpath (1-2 horas)
- Habilitar UDP transport
- Configurar firewall
- Probar conectividad

### 5. Habilitar Multipath (30 min)
- Verificar Shortpath activo
- Habilitar múltiples rutas

**📘 Ver documentación completa**: [CONFIGURATION-GUIDE.md](./CONFIGURATION-GUIDE.md)

---

## 🔧 Personalización

### Cambiar Valores por Defecto

Edita el archivo `portal-ui-cliente.json`:

```json
{
  "name": "domainName",
  "type": "Microsoft.Common.TextBox",
  "label": "Dominio corporativo",
  "defaultValue": "TU-DOMINIO.com",  // ← Cambiar aquí
  "toolTip": "FQDN del dominio de Active Directory"
}
```

### Agregar Validaciones Personalizadas

```json
{
  "constraints": {
    "required": true,
    "regex": "^.*\\.tuempresa\\.com$",
    "validationMessage": "El dominio debe terminar en .tuempresa.com"
  }
}
```

---

## 🧪 Pruebas

Antes de enviar a producción:

- [ ] Probar despliegue en suscripción de prueba
- [ ] Verificar que los 7 tabs se muestran correctamente
- [ ] Completar formulario con datos ficticios
- [ ] Validar que los recursos se crean sin errores
- [ ] Conectarse a un Session Host de prueba
- [ ] Verificar perfil FSLogix se crea correctamente

---

## 🆘 Troubleshooting

### Error: "Template deployment failed"
- ✅ Verifica que prerequisitos estén completos
- ✅ Revisa cuotas de VM disponibles
- ✅ Verifica conectividad a AD DS

### No aparecen las pestañas
- ✅ Verifica que ambos URLs sean accesibles públicamente
- ✅ Limpia caché del navegador
- ✅ Usa ventana incógnito

### Session Hosts no se registran
- ✅ Verifica conectividad de red
- ✅ Revisa credenciales de Domain Join
- ✅ Verifica que DNS resuelva correctamente

### FSLogix no carga perfil
- ✅ Verifica permisos NTFS en File Share
- ✅ Revisa configuración de GPO
- ✅ Valida conectividad a Storage Account

---

## 📚 Documentación Adicional

- [Microsoft Learn - Azure Virtual Desktop](https://learn.microsoft.com/azure/virtual-desktop/)
- [FSLogix con Azure Files](https://learn.microsoft.com/azure/virtual-desktop/create-fslogix-profile-container)
- [RDP Shortpath](https://learn.microsoft.com/azure/virtual-desktop/rdp-shortpath)
- [Multipath](https://learn.microsoft.com/azure/virtual-desktop/multipath-connection)
- [Best Practices de AVD](https://learn.microsoft.com/azure/virtual-desktop/best-practices)

---

## 💰 Estimación de Costos

Ejemplo para 50 usuarios concurrentes:

| Recurso | Cantidad | Costo Mensual (USD)* |
|---------|----------|---------------------|
| Session Hosts (D4s_v5) | 10 VMs | ~$1,800 |
| Storage Account Premium | 1 (500 GB) | ~$100 |
| Virtual Network | 1 | ~$10 |
| Log Analytics | 1 (10 GB/day) | ~$150 |
| **Total estimado** | | **~$2,060/mes** |

\* Precios aproximados para región East US, pueden variar

**💡 Tips para reducir costos**:
- Usar **Start VM on Connect** (iniciar VMs solo cuando se necesiten)
- Implementar **Scaling Plans** (apagar VMs fuera de horario laboral)
- Usar **Azure Hybrid Benefit** si tienes licencias on-premises

---

## 🤝 Contribuciones

¿Encontraste un bug o mejora? Abre un **Issue** o **Pull Request**.

---

## 📞 Soporte

Para soporte:
- 📧 Email: [tu-email@empresa.com]
- 🐛 Issues: [GitHub Issues](https://github.com/TU-USUARIO/TU-REPO/issues)

---

## 📄 Licencia

MIT License - Ver [LICENSE](./LICENSE) para más detalles.

---

## 🎯 Roadmap

- [ ] Soporte para múltiples regiones (multi-geo)
- [ ] Templates para AVD con Citrix
- [ ] Integración con Azure Monitor Workbooks
- [ ] Scripts de automatización para imagen gold
- [ ] Terraform equivalent

---

## ✅ Changelog

### v1.0.0 (2025-10-19)
- 🎉 Release inicial
- ✅ UI Definition en español con 7 tabs
- ✅ Valores de ejemplo precargados
- ✅ Validaciones en tiempo real
- ✅ ARM Template completo con todos los recursos

---

**Autor**: [Tu Nombre]  
**Fecha**: 19 de Octubre, 2025  
**Versión**: 1.0.0
