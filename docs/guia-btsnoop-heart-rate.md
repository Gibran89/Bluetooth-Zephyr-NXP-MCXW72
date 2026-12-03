# Laboratorio: Bluetooth LE con BTSnoop y Wireshark

## Objetivos

- Relacionar advertising, conexión, GATT y notificaciones con eventos de una captura.
- Usar filtros de visualización y examinar paquetes y bytes en Wireshark.
- Reconocer qué información proporciona HCI y qué requiere un sniffer de radio.

## Material y preparación

- FRDM-MCXW72 o FRDM-MCXW71 con el ejemplo Zephyr `peripheral_hr` funcionando y su NBU compatible.
- Un teléfono Android con nRF Connect y registro Bluetooth HCI habilitado.
- Wireshark en la computadora y acceso a la consola serie de la placa.

Las instrucciones de compilación y programación están en las secciones 7.2 y 7.4
del [README](../README.md). La frecuencia cardíaca del ejemplo es **simulada**;
no se está leyendo un sensor físico.

## 1. Generar y recuperar la captura

1. En Android, abre las opciones de desarrollador y activa **Enable Bluetooth HCI snoop log**. Si ofrece distintos modos, selecciona el registro completo.
2. Apaga y enciende Bluetooth para aplicar el cambio. Los nombres de los menús pueden variar según el dispositivo y la versión.
3. Enciende la placa y confirma en su consola que Bluetooth inició y que comenzó el advertising.
4. En nRF Connect, escanea, identifica `Zephyr Heartrate Sensor`, conecta y habilita las notificaciones de **Heart Rate Measurement**. Espera al menos unos segundos, desactívalas y desconecta. Anota los momentos de cada acción.
5. Genera un **Full report** desde las opciones de desarrollador después de la prueba y comparte el ZIP con la computadora. El informe puede tardar varios minutos.
6. Descomprime el ZIP y busca los archivos del registro. En el Pixel 9 probado se encontraron en `FS/data/misc/bluetooth/logs/btsnoop_hci.log` y `btsnoop_hci.log.last`. La ruta puede variar.
7. Abre primero `btsnoop_hci.log` en Wireshark. Si no contiene la prueba, revisa también `.last`, que puede contener datos de una sesión anterior.
8. Cuando termines, desactiva el registro HCI y reinicia Bluetooth para aplicar el cambio.

El informe completo es binario, aunque su extensión sea `.log`.

## 2. Qué está viendo Wireshark

HCI es la interfaz entre el **host Bluetooth del teléfono** y su **controlador**.
El registro contiene comandos del host, eventos del controlador y datos que
cruzan esa interfaz. El teléfono actúa como central y cliente GATT; la placa,
como periférico y servidor GATT.

| Capa o concepto | Papel en el ejercicio | Qué buscar |
|---|---|---|
| HCI | Comunicación host-controlador del Pixel | Comandos, respuestas, reportes de advertising y eventos de conexión. |
| L2CAP | Transporta datos entre los hosts de la conexión | Datos asociados al canal ATT. |
| ATT | Operaciones sobre atributos | Descubrimiento, lecturas, escrituras y notificaciones. |
| GATT | Organización de atributos como servicios y características | Heart Rate Service, su característica de medición y el descriptor de configuración. |

GATT se implementa sobre ATT: Wireshark puede mostrar una operación GATT como
un paquete ATT. No confundas el HCI registrado en el teléfono con la interfaz
interna entre el host y la NBU de la placa: son puntos de observación distintos.

El registro HCI **no es una captura por aire**. No permite reconstruir de forma
fiable cada paquete de Link Layer transmitido, retransmisiones, canales de radio,
RSSI de cada paquete o tiempos de radio exactos. Para estudiar esos detalles se
necesita un sniffer BLE compatible; incluso con uno, la visibilidad depende de
qué paquetes capture y del cifrado. Los tiempos en BTSnoop son del registro HCI,
no mediciones exactas del instante de transmisión por radio.

## 3. Orientarse en Wireshark

