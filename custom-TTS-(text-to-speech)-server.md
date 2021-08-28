My modified Spencer library allows you to bypass your custom server URL (and certificate) to use another (home) server for text to speech.
All you have to do is to define two new variables of type const char* which sontain the URL and certificate (optional) and change the called function.

You can find here an simple guide:
First generate the desired code with CircuitBlocks. Copy all code and insert it to a new empty Arduino sketch.

In the head after
`bool synthesizing = false;`
add your two new variables of type `const char*`:

`// text to speech (TTS) server address and certificate
const char* ttsUrl = "http://192.168.1.35:5500/api/tts?voice=nanotts%3Ade-DE";    // custom address used for TTS
const char* ttsCert = "false";                                                    // "" -> use default CircuitMess certificate; "false" -> dont use a certificate; "xx:xx:xx ..." -> use custom certificate`