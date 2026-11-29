# SI · Preguntas de práctica de la 1ª evaluación

Sesenta preguntas para practicar, con la respuesta correcta marcada y una explicación de cada una. Al final de cada explicación, entre paréntesis, dónde repasarlo. Tienen las mismas reglas que el examen y no tienen duración; el [simulacro](simulacro-P1-SI.md) tiene el tamaño del examen.

- **Verdadero o falso** (1 punto): se marca V o F. Cada acierto suma 1 punto, cada error resta 0,5 y una pregunta en blanco vale 0. Los errores solo restan dentro de esta parte, que nunca baja de 0: no quitan puntos de unir pares. Conviene contestar aunque haya dudas: compensa en cuanto se acierta más de una de cada tres veces.
- **Unir pares** (1 punto): cada elemento de la izquierda va con uno de la derecha. La derecha tiene una opción de más, que no va con ninguno. Cada pareja bien unida vale 0,25, y las mal unidas no restan.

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

*Por qué:* Las tres partes de la CPU (*Central Processing Unit*, unidad central de procesamiento) son la **unidad de control**, que lee e interpreta cada instrucción y da las órdenes para ejecutarla; la **ALU** (*Arithmetic Logic Unit*, unidad aritmético-lógica), que hace las cuentas y las comparaciones, y los **registros**, memorias diminutas y rapidísimas con los datos con los que trabaja en cada momento. La **RAM** (*Random Access Memory*, memoria de acceso aleatorio) está fuera de la CPU: para ejecutarse, un programa pasa del almacenamiento a la RAM, y de ahí la CPU lee sus instrucciones. La c no tiene pareja: es la **ROM** (*Read-Only Memory*, memoria de solo lectura) o la **flash**, que no son volátiles y guardan el firmware. Se suele confundir la RAM con los registros: los dos guardan datos, pero los registros están dentro de la CPU y son muchísimo más pequeños. *(Semana del 2 al 6, apuntes de la UD1, apartados 2, 3 y 7.)*

**2.** De más rápida a más lenta, el orden es: registros, caché L1, caché L3, RAM y SSD.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* Cuanto más cerca de la CPU, más rápida y más pequeña es la memoria: **registros → caché → RAM → almacenamiento** (SSD, *Solid State Drive*, unidad de estado sólido, o disco duro). Dentro de la caché, la **L1** es la más rápida y pequeña, y la **L3**, la más lenta y grande, compartida por todos los núcleos. Lo que se suele confundir es el orden de los niveles de caché: el número más bajo es el más rápido. *(Semana del 2 al 6, apuntes de la UD1, apartado 3; Semana del 16 al 20, apuntes «El equipo por dentro», apartado 2.)*

**3.** Al apagar el equipo se borran la RAM y el SSD, porque los dos son memorias.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* Se borran los registros, las cachés y la RAM, porque son **volátiles**: necesitan corriente para guardar los datos. El SSD (*Solid State Drive*) es **almacenamiento**, hecho de memoria flash, y lo que guarda sigue ahí al apagar. Que los dos se llamen «memoria» no los hace iguales: la diferencia está en si se borran o no al quitar la corriente. *(Semana del 2 al 6, apuntes de la UD1, apartado 3.)*

**4.** Una memoria DDR4-3600 tiene un reloj de 3600 MHz.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* La DDR (*Double Data Rate*, doble tasa de datos) hace **dos transferencias por ciclo** de reloj, así que los MT/s (millones de transferencias por segundo) son el doble de los MHz. Una DDR4-3600 hace 3600 MT/s con un reloj de 3600 / 2 = **1800 MHz**. El error habitual es leer el número del nombre como si fueran MHz. *(Semana del 16 al 20, apuntes «El equipo por dentro», apartado 3.)*

**5.** Una memoria DDR4-3600 CL18 tiene una latencia de unos 10 ns.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* La latencia CL (*CAS Latency*, latencia CAS) se da en ciclos de reloj, y para saber el tiempo hay que pasarla a nanosegundos. El reloj de una DDR4-3600 va a 3600 / 2 = 1800 MHz, así que un ciclo dura 1 / 1800 MHz ≈ 0,556 ns, y 18 ciclos son 18 × 0,556 ≈ **10 ns**. Un CL más alto no siempre es más lento: depende también de la frecuencia. *(Semana del 16 al 20, apuntes «El equipo por dentro», apartado 3.)*

**6.** Una memoria DDR4-2133 CL15 tiene menos latencia que una DDR4-3200 CL16, porque su CL (*CAS Latency*, latencia CAS) es más bajo.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* El CL se da en **ciclos**, y cada memoria tiene un ciclo de distinta duración. La DDR4-2133 va a 2133 / 2 ≈ 1066 MHz: un ciclo dura unos 0,94 ns y 15 ciclos son unos **14,1 ns**. La DDR4-3200 va a 1600 MHz: un ciclo dura 0,625 ns y 16 ciclos son **10 ns**. La DDR4-3200 tarda menos aunque su CL sea más alto. Para comparar dos memorias hay que pasar la latencia a nanosegundos. *(Semana del 16 al 20, apuntes «El equipo por dentro», apartado 3.)*

**7.** La memoria de un equipo aparece así en el Administrador de tareas: DDR4, 3200 MT/s, ranuras usadas 1 de 2, factor de forma SODIMM. Es la memoria de un portátil, y se puede ampliar.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* **SODIMM** (*Small Outline DIMM*, módulo pequeño) es el módulo de los portátiles; los de sobremesa usan **DIMM** (*Dual In-line Memory Module*), más largo. Con «ranuras usadas 1 de 2» queda una libre, así que se puede ampliar con otro módulo de la misma generación (DDR4). Ojo: en muchos portátiles la RAM va soldada y no se puede ampliar, pero aquí el Administrador de tareas dice que hay una ranura libre. *(Semana del 16 al 20, apuntes «El equipo por dentro», apartados 3 y 7.)*

