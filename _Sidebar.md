# HU-01 - Registro de usuarios con selección de rol

**Como** usuario nuevo  
**quiero** registrarme seleccionando mi rol (Administrador, Organizador o Participante)  
**para** acceder al sistema con permisos adecuados.

**Referencia:** RF1  
**Prioridad:** Alta  
**Story Points:** 5  

### Criterios de Aceptación
- **DADO** que estoy en la página de registro  
  **CUANDO** completo todos los campos obligatorios (nombre, apellido, email, contraseña, confirmación contraseña, rol)  
  **Y** selecciono un rol válido  
  **ENTONCES** el sistema crea la cuenta, envía email de bienvenida y redirige al dashboard correspondiente.  
- El email debe ser único → error "Email ya registrado".  
- Contraseña: mínimo 8 caracteres, mayúscula, minúscula, número y símbolo.  
- Rol "Administrador" solo visible/activable por usuario Admin existente.  
- Usuario aparece en lista de Admin con estado "Activo".  