1. Abre el archivo con **File > Open**. La lista superior muestra paquetes; el panel central, los campos decodificados; el inferior, sus bytes.
2. Selecciona un paquete y expande sus capas en el panel central. Al elegir un campo, Wireshark resalta los bytes correspondientes cuando están disponibles.
3. Para encontrar las acciones anotadas, cambia la presentación del tiempo desde **View > Time Display Format**. Recuerda que los tiempos de la captura y los anotados pueden tener distinta zona horaria o reloj.
4. La barra superior **Apply a display filter** oculta temporalmente los paquetes que no coinciden. Escribe el filtro, verifica que sea válido y pulsa Enter. No modifica el archivo ni borra paquetes; limpia la barra para volver a verlos todos.

El nombre de un protocolo en la columna *Protocol* suele ser el de la capa más
específica decodificada: un paquete que aparece como `ATT` puede incluir también
HCI y L2CAP en sus detalles. El primer `Reset` HCI corresponde a la inicialización
del controlador del teléfono, no necesariamente a un reinicio de la placa.

## 4. Filtros para explorar

| Filtro de visualización | Pregunta que ayuda a responder |
|---|---|
| `bthci_cmd` | ¿Qué comandos envió el host al controlador? |
| `bthci_evt` | ¿Qué eventos entregó el controlador al host? |
| `btl2cap` | ¿Qué tráfico L2CAP se observa? |
| `btatt` | ¿Qué operaciones ATT se observan? |
| `btatt.opcode == 0x1b` | ¿Qué notificaciones ATT aparecen? |
| `btatt.opcode == 0x12` | ¿Qué solicitudes ATT de escritura aparecen? |
| `btatt.opcode == 0x13` | ¿Qué respuestas ATT de escritura aparecen? |
| `btatt.opcode == 0x12 || btatt.opcode == 0x1b` | ¿Dónde están las escrituras y las notificaciones? |

Los filtros son de **visualización**, no filtros de captura. Para combinarlos usa
`&&` para «y», `||` para «o» y `!` para negar; por ejemplo,
`btatt && !(btatt.opcode == 0x1b)`. El autocompletado ayuda a encontrar campos.
También puedes seleccionar un campo decodificado, hacer clic derecho y usar
**Apply as Filter**. Si un filtro aparece inválido, comprueba los nombres de
campos disponibles en tu versión de Wireshark.

Estos filtros incluyen tráfico de todos los dispositivos presentes en el
registro. Para aislar la placa, identifica la conexión por dirección y momento;
después usa los campos que Wireshark muestre para ella mediante **Apply as Filter**.
Un *connection handle* HCI es temporal y puede reutilizarse; no es una dirección
Bluetooth ni debe asumirse que sea igual en otra captura.

## 5. Relacionar la teoría con los paquetes

### A. Advertising y conexión

En nRF Connect, el escaneo muestra el nombre de la placa. En `bthci_evt`, busca
eventos de **LE Advertising Report** o **LE Extended Advertising Report** y
examina sus datos y dirección. El nombre puede aparecer en una respuesta de
escaneo separada o no aparecer en todos los reportes. En el ejemplo, el
advertising incluye UUID de los servicios Heart Rate, Battery y Device
Information; en modo legacy el nombre se coloca en los datos de respuesta de
escaneo.

Busca después un evento de conexión LE exitoso y una desconexión. Identifica la
dirección, el estado y el handle de conexión que Wireshark muestre. No todos los
eventos tienen por qué aparecer: Android, el controlador y los filtros activos
pueden limitar lo registrado. Un reporte HCI de advertising representa
información recibida por el controlador y entregada al host, no todos los
anuncios presentes por radio.

### B. Servicios y atributos

Aplica `btatt` y busca el intercambio que sigue a la conexión: solicitudes y
respuestas de descubrimiento de servicios y características, además de posibles
lecturas. Compara los UUID con nRF Connect:

| Elemento | UUID de 16 bits | Función |
|---|---|---|
| Heart Rate Service | `0x180D` | Agrupa los atributos del servicio. |
| Heart Rate Measurement | `0x2A37` | Característica que entrega mediciones mediante notificaciones. |
| Client Characteristic Configuration Descriptor (CCCD) | `0x2902` | Permite al cliente configurar notificaciones o indicaciones. |

Un **UUID** identifica el tipo de servicio, característica o descriptor. Un
**attribute handle** identifica un atributo concreto en la base GATT del
servidor; sus valores dependen de la compilación y no deben suponerse fijos. El
valor del handle de la característica y el del CCCD son distintos.

