# C4 · Cuestionario · semana del 23 al 27 de noviembre · soluciones

Entre paréntesis, dónde está la respuesta para repasarla.

## Cuestiones sobre la actividad

**1.** ¿Qué ajustes de la máquina `windows11` son obligatorios para que se pueda instalar Windows 11, y cuáles se eligen para que funcione mejor? ¿Por qué el disco es dinámico y no de tamaño fijo?

**Respuesta.** *(apuntes, apartados 2 y 3; actividad, paso 1; apuntes de la UD2 del 9 al 13, apartado 5)* **Obligatorios**, porque son requisitos de Windows 11: **EFI** marcado (firmware UEFI), **TPM v2.0**, **arranque seguro** (*Enable Secure Boot*), **4096 MB** de memoria (el mínimo), **2 procesadores** (pide doble núcleo) y un disco de **64 GB o más**. Para que se pueda arrancar el instalador, además, la **ISO** en la unidad óptica y la **óptica delante del disco duro** en el orden de arranque. **Para que funcione mejor:** un disco de **80 GB** y no de 64, para las actualizaciones y las aplicaciones; **256 MB** de memoria de vídeo y aceleración 3D, si el anfitrión lo permite; y la memoria y los procesadores sin salir de la **zona verde**, porque lo que se da a la máquina se le quita al equipo real. El disco es **dinámico** porque crece según se usa: con Windows instalado ocupa unos 20 GB en el ordenador, no los 80. Uno de tamaño fijo ocuparía los 80 GB desde el principio, aunque es algo más rápido.

**2.** ¿Para qué se marca *Skip Unattended Installation*? ¿Qué haría VirtualBox si no se marcara?

**Respuesta.** *(apuntes, apartado 3; actividad, paso 1)* Se marca para que la instalación sea **interactiva**: Windows va preguntando pantalla a pantalla, y así se ve y se documenta cada decisión. Si no se marcara, con la ISO elegida al crear la máquina, VirtualBox haría una **instalación desatendida**: instalaría Windows solo, con el usuario, la contraseña y el nombre del equipo que se le dieran, sin mostrar las pantallas.

**3.** En la pantalla «¿Qué tipo de instalación quieres?», ¿por qué se elige *Personalizada* y no *Actualización*? En «¿Dónde quieres instalar Windows?», ¿por qué no hace falta crear particiones?

**Respuesta.** *(apuntes, apartado 4; actividad, paso 2)* *Actualización* conserva lo que ya hay en el equipo (un Windows anterior con sus archivos y programas), pero el disco de la máquina está **vacío**: no hay nada que actualizar, así que se elige **Personalizada: instalar solo Windows (avanzado)**. No hace falta crear particiones porque, si se elige el **espacio sin asignar** de la unidad 0 y se pulsa Siguiente, **Windows crea él solo las que necesita**: la EFI, la reservada (MSR), `C:` y la de recuperación.

**4.** ¿Qué cambia en la máquina después de instalar las Guest Additions? ¿En qué sistema se instalan, en el anfitrión o en el invitado?

**Respuesta.** *(apuntes, apartados 3 y 5; actividad, paso 4)* Se instalan **en el invitado**, el Windows de la máquina virtual. Después, la máquina queda integrada con el anfitrión: la **pantalla se adapta** al tamaño de la ventana; el **ratón entra y sale** sin la tecla anfitrión; se pueden compartir carpetas y portapapeles y arrastrar y soltar; y se sincroniza la hora. Además, en el Administrador de dispositivos, el **Adaptador de pantalla básico de Microsoft** se sustituye por el controlador de pantalla de VirtualBox.

**5.** ¿Qué particiones creó Windows en el disco de la máquina, para qué sirve cada una y en qué sistema de archivos está? ¿Por qué el disco es GPT?

**Respuesta.** *(apuntes, apartado 5, «MBR y GPT» y «FAT32 y NTFS»; actividad, paso 5)*

| Partición | Tamaño aproximado | Sistema de archivos | Para qué sirve |
|---|---|---|---|
| Partición de sistema **EFI** | 100 MB | **FAT32**, porque el firmware UEFI solo sabe leer FAT | Los programas de arranque |
| **Reservada (MSR)** | Pequeña | — (Administración de discos no la muestra; sí `list partition`) | Reservada para el uso interno de Windows |
| **C:** | El resto | **NTFS** | Windows, los programas y los datos |
| **Recuperación** | Unos 600 MB | **NTFS** | Las herramientas para reparar Windows |

Los tamaños exactos dependen de cada instalación, y se ven en Administración de discos y con `list partition`. El disco es **GPT** porque Windows 11 exige **UEFI**, y cada tabla va con su firmware: **UEFI con GPT** y BIOS con MBR. Por eso tiene una partición EFI. Se comprueba con `list disk`, que marca el disco con un `*` en la columna **Gpt**.

