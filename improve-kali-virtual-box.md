# 🧠 Optimización de Kali Linux en VirtualBox con Guest Additions

## Objetivo

Mejorar el rendimiento y la experiencia de uso de Kali Linux en VirtualBox instalando correctamente las **Guest Additions**, lo que permite:

- 🚀 Aceleración gráfica y mejor rendimiento del sistema.
- 🖥️ Redimensionado automático de pantalla.
- 📋 Portapapeles y carpetas compartidas entre host y VM.
- 🔗 Mejor comunicación entre el sistema anfitrión y la máquina virtual.

---

## ⚙️ Pasos para la Instalación y Configuración

### 1️⃣ Verificar módulos de VirtualBox cargados

Abre una terminal y ejecuta:

```bash
lsmod | grep vbox
```

**Resultado esperado:**  
Deberías ver `vboxguest` y `vboxsf` (los básicos).  
Si faltan `vboxvideo` y `vboxservice`, las Guest Additions no están completas.

---

### 2️⃣ Intento de instalación por paquetes (incompleto)

Probamos instalar los paquetes recomendados:

```bash
sudo apt install -y virtualbox-guest-utils virtualbox-guest-x11 virtualbox-guest-dkms
```

❌ **Error:**  
`virtualbox-guest-dkms` ya no existe en las versiones recientes de Kali.

#### ✅ Solución correcta:

```bash
sudo apt install -y virtualbox-guest-utils virtualbox-guest-x11
```

Esto instala los drivers necesarios para VirtualBox en Kali Linux.

---

### 3️⃣ Comprobación del servicio `vboxservice`

Intentamos habilitar y arrancar el servicio:

```bash
sudo systemctl enable vboxservice
sudo systemctl start vboxservice
```

❌ **Error:**  
`Unit vboxservice.service does not exist`  
➡️ Esto ocurre si el servicio no está instalado o hay incompatibilidad entre el kernel y VirtualBox.

---

### 4️⃣ Instalación manual de Guest Additions (recomendada)

Para una configuración estable y completa:

1. En VirtualBox, con la VM encendida, ve a:  
   **Dispositivos → Insertar imagen de CD de las Guest Additions...**

2. Dentro de Kali Linux, ejecuta:

   ```bash
   sudo mkdir /mnt/cdrom
   sudo mount /dev/cdrom /mnt/cdrom
   cd /mnt/cdrom
   sudo ./VBoxLinuxAdditions.run
   ```

3. Si aparecen errores de compilación, instala los headers del kernel:

   ```bash
   sudo apt install -y linux-headers-$(uname -r)
   sudo ./VBoxLinuxAdditions.run
   ```

4. Reinicia la máquina virtual:

   ```bash
   sudo reboot
   ```

---

### 5️⃣ Comprobación final

Tras el reinicio, verifica que todo esté activo:

```bash
lsmod | grep vbox
systemctl status vboxservice
```

**Deberías ver los siguientes módulos:**

- `vboxguest`
- `vboxsf`
- `vboxvideo`
- `vboxservice`

---

## ✅ Resultados Esperados

- Animaciones y movimiento más fluidos.
- Mejor respuesta del ratón y del escritorio.
- Pantalla que se ajusta automáticamente.
- Menos “lag” general en la VM.

---

¿Necesitas agregar más detalles o tienes alguna duda sobre el proceso? ¡Estoy aquí para ayudarte!