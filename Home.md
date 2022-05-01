# How to connect a Roland DXY-1200 plotter to a modern Mac
## Introduction
We will use the [Chiplotle](http://sites.music.columbia.edu/cmc/chiplotle/) Python library to control the plotter. I am currently working on porting it to Python 3 but for now we will have to use the Python 2 version. I'll explain how to install such an old version of python in the software section.
## Hardware
You will need to find/buy a DB-9 to USB dongle (plenty of them are on Amazon, any should do). You will also need to build an adapter from the DB-25 port to the DB-9 of the dongle since the ones you will find in shops/online don't work with this plotter (I tried).
The website for chiplotle has a [great guide](http://sites.music.columbia.edu/cmc/chiplotle/manual/_static/SerialPlotterCable_Chiplotle.pdf) on how to make one, you'll have to find a DB-9 female port and a DB-25 male port and do the connections as follows:

<img width="1180" alt="Capture d’écran 2022-05-01 à 15 40 36" src="https://user-images.githubusercontent.com/46382251/166148499-8580aaee-47c2-40b1-b6c7-b849caffe8c2.png">

Once all this is done you'll simply have to connect your shiny adapter to the plotter on one side and to the dongle on the other and then plug the dongle to your computer.
Finally you'll have to configure the switches on the back of the plotter in a certain way so that the plotter knows it has to communicate via the serial port using a certain configuration.
This table from the original Roland DXY 1300/1200/1100 Command Reference Manual (that can be found on [archive.org](https://archive.org/details/03PandasAndPlotting/page/n129/mode/2up)) explains what each switch does:

<img width="889" alt="Capture d’écran 2022-05-01 à 15 44 38" src="https://user-images.githubusercontent.com/46382251/166148710-e2247d4e-3a12-4db5-bb60-1c3ef7589586.png">

From this we can determine that we only need the 5th switch of the first switch to be ON while all the others are OFF.
Pay attention to the fact that counterintuitively the text on the switches might be upside down so the configuration should look something like that in the end:

![IMG_0852](https://user-images.githubusercontent.com/46382251/166148917-00c49b8e-f190-4ae6-a97a-74c0fa4c98a3.jpg)

Once all of that is done, you're ready to use your plotter (once you setup all the software part)
## Software
### Python 2
Installing Python 2 on a modern Mac is not easy because no one in the world wants you to do that.
The best way I found was using Homebrew and a tap made available by GitHub user [matt-chapman](https://github.com/matt-chapman/homebrew-python2): 
* You first need to install Homebrew if not already done. Open your terminal and paste the following command: 
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

* Then add the tap to Homebrew: 
```
brew tap matt-chapman/python2
```

* Finally install Python 2: 
```
brew install python@2
```

* Check everything worked by typing the following command to get Python's version: 
```
python2 -V
```

It should give you `Python 2.7.18` and if it does, everything went well.

>If you later wish to uninstall Python 2, just type the command: 
>```
>brew uninstall python@2
>```

### Chiplotle
Once all of this is done, you've done the hard part!
Now you simply have to install Chiplotle using the pip packet manager. To install pip simply run the command: 
```
python2 -m ensurepip --upgrade --user
```

You should now have access to the `pip2` command.
Now run the following command to install Chiplotle: 
```
python2 -m pip install chiplotle --user
```

You now have installed chiplotle on your computer ! Only thing left to do is configure it and have fun!
You need to run Chiplotle once for it to create the ".chiplotle" folder on your home directory. To do so, run the next command:
```
python2 -m chiplotle
```

To access the folder, copy the following command into your terminal:  
```
cd ~/.chiplotle/
```

You now need to turn your plotter ON and find which port of your computer it is connected to. To do that, type the following command:
```
ls /dev/tty.*
```

You need to find the option that looks something like this : `/dev/tty.usbserial-xxxxx` with a number instead of the xxxxx. Copy it for later.
In the ".chiplotle" folder you should find a file named "config.py". Edit it using your favorite file editor. I'll use nano:
```
nano config.py
```

Find the line that says `serial_port_to_plotter_map` and update it so that it says: 
```
serial_port_to_plotter_map = {'/dev/tty.usbserial-xxxxx' : 'DXY-1300'}
```

Where `/dev/tty.usbserial-xxxxx` is the port you copied earlier. Leave everything else as is, save and exit by pressing "Control" and "X" and by then typing "Y" and then "Enter" to confirm.

You're now ready to use Chiplotle!
To do so, simply type the following in your terminal:
```
python2 -m chiplotle
```

You should be welcomed with a message that looks like that if everything went well:
```
Instantiated plotter DXY-1300 in port /dev/tty.usbserial-xxxxx:
```

If you do, it means everything is ready and you can use your plotter !
All the commands available can be found on the [Chiplotle website](http://sites.music.columbia.edu/cmc/chiplotle/manual/).
A good command to check if your system is working correctly can be `plotter.select_pen(1)` which should make your plotter's arm grab the pen in the first slot.

Congratulations!