## Cuestiones sobre los apuntes

**6.** ¿Qué es el TPM y qué versión pide Windows 11? ¿Con qué herramienta se comprueba si un equipo lo tiene y está listo? ¿Qué otro requisito del firmware pide Windows 11?

**Respuesta.** *(apuntes, apartado 2)* El **TPM** (*Trusted Platform Module*, módulo de plataforma segura) es un chip de la placa base que guarda claves de cifrado y ayuda a comprobar que el equipo arranca sin manipulaciones. Windows 11 pide la **versión 2.0**, y en un equipo real hay que activarlo en el firmware. Se comprueba con **`tpm.msc`** (Windows+R): tiene que decir «TPM está listo para usarse» y «Versión de la especificación: 2.0». El otro requisito del firmware es **UEFI con arranque seguro** (*Secure Boot*), que solo deja arrancar programas de arranque firmados.

**7.** Un equipo tiene un procesador de doble núcleo a 2 GHz, 4 GB de RAM, un disco de 128 GB, firmware UEFI con arranque seguro y sin TPM. ¿Puede instalar Windows 11? ¿Y Windows 10? Justifica la respuesta con los requisitos mínimos.

**Respuesta.** *(apuntes, apartado 2, «Compara: requisitos mínimos»)* **Windows 11, no:** cumple el procesador (doble núcleo, de 1 GHz o más), la memoria (4 GB), el disco (64 GB o más) y el firmware (UEFI con arranque seguro), pero **le falta el TPM 2.0**, que es obligatorio. **Windows 10, sí:** pide 1 GHz, 2 GB de RAM y 20 GB de disco en 64 bits (1 GB y 16 GB en 32 bits), y no pide TPM ni UEFI.

**8.** Una empresa necesita cifrar los discos de sus portátiles con BitLocker y unirlos a un dominio. ¿Qué edición de Windows 11 no le sirve y cuál sí? ¿Qué edición usan los centros educativos?

**Respuesta.** *(apuntes, apartado 1, «Compara: las ediciones de Windows 11»)* **No le sirve Home**, la edición doméstica, que es la más básica. **Le sirve Pro**, que añade el cifrado de unidades con **BitLocker**, el escritorio remoto y **unirse a un dominio** (o a Active Directory de Azure). También las de empresa, Pro for Workstations y Enterprise. Los centros educativos usan **Education** y **Pro for Education**, con casi todo lo de Pro.

**9.** ¿Qué indica una marca amarilla en el Administrador de dispositivos? ¿Qué se puede hacer desde el botón secundario sobre ese dispositivo?

**Respuesta.** *(apuntes, apartado 5)* Indica que el dispositivo **no está bien reconocido**, normalmente porque le falta el **controlador**. Con el botón secundario se puede **actualizar el controlador** (buscándolo en Internet o en el equipo), **deshabilitar** el dispositivo o **desinstalarlo**. En **Propiedades**, la pestaña **General** dice si funciona bien y la pestaña **Controlador**, qué archivo y qué versión usa.

**10.** ¿Qué hacen las órdenes `list disk`, `select disk 0`, `list partition` y `list volume` de `diskpart`? ¿Cómo se sabe con `list disk` si un disco es GPT?

**Respuesta.** *(apuntes, apartado 5; actividad, paso 5)* `list disk` **lista los discos**; `select disk 0` **selecciona el disco 0**, sobre el que actúan las órdenes siguientes; `list partition` **lista las particiones** del disco seleccionado, también la reservada (MSR); y `list volume` **lista los volúmenes**, con su letra, su sistema de archivos y su tamaño. Un disco es GPT si `list disk` le pone un **`*` en la columna Gpt**.

**11.** ¿Para qué se documenta la instalación de un sistema operativo? ¿Qué debe recoger el documento como mínimo? ¿Por qué conviene escribirlo mientras se instala y no al terminar?

**Respuesta.** *(apuntes, apartado 6; actividad, pasos 0 y 6)* Para el **mantenimiento** y las **futuras actualizaciones**: quien tenga que reparar, actualizar o repetir la instalación, otra persona o quien la hizo meses después, sabe cómo está el equipo sin tener que adivinarlo. Como mínimo recoge:

- el **equipo** (o la máquina virtual) y su **configuración**;
- lo que se **eligió en cada paso**, con su porqué;
- las **incidencias** y cómo se resolvieron;
- las **comprobaciones** hechas después y su resultado;
- las **particiones** que se crearon.

Se escribe **mientras se instala** porque los detalles, como un mensaje de error o un valor, se olvidan enseguida.