**8.** El doble canal necesita dos módulos de RAM iguales en las ranuras que indica la placa: con un solo módulo, el procesador no puede leer de dos a la vez.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* Con **doble canal**, el procesador lee de los dos módulos a la vez y el ancho de banda se duplica. Para eso hacen falta **dos módulos iguales** colocados en las ranuras que indica la placa, que suelen ser del mismo color. Con un solo módulo, o con dos en ranuras que no forman pareja, la memoria funciona, pero en un solo canal. *(Semana del 16 al 20, apuntes «El equipo por dentro», apartado 3; Semana del 2 al 6, apuntes de la UD1, apartado 3.)*

**9.** Un procesador tiene 8 núcleos y 16 procesadores lógicos: cada núcleo lleva 2 hilos.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* Un **procesador lógico** es cada unidad de procesamiento que el sistema operativo reconoce y puede usar para ejecutar hilos. Cada **núcleo** es una CPU completa, y con 2 **hilos** por núcleo el sistema ve el doble de procesadores lógicos: 8 × 2 = 16. El Administrador de tareas muestra los dos datos, «Núcleos» y «Procesadores lógicos». *(Semana del 16 al 20, apuntes «El equipo por dentro», apartado 2.)*

**10.** Un SSD (*Solid State Drive*, unidad de estado sólido) NVMe (*Non-Volatile Memory Express*) va en formato M.2 y se conecta por PCI Express, y es mucho más rápido que un SSD SATA, que llega a unos 550 MB/s.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* Un SSD **SATA** (*Serial ATA*) llega a unos 550 MB/s, el límite del bus SATA. Un SSD **NVMe** va en formato **M.2** y se conecta por **PCI Express** (*Peripheral Component Interconnect Express*), el bus de alta velocidad de la placa, y llega a varios GB/s. Lo que se confunde es el formato con la conexión: un SSD M.2 puede ser SATA o NVMe, y una ranura M.2 puede admitir uno, otro o los dos, según el manual de la placa. *(Semana del 16 al 20, apuntes «El equipo por dentro», apartado 4; Semana del 2 al 6, apuntes de la UD1, apartado 4.)*

**11.** Los dos discos de un servidor están en RAID 1. Si alguien borra un archivo por error, se puede recuperar del otro disco.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* En **RAID 1** (*Redundant Array of Independent Disks*, conjunto redundante de discos independientes), en espejo, los dos discos guardan los mismos datos: lo que se borra en uno se borra a la vez en el otro. Un RAID protege del **fallo de un disco**, no de los errores de las personas ni de los virus, y por eso **no sustituye a las copias de seguridad**. Se suele pensar que el segundo disco es una copia de seguridad, y no lo es. *(Semana del 16 al 20, apuntes «El equipo por dentro», apartado 4.)*

**12.** Une cada nivel de RAID (*Redundant Array of Independent Disks*, conjunto redundante de discos independientes) con cómo funciona.

| | Nivel | | Cómo funciona |
|---|---|---|---|
| 1 | RAID 0 | a | Copia los mismos datos en cada disco (espejo): sigue funcionando si falla uno |
| 2 | RAID 1 | b | Reparte los datos y un cálculo de paridad: aguanta el fallo de 1 disco y necesita al menos 3 |
| 3 | RAID 5 | c | Guarda una copia de los archivos borrados para poder recuperarlos |
| 4 | RAID 6 | d | Reparte los datos entre los discos: más velocidad, pero si falla un disco se pierde todo |
| | | e | Como el 5, con doble paridad: aguanta el fallo de 2 discos y necesita al menos 4 |

1 → **d** &nbsp;&nbsp;&nbsp; 2 → **a** &nbsp;&nbsp;&nbsp; 3 → **b** &nbsp;&nbsp;&nbsp; 4 → **e**

*Por qué:* **RAID 0** reparte los datos para ganar velocidad, sin redundancia: si falla un disco, se pierde todo. **RAID 1** es el espejo. **RAID 5** reparte los datos y la **paridad**, un cálculo que permite reconstruir lo perdido si falla un disco; **RAID 6** lleva doble paridad. La c no tiene pareja: **un RAID no es una copia de seguridad**, y si se borra un archivo, se borra en todos los discos. *(Semana del 16 al 20, apuntes «El equipo por dentro», apartado 4.)*

**13.** Una fuente de alimentación se puede abrir sin peligro si está desconectada.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* Los **condensadores** de la fuente guardan una carga eléctrica peligrosa aunque esté desconectada de la red. Por eso la fuente **no se abre nunca**: si falla, se cambia entera. Desconectar el equipo basta para abrir la caja y tocar los demás componentes, pero no para abrir la fuente. *(Semana del 16 al 20, apuntes «El equipo por dentro», apartado 8; Semana del 2 al 6, apuntes de la UD1, apartado 9.)*

**14.** Antes de tocar los componentes de un equipo abierto, se descarga la electricidad estática del cuerpo con una pulsera antiestática conectada al chasis o tocando una parte metálica sin pintar de la caja.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* Una descarga de electricidad estática que ni se nota puede estropear un chip. Por eso, después de apagar y desconectar el equipo, se descarga el cuerpo con una **pulsera antiestática** conectada al chasis o tocando una parte metálica sin pintar. Después, los componentes se cogen **por los bordes**, sin tocar los contactos, y se guardan en su bolsa antiestática. *(Semana del 16 al 20, apuntes «El equipo por dentro», apartado 8; Semana del 2 al 6, apuntes de la UD1, apartado 9.)*

