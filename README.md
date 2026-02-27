# Informe Técnico:  Ataque de DTP (Dynamic Trunking Protocol)

## Video demostrativo

[![Ver video en YouTube](https://img.youtube.com/vi/N9y9LxE9_nM/maxresdefault.jpg)](https://youtu.be/N9y9LxE9_nM)

---

## I-) Objetivo y Mecánica del Script.

El propósito principal de este script es realizar una prueba de penetración en la Capa 2 del modelo OSI, específicamente dirigida al protocolo propietario de Cisco, DTP (Dynamic Trunking Protocol). La herramienta está diseñada para automatizar el envío de tramas de negociación malintencionadas que engañan al switch objetivo, haciéndole creer que el host del atacante es otro switch que desea establecer un enlace troncal. El objetivo final es forzar al puerto del switch a cambiar su estado operativo de "Acceso" a "Trunk", permitiendo al atacante realizar un salto de VLAN (VLAN Hopping) y capturar el tráfico de múltiples segmentos de la red que originalmente le estaban restringidos.

<img width="871" height="466" alt="Screenshot 2026-02-27 154549" src="https://github.com/user-attachments/assets/ad2ea88e-ad3c-4bc0-9a0e-a9e4af7827b7" />

---

## II-) Escenario de Laboratorio y Topología.

La infraestructura de prueba se compone de una topología de acceso donde un switch multicapa IOU actúa como el dispositivo central. La estación de auditoría se conecta físicamente (o lógicamente en entorno virtual GNS3) a un puerto de acceso, típicamente en la VLAN 1 o la VLAN por defecto del dominio. 

<img width="779" height="557" alt="Screenshot 2026-02-27 132543" src="https://github.com/user-attachments/assets/5574c6a5-7b72-4884-9398-1b6037a18083" />

La red utiliza el direccionamiento 10.24.20.0/24. El éxito del ataque se refleja cuando la interfaz del switch conectada a la MAC del atacante cambia su estado operativo de static access a trunking, lo cual es visible mediante la inspección de la base de datos de VLANs y el estado de las interfaces troncales en el switch central.

<img width="917" height="511" alt="Screenshot 2026-02-27 151115" src="https://github.com/user-attachments/assets/e8acb232-b3ab-4a75-a5a7-10aaf3994e86" />

---

## III-) Parámetros Técnicos del Ataque

Para la ejecución del script, se han definido parámetros críticos que garantizan la compatibilidad con el hardware de red. El parámetro de Interfaz (-i) define el socket raw que utilizará Scapy para la inyección. El Dominio VTP (-d) es un campo obligatorio en el frame DTP; si el dominio enviado no coincide con el configurado en el switch, la negociación fallará por razones de seguridad del protocolo. Finalmente, el parámetro de Número de frames (-n) controla la persistencia del ataque; dado que DTP envía anuncios cada 30 segundos, el script permite inundar el puerto para acelerar la transición del estado del puerto a Trunking y mantenerlo activo.

<img width="524" height="226" alt="Screenshot 2026-02-27 155144" src="https://github.com/user-attachments/assets/160b43c5-59b4-4590-90f6-3295ed3dd3f4" />

<img width="633" height="130" alt="Screenshot 2026-02-27 155043" src="https://github.com/user-attachments/assets/719c4bee-c04f-4af3-825c-df6a398debc5" />

<img width="499" height="91" alt="Screenshot 2026-02-27 155529" src="https://github.com/user-attachments/assets/2b6cea0e-4b46-4886-a32f-124849c93d31" />

---

## IV-) Requisitos para la Ejecución

El uso de esta herramienta requiere un entorno de ejecución controlado basado en Python 3. Es indispensable contar con la librería Scapy para la construcción manual de las capas Ethernet, LLC y SNAP, así como el payload DTP con sus respectivos TLVs (Type-Length-Value). Debido a que el script interactúa directamente con la tarjeta de red a bajo nivel para enviar tramas con direcciones MAC personalizadas, es estrictamente necesario contar con privilegios de superusuario (root). Además, el entorno debe estar conectado a un switch que tenga la negociación DTP habilitada (configuración por defecto en muchos modelos antiguos y de laboratorio).

<img width="608" height="790" alt="Screenshot 2026-02-27 155302" src="https://github.com/user-attachments/assets/ccdfc378-74e8-41a9-be3c-1677f3723f87" />

---

## V-) Medidas de Mitigación y Buenas Prácticas

La defensa contra este tipo de ataques es sencilla pero crítica para la seguridad de la infraestructura. La medida de mitigación principal consiste en desactivar la capacidad de negociación en todos los puertos que no sean troncales legítimos mediante el comando switchport nonegotiate. Asimismo, es fundamental definir explícitamente el modo de cada puerto como acceso con switchport mode access para evitar que el switch intente adivinar el rol del dispositivo conectado. Complementariamente, se recomienda deshabilitar los puertos que no estén en uso y cambiar la VLAN Nativa a una ID que no se utilice en la red, lo cual añade una capa de protección contra el etiquetado doble en caso de una mala configuración del troncal.
