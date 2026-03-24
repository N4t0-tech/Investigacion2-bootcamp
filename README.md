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

---

# Conexion directa con desarrollo

1.- ¿Qué IP usa tu backend cuando está en local vs producción?
Cuando desarrollas en local, tu backend corre en 127.0.0.1, que es la famosa localhost. Es una dirección especial que significa "este mismo computador". Solo tú puedes verlo. En cambio, cuando subes tu app a producción (un servidor en la nube como AWS, DigitalOcean, etc.), el backend usa una IP pública como 34.215.100.52, que cualquier persona en internet puede alcanzar.

2.- ¿Por qué no puedes acceder a localhost de otro computador?
Porque 127.0.0.1 es una dirección de loopback: apunta siempre a la propia máquina donde se ejecuta. Si desde tu PC escribes localhost, llegas a tu PC. Si tu compañero escribe localhost en la suya, llega a la suya. Nunca sale a la red, así que es imposible que otro equipo lo alcance.

3.-  ¿Qué pasa cuando haces npm run dev o levantas un servidor en 127.0.0.1?
Tu máquina abre un puerto (típicamente el 3000, 5173, 8080, etc.) y empieza a escuchar peticiones, pero solo desde tu propio equipo. Por eso accedes con http://localhost:3000 en tu navegador. Si quisieras que otro dispositivo en tu red local lo vea (por ejemplo, probar desde tu celular), tendrías que levantar el servidor en 0.0.0.0 en vez de 127.0.0.1, lo que lo expone a toda la red local.

4.- ¿Qué IP usa una base de datos en la nube?
Depende del servicio. Puede ser una IP pública o un hostname que resuelve a una, por ejemplo algo como db-produccion.us-east-1.rds.amazonaws.com que internamente apunta a una IP pública tipo 52.73.140.20. En entornos bien configurados, la base de datos usa una IP privada dentro de la misma red del servidor para que no quede expuesta directamente a internet.

---

# Caso práctico: Frontend funciona pero no conecta al backend

1.- ¿Podría ser un problema de IP?
Sí. Si el frontend apunta a una dirección que no corresponde al backend (por ejemplo, localhost en producción), la conexión no se establecerá. Es una de las causas más frecuentes, especialmente al migrar entre entornos.

2.- ¿Qué se debería revisar primero?
Verificar que el backend esté activo (curl http://localhost:8080/api/health), luego inspeccionar la URL configurada en el frontend (código o .env), y finalmente confirmar que el puerto esté accesible sin restricciones de red.

3.- Errores frecuentes
- IP incorrecta. El frontend mantiene localhost en producción o apunta a una dirección que no corresponde al entorno actual.

- Puerto erróneo u ocupado. El backend opera en un puerto distinto al configurado en el frontend, o el puerto está ocupado por otro proceso.

- CORS. El backend rechaza solicitudes porque el origen del frontend no está en la lista de orígenes permitidos.

- Firewall o reglas de red. El código es correcto pero el tráfico es bloqueado a nivel de infraestructura (firewall, Security Groups, 
etc.).
- Variables de entorno no cargadas. El .env existe pero no se lee correctamente, causando que se utilicen valores por defecto incorrectos.

---

# DHCP y DNS: lo mínimo que todo developer debe saber

1.-¿Qué hace DHCP?
DHCP (Dynamic Host Configuration Protocol) es el servicio que asigna automáticamente una dirección IP a cada dispositivo que se conecta a una red. Sin él, habría que configurar manualmente la IP, la máscara de subred, la puerta de enlace y el servidor DNS en cada equipo. En términos prácticos, es la razón por la que conectas tu notebook al WiFi y simplemente funciona.

2.-¿Qué hace DNS?
DNS (Domain Name System) traduce nombres de dominio legibles como google.com a direcciones IP como 142.250.80.46. Funciona como una agenda de contactos: en lugar de memorizar números, buscas por nombre. Sin DNS, habría que escribir la IP directamente en el navegador para acceder a cualquier sitio.

## ¿Qué pasa cuando escribes google.com en el navegador?
1. Tu equipo ya tiene una IP asignada por DHCP, que también le indicó qué servidor DNS utilizar.
2. El navegador consulta al servidor DNS: "¿cuál es la IP de google.com?"
3. El servidor DNS responde con la dirección IP correspondiente (por ejemplo, 142.250.80.46).
4. El navegador establece una conexión con esa IP en el puerto 443 (HTTPS).
5. El servidor de Google recibe la solicitud, la procesa y devuelve la página.
6. El navegador renderiza el contenido y lo muestra en pantalla.
En resumen, DHCP te conecta a la red y DNS te permite navegar por nombre en lugar de por número. Ambos trabajan en segundo plano, pero sin ellos el desarrollo web tal como lo conocemos no funcionaría.

---

# Analogía: Tu barrio como una red

- IP = la dirección de tu casa. Es el número único que identifica dónde vives. Sin ella, ningún correo ni encomienda podría llegar a destino.

- DNS = la agenda de contactos del barrio. Sabes que quieres ir "a la casa de Juan", pero no te sabes la dirección exacta. La agenda traduce ese nombre a la dirección real para que puedas llegar.

- DHCP = el administrador del barrio que asigna direcciones automáticamente. Cuando alguien nuevo se muda, este administrador le entrega un número de casa disponible, le indica cuál es la salida principal del barrio (puerta de enlace) y le entrega una copia de la agenda de contactos (servidor DNS). Todo sin que el nuevo vecino tenga que hacer nada.

El flujo completo sería: llegas al barrio, el administrador (DHCP) te asigna una dirección (IP) y te entrega la agenda (DNS). Cuando quieres visitar a alguien, consultas la agenda para saber su dirección exacta y te diriges allá.
