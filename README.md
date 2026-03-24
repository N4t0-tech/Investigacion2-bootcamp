Investigacion sobre administracion de direcciones IP
# ¿Que es una direccion IP?

| Concepto | Definición simple                                                                               | Nivel técnico                                                                   | Ejemplo                           |
| -------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | --------------------------------- |
| IP       | Dirección única que identifica a un dispositivo en una red, como una "dirección postal" digital | Protocolo que permite ubicar y comunicar dispositivos entre redes distintas     | 192.168.1.1 ó <br>2001:db8::1     |
| IPv4     | Versión clásica de IP, usa 4 grupos de números del 0 al 255 separados por puntos                | Usa 32 bits, lo que da ~4.300 millones de direcciones posibles (ya se agotaron) | 8.8.8.8/24,<br>172.16.0.0/24<br>  |
| IPv6     | Versión nueva de IP, creada porque las IPv4 se acabaron. Usa letras y números separados por ":" | Usa 128 bits, dando una cantidad prácticamente infinita de direcciones          | 2001:0db8:85a3::8a2e:0370:7334/64 |

---

Tipos de IP

- IP pública vs privada: 
Tu red de casa tiene una sola dirección que el mundo exterior puede ver: esa es la IP pública, la que te asigna tu proveedor de internet (como VTR o Entel). Ahora, dentro de tu casa, el router le da a cada dispositivo (tu celular, tu PC, la tele) una dirección interna que solo funciona dentro de esa red local: esa es la IP privada. Es como un edificio que tiene una sola dirección en la calle (pública), pero adentro cada departamento tiene su propio número (privada).

- IP estática vs dinámica: 
Una IP estática es una dirección fija que no cambia nunca, se configura manualmente y se usa típicamente en servidores o equipos que necesitan ser siempre ubicables en la misma dirección. Una IP dinámica, en cambio, la asigna automáticamente un servidor DHCP y puede cambiar cada vez que el dispositivo se conecta. La mayoría de los dispositivos en redes domésticas usan IP dinámica porque es más práctico y no requiere configuración manual.

En resumen: Una IP publica/privada habla de "dónde" se ve la direccion, y estática/dinámica habla de si cambia o no con el tiempo

| Tipo | ¿Qué es? | ¿Cuándo se usa? | Ejemplo real |
| --- | --- | --- | --- |
| Pública | La dirección que el mundo exterior ve de tu red, asignada por tu proveedor de internet | Cada vez que navegas, ves YouTube o entras a cualquier página web | 190.161.45.12 |
| Privada | La dirección interna que tu router le da a cada dispositivo dentro de tu casa | Para que tu celular, PC y tele se comuniquen dentro de la misma red local | 192.168.1.100 |
| Estática | Una dirección fija que no cambia, se configura a mano | En servidores, cámaras IP o impresoras de red que siempre deben estar en la misma dirección | Un servidor web siempre en 192.168.1.10 |
| Dinámica | Una dirección que se asigna automáticamente y puede cambiar cada vez que te conectas | En la mayoría de dispositivos de casa o la oficina, donde no necesitas una IP fija | Tu celular recibe 192.168.1.50 hoy y mañana podría tener 192.168.1.53 |

