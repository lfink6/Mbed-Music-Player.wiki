Welcome to the Mbed-Music-Player wiki!
Final project for ECE 4180 Authors Christopher Rothmann (chrisrothmann@gatech.edu) & Luke Fink (lfink6@gatech.edu)

Note: Please see the additional pages on the sidebar and the main.cpp file for more information and detailed coding documentation. 
The Bluefruit Connect app for android or IOS is needed to use the bluetooth functionality. Also Please see the libraries page for modifications necessary to the libraries used in this project. 

The Mbed Music player is a wave_player mbed project that is capable of playing .wav files stored on an SD card, in a directory called myMusic. In addition to providing a user interface on the uLCD screen. It is controlled using 4 push buttons or a bluetooth interface. The music player provides play, stop, and shuffle functionality as well as allowing the user to select a song on the sd card using the forward and back buttons. The shuffle function is provided by an accelerometer which will select a song based on the average acceleration over the last interval. In addition, the mbed LEDs are used as a simple audio-visualizer which can show the output level over 4 threshold values. 

![Photo of the Mbed Music Player](https://cdn.discordapp.com/attachments/843710304256524318/920732687097028648/20211215_123225.jpg)

[Music Player Demo](https://youtu.be/3iTTZbU7SUg) -Youtube Link
