# MexFlix

Plataforma de streaming de video bajo demanda (VOD) diseñada para gestionar catálogo audiovisual, perfiles de usuario, reproducción en tiempo real y recomendaciones de contenido.

## Características principales
- Catálogo multimedia con búsqueda instantánea, filtros por género, año y popularidad, y reproducción adaptativa en 4K HDR sin buffering.
- Sistema de cuentas y perfiles familiares con control parental y sincronización automática del progreso entre dispositivos.
- Panel administrativo con analítica en vivo, procesamiento de pagos recurrentes con pasarela integrada y notificaciones push multicanal.

## Tecnologías utilizadas
- **Frontend:** angular
- **Backend:** nest.js
- **Base de datos:** mongodb

## Modelo y Límites

Se puede confiar en el modelo de **MexFlix** como apoyo orientativo para priorizar acciones preventivas cuando los datos de entrada son recientes, están limpios y reflejan patrones similares al periodo histórico de entrenamiento sin exceder los cortes establecidos, usándolo como señal de alerta temprana y no como decisión automática absoluta. Por el contrario, **no** se debe confiar en él cuando se evalúan usuarios con comportamientos atípicos o excepciones poco representadas, cuando los datos presentan valores faltantes, errores de registro o cambios bruscos en el servicio/catálogo, o cuando se intenta extrapolar más allá del contexto histórico observado; en particular, el dataset puede tener **sesgos** por muestra pequeña o sintética/ficticia, desbalance entre clases (quienes cancelan vs. quienes permanecen), sesgo de selección por el periodo o segmento de usuarios capturado y sesgo de supervivencia o medición si las variables de uso, soporte o pagos no capturan por igual a todos los planes o cohortes.

## Seguridad y datos de prueba

Para garantizar la protección de la información y la privacidad dentro del entorno de desarrollo y demostración de **MexFlix**, se implementaron las siguientes medidas de seguridad:

- **Gestión segura de credenciales y secretos:** Las claves de API, cadenas de conexión a MongoDB y llaves de firma se administran exclusivamente mediante variables de entorno (`.env`), excluyéndolas del control de versiones para evitar filtraciones en el repositorio.
- **Cifrado y autenticación:** Las contraseñas de acceso se almacenan utilizando funciones de *hashing* criptográfico robusto, y la comunicación entre el cliente en Angular y los servicios en NestJS está protegida mediante tokens de sesión firmados (JWT) y validación estricta de esquemas de entrada.
- **Control de acceso y simulación de pagos:** El acceso a rutas administrativas y perfiles está restringido por roles, mientras que la pasarela de pagos opera en modo *sandbox* (entorno de pruebas), evitando el procesamiento o almacenamiento de datos financieros reales.

### Nota importante de seguridad

Las medidas descritas anteriormente representan los controles de seguridad previstos para MexFlix. Antes de considerar que están implementados, deben verificarse directamente en el código y mediante pruebas. En la revisión técnica del proyecto se identificaron los siguientes puntos que requieren atención:

- **Validación en el servidor:** no basta con validar los formularios en Angular. El backend debe validar los datos recibidos y rechazar campos incorrectos o incompletos.
- **Conexión a MongoDB:** la cadena de conexión debe configurarse mediante una variable de entorno y no permanecer escrita directamente en el código fuente.
- **CORS:** se deben permitir únicamente los orígenes autorizados para acceder a la API.
- **Imágenes:** además de revisar el tipo de archivo en el navegador, el servidor debe comprobar el formato real y limitar el tamaño de los archivos recibidos.
- **Autenticación y permisos:** antes de publicar el sistema, se debe comprobar que las rutas administrativas y las operaciones de creación, modificación y eliminación estén protegidas por autenticación y roles.
- **Secretos:** no se deben subir contraseñas, tokens ni claves reales al repositorio. El archivo `.env` debe mantenerse fuera del control de versiones y se debe proporcionar un archivo `.env.example` sin valores secretos.

**Estado de verificación:** esta nota documenta recomendaciones y riesgos detectados durante una revisión estática del código. No significa que las correcciones anteriores ya estén aplicadas ni que se haya realizado una prueba de penetración. Los controles deben probarse en el entorno de desarrollo antes de liberar MexFlix.

### Datos de prueba

Para las pruebas se deben utilizar únicamente datos ficticios, por ejemplo:

- Usuarios: `usuario_prueba1` y `usuario_prueba2`.
- Correos: `prueba1@example.com` y `prueba2@example.com`.
- Contraseñas: utilizar claves temporales de prueba, nunca contraseñas personales o reutilizadas.
- Contenido: títulos, sinopsis, géneros e imágenes de demostración que no contengan información privada ni material sensible.
- Pagos: utilizar exclusivamente datos y credenciales de prueba de la pasarela; no introducir números de tarjetas reales.

No se deben incluir datos personales reales, credenciales productivas ni información financiera en capturas, archivos de ejemplo o repositorios.
