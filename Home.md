# Welcome to the MTEC2280 wiki!

![arduino](https://www.arduino.cc/new_home/assets/illu-arduino-UNO.png)

My name is Dimple Mirpuri and I'm a student at CUNY New York City College of Technology majoring in Emerging Media Technology. This repository is strictly for MTEC2280 - Ins & Outs of Physical Computing :sunglasses:

<!--![dimple logo](https://github.com/dmirpuri/mtec2280/blob/master/dmirpuri_logo.jpg)-->
[[https://github.com/dmirpuri/mtec2280/blob/master/dmirpuri_logo.jpg|width=120px]]
<!--<img src="https://github.com/dmirpuri/mtec2280/blob/master/dmirpuri_logo.jpg" align="right" width="150" height="150">-->   
     


## Assignment 1 - IO Worksheet     
[Dimple Mirpuri - IO Worksheet](https://github.com/dmirpuri/mtec2280/blob/master/Dimple_ioworksheet.pdf)



## Assignment 2 - Rotary Encoder    
The game I'd like to modify using the rotary encoder is the classic TIC TAC TOE game. This should be pretty simple. You simply turn the rotary encoder to determine the position of your X or O. Once you have selected the position, you click the rotary encoder to place the X or O. The grid could be a 3x3 or more to make it more challenging. The opponent could be a second player or a computer. In case of a computer, it could randomly place it's piece (X or O).


## Classwork - Serial     
[Dimple Mirpuri - Serial Event Code](https://github.com/dmirpuri/mtec2280/blob/master/serialEvent.ino )

Type in W A S D for UP, LEFT, DOWN, RIGHT respectively.
Carlos and I will be implementing this code in our "Glitch Gone Wild" LCD Game.


# Projects       

## Game Project using LCD 
### Team: Dimple & Carlos
### Game Title: Glitch Gone Wild
[Arduino Code LCD Version](https://github.com/dmirpuri/mtec2280/blob/master/GlitchGoneWild_FinalVersion.ino)     
[Arduino Code Serial Version](https://github.com/dmirpuri/mtec2280/blob/master/GlitchGoneWild_SerialFinal.ino)

### Background Story of Glitch Gone Wild Game
You work for the bank and things have gone awry. There's a glitch in the system and it seems like you are the only one who has noticed. You have secretly hated banks after all, all they do is take your money. And that gets you upset. Doesn't it?
But with this new found glitch you can get back at the system!
What will you choose?     
1. Take all the money. Crafty and selfish huh?     
2. Give the the hard working people their money.     
3. Be a good employee and stop the transactions from happening.     

**Solution 1:**
What a sly fox you are! You played their game and won! You’re rich as can be!
Go walk out of this joint like the money you are.

**Solution 2:**
Phew! That was hard wasn't it. At least the people get a second chance eh?
You're a hero even if no one else notices!

**Solution 3:**
You've stopped the transactions from happening. You saved the bank billions of dollars.
And guess what? You got no recognition for it. That's life I guess.

**Losing:**
Uh-oh you’re screwed, couldn't figure it out on time and can you hear the sirens?
Yup! Guess you’re going to the slammer Clank


### Components used for the LCD version project:
* [RGB LCD Shield](https://www.adafruit.com/products/714)
* Arduino UNO
* Wires


### LCD Version
Input: 4 Push Buttons     
Output: Button input converted to Characters and LCD Backlight color     
[Arduino Code LCD Version](https://github.com/dmirpuri/mtec2280/blob/master/GlitchGoneWild_FinalVersion.ino)



![Game Title](https://github.com/dmirpuri/mtec2280/blob/master/game_title.jpg)

![Game Play](https://github.com/dmirpuri/mtec2280/blob/master/game_play.jpg)

![Check Screen](https://github.com/dmirpuri/mtec2280/blob/master/check_screen.jpg)  

[YouTube Video for LCD Version](https://www.youtube.com/watch?v=_FHUWIDHbyU&feature=youtu.be)   



### Serial Version
Input: Keyboard Input - 4 Characters = w a s d     
Output: Keyboard input converted to Characters = U D L R (Up, Down, Left, Right)     
[Arduino Code Serial Version](https://github.com/dmirpuri/mtec2280/blob/master/GlitchGoneWild_SerialFinal.ino)  



## Python Project    
### Team: Dimple & Carlos   
### Game Title: Glitch Gone Wild   

We continued our Glitch Gone Wild Game and added buzzer tones. The buzzer will activate firstly when the game starts. Then after evaluating the user's combination input, it will buzz again depending whether the input is correct or incorrect.    
Input: Keyboard Input - 4 Characters = w a s d     
Output: Keyboard input converted to Characters = U D L R (Up, Down, Left, Right) and buzzer tones.     

[Arduino Serial Code](https://github.com/dmirpuri/mtec2280/blob/master/GlitchGoneWild_PyTone.ino)   
[Arduino Pitches Header File](https://github.com/dmirpuri/mtec2280/blob/master/pitches.h)   
[Python Code](https://github.com/dmirpuri/mtec2280/blob/master/GGW_Python.py)   

[YouTube Video for Python Version](https://www.youtube.com/watch?v=NW-rK15e8wE&feature=youtu.be)   
