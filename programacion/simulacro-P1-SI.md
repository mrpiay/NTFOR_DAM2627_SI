# Sistemas Informáticos · 1º DAM · Examen parcial (P1) · Simulacro

- **Duración:** 1 hora y 30 minutos.
- **Verdadero o falso** (1 punto): se marca V o F. Cada acierto suma 1 punto, cada error resta 0,5 y una pregunta en blanco vale 0. Los errores solo restan dentro de esta parte, que nunca baja de 0: no quitan puntos de unir pares. Conviene contestar aunque haya dudas: compensa en cuanto se acierta más de una de cada tres veces.
- **Unir pares** (1 punto): cada elemento de la izquierda va con uno de la derecha. La derecha tiene una opción de más, que no va con ninguno. Cada pareja bien unida vale 0,25, y las mal unidas no restan.
- En total, 25 preguntas de 1 punto. **Con 20 puntos se obtiene un 10**: la nota, de 0 a 10, es puntos obtenidos × 10 / 20, y no pasa de 10.
- Debajo de cada pregunta, la respuesta correcta marcada y su porqué.

---

## UD1 · Sistemas informáticos. Hardware y software

### Componentes, memorias y seguridad

**1.** Une cada parte del equipo con lo que hace.

| | Parte | | Qué hace |
|---|---|---|---|
| 1 | Unidad de control | a | Hace las operaciones aritméticas y lógicas |
| 2 | ALU | b | Lee e interpreta cada instrucción y da las órdenes para ejecutarla |
| 3 | Registros | c | Guarda el firmware de la placa y no se borra al apagar |
| 4 | RAM | d | Memorias diminutas y muy rápidas dentro de la CPU, con los datos con los que trabaja en cada momento |
| | | e | Guarda los programas que se están ejecutando, que pasan a ella desde el almacenamiento |

1 → **b** &nbsp;&nbsp;&nbsp; 2 → **a** &nbsp;&nbsp;&nbsp; 3 → **d** &nbsp;&nbsp;&nbsp; 4 → **e**

*Por qué:* La unidad de control, la ALU y los registros son las tres partes de la CPU. Para ejecutarse, un programa pasa del almacenamiento a la **RAM**, y de ahí la CPU lee sus instrucciones. La c es la **ROM** o la **flash**, que no son volátiles.

**2.** De más rápida a más lenta, el orden es: registros, caché L1, caché L3, RAM y SSD.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* Registros → caché (L1 la más rápida, L3 la más lenta de las tres) → RAM → almacenamiento.

**3.** Una memoria DDR4-3600 tiene un reloj de 3600 MHz.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* Va a **1800 MHz**. La DDR hace dos transferencias por ciclo, así que los MT/s son el doble de los MHz: 3600 / 2.

**4.** La memoria de un equipo aparece así en el Administrador de tareas: DDR4, 3200 MT/s, ranuras usadas 1 de 2, factor de forma SODIMM. Es la memoria de un portátil, y se puede ampliar.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* **SODIMM** es el módulo pequeño de los portátiles; los de sobremesa usan **DIMM**. Se puede ampliar porque hay una ranura libre.

**5.** Los dos discos de un servidor están en RAID 1. Si alguien borra un archivo por error, se puede recuperar del otro disco.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* En **RAID 1** (espejo), los dos discos tienen los mismos datos: el archivo se borra en los dos a la vez. Un RAID protege del fallo de un disco, no de los errores, y por eso no sustituye a las copias de seguridad.

**6.** Una fuente de alimentación se puede abrir sin peligro si está desconectada.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* Sus **condensadores** guardan una carga eléctrica peligrosa aunque esté desconectada. No se abre nunca.

### Puesta en marcha de un equipo

**7.** Un ordenador pita al encenderlo y no da imagen. Falla en el POST, y lo que significan los pitidos se mira en el manual del fabricante de la placa base.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* El **POST** es la comprobación del hardware (procesador, memoria, gráfica) que hace el firmware al encender, antes de buscar el sistema. Los códigos de pitidos dependen del fabricante de la placa.

### Periféricos: clasificar, instalar y configurar

