- _/connection_ 
	- `POST`: Creat the knx tunnel between the server running the code to the knx/ip gateway
	- `GET`: Return if the tunnel is opened or not

- _/all_on_ 
	- `POST`: Send a message to all the light to light up at 80%
	- `DELETE`: Turn off the lights

- _/all_off_ 
	- `POST`: Turn off the lights

- _/all_rgb_on_ 
	- `POST`: Send a message to all the RGB light to light up at 80%
	- `DELETE`: Turn off the lights

- _/all_rgb_off_ 
	- `POST`: Turn off the lights

- _/animation/_**_animationName_**  
	- `POST`: Launch the animation if it is define in the URL. Choose one that is implemented
	- `GET`: Retrun the name of the current animation running
	- `DELETE`: Stop the animation in the background

- _/position/_**_X;Y_**
	Coordinates must be in the lab map. See the map for position and axes.
	It changes lights in a radius around the position.
	For a custom brightness, you need to send in the http-body, the light brightness for each color (R-G-B-W) (EX: {"R": 27, "G": 255, "B":0, "W": 23})

	- `POST`: Set the light to the disired level where you specified the coordinates
	- `DELETE`: Turn off the lights in the specified position in the lab

- _/zone/_**_zone_name_**
	Indicate the zone_name that you want to interact with. (wikihouse_1, squad_1, presentation, ...)
	For a custom brightness, you need to send in the http-body, the light brightness for each color (R-G-B-W) (EX: {"R": 27, "G": 255, "B":0, "W": 23})

	- `POST`: Set the light to the disired level in the zone specified in the URL
	- `DELETE`: Turn off the lights in the zone

- _/active_light_
	Set or clear the **_active-light_** bit. Active-light mode command the light brightness with the LORA sensor in the lab.

	- `POST`: Set the **_active-light_** bit
	- `DELETE`: Clear the **_active-light_** bit

- _/zone_light_**_num_**/**_zone_name_**
	Change the light level **_num_** of the selected zone
	The light level must be specified in the body in JSON formate (EX: {"value": 27})

	- `PUT`: Set the new light level in the file that contain the value dictionary

- _/zone_light_threshold_**_num_**/**_zone_name_**
	Change the light threshold **_num_** of the selected zone
	The light threshold must be specified in the body in JSON formate (EX: {"value": 27})

	- `PUT`: Set the new light threshold in the file that contain the value dictionary

- _/lora_
	- `POST`: Only used for sending sensor data
