La teleoperación se va a llevar a cabo por medio de una [red de ROS](http://wiki.ros.org/ROS/NetworkSetup). Para ello se debe contar con dos computadores que dispongan del software [ROS](http://wiki.ros.org/ROS/Installation). Adicionalmente, un computador debe tener Matlab con el toolbox de Peter Corke, ROS Toolbox, Simulink 3D Animation y Optimization Toolbox; el otro computador debe contar con Gazebo. 

En ROS se deben tener instalados los paquetes del Joint_state_controller, effort_controller y posistion_controles, esto puede realizarse con los siguientes comandos:       

`$ sudo apt-get install ros-<ROS VERSION>-joint-state-controller`   
`$ sudo apt-get install ros-<ROS VERSION>-effort-controllers`     
`$ sudo apt-get install ros-<ROS VERSION>-position-controllers`    


La red se creará entre ROS, definiendo uno como maestro y uno como esclavo, de esta manera el esclavo se puede suscribir a los tópicos y nodos del maestro. En el maestro se presentará el robot en Gazebo, en el esclavo se manejará ros. Para este tutorial, tomaremos la dirección IP del maestro como 192.168.1.1 y la del esclavo como 192.168.1.2. En las dos terminales de los computadores se debe escribir la siguiente línea de código.

`export ROS_MASTER_URI=http://192.168.1.1:11311`

Esto para configurar en ambos la dirección IP del maestro, en la misma ventana del maestro ejecutar el comando

`roscore`   