**8.** En Windows, un dispositivo al que le falta el driver aparece con una marca amarilla en el Administrador de dispositivos.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* El **driver** es el programa que explica al sistema operativo cómo manejar un dispositivo; sin él, el **Administrador de dispositivos** lo marca en amarillo.

**9.** Una impresora con escáner es un periférico de salida.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* Es de **entrada/salida**: imprime (salida) y escanea (entrada).

## UD2 · Sistemas operativos. Instalación

### Funciones, tipos, arquitectura, licencias y comparación de sistemas operativos

**10.** La única función de un sistema operativo es ofrecer una interfaz para usar el equipo.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* Tiene dos: ofrecer una **interfaz** para usar el equipo y **gestionar los recursos** (procesador, memoria, dispositivos, archivos) entre los programas.

**11.** Une cada término con lo que es.

| | Término | | Qué es |
|---|---|---|---|
| 1 | Kernel monolítico | a | Un driver que el kernel carga solo cuando hace falta |
| 2 | Microkernel | b | Todo el sistema, también los drivers, funciona dentro del kernel: rápido, pero un fallo puede tirarlo todo |
| 3 | Kernel de Linux | c | El kernel hace lo mínimo y el resto son programas aparte: más estable, pero más lento |
| 4 | Módulo del kernel | d | Monolítico, pero modular |
| | | e | Un hipervisor que funciona directamente sobre el hardware |

1 → **b** &nbsp;&nbsp;&nbsp; 2 → **c** &nbsp;&nbsp;&nbsp; 3 → **d** &nbsp;&nbsp;&nbsp; 4 → **a**

*Por qué:* Linux es monolítico, pero muchos de sus drivers son **módulos** que el kernel carga solo cuando hacen falta. La e es un hipervisor de tipo 1, no una parte del kernel.

**12.** La versión base de VirtualBox tiene licencia GPL. Una versión modificada se puede publicar como software propietario, sin dar su código.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* La GPL obliga a que la versión modificada también sea **GPL** y se distribuya con su código fuente: es el *copyleft*.

**13.** Una distribución de Linux es el kernel Linux solo, sin programas ni gestor de paquetes.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* Una **distribución** es un sistema operativo basado en el kernel Linux que incluye programas, herramientas, un sistema de gestión de paquetes y, normalmente, un entorno de escritorio: Debian, Ubuntu, Linux Mint, Fedora, Arch, Manjaro, Kali o Parrot.

### Planificar, virtualizar, actualizar, recuperar e instalar aplicaciones

**14.** VirtualBox es un hipervisor de tipo 1, porque funciona directamente sobre el hardware.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* Es de **tipo 2**: funciona como un programa dentro de un sistema operativo. El de **tipo 1** funciona directamente sobre el hardware, sin sistema operativo debajo, y se usa en servidores.

**15.** Las fases del arranque de Ubuntu, en orden, son: firmware, gestor de arranque (GRUB), kernel, systemd e inicio de sesión.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* El firmware hace el POST y busca en el orden de arranque; después vienen GRUB, el kernel, systemd y el inicio de sesión.

**16.** Si al encender sale `grub>`, el fallo está en la fase del kernel.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* Falla la fase del **gestor de arranque**: GRUB arranca, pero no encuentra su configuración.

**17.** Une cada orden con lo que hace.

| | Orden | | Qué hace |
|---|---|---|---|
| 1 | `sudo apt update` | a | Ejecuta la orden con permisos de administrador (`root`) |
| 2 | `sudo apt upgrade` | b | Vuelve a generar la configuración de arranque a partir de `/etc/default/grub` |
| 3 | `sudo` | c | Descarga la lista actualizada de paquetes de los repositorios |
| 4 | `sudo update-grub` | d | Actualiza los paquetes instalados |
| | | e | Borra los paquetes que ya no hacen falta |

1 → **c** &nbsp;&nbsp;&nbsp; 2 → **d** &nbsp;&nbsp;&nbsp; 3 → **a** &nbsp;&nbsp;&nbsp; 4 → **b**

*Por qué:* `update` solo descarga la lista; `upgrade` es la que actualiza. Las dos necesitan `sudo` porque instalar y actualizar cambia el sistema.

