# rsocial

Workspace docente de ROS 2 Jazzy con ejemplos de nodos, comunicaciones, TF,
sensores, máquinas de estados, árboles de comportamiento, navegación e
interacción humano-robot. Los ejemplos y cómo lanzarlos están en
[README-examples.md](README-examples.md), con el TurtleBot 4; lo que cambia con
el Kobuki, en [README-examples-kobuki.md](README-examples-kobuki.md).

## Instalación

Hay tres formas de instalar el workspace. Elige una y no las mezcles en el
mismo directorio:

| Opción | Cuándo usarla | Guía |
| --- | --- | --- |
| Nativa | Ubuntu 24.04 con ROS 2 Jazzy instalado en el sistema. Necesaria para usar el Kobuki real con cámara Astra o Xtion. Incluye también el simulador y la navegación del TurtleBot 4. | Este README |
| Pixi | Cualquier distribución Linux de 64 bits (x86_64), sin instalar ROS 2 en el sistema: todo queda aislado en el directorio del workspace. Incluye el simulador y la navegación del TurtleBot 4. | [README-pixi-install.md](README-pixi-install.md) |
| Docker | Entorno ya preparado en un contenedor, con escritorio en el navegador. | [README-docker-install.md](README-docker-install.md) |

Con Pixi, todas las tareas (`pixi run ...`) están resumidas en
[README-pixi-tasks.md](README-pixi-tasks.md), como referencia rápida.

Lo que cambia con el TurtleBot 4 físico respecto al simulador (red, acceso al
robot, base de carga, seguridad de la base, cámara, reloj) está resumido en
[README-tb4-real.md](README-tb4-real.md). Los problemas más habituales con el
robot real y su solución, en
[README-tb4-problemas.md](README-tb4-problemas.md).

Los comandos usan `~/rsocial` como directorio del workspace; puedes usar otra
sustituyendo esa ruta.

## Instalación nativa

### Requisitos

- Ubuntu 24.04 con [ROS 2 Jazzy](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html)
  (variante `desktop`).
- Unos 20 GB libres: los modelos de voz y visión usan PyTorch.
- Opcional, para ejecutar YOLO y Whisper en la GPU: tarjeta NVIDIA con driver
  580 o posterior (`nvidia-smi` lo muestra). Sin ella funcionan en la CPU,
  más despacio.

### 1. Herramientas

```bash
sudo apt update
sudo apt install -y git curl python3-rosdep python3-vcstool python3-colcon-common-extensions
[ -e /etc/ros/rosdep/sources.list.d/20-default.list ] || sudo rosdep init  # solo la primera vez
rosdep update
curl -LsSf https://astral.sh/uv/install.sh | sh
source "$HOME/.local/bin/env"
```

