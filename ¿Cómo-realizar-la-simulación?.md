
La teleoperación se va a llevar a cabo por medio de una [red de ROS](http://wiki.ros.org/ROS/NetworkSetup). Para ello se debe contar con dos computadores que dispongan del software [ROS](http://wiki.ros.org/ROS/Installation). Adicionalmente, un computador debe tener Matlab con el toolbox de Peter Corke, ROS Toolbox, Simulink 3D Animation y Optimization Toolbox; el otro computador debe contar con Gazebo. 

En ROS se deben tener instalados los paquetes del Joint_state_controller, effort_controller y posistion_controles, esto puede realizarse con los siguientes comandos:       

`$ sudo apt-get install ros-<ROS VERSION>-joint-state-controller`   
`$ sudo apt-get install ros-<ROS VERSION>-effort-controllers`     
`$ sudo apt-get install ros-<ROS VERSION>-position-controllers`    

# Conexión ROS-ROS

La red se creará entre ROS, definiendo uno como maestro y uno como esclavo, de esta manera el esclavo se puede suscribir a los tópicos y nodos del maestro. En el maestro se presentará el robot en Gazebo, en el esclavo se manejará ros. Para este tutorial, tomaremos la dirección IP del maestro como 192.168.1.1 y la del esclavo como 192.168.1.2. 



1. En las dos terminales de los computadores se debe escribir la siguiente línea de código. Esto para configurar en ambos la dirección IP del maestro.

`export ROS_MASTER_URI=http://192.168.1.1:11311`

2. En la misma ventana del maestro ejecutar el comando

`roscore`   

3. En el maestro, en otra terminal para abrir Gazebo escribimos:

`rosrun gazebo_ros gazebo`

*La carpeta [Phantom_Gazebo](https://github.com/Allocco14/Rob20201PI/tree/ROS) debe haberse guardado previamente en la carpeta src de [catkin_ws](http://wiki.ros.org/catkin/Tutorials/create_a_workspace). No olvide que al pegar la carpeta debe crear el espacio de trabajo con el comando
`cd catkin_ws`
`catkin_make`

4. Una vez asegurada la instrucción anterior, abrir una ventana nueva en la terminar para empezar la simulación. En la nueva terminal escribimos:

`roslaunch Phantom_Gazebo spawn.launch`

*En caso de que este comando nos diga que no se puede encontrar el archivo, antes del comando ejecutamos este código asumiendo que la carpeta catkin_ws está en home

`source /home/<user>/catkin_ws/devel/setup.bash` 

5. En el esclavo solo se debe ejecutar el .exe de la interfaz gŕafica y ya podremos controlar nuestro robot.

# Conexión Matlab-ROS

Para esta conexión, no es necesario que el computador en el que se ejcuta Matlab cuente con ROS, solo es necesario especificar en la interfaz gráfica la dirección IP del computador en el que corre la simulación del robot (como se explicó en la sección de la conexión ROS-ROS con los pasos 2,3 y 4).

# Trabajo en el mismo computador

La sumulación también se puede hacer en un solo computador, este debe contar con los paquetes especificados de ROS y Matlab.