### Puesta en marcha de un equipo

**15.** Un ordenador pita al encenderlo y no da imagen. Falla en el POST, y lo que significan los pitidos se mira en el manual del fabricante de la placa base.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* El **POST** (*Power-On Self Test*, autoprueba de encendido) es la comprobación del hardware (procesador, memoria, gráfica) que hace el **firmware** de la placa al encender, antes de buscar el sistema operativo. Si algo falla, como no hay imagen todavía, avisa con **pitidos** o códigos, y su significado depende del **fabricante de la placa**: se mira en su manual. No es un fallo del sistema operativo, que aún no ha empezado a cargarse. *(Semana del 2 al 6, apuntes de la UD1, apartado 8.)*

**16.** El POST (*Power-On Self Test*, autoprueba de encendido) lo hace el sistema operativo, nada más cargarse el kernel.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* El **POST** lo hace el **firmware** de la placa (BIOS o UEFI), lo primero al encender: comprueba el procesador, la memoria y la gráfica **antes** de buscar el sistema operativo. El kernel llega mucho después, cuando el gestor de arranque lo carga. Por eso un fallo en el POST se avisa con pitidos o códigos, y no con mensajes del sistema. *(Semana del 2 al 6, apuntes de la UD1, apartado 8; Semana del 9 al 13, apuntes de la UD2, apartado 8.)*

**17.** Con una tecla al encender, como Supr o F2, se entra en la configuración del firmware, y con otra, como F12 u F8, en su menú de arranque; qué tecla es depende del fabricante.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* La **configuración del firmware** (lo que mucha gente sigue llamando «la BIOS», aunque sea UEFI) permite cambiar el orden de arranque o activar el TPM y la virtualización. El **menú de arranque** solo elige desde dónde arrancar esa vez, sin cambiar la configuración. Las teclas no son las mismas en todos los equipos: dependen del fabricante de la placa o del portátil. *(Semana del 2 al 6, apuntes de la UD1, apartado 8.)*

**18.** Si el firmware no encuentra nada que arrancar, se para con un mensaje como `No bootable option or device was found`: el fallo está en la fase del firmware.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* Lo que sale en pantalla dice en qué fase falla el arranque. Un mensaje del firmware como `No bootable option or device was found` quiere decir que el **firmware** no encuentra nada que arrancar en el orden de arranque: se revisan el orden de arranque, el disco y la partición EFI. Es lo que se ve al arrancar una máquina virtual con el disco vacío y sin ISO. Si apareciera `grub>`, el fallo estaría en la fase siguiente, el gestor de arranque. *(Semana del 9 al 13, apuntes de la UD2, apartado 8.)*

### Periféricos: clasificar, instalar y configurar

**19.** En Windows, un dispositivo al que le falta el driver aparece con una marca amarilla en el Administrador de dispositivos.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* El **driver** (controlador) es el programa que explica al sistema operativo cómo manejar un dispositivo. Sin él, el sistema no sabe usarlo o lo usa a medias, y el **Administrador de dispositivos** lo marca con un aviso amarillo. Desde ahí, con el botón secundario, se actualiza, se deshabilita o se desinstala el controlador. *(Semana del 2 al 6, apuntes de la UD1, apartado 6; Semana del 23 al 27, apuntes de instalar Windows, apartado 5.)*

**20.** Una impresora con escáner es un periférico de salida.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* Una impresora con escáner (impresora multifunción) es de **entrada/salida**: imprime, que es salida, y escanea, que es entrada. Una impresora que solo imprime sí es de salida. Lo que se confunde es clasificar el aparato por su nombre y no por lo que hace. *(Semana del 16 al 20, apuntes «El equipo por dentro», apartado 6.)*

**21.** Una pantalla táctil es un periférico de entrada/salida.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* La pantalla táctil es de **entrada/salida**: muestra la imagen, que es salida, y recibe los toques, que son entrada. Un monitor normal es solo de salida. *(Semana del 2 al 6, apuntes de la UD1, apartado 5; Semana del 16 al 20, apuntes «El equipo por dentro», apartado 6.)*

**22.** Un dispositivo USB (*Universal Serial Bus*) 3.2 Gen 1, conectado a un puerto USB 2.0, funciona, pero a 480 Mb/s como mucho.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* Un dispositivo USB funciona en cualquier puerto USB, pero **a la velocidad del más lento de los dos**. USB 2.0 llega a 480 Mb/s (megabits por segundo) y USB 3.2 Gen 1, antes llamado USB 3.0, a 5 Gb/s. Se suele pensar que no funciona o que va a la velocidad del dispositivo. *(Semana del 16 al 20, apuntes «El equipo por dentro», apartado 6.)*

**23.** En Linux, `lsusb` muestra los dispositivos conectados por PCI Express (*Peripheral Component Interconnect Express*) y `lspci`, los dispositivos USB (*Universal Serial Bus*).

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* Es al revés: **`lspci`** muestra los dispositivos conectados por **PCI Express** (chipset, gráfica, red, controladores de disco y de USB) y **`lsusb`**, los dispositivos **USB** conectados. El nombre de cada orden lleva el bus que lista. Para ver el procesador está `lscpu`, y para los discos, `lsblk`. *(Semana del 16 al 20, apuntes «El equipo por dentro», apartado 7; Semana del 2 al 6, apuntes de la UD1, apartado 6.)*

**24.** Un móvil Android se conecta al ordenador por USB (*Universal Serial Bus*). Une cada modo elegido en el móvil con lo que es para el ordenador.

