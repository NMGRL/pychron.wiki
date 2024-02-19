# Pyscript API
## Commands

Below are all the available functions that may be used within a PyScript. Python builtins are also available 
and additional modules may be imported similar to any normal python script.
    

### <kbd>classmethod</kbd> `abort`

```python
abort()
```

Abort the current script. :return: 


### <kbd>method</kbd> `acquire`

```python
acquire(name=None, clear=False)
```






### <kbd>method</kbd> `acquire_grain_polygon_blob`

```python
acquire_grain_polygon_blob()
```






### <kbd>method</kbd> `autofocus`

```python
autofocus(set_zoom=True)
```






### <kbd>method</kbd> `begin_heating_interval`

```python
begin_heating_interval(
    duration,
    min_rise_rate=None,
    check_time=60,
    check_delay=60,
    check_period=1,
    temperature=None,
    timeout=300,
    tol=10,
    name=None,
    calc_time=False
)
```






### <kbd>method</kbd> `begin_interval`

```python
begin_interval(duration, name=None, calc_time=False)
```



**Args:**
 
 - <b>`duration`</b> (`float`, `int`):  Duration of interval in seconds 
 - <b>`name`</b> (`str`, optional):  Optional name of this interval. Useful for logging 



**Returns:**
 None 


### <kbd>classmethod</kbd> `cancel`

```python
cancel(**kw)
```

Cancel the current script 



:return: 


### <kbd>method</kbd> `check_reached_setpoint`

```python
check_reached_setpoint()
```






### <kbd>method</kbd> `close`

```python
close(name=None, description='', cancel_on_failed_actuation=True, ntries=100)
```






### <kbd>classmethod</kbd> `complete_interval`

```python
complete_interval()
```






### <kbd>method</kbd> `delay`

```python
delay(duration=0, message=None, calc_time=False)
```






### <kbd>method</kbd> `disable`

```python
disable()
```






### <kbd>method</kbd> `drop_sample`

```python
drop_sample(position='')
```






### <kbd>method</kbd> `dump_sample`

```python
dump_sample()
```






### <kbd>method</kbd> `enable`

```python
enable()
```






### <kbd>method</kbd> `end_extract`

```python
end_extract()
```






### <kbd>method</kbd> `execute_pattern`

```python
execute_pattern(pattern='', block=True, duration=None)
```






### <kbd>method</kbd> `exit`

```python
exit()
```






### <kbd>method</kbd> `extract`

```python
extract(power='', units='', block=None)
```






### <kbd>method</kbd> `extract_pipette`

```python
extract_pipette(identifier='', timeout=300)
```

this is an atomic command. use the apis_controller config file to define the isolation procedures. 


### <kbd>method</kbd> `fire_laser`

```python
fire_laser()
```






### <kbd>method</kbd> `get_cryo_temp`

```python
get_cryo_temp(value=1)
```






### <kbd>method</kbd> `get_device`

```python
get_device(name)
```






### <kbd>method</kbd> `get_manometer_pressure`

```python
get_manometer_pressure(idx=0)
```






### <kbd>method</kbd> `get_pressure`

```python
get_pressure(controller, gauge)
```






### <kbd>method</kbd> `get_resource_value`

```python
get_resource_value(name=None)
```






### <kbd>method</kbd> `get_value`

```python
get_value(name)
```






### <kbd>classmethod</kbd> `grain_polygon`

```python
grain_polygon()
```






### <kbd>method</kbd> `_m_info`

```python
_m_info(message=None)
```






### <kbd>classmethod</kbd> `interval`

```python
interval(dur)
```

:type dur: float, int 


### <kbd>method</kbd> `is_closed`

```python
is_closed(name=None, description='')
```






### <kbd>method</kbd> `is_open`

```python
is_open(name=None, description='')
```






### <kbd>classmethod</kbd> `lighting`

```python
lighting(value=75)
```






### <kbd>method</kbd> `load_and_execute_lascon_script`

```python
load_and_execute_lascon_script(scriptnumber, block=True)
```






### <kbd>method</kbd> `load_pipette`

```python
load_pipette(identifier, timeout=300)
```

this is a non blocking command. it simply sends a command to apis to start one of its runscripts. 

it is the ExtractionPyScripts responsiblity to handle the waiting. use the waitfor command to wait for signals from apis. 


### <kbd>method</kbd> `lock`

```python
lock(name=None, description='')
```






### <kbd>method</kbd> `move_to_position`

```python
move_to_position(position='', autocenter=True, block=True)
```






### <kbd>method</kbd> `_m_open`

```python
_m_open(name=None, description='', cancel_on_failed_actuation=True, ntries=100)
```






### <kbd>method</kbd> `pause`

```python
pause(delay=2)
```






### <kbd>method</kbd> `power_map`

```python
power_map(cx, cy, padding, bd, power)
```






### <kbd>method</kbd> `prepare`

```python
prepare()
```






### <kbd>method</kbd> `ramp`

```python
ramp(start=0, setpoint=0, duration=0, rate=0, period=1)
```






### <kbd>method</kbd> `release`

```python
release(name=None)
```






