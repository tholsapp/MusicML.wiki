# MusicML
MusicML 
***

# [Data Set](http://marsyasweb.appspot.com/download/data_sets/)
> The dataset consists of 1000 audio tracks each 30 seconds long. It contains 10 genres, each represented by 100 tracks. The tracks are all 22050Hz Mono 16-bit audio files in .wav format - <cite>George Tzanetakis</cite>

Note: This is a great data set to get the application working. After project is initially set up, I would like to gather more modern audio tracks. This will however require the work of gathering and cleaning the data, which may be out of the time-span. We will see... 

# Frameworks
* nose

Nose lets us call `nosetests` in the terminal to run all tests. Python isn't the when it comes to packaging, nose allows us to keep a modern oop infrastructure and keep our tests separate from the source code.

# Testing
* [nose](https://nose.readthedocs.io/en/latest/) - [a helpful introduction to nose framework](http://pythontesting.net/framework/nose/nose-introduction/)

# Project Outline
## Data Layer
```python
AudioManager:
- batch_get(f, sz)
- batch_save(f, fdir)
- get(f, fdir)
- get_all(fdir)
- save(f, fdir)
```
***