| | Modo en Android | | Qué es para el ordenador |
|---|---|---|---|
| 1 | Solo carga | a | Una cámara |
| 2 | Transferencia de archivos (MTP, *Media Transfer Protocol*) | b | Una tarjeta de red, por la que el ordenador sale a Internet |
| 3 | Fotos (PTP, *Picture Transfer Protocol*) | c | Un disco, con su letra de unidad |
| 4 | Compartir conexión por USB | d | Ningún dispositivo de datos: solo toma corriente |
| | | e | Un dispositivo portátil: se ven sus carpetas, pero no es un disco |

1 → **d** &nbsp;&nbsp;&nbsp; 2 → **e** &nbsp;&nbsp;&nbsp; 3 → **a** &nbsp;&nbsp;&nbsp; 4 → **b**

*Por qué:* Conectado por USB, **el móvil decide qué tipo de dispositivo es**, según el modo elegido en su pantalla, y para el ordenador cada modo es un dispositivo distinto, con su propio driver. En Windows, MTP y PTP salen en *Dispositivos portátiles* (o *Cámaras*) y la conexión compartida, en *Adaptadores de red*. La c no tiene pareja: en modo transferencia de archivos se ven las carpetas del móvil, pero no es un disco ni tiene letra de unidad. *(Semana del 16 al 20, apuntes «El equipo por dentro», apartado 6.)*

## UD2 · Sistemas operativos. Instalación

### Funciones, tipos, arquitectura, licencias y comparación de sistemas operativos

**25.** La única función de un sistema operativo es ofrecer una interfaz para usar el equipo.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* El sistema operativo tiene **dos funciones**: ofrecer una **interfaz** para usar el equipo sin saber cómo funciona por dentro, y **gestionar los recursos** (procesador, memoria, dispositivos, archivos y seguridad) para que todos los programas los compartan bien. Lo que se olvida es la segunda, que no se ve: es la que reparte el procesador y la memoria entre los programas. *(Semana del 9 al 13, apuntes de la UD2, apartado 1.)*

**26.** El kernel es la parte del sistema operativo que siempre está en memoria y que habla con el hardware.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* El **kernel** (núcleo) es la parte central del sistema operativo: siempre está en memoria y es quien habla con el hardware, en **modo núcleo**, con acceso total al equipo. Los programas funcionan en modo usuario y, cuando necesitan algo del hardware, se lo piden al kernel con una **llamada al sistema**. *(Semana del 9 al 13, apuntes de la UD2, apartado 1.)*

**27.** Une cada término con lo que es.

| | Término | | Qué es |
|---|---|---|---|
| 1 | Kernel monolítico | a | Un driver que el kernel carga solo cuando hace falta |
| 2 | Microkernel | b | Todo el sistema, también los drivers, funciona dentro del kernel: rápido, pero un fallo puede tirarlo todo |
| 3 | Kernel de Linux | c | El kernel hace lo mínimo y el resto son programas aparte: más estable, pero más lento |
| 4 | Módulo del kernel | d | Monolítico, pero modular |
| | | e | Un hipervisor que funciona directamente sobre el hardware |

1 → **b** &nbsp;&nbsp;&nbsp; 2 → **c** &nbsp;&nbsp;&nbsp; 3 → **d** &nbsp;&nbsp;&nbsp; 4 → **a**

*Por qué:* La diferencia está en **qué funciona dentro del kernel**. En el **monolítico** funciona todo dentro, también los drivers: es rápido, pero un fallo en un driver puede tirar el sistema. En el **microkernel**, el kernel hace lo mínimo y el resto son programas aparte: más estable, pero más lento. **Linux** es monolítico, pero **modular**: muchos drivers son **módulos** que el kernel carga solo cuando hacen falta, y que después funcionan dentro de él. La e no tiene pareja: es un **hipervisor de tipo 1**, que no es una parte del kernel. *(Semana del 9 al 13, apuntes de la UD2, apartados 3 y 5.)*

**28.** Todo sistema operativo multitarea es también multiusuario.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* Es al revés: **todo sistema multiusuario es multitarea**, porque atiende a varias personas a la vez, cada una con sus programas; pero un sistema multitarea puede ser **monousuario**. Windows 11 es multitarea y admite varias cuentas, pero está pensado para que lo use una persona cada vez. Un servidor Linux con muchos usuarios conectados por la red es multiusuario. *(Semana del 9 al 13, apuntes de la UD2, apartado 2.)*

**29.** El software libre se puede usar, estudiar, modificar y redistribuir.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* Son las **cuatro libertades** del software libre: usarlo para lo que se quiera, estudiar cómo funciona (por eso el código tiene que estar disponible), modificarlo y redistribuirlo. Habla de libertad, no de precio: el software libre también se puede vender. El **propietario** no da el código y limita el uso. *(Semana del 9 al 13, apuntes de la UD2, apartado 4.)*

**30.** Google Chrome se descarga gratis, así que es software libre.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* **Gratis no es lo mismo que libre.** Chrome es **freeware**: propietario, pero gratis; su código no está disponible y no se puede modificar ni redistribuir. El software libre habla de libertades (usar, estudiar, modificar y redistribuir), no de precio: Red Hat Enterprise Linux es libre y es de pago. *(Semana del 9 al 13, apuntes de la UD2, apartado 4.)*

**31.** La versión base de VirtualBox tiene licencia GPL. Una versión modificada se puede publicar como software propietario, sin dar su código.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* La **GPL** (*General Public License*, licencia pública general) obliga a que las copias y versiones modificadas **sigan siendo GPL** y se distribuyan con su código fuente: es el *copyleft*. Una licencia como la **MIT** sí permite usar el código dentro de un programa propietario. Se suele pensar que cualquier licencia libre deja hacer cualquier cosa con el código, y la GPL no lo deja. *(Semana del 9 al 13, apuntes de la UD2, apartado 4.)*

