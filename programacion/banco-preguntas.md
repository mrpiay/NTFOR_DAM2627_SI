# SI · Preguntas de práctica de la 1ª evaluación

Sesenta y ocho preguntas para practicar, sin las respuestas. Las 25 primeras son las del examen parcial (P1); las demás son del mismo tipo, ordenadas por unidades. Tienen las mismas reglas que el examen y no tienen duración. Las respuestas, con su explicación, están en [banco-preguntas-solucion.md](banco-preguntas-solucion.md).

- **Verdadero o falso** (1 punto): se marca V o F. Cada acierto suma 1 punto, cada error resta 0,5 y una pregunta en blanco vale 0. Los errores solo restan dentro de esta parte, que nunca baja de 0: no quitan puntos de unir pares.
- **Unir pares** (1 punto): cada elemento de la izquierda va con uno de la derecha. La derecha tiene una opción de más, que no va con ninguno. Cada pareja bien unida vale 0,25, y las mal unidas no restan.

---

## El examen parcial (P1)

**1.** Une cada parte del equipo con lo que hace.

| | Parte | | Qué hace |
|---|---|---|---|
| 1 | ALU (*Arithmetic Logic Unit*) | a | Memorias diminutas y muy rápidas dentro de la CPU (*Central Processing Unit*), con los datos con los que trabaja en cada momento |
| 2 | RAM | b | Guarda el firmware de la placa y no se borra al apagar |
| 3 | Unidad de control | c | Hace las operaciones aritméticas y lógicas |
| 4 | Registros | d | Guarda los programas que se están ejecutando, que pasan a ella desde el almacenamiento |
| | | e | Lee e interpreta cada instrucción y da las órdenes para ejecutarla |

1 → ☐ &nbsp;&nbsp;&nbsp; 2 → ☐ &nbsp;&nbsp;&nbsp; 3 → ☐ &nbsp;&nbsp;&nbsp; 4 → ☐

**2.** De más rápida a más lenta, el orden es: registros, caché L1, caché L3, RAM y SSD (*Solid State Drive*).

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**3.** Método para calcular la latencia en nanosegundos de una memoria DDR (*Double Data Rate*) a partir de su nombre, como DDR4-3200 CL16 (CL, *CAS Latency*): 1) reloj (MHz) = MT/s del nombre ÷ 2; 2) un ciclo (ns) = 1000 ÷ reloj (MHz); 3) latencia (ns) = (CL ÷ 2) × un ciclo (ns). El método es correcto.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**4.** Los dos discos de un servidor están en RAID (*Redundant Array of Independent Disks*) 1. Si alguien borra un archivo por error, se puede recuperar del otro disco.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**5.** Una fuente de alimentación se puede abrir sin peligro si está desconectada.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**6.** Un ordenador pita al encenderlo y no da imagen. Falla en el POST (*Power-On Self-Test*), y lo que significan los pitidos se mira en el manual del fabricante de la placa base.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**7.** En Windows, un dispositivo al que le falta el driver aparece con una marca amarilla en el Administrador de dispositivos.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**8.** Un monitor con pantalla táctil es solo un periférico de salida.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**9.** Además de ofrecer una interfaz para usar el equipo, un sistema operativo tiene otras funciones.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**10.** Une cada término con lo que es.

| | Término | | Qué es |
|---|---|---|---|
| 1 | Módulo del kernel | a | Monolítico, pero modular |
| 2 | Kernel monolítico | b | Un hipervisor que funciona directamente sobre el hardware |
| 3 | Kernel de Linux | c | El kernel hace lo mínimo y el resto son programas aparte: más estable, pero más lento |
| 4 | Microkernel | d | Un driver que el kernel carga solo cuando hace falta |
| | | e | Todo el sistema, también los drivers, funciona dentro del kernel: rápido, pero un fallo puede tirarlo todo |

1 → ☐ &nbsp;&nbsp;&nbsp; 2 → ☐ &nbsp;&nbsp;&nbsp; 3 → ☐ &nbsp;&nbsp;&nbsp; 4 → ☐

**11.** La versión base de VirtualBox tiene licencia GPL (*GNU General Public License*). Una versión modificada se puede publicar como software propietario, sin dar su código.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**12.** Una distribución de Linux es el kernel Linux solo, sin programas ni gestor de paquetes.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**13.** VirtualBox es un hipervisor de tipo 2, porque funciona como un programa dentro de un sistema operativo.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**14.** Las fases del arranque de Ubuntu, en orden, son: firmware, gestor de arranque (GRUB, *GRand Unified Bootloader*), kernel, systemd e inicio de sesión.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**15.** Si al encender sale `grub>`, el fallo está en la fase del gestor de arranque.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**16.** Une cada orden con lo que hace.

