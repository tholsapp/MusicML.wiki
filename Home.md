# MusicML
MusicML is a...

# Preliminary Setup
Get project source from github.
```
git clone https://github.com/tholsapp/MusicML
```
Create a virtual environment.
```
virtualenv -p python3 venv
```
Activate virtual environment
```
source venv/bin/activate
```
and
```
pip install -r requirements.txt
```

NOTE: You may need to install portaudio manually before installing dependencies. Required for pyAudio
NOTE: You may need to install sox manually before install depencies.
```
brew install portaudio
brew install sox
```

#Install dependencies.
```
#python setup.py install
```

Config Changes

Update `ROOT_SRC` with current working directory
```
ROOT_SRC = "[path to project directory]"
```

# Running Tests
To run all tests.
```
python -m pytest test
```
This will run all tests in directory `test/`.

# Contributing