**32.** Una distribución de Linux es el kernel Linux solo, sin programas ni gestor de paquetes.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* Linux es solo el **kernel**. Una **distribución** es un sistema operativo basado en el kernel Linux que incluye programas, herramientas, un sistema de gestión de paquetes y, normalmente, un entorno de escritorio: Debian, Ubuntu, Linux Mint, Fedora, Arch, Manjaro, Kali o Parrot. Todas ejecutan los mismos programas; cambian sobre todo el gestor de paquetes (`apt`, `dnf`, `pacman`) y el ritmo de actualizaciones. *(Semana del 2 al 6, apuntes de la UD3, apartado 6; Semana del 9 al 13, apuntes de la UD2, apartado 3.)*

### Planificar, virtualizar, actualizar, recuperar e instalar aplicaciones

**33.** VirtualBox es un hipervisor de tipo 1, porque funciona directamente sobre el hardware.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* Un **hipervisor** es el programa que crea y ejecuta máquinas virtuales. VirtualBox es de **tipo 2** (alojado): funciona como un programa dentro de un sistema operativo, Windows en este caso. El de **tipo 1** (nativo) funciona directamente sobre el hardware, sin sistema operativo debajo, y se usa en servidores (VMware ESXi, Hyper-V, Proxmox). *(Semana del 9 al 13, apuntes de la UD2, apartado 5.)*

**34.** WSL ejecuta un Linux dentro de Windows sin crear un ordenador virtual completo, con su firmware, su disco y su arranque, como hace VirtualBox.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* **WSL** (*Windows Subsystem for Linux*, subsistema de Windows para Linux) ejecuta un Linux de verdad dentro de Windows, sin máquina virtual aparte ni arranque dual: se instala con `wsl --install` y Ubuntu se abre como una aplicación más. Con VirtualBox, en cambio, se crea un ordenador virtual completo, con su firmware, su disco y su arranque, y en él se instala el sistema. *(Semana del 2 al 6, actividad de WSL, Java y VS Code, apartado 1; Semana del 9 al 13, apuntes de la UD2, apartado 5.)*

**35.** Un disco con tabla MBR admite como máximo 4 particiones principales.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* La tabla **MBR** (*Master Boot Record*, registro de arranque principal) está en el primer sector del disco y admite como mucho **4 particiones principales**; para tener más, una de ellas se hace **extendida** y dentro se crean particiones **lógicas**. La **GPT** (*GUID Partition Table*, tabla de particiones con identificadores únicos) admite hasta **128** en Windows. *(Semana del 9 al 13, apuntes de la UD2, apartado 7; Semana del 23 al 27, apuntes de instalar Windows, apartado 5.)*

**36.** En un disco GPT, para tener más de 4 particiones hay que crear particiones lógicas.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* La **GPT** (*GUID Partition Table*) admite hasta 128 particiones en Windows, así que **no necesita** particiones lógicas. Las extendidas y las lógicas eran el truco de **MBR** (*Master Boot Record*) para pasar de 4. Se mezclan las dos tablas: las lógicas solo existen en MBR. *(Semana del 9 al 13, apuntes de la UD2, apartado 7.)*

**37.** Con firmware UEFI se usa la tabla de particiones GPT, y con BIOS, MBR.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* Cada firmware va con su tabla de particiones: la **BIOS** (*Basic Input/Output System*) con **MBR** (*Master Boot Record*) y la **UEFI** (*Unified Extensible Firmware Interface*) con **GPT** (*GUID Partition Table*). Si el modo de arranque y la tabla no coinciden, el firmware no encuentra el sistema. Windows 11 exige UEFI, así que siempre se instala en un disco GPT. *(Semana del 9 al 13, apuntes de la UD2, apartado 8; Semana del 23 al 27, apuntes de instalar Windows, apartado 5.)*

**38.** Las fases del arranque de Ubuntu, en orden, son: firmware, gestor de arranque (GRUB), kernel, systemd e inicio de sesión.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* El orden es: el **firmware** hace el POST (*Power-On Self Test*) y busca en el orden de arranque; el **gestor de arranque**, GRUB (*GRand Unified Bootloader*), muestra el menú y carga el kernel; el **kernel** reconoce el hardware y monta la raíz; **systemd**, el proceso 1, arranca los servicios, y por último sale el **inicio de sesión**. GRUB va antes que el kernel porque es quien lo carga. *(Semana del 9 al 13, apuntes de la UD2, apartado 8.)*

**39.** Si al encender sale `grub>`, el fallo está en la fase del kernel.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* Lo que sale en pantalla dice en qué fase falla el arranque. `grub>` es la consola de **GRUB** (*GRand Unified Bootloader*): el **gestor de arranque** se ha ejecutado, pero no encuentra su configuración (`grub.cfg`). El kernel ni siquiera se ha cargado. Si fallara el kernel se verían sus mensajes y una consola de emergencia, `(initramfs)`. *(Semana del 9 al 13, apuntes de la UD2, apartado 8.)*

**40.** Para cambiar la configuración de GRUB, se edita `/boot/grub/grub.cfg` y después se ejecuta `sudo update-grub`.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* La configuración de GRUB (*GRand Unified Bootloader*) se cambia en **`/etc/default/grub`** (menú, tiempo de espera, entrada por defecto), y `sudo update-grub` vuelve a generar `/boot/grub/grub.cfg` a partir de ella. Ese archivo se regenera también en las actualizaciones, así que lo escrito a mano en él se perdería. Se confunden los dos archivos: `grub.cfg` es el que lee GRUB, pero no el que se edita. *(Semana del 9 al 13, apuntes de la UD2, apartado 8.)*