[`uv`](https://docs.astral.sh/uv/) gestiona los entornos virtuales de Python.
`yolo_ros` también lo usa al compilar para crear su propio entorno.

### 2. Descargar el código

El repositorio es la raíz del workspace. Los paquetes de terceros se
descargan con `vcs` a partir de los manifiestos `.repos` de `src/`:

```bash
git clone https://github.com/rodperex/rsocial.git ~/rsocial
cd ~/rsocial/src
vcs import < thirdparty-native.repos
vcs import < kobuki-native.repos  # solo si vas a usar el Kobuki
```

Con `thirdparty-native.repos` basta para el TurtleBot 4. Si algún
`vcs import` falla por la red, vuelve a ejecutarlo.

| Manifiesto | Contenido | Instalación |
| --- | --- | --- |
| `thirdparty-native.repos` | Paquetes que usan los ejemplos: `simple_hri`, `yolo_ros`, cámaras, NAO..., y la casa para el simulador del TurtleBot 4 | Nativa |
| `kobuki-native.repos` | Kobuki (robot y simulador) y sus drivers de láser y cámara. Opcional | Nativa |
| `thirdparty-pixi.repos` | Lo mismo que `thirdparty-native.repos`, adaptado a Pixi (añade `depthai-ros` y `nao_lola`) | Pixi |
| `kobuki-pixi.repos` | Kobuki (simulador y robot real con láser RPLIDAR), adaptado a Pixi. Opcional | Pixi |

Todos descargan en `src/kobuki` y `src/thirdparty`, que Git ignora. No mezcles
los manifiestos de las dos instalaciones en el mismo workspace.

### 3. Dependencias del sistema

```bash
cd ~/rsocial
source /opt/ros/jazzy/setup.bash
rosdep install --from-paths src --ignore-src -r -y \
  --skip-keys="gazebo gazebo_ros gazebo_plugins python3-torchvision-pip python3-ultralytics-pip"
sudo apt install -y libusb-1.0-0-dev libftdi1-dev libuvc-dev \
  libportaudio2 alsa-utils
sudo apt install -y ros-jazzy-turtlebot4-simulator ros-jazzy-turtlebot4-navigation \
  ros-jazzy-turtlebot4-viz ros-jazzy-gz-ros2-control ros-jazzy-irobot-create-msgs \
  ros-jazzy-rmw-fastrtps-cpp
```

- `rosdep` instala las dependencias que declaran los `package.xml` de los
  paquetes.
- `sudo apt install` instala lo que ningún paquete declara: las librerías USB
  del Kobuki, PortAudio (para grabar audio) y `alsa-utils` (`aplay`, para
  reproducirlo).
- El segundo `sudo apt install` instala lo necesario para el TurtleBot 4: su
  simulador (Gazebo), su navegación (Nav2), su configuración de RViz, el
  plugin de Gazebo que mueve la base Create 3 (`gz_ros2_control`), los
  mensajes de la Create 3 (los usan los bump and go) y Fast DDS, el
  middleware que usa el robot.
- `--skip-keys` indica a `rosdep` qué dependencias no debe intentar instalar:

  | Clave | Quién la declara | Por qué se omite |
  | --- | --- | --- |
  | `gazebo`, `gazebo_ros` y `gazebo_plugins` | `aws-robomaker-small-house-world` | Son de Gazebo clásico, que no existe en Jazzy; el mundo usa el Gazebo actual (`ros_gz_sim`), que sí se instala |
  | `python3-torchvision-pip` y `python3-ultralytics-pip` | `yolo_ros` | Son dependencias Python que `yolo_ros` instala en su propio entorno al compilar |

### 4. Entorno virtual de Python

Las dependencias Python de la interacción humano-robot (PyTorch, Whisper,
Transformers...) se instalan en un entorno virtual para no interferir con las
del sistema:

```bash
cd ~/rsocial
uv venv --python /usr/bin/python3 --system-site-packages --seed .venv
source .venv/bin/activate
python3 -m pip install colcon-common-extensions \
  -r src/thirdparty/simple_hri/simple_hri/requirements.txt
```

- `--python /usr/bin/python3` usa el Python del sistema, el mismo con el que
  está compilado ROS 2.
- `--system-site-packages` permite ver los paquetes Python que instala `apt`
  (por ejemplo, los que acaba de instalar `rosdep`).
- `colcon` se instala dentro del entorno para que los nodos compilados usen
  su Python y encuentren sus dependencias.

### 5. Compilar

```bash
cd ~/rsocial
source /opt/ros/jazzy/setup.bash
source .venv/bin/activate
python3 -m colcon build --symlink-install
```

La primera compilación tarda un rato: `yolo_ros` crea su propio entorno
(`src/thirdparty/yolo_ros/yolo_ros/.venv`) y descarga sus dependencias. Si el
equipo se queda sin memoria, compila con `--parallel-workers 1`.

### 6. Usar el workspace

En cada terminal nueva, carga ROS 2, el entorno virtual y el workspace, en este
orden:

```bash
source /opt/ros/jazzy/setup.bash
source ~/rsocial/.venv/bin/activate
source ~/rsocial/install/setup.bash
```

Para no repetirlo, puedes añadir esas tres líneas al final de `~/.bashrc`.
Comprueba que todo funciona con el simulador del TurtleBot 4 o, si
importaste `kobuki-native.repos`, con el del Kobuki (cierra cada uno con
Ctrl+C):

```bash
RMW_IMPLEMENTATION=rmw_fastrtps_cpp ros2 launch turtlebot4_gz_bringup turtlebot4_gz.launch.py
ros2 launch kobuki simulation.launch.py
```

### Kobuki real

Para conectar el Kobuki, su láser o su cámara por USB hacen falta reglas udev
que den permisos a los dispositivos (una sola vez por equipo):

```bash
cd ~/rsocial/src/thirdparty
sudo cp kobuki_ros/60-kobuki.rules rplidar_ros/scripts/rplidar.rules \
  ros_astra_camera/astra_camera/scripts/56-orbbec-usb.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules && sudo udevadm trigger
```

Después, en lugar del simulador: `ros2 launch kobuki kobuki.launch.py` (ver
las opciones de láser y cámara en `src/kobuki/README.md`). Los ejemplos se
lanzan entonces con `robot:=kobuki` en lugar de `robot:=kobuki_sim` (ver
[README-examples-kobuki.md](README-examples-kobuki.md#elegir-el-robot-en-los-ejemplos)).

### TurtleBot 4

El uso del TurtleBot 4 (simulador, navegación y robot real) es igual que con
Pixi y está explicado en
[README-pixi-install.md](README-pixi-install.md#turtlebot-4-simulador-y-navegación).
Solo cambian dos cosas:

- Para preparar cada terminal, en lugar de `pixi shell` y
  `source install/setup.bash`, carga el workspace como en el paso 6. Después
  ejecuta `tb4sim` o `tb4` igual que con Pixi. Las tareas `pixi run tb4-rgbd`
  y `tb4-rgbd-c` tampoco existen: usa `tb4` y después
  `export ROBOT=tb4_rgbd` o `export ROBOT=tb4_rgbd_c`.
- Las tareas `pixi run sim`, `sim-nvidia`, `sim-generic` y `sim-house*` no
  existen. Usa los comandos `ros2 launch` equivalentes que aparecen en esa
  guía. Por ejemplo:

  ```bash
  ros2 launch turtlebot4_gz_bringup turtlebot4_gz.launch.py rviz:=true   # pixi run sim rviz:=true
  ros2 launch tb4_worlds small_house.launch.py rviz:=true                # pixi run sim-house rviz:=true
  ```

  En lugar de `pixi run undock` y `pixi run dock`, lanza el mismo script
  desde `~/rsocial`: `bash pixi/tb4-dock.sh undock` y
  `bash pixi/tb4-dock.sh dock` (ver
  [Base de carga del TurtleBot 4](README-pixi-tasks.md#base-de-carga-del-turtlebot-4)).

## Varios equipos en la misma red

ROS 2 descubre automáticamente los nodos de otros equipos de la red. En un laboratorio eso hace que los robots y simuladores de distintas personas se mezclen. Para
evitarlo, cada persona puede limitar ROS 2 a su propio equipo, o usar un
dominio distinto (un número entre 1 y 101). Añade una de estas líneas a
`~/.bashrc`:

```bash
export ROS_AUTOMATIC_DISCOVERY_RANGE=LOCALHOST  # solo este equipo
export ROS_DOMAIN_ID=42                         # o un número distinto por persona
```

Para comunicarse con el robot real desde otro equipo, ambos deben tener el
mismo `ROS_DOMAIN_ID` y no usar `LOCALHOST`.

## Interacción humano-robot

Los ejemplos de interacción usan
[`simple_hri`](https://github.com/rodperex/simple_hri), que ofrece
reconocimiento de voz, síntesis de voz y extracción de información con modelos
de lenguaje. Puede usar modelos locales o servicios en la nube (ver
[README-examples.md](README-examples.md#11-interacción-humano-robot)). Los
modelos locales se descargan la primera vez que se lanzan, así que esa vez
necesitan Internet.

Hacen falta micrófono y altavoces accesibles desde el sistema. Si no funciona,
comprueba los dispositivos de audio y las dependencias desde una terminal con
el workspace cargado:

```bash
python3 -c "import sounddevice as sd; print(sd.query_devices())"
python3 -c "import torch, whisper, transformers; print('OK, GPU:', torch.cuda.is_available())"
```

## Actualizar el workspace

```bash
cd ~/rsocial
git pull
vcs pull src/thirdparty src/kobuki
source /opt/ros/jazzy/setup.bash
source .venv/bin/activate
python3 -m colcon build --symlink-install
```

Si tras actualizar la compilación falla por restos antiguos, borra
`build install log` y vuelve a compilar.

## Licencia

Copyright 2026 Rodrigo Pérez-Rodríguez. Distribuido bajo la
[Apache License 2.0](LICENSE) (ver también [NOTICE](NOTICE)).
