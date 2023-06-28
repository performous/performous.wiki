There exist some tools for separation of stems from an audio file. One useful function of those tools is removing the vocal stem to produce an audio file without vocals.

## AI tools 
Pretty good results one get with AI based tools:

* [spleeter](#spleeter)
* [[karaokey]]
* [[demucs]]

## Integrate separated songs

...

# Spleeter  
## Installation  
The easiest way to install `spleeter` is to create a python `virtualenv` (which should be available in any Linux OS package repository or Homebrew) and use `pip` to install:  
```sh
## Set up the virtualenv
mkdir spleeter
virtualenv spleeter/
cd spleeter/

## Activate the virtualenv
. bin/activate

## Use pip to install
pip install spleeter

## OPTIONAL: Deactivate the virtualenv and get your regular environment back when you're done
deactivate
```

## Splitting a track with `spleeter`
Spleeter can split tracks into differing levels of `stems`, or separate audio tracks split from the source. [More information can be found in the REAMDE for the project.](https://github.com/deezer/spleeter). To separate vocals from all other instruments and effects, run a 2 stem split:  
```sh
cd spleeter/

## Activate the virtualenv to access the spleeter installation
. bin/activate

## Run the split, creating the output folder where the stems will be stored
spleeter separate -p spleeter:2stems -o output/ <Your_Song_File_Name.mp3/flac/m4v/etc>

## Deactivate the virtualenv and get your regular environment back when you're done
deactivate
```  