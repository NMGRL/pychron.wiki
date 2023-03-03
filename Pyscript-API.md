# Pyscript API
## Commands
### store_manometer_pressure



### get_manometer_pressure



### get_pressure



### start_cryo_recorder



### stop_cryo_recorder



### set_cryo



### get_cryo_temp



### begin_heating_interval



### set_response_recorder_period



### start_response_recorder



### stop_response_recorder



### check_reached_setpoint



### wake



### pause



### waitfor


        tuple format: (device_name, function_name, comparison, ...)
        addition tuple elements are passed to function_name

        comparison ::

          x<10
          10<x<20

        callable can of form ``func() or func(ti) or func(ti, i)``
        where ``ti`` is the current relative time (relative to start of waitfor) and ``i`` is a counter

        :param func_or_tuple: wait for function to return True
        :type func_or_tuple: callable, tuple
        :param start_message: Message to display at start
        :type start_message: str
        :param end_message: Message to display at end
        :type end_message: str
        :param check_period: Delay between checks in seconds
        :type check_period: int, float
        :param timeout: Cancel waiting after ``timeout`` seconds
        :type timeout: int, float
        


### power_map



### autofocus



### set_light



### snapshot

        if name not specified use RID_Position e.g 12345-01A_3
        


### grain_polygon



### lighting



### video_recording



### start_video_recording



### stop_video_recording



### set_x



### set_y



### set_z



### set_xy



### set_motor_lock



### set_motor



### get_value



### move_to_position



### dump_sample



### drop_sample



### execute_pattern



### set_tray



### load_pipette

        this is a non blocking command. it simply sends a command to apis to
        start one of its runscripts.

        it is the ExtractionPyScripts responsiblity to handle the waiting.
        use the waitfor command to wait for signals from apis.
        


### extract_pipette

        this is an atomic command. use the apis_controller config file to define
        the isolation procedures.
        


### set_pid_parameters



### warmup



### extract



### end_extract



### acquire_grain_polygon_blob



### start_grain_polygon



### stop_grain_polygon



### fire_laser



### ramp



### acquire



### wait



### release



### set_resource



### get_resource_value



### enable



### disable



### prepare



### set_intensity_scalar



### get_device



### lock



### unlock



### open



### close



### is_open



### is_closed



### abort



### cancel



### safe_while



### gosub



### exit



### interval

        :type dur: float, int

        


### complete_interval
 


### begin_interval



### delay



### sleep



### info



## Context
### ex
    Type: EXPObject


### position
    Type: str


### pattern
    Type: str


### extract_value
    Type: int


### extract_units
    Type: str


### tray
    Type: str


### ramp_rate
    Type: int


### ramp_duration
    Type: int


### duration
    Type: int


### delay_after
    Type: int


### cleanup
    Type: int


### pre_cleanup
    Type: int


### post_cleanup
    Type: int


### cryo_temperature
    Type: int


### light_value
    Type: int


### beam_diameter
    Type: NoneType


### load_identifier
    Type: str


### run_identifier
    Type: str


### analysis_type
    Type: str


### extract_device
    Type: str


### testing_syntax
    Type: bool