**18.** WSL ejecuta un Linux dentro de Windows sin crear un ordenador virtual completo, con su firmware, su disco y su arranque, como hace VirtualBox.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* **WSL** (*Windows Subsystem for Linux*) ejecuta un Linux de verdad dentro de Windows, sin máquina virtual aparte ni arranque dual. Con VirtualBox se crea un ordenador virtual completo y en él se instala el sistema.

**19.** La máquina virtual con Ubuntu tiene dos adaptadores de red: el 1 en NAT y el 2 en solo-anfitrión (*host-only*). Así, Ubuntu sale a Internet y Windows llega a Ubuntu.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* Cada adaptador da una cosa: el de **NAT**, la salida a Internet, y el de **solo-anfitrión**, la red interna entre Windows y la máquina. Con NAT solo, Windows no llega a Ubuntu; con solo-anfitrión solo, Ubuntu no sale a Internet.

**20.** En la máquina virtual con Ubuntu funciona un servidor web con `python3 -m http.server 8000`. Desde el navegador de Windows, `http://192.168.56.101` es lo mismo que `http://192.168.56.101:8000`.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* La **IP** dice a qué máquina se llega y el **puerto**, a qué programa de esa máquina. Si no se escribe el puerto, el navegador usa el **80**, el estándar de HTTP: `http://192.168.56.101` es lo mismo que `http://192.168.56.101:80`, y el servidor está en el 8000.

### Instalar y actualizar sistemas libres y propietarios

**21.** Un equipo tiene un procesador compatible con Windows 11 de cuatro núcleos a 2,5 GHz, 8 GB de RAM, un SSD de 256 GB y firmware UEFI con arranque seguro, pero no tiene TPM. Puede instalar Windows 11.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* Cumple el procesador, la memoria, el disco y UEFI con arranque seguro, pero le falta el **TPM 2.0**.

**22.** Las Guest Additions de VirtualBox se instalan en el sistema anfitrión, para que la pantalla de la máquina virtual se adapte a la ventana.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* Las **Guest Additions** se instalan **en el sistema invitado**, el de la máquina virtual, para integrarlo con el anfitrión: la pantalla se adapta a la ventana, el ratón entra y sale sin la tecla anfitrión, se comparten carpetas y portapapeles y se sincroniza la hora.

**23.** La partición EFI que crea Windows 11 está en FAT32, porque el firmware UEFI solo sabe leer FAT.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* `C:` y la partición de recuperación son **NTFS**, pero la **EFI**, la de los programas de arranque, es **FAT32**: la tiene que leer el firmware UEFI antes de que arranque Windows.

**24.** Une cada orden de `diskpart` con lo que hace.

| | Orden | | Qué hace |
|---|---|---|---|
| 1 | `list disk` | a | Lista los volúmenes, con su letra, sistema de archivos y tamaño |
| 2 | `select disk 0` | b | Lista los discos; un `*` en la columna Gpt indica que el disco es GPT |
| 3 | `list partition` | c | Muestra el modo de arranque, UEFI o Heredado (BIOS) |
| 4 | `list volume` | d | Selecciona el disco 0 |
| | | e | Lista las particiones del disco seleccionado |

1 → **b** &nbsp;&nbsp;&nbsp; 2 → **d** &nbsp;&nbsp;&nbsp; 3 → **e** &nbsp;&nbsp;&nbsp; 4 → **a**

*Por qué:* `list partition` lista las del disco elegido antes con `select disk`. La c no es de `diskpart`: el modo de arranque se ve en **Información del sistema** (`msinfo32`) → **Resumen del sistema** → **Modo de BIOS**.

### Documentar los procesos

**25.** El documento de una instalación se escribe al terminarla, de memoria, cuando ya se sabe cómo ha quedado todo.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* Se escribe **mientras se instala**: los detalles, como un mensaje de error o un valor, se olvidan enseguida. Recoge el equipo y su configuración, lo que se eligió en cada paso y su porqué, las incidencias y cómo se resolvieron, las comprobaciones hechas y las particiones creadas.
