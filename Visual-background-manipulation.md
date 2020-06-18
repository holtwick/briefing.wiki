All manipulation happens locally! 

Google's [Javascript TensorFlow/BodyPix](https://github.com/tensorflow/tfjs-models/blob/master/body-pix/README.md) project is used to identify persons shapes. Based on this data the original video stream is used to write the manipulated image to a hidden `canvas` element. This is then used to create a new video stream, where the audio data is mixed in for transmission.

For background images the [Unsplash.com](https://unsplash.com/) service is used. A random image that matches the search term `background` will be proposed and is then downloaded and stored locally.