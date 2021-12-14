# 4DGL-uLCD-SE
Mbed Library to communicate with the uLCD screen. [https://os.mbed.com/users/4180_1/code/4DGL-uLCD-SE/docs/tip/uLCD__4DGL__Text_8cpp_source.html](https://os.mbed.com/users/4180_1/code/4DGL-uLCD-SE/docs/tip/uLCD__4DGL__Text_8cpp_source.html)
# mbed-rtos
Mbed Real time operating System library. See link for details [https://os.mbed.com/handbook/RTOS](https://os.mbed.com/handbook/RTOS)
# PinDetect
A Library which provides debounced Interrupts from an input pin. This library was used for providing interrupt functionality to the four pushbutton inputs. 
[https://os.mbed.com/users/AjK/code/PinDetect/docs/cb3afc45028b/classAjK_1_1PinDetect.html](https://os.mbed.com/users/AjK/code/PinDetect/docs/cb3afc45028b/classAjK_1_1PinDetect.html)
# SDFileSystem
Provides the functionality to read files from the SD card reader. This library requires modification to the SDFileSystem.cpp file. Line 213 must be changed to a higher SPI frequency, between 10 and 25 MHz based on the SD card's supported frequencies. 
`_spi.frequency(100000000); // Set to 10MHz for data transfer`
# wave_player
Provides Functionality to play .wav files to the mbed DAC analogOut pin. This library was modified to provide play/stop functionality that was available in future versions of this player. 
An external boolian variable 'playing' was added to the wave_player.cpp file.         `extern bool playing;` In addition, where the wave_player begins to read slices of the wave file, the following code block must be added (line 133)
       
`for (slice=0;slice<num_slices;slice+=1) {`
          `if (playing == true){`
          `break;`
        `} `
`...`
# mbed
Contains standard input and output classes as well as classes for I2C, SPI and interrupts 

The wave_player, mbed-rtos, and SDFileSystem libraries used in this project were taken from this project [https://os.mbed.com/users/4180_1/code/WavePlayer_HelloWorld_RTOS/](https://os.mbed.com/users/4180_1/code/WavePlayer_HelloWorld_RTOS/)
