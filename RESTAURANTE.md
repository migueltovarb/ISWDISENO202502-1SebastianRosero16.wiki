# 1. REQUERIMIENTOS FUNCIONALES

## 1.1 RQF001
Permitir que el cliente se registre proporcionando nombre, correo, contraseña, pregunta de seguridad y su respuesta.

## 1.2 RQF002
Permitir que el cliente inicie sesión con sus credenciales registradas.

## 1.3 RQF003
Permitir que el administrador inicie sesión con sus credenciales registradas.

## 1.4 RQF004
Permitir que el cliente recupere su contraseña mediante la respuesta a su pregunta de seguridad.

## 1.5 RQF005
Permitir que el cliente visualice el menú completo del restaurante con detalles (nombre, descripción, precio, disponibilidad).

## 1.6 RQF006
Permitir que el administrador registre nuevos productos en el menú.

## 1.7 RQF007
Permitir que el administrador cambie la disponibilidad de un producto (disponible / no disponible).

## 1.8 RQF008
Permitir que el cliente personalice su pedido (ingredientes y tamaño).

## 1.9 RQF009
Permitir que el cliente confirme su pedido, generando un identificador único del mismo que será almacenado junto con los detalles del pedido.

## 1.10 RQF010
Permitir que el sistema notifique al cliente cuando el pedido esté listo para recoger o enviar.

## 1.11 RQF011
Permitir que el administrador marque un pedido como “Listo” o “Enviado” para notificar al cliente.

## 1.12 RQF012
Permitir que el cliente seleccione el tipo de entrega (recoger en el restaurante o entrega a domicilio).

# 2. Historias de Usuario con sus Criterios de Aceptación y Wireframes

## 2.1 HU001 — Registro de Cliente
**Como cliente**, quiero registrarme proporcionando mi nombre, correo, contraseña, pregunta y respuesta de seguridad, para crear una cuenta y poder realizar pedidos.

### Criterios de Aceptación
1. El sistema muestra un formulario con campos: nombre, correo, contraseña, pregunta y respuesta de seguridad.  
2. Todos los campos son obligatorios.  
3. El correo debe tener formato válido.  
4. La contraseña debe tener al menos 8 caracteres.  
5. El sistema verifica que el correo no esté registrado previamente.  
6. Si el correo existe, devuelve mensaje: “Correo ya registrado”.  
7. El cliente define libremente su pregunta de seguridad y su respuesta.  
8. La contraseña y respuesta de seguridad se almacenan cifradas (RNF001).  
9. Los datos se guardan correctamente en la base de datos.  
10. Devuelve mensaje confirmando registro exitoso.

**Wireframe asociado:**  

<img width="900" height="593" alt="image" src="https://github.com/user-attachments/assets/d04b1215-a64f-42d6-9677-2554a23b8ebe" />

