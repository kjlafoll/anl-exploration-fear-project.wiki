## Installing Anaconda on Windows
Download Anaconda python via the .exe installer from the Continuum.io website at https://www.continuum.io/downloads. Find the links to install Anaconda for Windows, Python 3 version. Select the correct bit installer for your system.

After Anaconda is installed, it creates a number of programs in the Start menu, one of which is called Anaconda prompt. This opens a terminal session with Anaconda python on the PATH. What this means is that whenever you type `python` in Anaconda prompt, you will run whatever version of python is installed by Anaconda. Other terminals (i.e., PowerShell, Git Bash) may have access to your Windows machine, but may not be able to find and run your Anaconda python install. If you want to see which version of python you have access to in your terminal, type `which python`. 

## Installing Anaconda on macOS
On macOS, we recommend installing Anaconda python via Homebrew.

```
brew cask install anaconda
```

This will likely install Anaconda system-wide in "/usr/local/anaconda3/". To use it, open up the terminal and activate it with:

```
source /usr/local/anaconda3/bin/activate
(root) $
```

## Create a virtualenv named "psychopy"
The next step is to create an isolated virtual environment. We'll name it "psychopy", as we'll be running FCond via the PsychoPy stimulus presentation library. Run the following commands to create and activate this environment:

```
(root) $ conda create -n psychopy python=3
(root) $ source activate psychopy
(psychopy) $
```

And that's it! You will need some additional python modules installed that the base Anaconda python distribution does not include, but FCond will take care of that at startup. All of these will be installed to your "psychopy" virtualenv. Next, [let's download the contents of the FCond repository](https://github.com/kjlafoll/anl-exploration-fear-project/wiki/Downloading-FCond).

## What if I don't want Anaconda?

You can run the CONDExp.py script through the PsychoPy standalone application, if you choose. That said, you will need to ensure that you have all dependencies installed to a path accessable to PsychoPy. We recommend installing the dependent packages through your terminal, referencing the installation path(s) by typing `echo $PATH`, and then pasting those paths to PsychoPy under PsychoPy>Preferences>General>Paths. Note that all paths need to be in list format. If you follow these steps correctly, PsychoPy should be able to import all required packages and run FCond in the standalone application.