# TurtleBot 4 real: problemas frecuentes

Referencia rápida de los fallos más habituales con el TurtleBot 4 físico:
qué se ve y cómo se arregla. La explicación completa de cada uno está en
[README-tb4-real.md](README-tb4-real.md), enlazada en cada punto.

Cada comando indica dónde se ejecuta:

- **En el portátil:** en una terminal preparada con `pixi run tb4` (o
  `pixi run tb4-rgbd`, `pixi run tb4-rgbd-c`).
- **En el robot:** dentro del Raspberry Pi. Primero entra en él desde una
  terminal del portátil, con la IP que sale en el display:

  ```bash
  ssh ubuntu@<IP del robot>
  ```

  Al entrar ya tienes ROS cargado. Los comandos con `sudo` piden la
  contraseña de `ubuntu`. Para volver al portátil, `exit`.

## Reiniciar el servicio del robot

Muchos problemas se arreglan reiniciando el servicio del robot. **En el
robot** (después del `ssh`):

```bash
turtlebot4-service-restart
```

Tarda en torno a un minuto. Hazlo con el robot **fuera de la base**: así la
cámara arranca directamente. Si el robot está en la base, la cámara arranca
apagada y, con la profundidad activada, puede bloquearse al volver a
encenderse (ver
[Arrancar y parar la cámara y el láser](README-tb4-real.md#arrancar-y-parar-la-cámara-y-el-láser)).

Si después siguen faltando nodos, limpia la memoria compartida de Fast DDS
(ver [Faltan algunos topics o nodos del robot](#faltan-algunos-topics-o-nodos-del-robot)).

## Conexión con el robot

### No sale ningún topic del robot

En el portátil, `ros2 topic list` no muestra `/scan`, `/odom`,
`/hazard_detection`... Todo esto, **en el portátil**:

1. Comprueba la terminal. Debe salir `0 rmw_fastrtps_cpp`; si no, prepárala
   con `pixi run tb4`:

   ```bash
   echo $ROS_DOMAIN_ID $RMW_IMPLEMENTATION
   ```

2. Para el daemon de `ros2`, que puede seguir con una configuración anterior:

   ```bash
   ros2 daemon stop
   ros2 topic list
   ```

3. Comprueba que el portátil está en la misma wifi que el robot y que llega a
   él:

   ```bash
   ping <IP del robot>
   ```

Ver [Terminales: dominio y middleware](README-tb4-real.md#terminales-dominio-y-middleware).

### Faltan algunos topics o nodos del robot

Se ven unos topics pero faltan otros (por ejemplo `/oakd` o
`/turtlebot4_node`), o sus servicios se quedan en
`waiting for service to become available...`. Pasa después de que los
procesos del robot mueran de golpe (cortes de batería, reinicios del servicio
que tardan): quedan ficheros viejos de la memoria compartida de Fast DDS y
los nodos dejan de descubrirse entre sí.

**En el portátil** (este comando ya entra por SSH en el robot y lo hace todo
allí: para el servicio, limpia esos ficheros y lo vuelve a arrancar):

```bash
ssh -t ubuntu@<IP del robot> 'sudo systemctl stop turtlebot4.service; source /etc/turtlebot4/setup.bash; ros2 daemon stop; fastdds shm clean; sudo systemctl start turtlebot4.service'
```

Después, si el robot está en la base,
[enciende la cámara](#no-hay-scan-ni-oakd).

Ver [Si el robot deja de responder o desaparecen nodos](README-tb4-real.md#si-el-robot-deja-de-responder-o-desaparecen-nodos).

### El robot no responde a `ping` ni a `ssh`

Casi siempre es la batería: con poca carga, la base corta la alimentación del
Raspberry Pi y este se reinicia sin avisar. Ponlo a cargar antes de seguir.

Mira la batería al empezar cada sesión: en el display o, **en el portátil**,
con:

```bash
ros2 topic echo --once /battery_state --field percentage
```

Ver [Si el robot deja de responder o desaparecen nodos](README-tb4-real.md#si-el-robot-deja-de-responder-o-desaparecen-nodos).

### El display muestra `UNKNOWN` en lugar de la IP

El servicio del robot arrancó antes de que hubiera wifi. Para saber la IP,
**en el portátil**:

```bash
ros2 topic echo --once /ip
```

Si da la IP, el display la mostrará al redibujarse. Si no,
[reinicia el servicio](#reiniciar-el-servicio-del-robot) (en el robot).

Ver [Red y acceso al robot](README-tb4-real.md#red-y-acceso-al-robot).

### El Raspberry Pi no se conecta a la wifi

- La wifi se cambia **en el robot** con `sudo turtlebot4-setup`
  (**Wi-Fi Setup**) y después hay que pulsar **Apply settings**. Comprueba,
  también en el robot, que se ha guardado:
  `grep band /etc/netplan/50-wifis.yaml`.
- En 5 GHz, el router debe emitir en un canal del 36 al 48. En los canales DFS
  (52 a 144), el Raspberry Pi se desconecta o no ve la red.
- Sin wifi, para entrar en el robot conecta el portátil por cable al puerto
  Ethernet del Raspberry Pi. De fábrica tiene la IP `192.168.185.3/24`; pon en
  el portátil otra de esa red, sin puerta de enlace, y entra con
  `ssh ubuntu@192.168.185.3`.

Ver [Red y acceso al robot](README-tb4-real.md#red-y-acceso-al-robot).

## Cámara y láser

Para los ejemplos con la cámara completa o la profundidad, abre **todas** las
terminales del portátil con `pixi run tb4-rgbd-c`: las imágenes viajan
comprimidas por la wifi y se descomprimen en el portátil. Lanza los ejemplos
con `robot:=$ROBOT` (esa tarea deja `ROBOT=tb4_rgbd_c`).

### Con `tb4-rgbd-c`, las imágenes van muy despacio

Casi siempre es que algo en el portátil está suscrito a la imagen **sin
comprimir** (`/oakd/rgb/image_raw` o `/oakd/stereo/image_raw`). El robot
solo manda por la wifi los topics a los que alguien está suscrito, y en
cuanto alguien se suscribe a esos, vuelven a viajar sin comprimir y saturan
la wifi. Pasa a todos los que usan esa wifi, no solo a quien se ha
suscrito.

1. Mira quién está suscrito. **En el portátil**:

   ```bash
   ros2 topic info -v /oakd/rgb/image_raw
   ros2 topic info -v /oakd/stereo/image_raw
   ```

   Lo correcto es `Subscription count: 0` en los dos. Si no, `Node name`
   dice qué nodo es.

2. Quita esa suscripción. Lo habitual es:
   - **RViz** con un display *Image* o *Camera* en `/oakd/rgb/image_raw` o
     `/oakd/stereo/image_raw`. Cámbialo a `/oakd/rgb/image_local` o
     `/oakd/stereo/image_local`. Sin YOLO en marcha, esos topics los publican
     los descompresores, que hay que lanzar en el portátil:
     `ros2 launch camera decompress.launch.py robot:=$ROBOT`.
   - **Un ejemplo lanzado desde una terminal sin `tb4-rgbd-c`** (por ejemplo,
     una abierta con `pixi run tb4-rgbd`), o con `robot:=tb4_rgbd` escrito a
     mano. Comprueba en esa terminal que `echo $ROBOT` da `tb4_rgbd_c` y
     vuelve a lanzar el ejemplo con `robot:=$ROBOT`.
   - **`rqt_image_view`, `ros2 topic hz`, `ros2 topic bw` o `ros2 topic echo`**
     sobre esos topics. Ciérralos y usa los `_local` o los comprimidos
     (`/oakd/rgb/image_raw/compressed`).
   - **Un nodo propio** suscrito a `image_raw`. Cambia el topic a
     `/oakd/rgb/image_local` (o `/oakd/stereo/image_local`).

Ver [Imágenes comprimidas](README-tb4-real.md#imágenes-comprimidas).

### No hay `/scan` ni `/oakd`

Con el robot en la base, el `power_saver` apaga la cámara y el láser sin dar
ningún error. Sácalo de la base o enciéndelos a mano. **En el portátil**:

```bash
pixi run undock                                             # saca el robot de la base
# o, sin moverlo:
ros2 service call /oakd/start_camera std_srvs/srv/Trigger   # cámara
ros2 service call /start_motor std_srvs/srv/Empty           # láser
```

Ver [Arrancar y parar la cámara y el láser](README-tb4-real.md#arrancar-y-parar-la-cámara-y-el-láser).

### Solo sale `/oakd/rgb/preview/image_raw`

Faltan la imagen completa (`/oakd/rgb/image_raw`) y la profundidad
(`/oakd/stereo/image_raw`), que necesitan los ejemplos 3D.

- **Si la cámara nunca se ha configurado:** de fábrica solo publica la imagen
  pequeña. Hay que cambiar `oakd_pro.yaml` **en el robot** (ver
  [Activarlas](README-tb4-real.md#activarlas)).
- **Si ya estaba configurada y el robot acaba de salir de la base:** la cámara
  se ha bloqueado al volver a encenderse. **En el robot**, `top` muestra
  `component_container` al 100 % de CPU, y **en el portátil**
  `ros2 service call /oakd/start_camera std_srvs/srv/Trigger` no responde.
  [Reinicia el servicio](#reiniciar-el-servicio-del-robot) (en el robot) con
  el robot fuera de la base. Para que no vuelva a pasar, desactiva el
  `power_saver` (ver
  [Arrancar y parar la cámara y el láser](README-tb4-real.md#arrancar-y-parar-la-cámara-y-el-láser)).

### No salen los topics comprimidos

Con `tb4-rgbd-c`, este comando **en el portátil** no muestra nada:

```bash
ros2 topic list | grep -E 'compressed$|compressedDepth$'
```

En el robot faltan los plugins de compresión. **En el robot** (después del
`ssh`):

```bash
sudo apt install ros-jazzy-image-transport-plugins
turtlebot4-service-restart
```

Ver [Imágenes comprimidas](README-tb4-real.md#imágenes-comprimidas).

### Llegan pocas imágenes al portátil

- Sube el búfer de recepción del portátil. **En el portátil**, una sola vez
  (queda guardado):

  ```bash
  echo 'net.core.rmem_max=4194304' | sudo tee /etc/sysctl.d/60-ros2-buffers.conf
  sudo sysctl --system
  ```

  Ver [Búfer de recepción del portátil](README-tb4-real.md#búfer-de-recepción-del-portátil).

- Sin comprimir, no pases de 640x360 a 3 fps (en `oakd_pro.yaml`, en el
  robot). Para más fps, usa `tb4-rgbd-c` (ver
  [Subir los fps](README-tb4-real.md#subir-los-fps)).
- Cierra en el portátil lo que no uses: cada programa suscrito a la cámara
  (RViz, `rqt`, `ros2 topic hz`...) recibe su propia copia.
- Con `tb4-rgbd-c`, comprueba que nada se suscribe a la imagen sin comprimir
  (ver [Con `tb4-rgbd-c`, las imágenes van muy despacio](#con-tb4-rgbd-c-las-imágenes-van-muy-despacio)).

### YOLO 3D no publica `/yolo/detections_3d`

La profundidad y el color llegan con más de 0,5 s de diferencia. Sin
comprimir, pon la cámara a 3 fps: **en el robot**, `i_fps: 3.0` en `rgb`,
`left` y `right` de `oakd_pro.yaml`, y reinicia el servicio. O usa
`tb4-rgbd-c` en el portátil. Ver
[Por qué 640x360 y pocas imágenes por segundo](README-tb4-real.md#por-qué-640x360-y-pocas-imágenes-por-segundo).

## Movimiento

### El robot no se mueve

- **`Twist` en lugar de `TwistStamped`:** en Jazzy, `/cmd_vel` espera
  `geometry_msgs/TwistStamped`. Para mandar `Twist`, usa
  `/cmd_vel_unstamped`.
- **Bump and go lanzado con `robot:=tb4`:** el TurtleBot 4 tiene sus propios
  launchers, que terminan en `_tb4`.
- **Empuja contra la base:** sácalo antes, **en el portátil**, con
  `pixi run undock`.
- **Batería baja:** la base puede negarse a moverse.

Ver [Moverlo](README-tb4-real.md#moverlo).

### `pixi run undock` se queda en `Waiting for an action server...`

La terminal del portátil no está preparada y busca al robot en otro dominio.
Corta con `Ctrl+C`, prepárala con `pixi run tb4` y repite. Ver
[Base de carga del TurtleBot 4](README-pixi-tasks.md#base-de-carga-del-turtlebot-4).

### El bump and go no detecta los choques

Comprueba **en el portátil** si alguien publica el bumper:

```bash
ros2 topic info /hazard_detection     # Publisher count: 0 → no se republica
```

Con 0 publicadores, **en el robot** (después del `ssh`), descomenta
`hazard_detection` en el fichero del republisher y reinicia el servicio:

```bash
sudo nano /opt/ros/jazzy/share/turtlebot4_bringup/config/republisher.yaml
turtlebot4-service-restart
```

Ver [Bumper](README-tb4-real.md#bumper).

### El bump and go va a saltos

Los reflejos y el límite de marcha atrás de la base Create 3 toman el control
al chocar. Desactívalos **en el portátil** (si se queda en
`waiting for service...`, ejecútalo **en el robot**, después del `ssh`):

```bash
ros2 service call /_do_not_use/motion_control/set_parameters rcl_interfaces/srv/SetParameters \
  "{parameters: [{name: safety_override, value: {type: 4, string_value: backup_only}},
                 {name: reflexes_enabled, value: {type: 1, bool_value: false}}]}"
```

El cambio dura hasta que se reinicie la base: compruébalo en cada sesión, o
guárdalo de forma permanente desde la web de la base
(`http://<IP del robot>:8080`, en el navegador del portátil). Ver
[Mecanismos de seguridad de la Create 3](README-tb4-real.md#mecanismos-de-seguridad-de-la-create-3).

### Después de reiniciar la base no llegan `/odom` ni `/tf`

Al reiniciar la aplicación de la Create 3, el Raspberry Pi deja de republicar
sus datos. [Reinicia el servicio](#reiniciar-el-servicio-del-robot) (en el
robot) y comprueba **en el portátil** que llegan unos 20 Hz:

```bash
ros2 topic hz /odom
```

## Navegación y otros

### Fallan TF, RViz o la navegación

- **El reloj del robot no coincide con el del portátil.** Pasa si la red del
  robot no tiene salida a internet. Compara la salida de `date` en el
  portátil y en el robot. Si no coinciden, ponle al robot la hora del
  portátil. **En el portátil** (este comando ya entra en el robot; repítelo
  cada vez que se encienda el robot):

  ```bash
  ssh -t ubuntu@<IP del robot> "sudo date -s '$(date -u +%Y-%m-%dT%H:%M:%SZ)'"
  ```

  Ver [Reloj del robot](README-tb4-real.md#reloj-del-robot).

- **El robot está en la base:** el láser está apagado. Sácalo, **en el
  portátil**, con `pixi run undock`.
- **Se ha lanzado con `use_sim_time:=true`:** en el robot real no se pone. Ver
  [TurtleBot 4 real: mapa y navegación](README-examples.md#turtlebot-4-real-mapa-y-navegación).

### Los cambios hechos en el robot han desaparecido

Una actualización del robot (`sudo apt upgrade` en el robot) puede devolver a
su versión de fábrica `republisher.yaml` (bumper), `oakd_pro.yaml`
(profundidad) y `turtlebot4.yaml` (`power_saver`). Hay que repetir los
cambios. Ver
[Ficheros del robot que cambian con las actualizaciones](README-tb4-real.md#ficheros-del-robot-que-cambian-con-las-actualizaciones).

### El Raspberry Pi va justo de CPU

Desactiva los diagnósticos, que ningún ejemplo usa y gastan en torno al 28 %
de un núcleo. **En el robot** (después del `ssh`):

```bash
sed -i 's/TURTLEBOT4_DIAGNOSTICS="1"/TURTLEBOT4_DIAGNOSTICS="0"/' /etc/turtlebot4/setup.bash
turtlebot4-service-restart
```

Ver [Liberar CPU del Raspberry Pi: los diagnósticos](README-tb4-real.md#liberar-cpu-del-raspberry-pi-los-diagnósticos).
