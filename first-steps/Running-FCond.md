If you've already [installed Anaconda](https://github.com/kjlafoll/anl-exploration-fear-project/wiki/Installing-Anaconda), [downloaded FCond](https://github.com/kjlafoll/anl-exploration-fear-project/wiki/Downloading-FCond), and [curated images for the stimuli](https://github.com/kjlafoll/anl-exploration-fear-project/wiki/Navigating-FCond), you're ready to start FCond. FCond can be run either through the PsychoPy software graphical interface, or through the terminal. We suggest circumventing the software and running directly through the terminal. To do so, open a terminal window and first check your current working directory with `pwd`. Before we can start FCond, you'll need to change directories to the location the CONDExp.py script. Remember, this can be found under `CONDMain/Scripts/`. To change directories, type

```
cd {pathtoCONDMain}/CONDMain/Scripts
```

Where {pathtoCONDMain} is the path to the CONDMain folder. An easy way to find this entire path is to right click on the CONDExp.py file, get information about the file, and copy its location.

After you've changed your working directory to the location of the CONDExp.py script, type the following:

```
python CONDExp.py
```

And that's it! Python may take some time to load, specifically the psychopy and pygame modules. Wait a minute and the FCond GUI will soon appear. Congratulations, you've succesfully started FCond! See [Preset-Designs](https://github.com/kjlafoll/anl-exploration-fear-project/wiki/Preset-Designs) to learn more about FCond's GUI and how to navigate the available presets.