#Welcome to the mp3wav wiki!

mp3wav is a python project which converts mp3 files to wav files using ffmpeg library as backbone. You can use GUI of this application or you can use direct commands.

##Pre-requisites
* You will need to install ffmpeg for support.[Download Page](https://www.ffmpeg.org/download.html)
* You will need to install pyqt4 for GUI application.(You can skip it if you can work with command line interface)
* You will need to install Qt for GUI application. (Again you can skip it)

##How to install
###Method 1
1. fork and clone the repository.
2. run `python setup.py install`

###Method 2
run `pip install -e git+https://github.com/kapilgarg1996/mp3wav.git#egg=mp3wav`

##How to use
###Command line
`mp3wav --flags-- input-file output-file`
####flags
`-o --overwrite`: To overwrite the output file

`-a --app`: To run the GUI Application (Input and outfile file names are not required for gui mode)