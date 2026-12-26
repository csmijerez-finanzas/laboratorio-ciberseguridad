# Reporte Técnico de Configuración de Laboratorio

Checkpoint: Mi primer laboratorio seguro de ciberseguridad.

**Reporte completo en PDF:** [Reporte_Laboratorio_Jerez_Camila.pdf](Reporte_Laboratorio_Jerez_Camila.pdf)

| Componente | Configuración |
|---|---|
| Virtualizador | Oracle VirtualBox 7.2.24 sobre macOS (Apple M5) |
| Sistema invitado | Ubuntu 24.04.5 LTS (ARM de 64 bits) |
| Recursos | 4 GB de memoria, 2 CPU, disco virtual de 30 GB |
| Red | NAT |

## 1. Red en modo NAT

**Qué hice:** Antes del primer arranque dejé el adaptador de red en NAT.

**Por qué importa:** La máquina virtual sale a internet a través de mi computadora, pero queda en una red aparte: los demás equipos de mi casa no la ven ni pueden iniciar una conexión hacia ella. En modo Bridge sería un equipo más de mi red, expuesto a todos. NAT reduce el riesgo, pero no aísla por completo: la máquina virtual sigue pudiendo iniciar conexiones hacia afuera.

![Adaptador 1 conectado a NAT, antes del primer arranque](capturas/01_red_nat.jpg)

## 2. Usuarios y actualización

**Qué hice:** Creé dos cuentas: `adminlab`, que puede usar sudo, y `camilab`, un usuario estándar sin sudo para trabajar.

**Por qué importa:** Es el principio de mínimo privilegio: si algo malicioso se ejecuta con camilab, no puede cambiar el sistema.

![adminlab pertenece al grupo sudo; camilab, no](capturas/04_usuarios.png)

**Qué hice:** Actualicé la lista de paquetes con `apt update` e instalé las 82 actualizaciones pendientes con `apt upgrade`.

**Por qué importa:** Las actualizaciones corrigen fallas conocidas, que son las primeras que prueba un atacante.

![Primera revisión: 82 paquetes para actualizar](capturas/02_apt_update.png)

![sudo apt update y sudo apt upgrade después de actualizar: no queda nada pendiente](capturas/03_actualizado.png)

## 3. Permisos en Linux

**Qué hice:** Con camilab creé el archivo `notas_lab.txt`, miré sus permisos con `ls -l` y los cambié con `chmod 600`.

**Por qué importa:** Al principio el archivo era `-rw-rw-r--`, es decir, con lectura habilitada para todos los usuarios. Con `-rw-------` solo lo lee y lo modifica su dueño.

![Permisos del archivo antes y después de chmod 600](capturas/06_permisos.png)

## 4. Hardening básico

**Qué hice:** Activé el firewall para rechazar conexiones entrantes y deshabilité tres servicios que no uso: cups y cups-browsed (impresión) y avahi-daemon (descubrimiento de equipos en la red).

**Por qué importa:** Cada servicio encendido es una posible puerta de entrada. Menos servicios significa menos superficie de ataque.

![Firewall activo y servicios deshabilitados](capturas/05_servicios.png)

## 5. Snapshots

**Qué hice:** Con la máquina apagada creé dos snapshots: **Clean Install - Hardening applied** y **Hardening Inicial**.

**Por qué importa:** Guardan el sistema en un estado limpio y conocido. Si una práctica lo rompe o lo infecta, vuelvo a ese punto sin reinstalar.

![Los dos snapshots en VirtualBox, con la máquina apagada](capturas/07_snapshots.jpg)
