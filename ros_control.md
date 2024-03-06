# Tutorial ros_control

## Cómo ver los controladores - controller manager


Ver controladores

todos los controladores disponibles:

https://github.com/ros-controls/ros_controllers



parar e iniciar controladores
http://wiki.ros.org/ros_control/Tutorials/Loading%20and%20starting%20controllers%20through%20service%20calls


Para revisar [info](http://wiki.ros.org/rosservice) de los servicios en general y para el nodo controller_manager ver [aqui](http://wiki.ros.org/controller_manager)

$ rosservice args /service_name
$ rosservice call /service_name service-args

Cargar otros controladores

```
$ rosservice list
...
/onedof/controller_manager/list_controller_types
/onedof/controller_manager/list_controllers
/onedof/controller_manager/load_controller
/onedof/controller_manager/reload_controller_libraries
/onedof/controller_manager/switch_controller
/onedof/controller_manager/unload_controller
/onedof/controller_spawner/get_loggers
/onedof/controller_spawner/set_logger_level
/onedof/joint1_position_controller/pid/set_parameters
...
```

Listar los controladores

```
rosservice call /onedof/controller_manager/list_controllers
controller: 
  - 
    name: "joint1_position_controller"
    state: "stopped"
    type: "effort_controllers/JointPositionController"
    claimed_resources: 
      - 
        hardware_interface: "hardware_interface::EffortJointInterface"
        resources: 
          - joint1
  - 
    name: "joint_state_controller"
    state: "running"
    type: "joint_state_controller/JointStateController"
    claimed_resources: 
      - 
        hardware_interface: "hardware_interface::JointStateInterface"
        resources: []

```


Parar el controlador

```
rosservice call /onedof/controller_manager/switch_controller "start_controllers: []
stop_controllers: ['joint1_position_controller']
strictness: 2
start_asap: false
timeout: 0.0" 
ok: True
```

Inicializar el controlador

```
rosservice call /onedof/controller_manager/switch_controller "start_controllers: ['joint1_position_controller']
stop_controllers: []
strictness: 2
start_asap: false
timeout: 0.0" 
ok: True
```




Ver el estado de los controladores con `controller_manager`

```
rosrun controller_manager controller_manager list
```


Ver la info de los controladores en una GUI

```
rosrun rqt_controller_manager rqt_controller_manager
```