| | Orden | | Qué hace |
|---|---|---|---|
| 1 | `sudo update-grub` | a | Actualiza los paquetes instalados |
| 2 | `sudo` | b | Descarga la lista actualizada de paquetes de los repositorios |
| 3 | `sudo apt upgrade` | c | Aplica al arranque los cambios hechos en la configuración de GRUB (*GRand Unified Bootloader*) |
| 4 | `sudo apt update` | d | Borra los paquetes que ya no hacen falta |
| | | e | Ejecuta la orden con permisos de administrador (`root`) |

1 → ☐ &nbsp;&nbsp;&nbsp; 2 → ☐ &nbsp;&nbsp;&nbsp; 3 → ☐ &nbsp;&nbsp;&nbsp; 4 → ☐

**17.** Para cambiar la configuración de GRUB (*GRand Unified Bootloader*), se edita `/boot/grub/grub.cfg` y después se ejecuta `sudo update-grub`.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**18.** WSL (*Windows Subsystem for Linux*) ejecuta un Linux dentro de Windows sin crear un ordenador virtual completo, con su firmware, su disco y su arranque, como hace VirtualBox.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**19.** La máquina virtual con Ubuntu tiene dos adaptadores de red: el 1 en NAT (*Network Address Translation*) y el 2 en solo-anfitrión (*host-only*). Así, Ubuntu sale a Internet y Windows llega a Ubuntu.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**20.** En la máquina virtual con Ubuntu funciona un servidor web con `python3 -m http.server 8000`. Desde el navegador de Windows, `http://192.168.56.101` es lo mismo que `http://192.168.56.101:8000`.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**21.** Un equipo tiene un procesador compatible con Windows 11 de cuatro núcleos a 2,5 GHz, 8 GB de RAM, un SSD (*Solid State Drive*) de 256 GB y firmware UEFI (*Unified Extensible Firmware Interface*) con arranque seguro, pero no tiene TPM (*Trusted Platform Module*). Puede instalar Windows 11.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**22.** Las Guest Additions de VirtualBox se instalan en el sistema invitado, el de la máquina virtual, para que la pantalla de la máquina virtual se adapte a la ventana.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**23.** La partición EFI (*Extensible Firmware Interface*) que crea Windows 11 está en FAT32 (*File Allocation Table*), porque el firmware UEFI (*Unified Extensible Firmware Interface*) solo sabe leer FAT.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**24.** El documento de una instalación se escribe al terminarla, de memoria, cuando ya se sabe cómo ha quedado todo.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**25.** Al ejecutar estas órdenes, la última muestra las frutas en el orden en que se escribieron: pera, manzana y kiwi.

```bash
echo "pera" > frutas.txt
echo "manzana" >> frutas.txt
echo "kiwi" >> frutas.txt
cat frutas.txt | sort
```

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

## UD1 · Sistemas informáticos. Hardware y software

### Componentes, memorias y seguridad

**26.** Al apagar el equipo se borran la RAM y el SSD, porque los dos son memorias.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**27.** Una memoria DDR4-3600 tiene un reloj de 3600 MHz.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**28.** Una memoria DDR4-3600 CL18 tiene una latencia de unos 10 ns.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**29.** Una memoria DDR4-2133 CL15 tiene menos latencia que una DDR4-3200 CL16, porque su CL (*CAS Latency*, latencia CAS) es más bajo.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**30.** La memoria de un equipo aparece así en el Administrador de tareas: DDR4, 3200 MT/s, ranuras usadas 1 de 2, factor de forma SODIMM. Es la memoria de un portátil, y se puede ampliar.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**31.** El doble canal necesita dos módulos de RAM iguales en las ranuras que indica la placa: con un solo módulo, el procesador no puede leer de dos a la vez.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**32.** Un procesador tiene 8 núcleos y 16 procesadores lógicos: cada núcleo lleva 2 hilos.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**33.** Un SSD (*Solid State Drive*, unidad de estado sólido) NVMe (*Non-Volatile Memory Express*) va en formato M.2 y se conecta por PCI Express, y es mucho más rápido que un SSD SATA, que llega a unos 550 MB/s.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**34.** Une cada nivel de RAID (*Redundant Array of Independent Disks*, conjunto redundante de discos independientes) con cómo funciona.