**41.** Une cada orden con lo que hace.

| | Orden | | Qué hace |
|---|---|---|---|
| 1 | `sudo apt update` | a | Ejecuta la orden con permisos de administrador (`root`) |
| 2 | `sudo apt upgrade` | b | Vuelve a generar la configuración de arranque a partir de `/etc/default/grub` |
| 3 | `sudo` | c | Descarga la lista actualizada de paquetes de los repositorios |
| 4 | `sudo update-grub` | d | Actualiza los paquetes instalados |
| | | e | Borra los paquetes que ya no hacen falta |

1 → **c** &nbsp;&nbsp;&nbsp; 2 → **d** &nbsp;&nbsp;&nbsp; 3 → **a** &nbsp;&nbsp;&nbsp; 4 → **b**

*Por qué:* `sudo apt update` solo **descarga la lista** actualizada de paquetes de los repositorios, sin instalar nada; `sudo apt upgrade` es la que **actualiza** los paquetes instalados. `sudo` ejecuta la orden con permisos de administrador (`root`), que hacen falta porque instalar y actualizar cambia el sistema. `sudo update-grub` regenera la configuración de arranque a partir de `/etc/default/grub`. La e es lo que hace `sudo apt autoremove`, que no está a la izquierda. *(Semana del 9 al 13, apuntes de la UD2, apartados 8 y 9; Semana del 2 al 6, apuntes de la UD3, apartados 1 y 2.)*

**42.** `sudo apt update` va antes que `sudo apt upgrade` porque, sin la lista actualizada de los repositorios, `apt` no sabe que hay versiones nuevas de los paquetes.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* `apt` actualiza comparando lo instalado con la **lista de paquetes** de los repositorios. `update` descarga esa lista y no instala nada; `upgrade` instala las versiones nuevas que aparecen en ella. Si se ejecuta `upgrade` con la lista antigua, no ve lo que se ha publicado después. *(Semana del 9 al 13, apuntes de la UD2, apartado 9; Semana del 2 al 6, apuntes de la UD3, apartado 2.)*

**43.** En VirtualBox, la máquina virtual se comunica con Windows en el modo de red NAT, a través del adaptador *VirtualBox Host-Only*.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* Ese es el modo **Host-only** (solo-anfitrión): Windows y la máquina están en una red interna a través del adaptador *VirtualBox Host-Only*. En **NAT** (*Network Address Translation*), el otro extremo es un router virtual de VirtualBox que saca la máquina a Internet por la tarjeta real de Windows, y Windows no puede llegar a la máquina. El adaptador Host-Only sale siempre en `ipconfig`, pero eso no quiere decir que la máquina esté conectada a él. *(Semana del 16 al 20, ampliación sobre la red de la máquina virtual, apartados 3 a 5.)*

**44.** Una máquina virtual con Ubuntu tiene la IP `10.0.2.15` en NAT, y `192.168.56.101` en Host-only. Une cada `ping` con lo que pasa.

| | `ping` | | Qué pasa |
|---|---|---|---|
| 1 | En NAT, desde Ubuntu: `ping -c 4 8.8.8.8` | a | Responde: el router virtual de VirtualBox saca la máquina a Internet por la tarjeta real de Windows |
| 2 | En NAT, desde Windows: `ping 10.0.2.15` | b | No responde: Windows no tiene ninguna tarjeta en la red `10.0.2.0/24` |
| 3 | En Host-only, desde Windows: `ping 192.168.56.101` | c | Responde: el adaptador *VirtualBox Host-Only* de Windows y la máquina están en la misma red, `192.168.56.0/24` |
| 4 | En Host-only, desde Ubuntu: `ping -c 4 8.8.8.8` | d | `Network is unreachable`: sin puerta de enlace, Ubuntu no sabe por dónde enviar lo que no es de su red |
| | | e | Responde: el adaptador *VirtualBox Host-Only* de Windows está conectado con la máquina en cualquier modo de red |

1 → **a** &nbsp;&nbsp;&nbsp; 2 → **b** &nbsp;&nbsp;&nbsp; 3 → **c** &nbsp;&nbsp;&nbsp; 4 → **d**

*Por qué:* En **NAT** (*Network Address Translation*), el otro extremo es un router virtual de VirtualBox (`10.0.2.2`), que saca la máquina a Internet; Windows no está en la red `10.0.2.0/24`, así que no llega a `10.0.2.15`. En **Host-only**, el otro extremo es el adaptador *VirtualBox Host-Only* de Windows (`192.168.56.1`): Windows y la máquina se ven, pero no hay puerta de enlace ni salida a Internet, y Ubuntu responde `Network is unreachable`. La e es falsa: ese adaptador sale siempre en `ipconfig`, pero con la máquina en NAT no hay nadie al otro extremo. *(Semana del 16 al 20, ampliación sobre la red de la máquina virtual, apartados 4, 5 y 9.)*

**45.** Con la máquina en Host-only, `ping -c 4 192.168.56.1` desde Ubuntu no responde. Eso quiere decir que Ubuntu y Windows no están conectados.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* La conexión existe: desde Windows, `ping 192.168.56.101` sí responde. Lo normal es que el **cortafuegos de Windows** no conteste a los `ping` que le llegan, porque suele tratar el adaptador Host-Only como una red pública. La prueba fiable es el `ping` de Windows a Ubuntu, no al revés. *(Semana del 16 al 20, ampliación sobre la red de la máquina virtual, apartado 5.)*

