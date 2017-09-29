# How to opencv (with python)
## Install python on your computer:
1. got to https://conda.io/miniconda.html
2. download install for your os and python 2.7

Linux setup instructions:
```
cd ~/Downloads/
sudo bash <minicondafile.sh>
<go through setup>
<yes you want to add to path>
sudo chmod 777 -R ~/miniconda2
```

## Install OpenCV
1. Open the terminal
2. terminal: ```conda install -c menpo opencv```
3. terminal: ```conda install -c anaconda numpy```

## A simple OpenCV program (for reference)
**test.py**
```python
import cv2

print(cv2.__version__)

cap = cv2.VideoCapture(0)

```
( to run it from the terminal: ```python test.py```