| | Nivel | | Cómo funciona |
|---|---|---|---|
| 1 | RAID 0 | a | Copia los mismos datos en cada disco (espejo): sigue funcionando si falla uno |
| 2 | RAID 1 | b | Reparte los datos y un cálculo de paridad: aguanta el fallo de 1 disco y necesita al menos 3 |
| 3 | RAID 5 | c | Guarda una copia de los archivos borrados para poder recuperarlos |
| 4 | RAID 6 | d | Reparte los datos entre los discos: más velocidad, pero si falla un disco se pierde todo |
| | | e | Como el 5, con doble paridad: aguanta el fallo de 2 discos y necesita al menos 4 |

1 → ☐ &nbsp;&nbsp;&nbsp; 2 → ☐ &nbsp;&nbsp;&nbsp; 3 → ☐ &nbsp;&nbsp;&nbsp; 4 → ☐

**35.** Antes de tocar los componentes de un equipo abierto, se descarga la electricidad estática del cuerpo con una pulsera antiestática conectada al chasis o tocando una parte metálica sin pintar de la caja.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

### Puesta en marcha de un equipo

**36.** El POST (*Power-On Self Test*, autoprueba de encendido) lo hace el sistema operativo, nada más cargarse el kernel.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**37.** Con una tecla al encender, como Supr o F2, se entra en la configuración del firmware, y con otra, como F12 u F8, en su menú de arranque; qué tecla es depende del fabricante.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**38.** Si el firmware no encuentra nada que arrancar, se para con un mensaje como `No bootable option or device was found`: el fallo está en la fase del firmware.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

### Periféricos: clasificar, instalar y configurar

**39.** Una impresora con escáner es un periférico de salida.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**40.** Una pantalla táctil es un periférico de entrada/salida.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**41.** Un dispositivo USB (*Universal Serial Bus*) 3.2 Gen 1, conectado a un puerto USB 2.0, funciona, pero a 480 Mb/s como mucho.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**42.** En Linux, `lsusb` muestra los dispositivos conectados por PCI Express (*Peripheral Component Interconnect Express*) y `lspci`, los dispositivos USB (*Universal Serial Bus*).

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**43.** Un móvil Android se conecta al ordenador por USB (*Universal Serial Bus*). Une cada modo elegido en el móvil con lo que es para el ordenador.

| | Modo en Android | | Qué es para el ordenador |
|---|---|---|---|
| 1 | Solo carga | a | Una cámara |
| 2 | Transferencia de archivos (MTP, *Media Transfer Protocol*) | b | Una tarjeta de red, por la que el ordenador sale a Internet |
| 3 | Fotos (PTP, *Picture Transfer Protocol*) | c | Un disco, con su letra de unidad |
| 4 | Compartir conexión por USB | d | Ningún dispositivo de datos: solo toma corriente |
| | | e | Un dispositivo portátil: se ven sus carpetas, pero no es un disco |

1 → ☐ &nbsp;&nbsp;&nbsp; 2 → ☐ &nbsp;&nbsp;&nbsp; 3 → ☐ &nbsp;&nbsp;&nbsp; 4 → ☐

## UD2 · Sistemas operativos. Instalación

### Funciones, tipos, arquitectura, licencias y comparación de sistemas operativos

**44.** La única función de un sistema operativo es ofrecer una interfaz para usar el equipo.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**45.** El kernel es la parte del sistema operativo que siempre está en memoria y que habla con el hardware.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**46.** Todo sistema operativo multitarea es también multiusuario.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**47.** El software libre se puede usar, estudiar, modificar y redistribuir.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**48.** Google Chrome se descarga gratis, así que es software libre.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

### Planificar, virtualizar, actualizar, recuperar e instalar aplicaciones

**49.** VirtualBox es un hipervisor de tipo 1, porque funciona directamente sobre el hardware.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**50.** Un disco con tabla MBR admite como máximo 4 particiones principales.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**51.** En un disco GPT, para tener más de 4 particiones hay que crear particiones lógicas.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**52.** Con firmware UEFI se usa la tabla de particiones GPT, y con BIOS, MBR.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**53.** Si al encender sale `grub>`, el fallo está en la fase del kernel.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**54.** `sudo apt update` va antes que `sudo apt upgrade` porque, sin la lista actualizada de los repositorios, `apt` no sabe que hay versiones nuevas de los paquetes.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**55.** En VirtualBox, la máquina virtual se comunica con Windows en el modo de red NAT, a través del adaptador *VirtualBox Host-Only*.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**56.** Una máquina virtual con Ubuntu tiene la IP `10.0.2.15` en NAT, y `192.168.56.101` en Host-only. Une cada `ping` con lo que pasa.

