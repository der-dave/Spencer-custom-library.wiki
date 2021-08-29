Welcome to the Spencer-custom-library wiki!

My modified Spencer library allows you to bypass your custom server URL (and certificate) to use another (home) server for text to speech.
All you have to do is to define two new variables of type const char* which contain the URL and certificate (optional) and change the caller function.

Please remember this will only work with uncompressed WAV audio. If your custom server sends compressed MP3 or a JSON response with base64 decoded audio this library will not work for your needs.

This library is tested with Rhasspy speech to intent and OpenTTS for text to speech generation. All tested with Raspberry Pi 3.


For some details and examples please see the example Arduino sketches delivered with this library.