**46.** Con la máquina en NAT, `ping -c 4 10.0.2.2` desde Ubuntu responde.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* `10.0.2.2` es el **router virtual de VirtualBox**, la puerta de enlace de la máquina en NAT (*Network Address Translation*): es la línea `default via 10.0.2.2` de `ip route`. Por él sale todo lo que Ubuntu envía fuera de su red, y responde al `ping` porque está dentro del propio VirtualBox. *(Semana del 16 al 20, ampliación sobre la red de la máquina virtual, apartado 4.)*

**47.** La máquina virtual con Ubuntu tiene dos adaptadores de red: el 1 en NAT y el 2 en solo-anfitrión (*host-only*). Así, Ubuntu sale a Internet y Windows llega a Ubuntu.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* Cada adaptador da una cosa. El de **NAT** (*Network Address Translation*, traducción de direcciones de red) da la salida a Internet: un router virtual de VirtualBox saca la máquina por la tarjeta real de Windows. El de **solo-anfitrión** (*host-only*) crea una red interna entre Windows y la máquina, sin salida a Internet. Con NAT solo, Windows no llega a Ubuntu; con solo-anfitrión solo, Ubuntu no sale a Internet; con los dos, se tienen las dos cosas. *(Semana del 23 al 27, actividad del servidor web en Ubuntu, paso 1; Semana del 16 al 20, ampliación sobre la red de la máquina virtual, apartado 6.)*

**48.** En la máquina virtual con Ubuntu funciona un servidor web con `python3 -m http.server 8000`. Desde el navegador de Windows, `http://192.168.56.101` es lo mismo que `http://192.168.56.101:8000`.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* La **IP** dice a qué máquina se llega y el **puerto**, a qué programa de esa máquina. Si no se escribe el puerto, el navegador usa el **80**, el estándar de HTTP (*Hypertext Transfer Protocol*, protocolo de transferencia de hipertexto): `http://192.168.56.101` es lo mismo que `http://192.168.56.101:80`, y este servidor escucha en el 8000. Por eso la dirección tiene que llevar `:8000` al final. *(Semana del 23 al 27, actividad del servidor web en Ubuntu, «Por qué el puerto 8000».)*

**49.** Con un usuario normal, `python3 -m http.server 80` falla con `Permission denied`, porque en Linux los puertos por debajo de 1024 solo los puede abrir `root`.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* En Linux, los puertos por debajo de **1024** están reservados: solo `root` puede abrir un servidor en ellos. Con un usuario normal falla con `Permission denied`, y con `sudo python3 -m http.server 80` sí funciona. Para pruebas y desarrollo se usan puertos altos, como el 8000 o el 8080, que no necesitan permisos especiales. *(Semana del 23 al 27, actividad del servidor web en Ubuntu, «Por qué el puerto 8000».)*

### Instalar y actualizar sistemas libres y propietarios

**50.** Windows 11 pide un TPM 2.0, y con `tpm.msc` se comprueba si está listo para usarse.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* El **TPM** (*Trusted Platform Module*, módulo de plataforma segura) es un chip de la placa base que guarda claves de cifrado y ayuda a comprobar que el equipo arranca sin manipulaciones. Windows 11 pide la **versión 2.0**. Con Windows+R y `tpm.msc` se ve si está «listo para usarse» y su versión. Si no aparece, puede que esté desactivado en el firmware, y hay que activarlo allí. *(Semana del 23 al 27, apuntes de instalar Windows, apartado 2.)*

**51.** Un equipo tiene un procesador compatible con Windows 11 de cuatro núcleos a 2,5 GHz, 8 GB de RAM, un SSD de 256 GB y firmware UEFI con arranque seguro, pero no tiene TPM. Puede instalar Windows 11.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* Para instalar Windows 11 hay que cumplir **todos** los requisitos mínimos: procesador compatible de doble núcleo a 1 GHz o más, 4 GB de RAM, 64 GB de disco, firmware UEFI (*Unified Extensible Firmware Interface*) con arranque seguro y **TPM 2.0** (*Trusted Platform Module*). Este equipo los cumple todos menos el TPM, y con que falte uno ya no se puede. Windows 10, en cambio, no pide TPM. *(Semana del 23 al 27, apuntes de instalar Windows, apartado 2.)*

**52.** Una empresa quiere cifrar los discos de sus portátiles con BitLocker. Le sirve Windows 11 Home.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* La edición **Home** no tiene **BitLocker**, el cifrado de unidades de Windows. Le sirve **Pro**, que añade BitLocker, escritorio remoto y unirse a un dominio, o **Enterprise**, si es una empresa mediana o grande. *(Semana del 23 al 27, apuntes de instalar Windows, apartado 1.)*

**53.** La partición EFI que crea Windows 11 tiene las herramientas para reparar Windows.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* La partición **EFI** (*Extensible Firmware Interface*), de unos 100 MB en FAT32, guarda los **programas de arranque**, los que lee el firmware. Las herramientas para reparar Windows, el entorno de recuperación (WinRE), están en la partición de **recuperación**, de unos 600 MB en NTFS. Se confunden porque las dos son pequeñas y no tienen letra de unidad. *(Semana del 23 al 27, apuntes de instalar Windows, apartado 5; Semana del 9 al 13, apuntes de la UD2, apartado 8.)*

**54.** La partición EFI que crea Windows 11 está en FAT32, porque el firmware UEFI solo sabe leer FAT.

**V** ☒ &nbsp;&nbsp;&nbsp; **F** ☐

*Por qué:* `C:` y la partición de recuperación son **NTFS** (*New Technology File System*), pero la **EFI** (*Extensible Firmware Interface*), la de los programas de arranque, es **FAT32** (*File Allocation Table*, 32 bits): la tiene que leer el firmware UEFI antes de que arranque Windows, y el firmware solo entiende FAT. Windows solo se instala en NTFS, pero no todo el disco es NTFS. *(Semana del 23 al 27, apuntes de instalar Windows, apartado 5; Semana del 9 al 13, apuntes de la UD2, apartado 8.)*

