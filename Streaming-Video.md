[master](https://github.com/jeffreydwalter/arlo)
```python
from Arlo import Arlo

from subprocess import Popen

USERNAME = 'user@example.com'
PASSWORD = 'supersecretpassword'

try:

    # Instantiating the Arlo object automatically calls Login(),
    # which returns an oAuth token that gets cached.
    # Subsequent successful calls to login will update the oAuth token.
    arlo = Arlo(USERNAME, PASSWORD)
    # At this point you're logged into Arlo.

    # Get the list of devices and filter on device type to only get the basestation.
    # This will return an array which includes all of the basestation's associated metadata.
    cameras = arlo.GetDevices('camera')

    # Send the command to start the stream and return the stream url.
    url = arlo.StartStream(cameras[0])
    
    # Record the stream to a file named 'test.mp4'.
    # **Requires ffmpeg 3.4 or greater.**
    # For this example, I'm going to open ffmpeg in the background so I can stop it when I want.
    # This is just a crude example, but hopefully it will give you some ideas.
    # You can use any number of libraries to do the actual streaming. OpenCV or VLC are both good choices. 
    # NOTE: This will print the output of ffmpeg to STDOUT/STDERR. If you don't want that, you will
    # need to pass additional arguments to handle those streams.
    p = Popen(['ffmpeg', '-re', '-i', url, '-acodec', 'copy', '-vcodec', 'copy', 'test.mp4'])

    # Record for 10 seconds.
    time.sleep(10)

    # Kill the ffmpeg process, which is crude, but works okay for stopping the recording.
    p.terminate()

except Exception as e:
    print(e)
`