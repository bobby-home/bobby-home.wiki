By default, the Camera isn't enabled on your raspberry pi. To enable it, it's very simple, go on your rpi config:
```
sudo raspi-config
```
And then go to "Interfacing Options" -> "Camera" and enable it.

If your camera is enable and working well, you should be able to take pictures without error:
```
```
Otherwise you will get this kind of error message:
```
Camera is not enabled in this build. Try running "sudo raspi-config" and ensure that "camera" has been enabled
```