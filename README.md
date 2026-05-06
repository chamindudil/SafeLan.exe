# SafeLan.exe
client run

python -m venv clientVENV
.\clientVENV\Scripts\activate
python -m pip install "C:\Users\user\Downloads\Dlib_Windows_Python3.x-main\Dlib_Windows_Python3.x-main\dlib-19.24.1-cp311-cp311-win_amd64.whl"
python -m pip install "opencv-contrib-python==4.9.0.80"
python -m pip install "opencv-python==4.9.0.80"
pip install -r requirements.txt
python -m Client.src.gui.app

server run
python -m venv serverVENV
.\serverVENV\Scripts\activate
pip install -r requirements.txt

exe compile
.\clientVENV\Scripts\activate
pip install pyinstaller

rmdir /s /q dist
rmdir /s /q build

pyinstaller --onefile --windowed --name SafeLAN_Client ^
  --additional-hooks-dir . ^
  --add-data "Client;Client" ^
  --add-data "config;config" ^
  --add-data "Client\models\hand_landmarker.task;Client\models" ^
  --collect-submodules Client ^
  --collect-all requests ^
  --collect-all charset_normalizer ^
  --collect-all customtkinter ^
  --collect-all sklearn ^
  --collect-all mediapipe ^
  --collect-data face_recognition_models ^
  --collect-data cv2 ^
  --hidden-import chardet ^
  --hidden-import charset_normalizer ^
  --hidden-import certifi ^
  --hidden-import idna ^
  --hidden-import urllib3 ^
  --hidden-import requests ^
  --hidden-import face_recognition ^
  --hidden-import face_recognition_models ^
  --hidden-import dlib ^
  --hidden-import cv2 ^
  --hidden-import sklearn ^
  --hidden-import sklearn.ensemble ^
  --hidden-import sklearn.ensemble._iforest ^
  --hidden-import joblib ^
  --hidden-import customtkinter ^
  --hidden-import PIL ^
  --hidden-import numpy ^
  --hidden-import pandas ^
  --hidden-import mediapipe ^
  Client\src\gui\app.py
