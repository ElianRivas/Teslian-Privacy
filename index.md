# Política de Privacidad de Teslian

**Última actualización:** 5 de mayo de 2026

Esta política describe qué información trata la aplicación **Teslian** (en adelante, "la App"), publicada por **Lumiere Studios** (en adelante, "nosotros"), cómo se utiliza y con quién se comparte. Al instalar y utilizar la App aceptas esta política.

Si tienes cualquier duda, puedes contactarnos en: **elian@lumieresoft.com**

---

## 1. Qué es Teslian

Teslian es una aplicación para Android (móvil y Wear OS) que permite enviar comandos a vehículos Tesla compatibles utilizando el protocolo oficial *phone-as-key* a través de Bluetooth Low Energy (BLE). La App se comunica directamente con el vehículo, sin pasar por servidores propios.

## 2. Información que tratamos

### 2.1. Información que se almacena **únicamente en tu dispositivo**

Para funcionar como llave digital, la App guarda en el almacenamiento local del teléfono y/o reloj:

- **VIN (número de identificación del vehículo).**
- **Dirección Bluetooth (MAC) del vehículo.**
- **Apodo del vehículo** que tú definas.
- **Claves criptográficas de la sesión Tesla** asociadas al vehículo. La clave privada se genera y almacena en el *Android Keystore* del sistema y no es exportable.
- **Preferencias de la App** (idioma, comandos favoritos, ajustes de comportamiento).

Estos datos **no salen de tu dispositivo**. No se suben a ningún servidor nuestro, no los compartimos con terceros y no los utilizamos para ningún otro fin distinto a hacer funcionar la App.

### 2.2. Permisos del sistema

La App solicita estos permisos para cumplir su función:

| Permiso | Para qué |
|---|---|
| Bluetooth (escaneo y conexión) | Detectar y comunicarse con tu Tesla. |
| Ubicación (precisa y aproximada) | Android **exige** este permiso para escanear dispositivos BLE cercanos. La App **no rastrea** tu ubicación, no la guarda y no la envía a ningún sitio. |
| Servicio en primer plano (dispositivo conectado) | Mantener la conexión BLE estable cuando la pantalla está apagada. |
| Notificaciones | Mostrar el estado del servicio activo. |
| Vibración / *wake lock* / optimización de batería | Reaccionar a eventos del coche y mantener la sesión viva en condiciones reales de uso. |

### 2.3. Datos que se envían a terceros (Google / Firebase)

La App utiliza dos servicios de Google para mantener la calidad y la estabilidad:

- **Firebase Crashlytics** — registra **informes de fallos** (stack traces, modelo de dispositivo, versión de Android, versión de la App). Esto incluye tanto cierres inesperados de la App como errores no fatales en operaciones críticas (por ejemplo, cuando un comando programado al vehículo no llega a ejecutarse o falla). Los informes técnicos pueden contener: nombre del comando, niveles de señal Bluetooth (RSSI), eventos de conexión y duración de la sesión. **No se incluye el VIN, la dirección Bluetooth, las claves criptográficas ni la ubicación del vehículo.** Sirve para detectar y corregir bugs y patrones de error.
- **Firebase Analytics** — registra **eventos de uso agregados y anónimos** (por ejemplo, sesiones, eventos de pantalla, país, idioma, modelo de dispositivo).

Estos servicios pueden recopilar identificadores propios de Google asociados a tu instalación (*Firebase Installation ID*, *Android Advertising ID* si está disponible). Google trata estos datos como responsable o corresponsable conforme a su propia política. Más información:

- Política de privacidad de Google: <https://policies.google.com/privacy>
- Privacidad y seguridad en Firebase: <https://firebase.google.com/support/privacy>

**Nunca enviamos a estos servicios el VIN, las claves criptográficas, la dirección Bluetooth ni la ubicación del vehículo.**

## 3. Para qué utilizamos la información

| Finalidad | Datos implicados |
|---|---|
| Hacer funcionar la llave digital y enviar comandos al coche. | VIN, MAC, claves de sesión, preferencias (todo local). |
| Detectar y corregir fallos de la App. | Informes de fallos de Firebase Crashlytics. |
| Entender de forma agregada cómo se usa la App para mejorarla. | Eventos anónimos de Firebase Analytics. |

No utilizamos tus datos para publicidad ni los vendemos a terceros.

## 4. Con quién compartimos la información

- Con **Tesla, Inc.**, exclusivamente a través de la comunicación BLE directa entre tu teléfono o reloj y tu vehículo, según el protocolo *phone-as-key* publicado por Tesla. Esta comunicación es necesaria para que el coche acepte tus comandos.
- Con **Google LLC** mediante Firebase Crashlytics y Firebase Analytics, en los términos descritos en el apartado 2.3.

No compartimos tus datos con ningún otro tercero.

## 5. Conservación y eliminación

- Los datos guardados localmente permanecen en tu dispositivo hasta que **desinstalas la App**, **eliminas un vehículo desde la propia App** o **borras los datos de la App** desde los ajustes de Android. En cualquiera de esos casos, la información local se elimina del dispositivo.
- Los datos transmitidos a Firebase se conservan según los plazos definidos por Google. Puedes consultar y, en su caso, ejercer derechos sobre ellos a través de tu cuenta de Google.

## 6. Seguridad

- Las claves privadas se generan y almacenan en el *Android Keystore* del sistema, protegido por hardware en los dispositivos compatibles, y no son exportables por la App.
- La comunicación con el vehículo está cifrada y autenticada de extremo a extremo según el protocolo de Tesla.
- La App no expone componentes públicos que permitan extraer información sensible.

Ningún sistema es completamente invulnerable. Te recomendamos mantener tu dispositivo actualizado y protegido con bloqueo de pantalla.

## 7. Menores de edad

La App está dirigida a personas mayores de edad propietarias o usuarias autorizadas de un vehículo Tesla compatible. No recopilamos conscientemente datos de menores de 13 años (o de la edad mínima aplicable en tu país).

## 8. Tus derechos

Dependiendo de tu país de residencia (por ejemplo, en la Unión Europea bajo el RGPD, o en otras jurisdicciones con leyes equivalentes), puedes tener derecho a:

- Acceder a tus datos.
- Rectificarlos o suprimirlos.
- Oponerte al tratamiento o limitarlo.
- Solicitar la portabilidad de tus datos.
- Presentar una reclamación ante la autoridad de protección de datos de tu país.

Para los datos almacenados localmente, puedes ejercer estos derechos directamente desde la App o desinstalándola. Para los datos tratados por Firebase, debes dirigirte a Google a través de su política. Si deseas contactarnos, escríbenos a **elian@lumieresoft.com**.

## 9. Sobre Tesla

Teslian es una App **independiente**, **no oficial** y **sin afiliación** con Tesla, Inc. *Tesla* y los nombres y logotipos relacionados son marcas registradas de Tesla, Inc. La App utiliza el protocolo público *phone-as-key* publicado por Tesla.

## 10. Cambios en esta política

Podemos actualizar esta política para reflejar cambios en la App o en la legislación aplicable. La fecha de la última actualización aparece al principio del documento. Si los cambios son significativos, se anunciarán dentro de la App o a través del listado en Google Play.

## 11. Contacto

**Lumiere Studios**
Correo electrónico: **elian@lumieresoft.com**
