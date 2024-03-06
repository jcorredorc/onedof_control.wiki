# Crear nuevo controlador effort para controlar velocidad

1. incluir en xacro

2. parar el controlador de posición

3. cargar el archivo de configuración YAML con el nuevo controlador de vel

se puede adjuntar al launch

```
 <launch>
   <node pkg="controller_manager"
         type="spawner"
         args="--stopped controller_name1 controller_name2" />
 </launch>
```

Se puede cargar por consola

```
rosparam load my_params.yaml
```

4. Inicializar el controlador de velocidad

Al iniciar se cae el link2.

![alt text](image.png)

Esto ocurre por mala configuración del PID

Es necesario primero parar el controlador actual, luego descargar (unload) y finalmente si cargar y ejecutar el controlador nuevo

```
rosservice call /onedof/controller_manager/switch_controller "start_controllers: []
stop_controllers: ['joint1_position_controller']
strictness: 2
start_asap: false
timeout: 0.0"
```

```
rosservice call /onedof/controller_manager/unload_controller "name: 'joint1_position_controller'"
```

4.1 cargar el de velocidad

```
rosservice call /onedof/controller_manager/load_controller "name: 'joint1_velocity_controller'"
```

e inicializarlo

```
rosservice call /onedof/controller_manager/switch_controller "start_controllers: ['joint1_velocity_controller']
stop_controllers: []
strictness: 2
start_asap: false
timeout: 0.0"
```

Probarlo

```
rostopic pub -1 /onedof/joint1_velocity_controller/command std_msgs/Float64 "data: 0.1"
```

5. Visualizar el controlador en herramienta gráfica.

rqt_gui y plotJuggler
