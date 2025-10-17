# 🏁 Sprint 1 — Ingesta IMAP y Modelo de Datos Unificado

### 🎯 Objetivo
Lograr que InboxSphere lea correos desde una cuenta IMAP personal y los procese junto con los provenientes de Pipermail, dentro de un modelo de datos coherente y unificado.

---

### 🔧 Tareas del Sprint

1. **Conectar y leer desde IMAP**
   - Permitir conexión a una cuenta de correo y lectura de mensajes desde una carpeta específica.

2. **Procesamiento conjunto**
   - Integrar los correos leídos al flujo actual de análisis y visualización de Pipermail.

3. **Unificación del modelo de datos**
   - Establecer una estructura que distinga el origen de los mensajes (IMAP, Pipermail o SMTP).

4. **Evitar duplicados**
   - Asegurar que los mensajes con el mismo identificador no se registren más de una vez.

5. **Agrupación de hilos multicanal**
   - Permitir que los hilos combinen mensajes de diferentes orígenes manteniendo la secuencia correcta.

6. **Validación funcional**
   - Verificar que los mensajes de distintos canales se integran correctamente y que los hilos se presentan de forma coherente.

---

### ✅ Criterios de éxito
- Se pueden leer correos IMAP reales.  
- Los mensajes se integran en la base de datos unificada.  
- No existen duplicaciones entre fuentes.  
- Los hilos combinan mensajes multicanal correctamente.  
