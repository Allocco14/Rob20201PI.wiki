
La teleoperación se va a llevar a cabo por medio de una [red de ROS](http://wiki.ros.org/ROS/NetworkSetup). Para ello se debe contar con dos computadores que dispongan del software [ROS](http://wiki.ros.org/ROS/Installation). Adicionalmente, un computador debe tener Matlab con el toolbox de Peter Corke, ROS Toolbox, Simulink 3D Animation y Optimization Toolbox; el otro computador debe contar con Gazebo. 

En ROS se deben tener instalados los paquetes del Joint_state_controller, effort_controller y posistion_controles, esto puede realizarse con los siguientes comandos:       

`$ sudo apt-get install ros-<ROS VERSION>-joint-state-controller`   
`$ sudo apt-get install ros-<ROS VERSION>-effort-controllers`     
`$ sudo apt-get install ros-<ROS VERSION>-position-controllers`    

# Conexión ROS-ROS

La red se creará entre ROS, definiendo uno como maestro y uno como esclavo, de esta manera el esclavo se puede suscribir a los tópicos y nodos del maestro. En el maestro se presentará el robot en Gazebo, en el esclavo se manejará ros. Para este tutorial, tomaremos la dirección IP del maestro como 192.168.1.2 y la del esclavo como 192.168.1.3. 

![Esquema de conexión ROS-ROS](https://github.com/clbarriosb/Rob20201PI/blob/master/ros-ros.png)


1. En las dos terminales de los computadores se debe escribir la siguiente línea de código. Esto para configurar en ambos la dirección IP del maestro.

`export ROS_MASTER_URI=http://192.168.1.1:11311`

2. En cada equipo se debe escribir el código, donde x corresponde al digito de la dirección IP de cada computador.

`export ROS_IP=192.168.1.x`

3. En la misma ventana del maestro ejecutar el comando

`roscore`   

4. En el maestro, en otra terminal para abrir Gazebo escribimos:

`rosrun gazebo_ros gazebo`

*La carpeta [Phantom_Gazebo](https://github.com/Allocco14/Rob20201PI/tree/ROS) debe haberse guardado previamente en la carpeta src de [catkin_ws](http://wiki.ros.org/catkin/Tutorials/create_a_workspace). No olvide que al pegar la carpeta debe crear el espacio de trabajo con el comando
`cd catkin_ws`
`catkin_make`

5. Una vez asegurada la instrucción anterior, abrir una ventana nueva en la terminar para empezar la simulación. En la nueva terminal escribimos:

`roslaunch Phantom_Gazebo spawn.launch`

*En caso de que este comando nos diga que no se puede encontrar el archivo, antes del comando ejecutamos este código asumiendo que la carpeta catkin_ws está en home

`source /home/<user>/catkin_ws/devel/setup.bash` 

6. Para utilizar la interfaz gráfica, se ben seguir los siguientes pasos:

* Instale la fuente tipográfica incluida (Prototype.ttf) con MATLAB cerrado.
* Asegúrese de contar con el Toolbox de Peter Corke instalado y activado en MATLAB.
* Traslade al path de MATLAB los archivos de imágenes incluidos.
* Traslade al path de MATLAB el archivo principal picknplace_def.m.
* Abra MATLAB y corra el archivo principal.

Estas instrucciones también se pueden encontrar en el readme del archivo picknplace_def.zip que se encuentra en el [master](https://github.com/Allocco14/Rob20201PI) del proyecto.

Una vez abierta la interfaz gráfica y realizado los pasos anteriores que creaban la conexión ROS-ROS, los comando que se envíen desde Matlab se verán reflejados en el equipo1 con Gazebo.

# Conexión Matlab-ROS

Para esta conexión, no es necesario que el computador en el que se ejecuta Matlab cuente con ROS, solo es necesario especificar en la interfaz gráfica en la zona de **Conexión** la dirección IP del computador en el que corre la simulación del robot. 


![Esquema de Conexión Matlab-ROS](https://github.com/clbarriosb/Rob20201PI/blob/master/ros-ip.png)

1. En la terminal del computador donde se realizará la simulación del robot escribir la siguiente línea de código. Esto para configurar la dirección IP del computador.

`export ROS_MASTER_URI=http://192.168.1.2:11311`
`export ROS_IP=192.168.1.2`
`roscore`   

2. En otra terminal para abrir Gazebo escribimos:

`rosrun gazebo_ros gazebo`

*La carpeta [Phantom_Gazebo](https://github.com/Allocco14/Rob20201PI/tree/ROS) debe haberse guardado previamente en la carpeta src de [catkin_ws](http://wiki.ros.org/catkin/Tutorials/create_a_workspace). No olvide que al pegar la carpeta debe crear el espacio de trabajo con el comando
`cd catkin_ws`
`catkin_make`

3. Una vez asegurada la instrucción anterior, abrir una ventana nueva en la terminar para empezar la simulación. En la nueva terminal escribimos:

`roslaunch Phantom_Gazebo spawn.launch`

*En caso de que este comando nos diga que no se puede encontrar el archivo, antes del comando ejecutamos este código asumiendo que la carpeta catkin_ws está en home

`source /home/<user>/catkin_ws/devel/setup.bash` 

4. Para utilizar la interfaz gráfica, se ben seguir los siguientes pasos:

* Instale la fuente tipográfica incluida (Prototype.ttf) con MATLAB cerrado.
* Asegúrese de contar con el Toolbox de Peter Corke instalado y activado en MATLAB.
* Traslade al path de MATLAB los archivos de imágenes incluidos.
* Traslade al path de MATLAB el archivo principal picknplace_def.m.
* Abra MATLAB y corra el archivo principal.

Estas instrucciones también se pueden encontrar en el readme del archivo picknplace_def.zip que se encuentra en el [master](https://github.com/Allocco14/Rob20201PI) del proyecto.

5. En la interfaz gráfica en la zona de **Conexión** en la zona de dirección IP Local se debe colocar la dirección IP del computador donde se utiliza Matlab (192.168.1.3) , en la zona Dirección IP Remota, se debe colocar la del computador con Gazebo (192.168.1.2). De esta manera ya se tiene creada la conexión entre Matlab y ROS, estos se pueden identificar bidireccionalmente por lo que se pueden enviar y recibir comandos por ambas partes.

Esta conexión se puede utilizar también si se tiene linux en una máquina virtual.

# Apliación de la Interfaz Gráfica

Adicionalmente, se creó una aplicación de la Interfaz Gráfica, de manera que no sea necesario tener Matlab instalado en el computador. Por el momento, la aplicación solo se puede instalar en sistemas operativos MacOS.

Para poder acceder a la aplicación, se debe pedir un permiso al propietario.
[Instalador de la aplicación](https://drive.google.com/file/d/1-Iy8_m4aqJ4wbvp7QAnj8L2RW0ZxaQfS/view)