Puede no verse todo el descubrimiento si el cliente utiliza caché GATT o si la
captura comienza después de conectar. Wireshark necesita observar suficiente
contexto para asociar un handle con su UUID; si no lo identifica, compáralo con
el descubrimiento o con los detalles que muestre nRF Connect.

### C. Activar notificaciones

Localiza una **Write Request** (`0x12`) dirigida al handle del CCCD y su
**Write Response** (`0x13`). En una activación de notificaciones, el valor del
CCCD suele ser `01 00`; al desactivarlas, `00 00`. Estos bytes representan el
valor de 16 bits en orden little-endian. Confirma el handle y el momento: no toda
escritura con esos bytes pertenece necesariamente al Heart Rate.

En Zephyr, la consola puede indicar que cambiaron las notificaciones HRS. El
texto concreto depende de la versión; la confirmación en nRF Connect y la
secuencia ATT ayudan a relacionar la acción con el tráfico.

### D. Decodificar una medición

Aplica `btatt.opcode == 0x1b` y selecciona una notificación del handle de
**Heart Rate Measurement**. ATT lleva el opcode, el handle y el valor; el valor
de la característica comienza con un byte de **flags** que indica cómo
interpretar los bytes siguientes.

Ejemplo ilustrativo de valor, no una afirmación sobre tu captura:

```text
00 5b
```

- `00`: flags; el bit 0 es cero, por lo que la frecuencia es un entero de 8 bits.
- `5b`: frecuencia hexadecimal `0x5B`, equivalente a **91 latidos por minuto**.

Si el bit 0 de flags es uno, la frecuencia ocupa 16 bits en little-endian. Otros
bits pueden indicar datos adicionales; no interpretes todos los valores como si
siempre tuvieran dos bytes. Compara el valor decodificado, el panel de bytes y
el número mostrado por nRF Connect. En el código del ejemplo, `hrs_notify()`
genera valores simulados y llama a `bt_hrs_notify()` cuando las notificaciones
están habilitadas; el valor concreto depende del momento observado.

Una notificación ATT no tiene una respuesta ATT de confirmación por cada valor;
no debe confundirse con una **indicación**, que sí requiere confirmación ATT.
Esto no describe los mecanismos de entrega o retransmisión de capas inferiores.

## 6. Ejercicios

1. Identifica una pareja de comando y evento HCI. ¿Cuál es la dirección de cada uno y qué estado devolvió el controlador?
2. Localiza un reporte de advertising de la placa y la conexión. Anota qué campos permiten relacionarlos sin asumir que todos los dispositivos tienen direcciones permanentes.
3. Encuentra el servicio `0x180D`, la característica `0x2A37` y el CCCD `0x2902`; registra sus handles si aparecen en la captura. ¿Qué diferencia hay entre UUID y handle?
4. Encuentra la escritura que activa las notificaciones y una posterior notificación. Explica por qué usan handles distintos y compara sus tiempos con las acciones en nRF Connect.
5. Decodifica una medición usando flags y bytes, y compárala con nRF Connect. Indica si el valor es real o simulado.
6. Explica dos observaciones que no puedes garantizar a partir de HCI y qué instrumento adicional usarías.

Entrega una tabla con número de paquete, tiempo, acción, capa y evidencia. Si no
encuentras un evento, explica qué evidencia falta y qué harías para obtenerla;
no lo atribuyas a un fallo de la placa sin más pruebas.

## 7. Si no aparecen los paquetes

- Confirma que el registro HCI estaba activado y que Bluetooth se reinició **antes** de la prueba. Repite la conexión y genera un informe nuevo justo después.
- Revisa los filtros de registro HCI en Android y verifica si se están omitiendo datos. Su funcionamiento depende de la versión y configuración del dispositivo.
- Comprueba ambos archivos, incluido `.last`, y que la captura abarque el momento de la prueba. El registro puede rotar o tener tamaño limitado.
- Quita los filtros de visualización de Wireshark; después prueba `bthci_evt`, `btl2cap` y `btatt` por separado.
- Confirma en nRF Connect que hubo conexión y que se activaron las notificaciones. Otras conexiones BLE pueden generar paquetes similares.
- Si faltan nombres, UUID o partes del descubrimiento, considera una captura incompleta, respuestas de escaneo ausentes o la caché GATT. El cifrado y la política de registro pueden afectar la visibilidad según dispositivo y versión.