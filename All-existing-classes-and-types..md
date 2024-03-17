## API Docs:

### Global functions or variables:

`info(text)` - Print a info message 

`warn(text)` - Print a warning message 

`err(text)` - Print a error message 

`verb(text)` - Print a verbose message 


### Fatal type of message is throw exception 

`fatal(text)` - Print a fatal message (Warning, when you are call the `fatal` function will execute a crash) 

***

## Core
`game_window` - 

Type: Class 

Description: GLFW Window class

Function list: 


***

LUA -> engine ref 

`"get_instance", core::game_window::get_instance`

`"set_height", core::game_window::set_height`

`"set_left", core::game_window::set_left`

`"set_top", core::game_window::set_top`

`"set_width", core::game_window::set_width`

`"get_height", core::game_window::get_height`

`"get_left", core::game_window::get_left`

`"get_top", core::game_window::get_top`

`"get_width", core::game_window::get_width`


***

`engine` - 

Type: Class 

Description: A engine core 

Function list: 


***



`game_time` Class

`key_code` List

`key_state` Enum

`input_device` Enum

`input` Class

***

### Core | Utils
`uuid_object` - Class

`callback_storage` - Class

***

## Game
`game_object` - Class

### Game | Components
`component` - Class

`camera` - Class 

`test_comp_rotator` - Class **(Will be removed)**

`physical_body` - Class

`drawable` - Class

`transform` - Class

***

## Scene
`scene_manager` - Class

***

## Graphics 
`texture` - Class 

`shader` - Class

***

## 3rd party api

### GLM

`mat2` - Class

`mat3` - Class

`mat4` - Class

`vec1` - Class

`vec2` - Class

`vec3` - Class

`vec4` - Class