| | `ping` | | Qué pasa |
|---|---|---|---|
| 1 | En NAT, desde Ubuntu: `ping -c 4 8.8.8.8` | a | Responde: el router virtual de VirtualBox saca la máquina a Internet por la tarjeta real de Windows |
| 2 | En NAT, desde Windows: `ping 10.0.2.15` | b | No responde: Windows no tiene ninguna tarjeta en la red `10.0.2.0/24` |
| 3 | En Host-only, desde Windows: `ping 192.168.56.101` | c | Responde: el adaptador *VirtualBox Host-Only* de Windows y la máquina están en la misma red, `192.168.56.0/24` |
| 4 | En Host-only, desde Ubuntu: `ping -c 4 8.8.8.8` | d | `Network is unreachable`: sin puerta de enlace, Ubuntu no sabe por dónde enviar lo que no es de su red |
| | | e | Responde: el adaptador *VirtualBox Host-Only* de Windows está conectado con la máquina en cualquier modo de red |

1 → ☐ &nbsp;&nbsp;&nbsp; 2 → ☐ &nbsp;&nbsp;&nbsp; 3 → ☐ &nbsp;&nbsp;&nbsp; 4 → ☐

**57.** Con la máquina en Host-only, `ping -c 4 192.168.56.1` desde Ubuntu no responde. Eso quiere decir que Ubuntu y Windows no están conectados.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**58.** Con la máquina en NAT, `ping -c 4 10.0.2.2` desde Ubuntu responde.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**59.** Con un usuario normal, `python3 -m http.server 80` falla con `Permission denied`, porque en Linux los puertos por debajo de 1024 solo los puede abrir `root`.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

### Instalar y actualizar sistemas libres y propietarios

**60.** Windows 11 pide un TPM 2.0, y con `tpm.msc` se comprueba si está listo para usarse.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**61.** Un equipo tiene un procesador compatible con Windows 11 de cuatro núcleos a 2,5 GHz, 8 GB de RAM, un SSD de 256 GB y firmware UEFI con arranque seguro, pero no tiene TPM. Puede instalar Windows 11.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**62.** Una empresa quiere cifrar los discos de sus portátiles con BitLocker. Le sirve Windows 11 Home.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**63.** La partición EFI que crea Windows 11 tiene las herramientas para reparar Windows.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**64.** La partición EFI que crea Windows 11 está en FAT32, porque el firmware UEFI solo sabe leer FAT.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**65.** Un archivo de 6 GB se puede guardar en un pendrive formateado en FAT32.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**66.** Las Guest Additions de VirtualBox se instalan en el sistema anfitrión, para que la pantalla de la máquina virtual se adapte a la ventana.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☐

**67.** Une cada orden de `diskpart` con lo que hace.

| | Orden | | Qué hace |
|---|---|---|---|
| 1 | `list disk` | a | Lista los volúmenes, con su letra, sistema de archivos y tamaño |
| 2 | `select disk 0` | b | Lista los discos; un `*` en la columna Gpt indica que el disco es GPT |
| 3 | `list partition` | c | Muestra el modo de arranque, UEFI o Heredado (BIOS) |
| 4 | `list volume` | d | Selecciona el disco 0 |
| | | e | Lista las particiones del disco seleccionado |

1 → ☐ &nbsp;&nbsp;&nbsp; 2 → ☐ &nbsp;&nbsp;&nbsp; 3 → ☐ &nbsp;&nbsp;&nbsp; 4 → ☐

### Documentar los procesos

**68.** Une cada cosa que recoge el documento de una instalación con para qué sirve.

| | Qué se recoge | | Para qué sirve |
|---|---|---|---|
| 1 | El equipo y su configuración | a | Si vuelven a pasar, ya se sabe la solución |
| 2 | Lo que se eligió en cada paso, con su porqué | b | Para que la instalación vaya más rápida |
| 3 | Las incidencias y cómo se resolvieron | c | Para tocar el disco sin perder datos |
| 4 | Las particiones que se crearon | d | Para saber en qué hardware funciona y con qué ajustes |
| | | e | Para repetir la instalación igual o entender una decisión |

1 → ☐ &nbsp;&nbsp;&nbsp; 2 → ☐ &nbsp;&nbsp;&nbsp; 3 → ☐ &nbsp;&nbsp;&nbsp; 4 → ☐