### <kbd>classmethod</kbd> `safe_while`

```python
safe_while(func, timeout=60, period=1, calc_time=False)
```






### <kbd>method</kbd> `set_cryo`

```python
set_cryo(value, device_name=None, block=False, delay=1)
```

Set the cryotrap to setpoint `value` in degrees K. 



**Args:**
 
 - <b>`value`</b> (`float,int`):  Setpoint in degrees K 
 - <b>`block`</b> (`bool,float,int`, optional):  If `True` command is blocking, i.e. the command will not return  until setpoint reached. If `block` is a number than block until `block>abs(current_temp-setpoint)` 
 - <b>`delay`</b> (`float,int`):  Delay in seconds between each check to determine if blocking is complete. 


### <kbd>method</kbd> `set_intensity_scalar`

```python
set_intensity_scalar(v)
```






### <kbd>method</kbd> `set_light`

```python
set_light(value='')
```






### <kbd>method</kbd> `set_motor`

```python
set_motor(name='', value='')
```






### <kbd>method</kbd> `set_motor_lock`

```python
set_motor_lock(name='', value='')
```






### <kbd>method</kbd> `set_pid_parameters`

```python
set_pid_parameters(v)
```






### <kbd>method</kbd> `set_resource`

```python
set_resource(name=None, value=1)
```






### <kbd>method</kbd> `set_response_recorder_period`

```python
set_response_recorder_period(p)
```






### <kbd>method</kbd> `set_tray`

```python
set_tray(tray='')
```






### <kbd>method</kbd> `set_x`

```python
set_x(value, velocity='')
```






### <kbd>method</kbd> `set_xy`

```python
set_xy(value, velocity='')
```






### <kbd>method</kbd> `set_y`

```python
set_y(value, velocity='')
```






### <kbd>method</kbd> `set_z`

```python
set_z(value, velocity='')
```






### <kbd>method</kbd> `sleep`

```python
sleep(duration=0, message=None, calc_time=False)
```






### <kbd>method</kbd> `snapshot`

```python
snapshot(name='', prefix='', view_snapshot=False, pic_format='.jpg')
```

if name not specified use RID_Position e.g 12345-01A_3 


### <kbd>method</kbd> `start_cryo_recorder`

```python
start_cryo_recorder()
```






### <kbd>method</kbd> `start_grain_polygon`

```python
start_grain_polygon()
```






### <kbd>method</kbd> `start_response_recorder`

```python
start_response_recorder()
```






### <kbd>method</kbd> `start_video_recording`

```python
start_video_recording(name='video')
```






### <kbd>method</kbd> `stop_cryo_recorder`

```python
stop_cryo_recorder()
```






### <kbd>method</kbd> `stop_grain_polygon`

```python
stop_grain_polygon()
```






### <kbd>method</kbd> `stop_response_recorder`

```python
stop_response_recorder()
```






### <kbd>method</kbd> `stop_video_recording`

```python
stop_video_recording(save_db=True)
```






### <kbd>method</kbd> `store_manometer_pressure`

```python
store_manometer_pressure(idx=0)
```






### <kbd>method</kbd> `unlock`

```python
unlock(name=None, description='')
```






### <kbd>classmethod</kbd> `video_recording`

```python
video_recording(name='video')
```






### <kbd>method</kbd> `wait`

```python
wait(name=None, criterion=0)
```






### <kbd>method</kbd> `waitfor`

```python
waitfor(
    func_or_tuple,
    start_message='',
    end_message='',
    check_period=1,
    timeout=0,
    func_kw=None
)
```

tuple format: (device_name, function_name, comparison, ...) addition tuple elements are passed to function_name 

comparison :
``` 

   x<10    10<x<20 

```
callable can of form ``func() or func(ti) or func(ti, i)`` where ``ti`` is the current relative time (relative to start of waitfor) and ``i`` is a counter 

:param func_or_tuple: wait for function to return True :type func_or_tuple: callable, tuple :param start_message: Message to display at start :type start_message: str :param end_message: Message to display at end :type end_message: str :param check_period: Delay between checks in seconds :type check_period: int, float :param timeout: Cancel waiting after ``timeout`` seconds :type timeout: int, float 


### <kbd>method</kbd> `wake`

```python
wake()
```






### <kbd>method</kbd> `warmup`

```python
warmup(block=False)
```





## Context

Below are all the "contextual" values availiable to a PyScript. These contextual values are typically set by the 
Experiment Editor and used when running an Automated Analysis
    
### analysis_type
    Type: str


### beam_diameter
    Type: NoneType


### cleanup
    Type: int


### cryo_temperature
    Type: int


### delay_after
    Type: int


### duration
    Type: int


### extract_device
    Type: str


### extract_units
    Type: str


### extract_value
    Type: int


### light_value
    Type: int


### load_identifier
    Type: str


### next_position
    Type: str


### pattern
    Type: str


### position
    Type: str


### post_cleanup
    Type: int


### pre_cleanup
    Type: int


### ramp_duration
    Type: int


### ramp_rate
    Type: int


### run_identifier
    Type: str


### tray
    Type: str