**55.** Un archivo de 6 GB se puede guardar en un pendrive formateado en FAT32.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* En **FAT32** (*File Allocation Table*, 32 bits), un archivo puede ocupar como máximo **4 GB**, aunque quede espacio libre en el pendrive: Windows responde «El archivo es demasiado grande para el sistema de archivos de destino». En **exFAT** o **NTFS** (*New Technology File System*) se copia sin problema; NTFS, además, permite poner permisos a archivos y carpetas. *(Semana del 23 al 27, apuntes de instalar Windows, apartado 5; Semana del 9 al 13, apuntes de la UD2, apartado 7.)*

**56.** Las Guest Additions de VirtualBox se instalan en el sistema anfitrión, para que la pantalla de la máquina virtual se adapte a la ventana.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* Las **Guest Additions** se instalan **en el sistema invitado**, el de la máquina virtual, para integrarlo con el anfitrión: la pantalla se adapta a la ventana, el ratón entra y sale sin la tecla anfitrión, se comparten carpetas y portapapeles y se sincroniza la hora. Hasta instalarlas, Windows usa el «Adaptador de pantalla básico de Microsoft». En el anfitrión ya está VirtualBox, que es quien las ofrece. *(Semana del 23 al 27, apuntes de instalar Windows, apartados 3 y 5; Semana del 23 al 27, actividad guiada de instalar Windows, paso 4.)*

**57.** Une cada orden de `diskpart` con lo que hace.

| | Orden | | Qué hace |
|---|---|---|---|
| 1 | `list disk` | a | Lista los volúmenes, con su letra, sistema de archivos y tamaño |
| 2 | `select disk 0` | b | Lista los discos; un `*` en la columna Gpt indica que el disco es GPT |
| 3 | `list partition` | c | Muestra el modo de arranque, UEFI o Heredado (BIOS) |
| 4 | `list volume` | d | Selecciona el disco 0 |
| | | e | Lista las particiones del disco seleccionado |

1 → **b** &nbsp;&nbsp;&nbsp; 2 → **d** &nbsp;&nbsp;&nbsp; 3 → **e** &nbsp;&nbsp;&nbsp; 4 → **a**

*Por qué:* `list disk` lista los discos (un `*` en la columna Gpt indica que el disco es GPT); `select disk 0` elige el disco 0; `list partition` lista las particiones **del disco elegido antes** con `select disk`, y `list volume`, los volúmenes, con su letra, sistema de archivos y tamaño. La c no es de `diskpart`: el modo de arranque se ve en **Información del sistema** (`msinfo32`) → **Resumen del sistema** → **Modo de BIOS**. *(Semana del 23 al 27, apuntes de instalar Windows, apartado 5.)*

### Documentar los procesos

**58.** El documento de una instalación se escribe al terminarla, de memoria, cuando ya se sabe cómo ha quedado todo.

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* Se escribe **mientras se instala**: los detalles, como un mensaje de error o un valor, se olvidan enseguida. Recoge el equipo y su configuración, lo que se eligió en cada paso y su porqué, las incidencias y cómo se resolvieron, las comprobaciones hechas y las particiones creadas, para mantener y actualizar el equipo después. *(Semana del 23 al 27, apuntes de instalar Windows, apartado 6.)*

**59.** Une cada cosa que recoge el documento de una instalación con para qué sirve.

| | Qué se recoge | | Para qué sirve |
|---|---|---|---|
| 1 | El equipo y su configuración | a | Si vuelven a pasar, ya se sabe la solución |
| 2 | Lo que se eligió en cada paso, con su porqué | b | Para que la instalación vaya más rápida |
| 3 | Las incidencias y cómo se resolvieron | c | Para tocar el disco sin perder datos |
| 4 | Las particiones que se crearon | d | Para saber en qué hardware funciona y con qué ajustes |
| | | e | Para repetir la instalación igual o entender una decisión |

1 → **d** &nbsp;&nbsp;&nbsp; 2 → **e** &nbsp;&nbsp;&nbsp; 3 → **a** &nbsp;&nbsp;&nbsp; 4 → **c**

*Por qué:* El documento sirve para que quien tenga que reparar, actualizar o repetir la instalación (otra persona, o quien la hizo, meses después) sepa cómo está el equipo sin tener que adivinarlo. Recoge también las **comprobaciones** hechas después y su resultado. La b no tiene pareja: documentar no acelera la instalación; sirve para el mantenimiento y las actualizaciones posteriores. *(Semana del 23 al 27, apuntes de instalar Windows, apartado 6.)*

## UD3 · Linux (introducción: cuenta en la 2ª evaluación)

### Sistema de archivos, órdenes básicas y redirección

**60.** Al ejecutar estas órdenes, la última muestra las frutas en el orden en que se escribieron: pera, manzana y kiwi.

```bash
echo "pera" > frutas.txt
echo "manzana" >> frutas.txt
echo "kiwi" >> frutas.txt
cat frutas.txt | sort
```

**V** ☐ &nbsp;&nbsp;&nbsp; **F** ☒

*Por qué:* El `|` es una **tubería**: pasa lo que sale de una orden como entrada de la siguiente. `cat` saca el contenido del archivo (pera, manzana, kiwi) y `sort` **ordena** las líneas alfabéticamente: sale `kiwi`, `manzana` y `pera`, cada una en una línea. Sin `| sort` sí saldrían en el orden en que se escribieron. *(Semana del 2 al 6, apuntes de la UD3, apartados 4 y 5.)*
