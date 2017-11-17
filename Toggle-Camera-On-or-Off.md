[master](https://github.com/jeffreydwalter/arlo)
```python
from Arlo import Arlo

USERNAME = 'user@example.com'
PASSWORD = 'supersecretpassword'

try:
	# Instantiating the Arlo object automatically calls Login(), which returns an oAuth token that gets cached.
	# Subsequent successful calls to login will update the oAuth token.
	arlo = Arlo(USERNAME, PASSWORD)
	# At this point you're logged into Arlo.

        # Get the list of devices and filter on device type to only get the basestations.
	# This will return an array of basestations, including all of the basestations' associated metadata.
        basestations = arlo.GetDevices('basestation')
	
        # Get the list of devices and filter on device type to only get the cameras.
	# This will return an array of cameras, including all of the cameras' associated metadata.
	cameras = arlo.GetDevices('camera')

	# Turn camera on.
	print(arlo.ToggleCamera(basestations[0], cameras[0], True)))
	# Turn camera off.
	print(arlo.ToggleCamera(basestations[0], cameras[0], False)))

except Exception as e:
    print(e)
```

[0.9 release](https://github.com/jeffreydwalter/arlo/tree/0.9)
```python
from Arlo import Arlo

USERNAME = 'user@example.com'
PASSWORD = 'supersecretpassword'

try:
	# Instantiating the Arlo object automatically calls Login(), which returns an oAuth token that gets cached.
	# Subsequent successful calls to login will update the oAuth token.
	arlo = Arlo(USERNAME, PASSWORD)
	# At this point you're logged into Arlo.

	# Get the list of devices and filter on device type to only get the cameras.
	# This will return an array of cameras, including all of the cameras' associated metadata.
	cameras = arlo.GetDevices('camera')

	# Turn camera on.
	print(arlo.ToggleCamera(cameras[0]['deviceId'], cameras[0]['xCloudId'], True)))
	# Turn camera off.
	print(arlo.ToggleCamera(cameras[0]['deviceId'], cameras[0]['xCloudId'], False)))

except Exception as e:
    print(e)
```