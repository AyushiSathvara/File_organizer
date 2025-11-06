# File_organizer
import os
import shutil

audio=[".mp3",".wma",".aac",".mpeg"]
image=[".jpg",".png",".jpeg"]
document=[".pdf",".word",".ppt",".docx"]
video=[".mp4",".wmv",".avi"]
software=[".exe",".apk",".py",".c",".html",".css"]
unknown=[""]

path=input("Enter path:")
files=os.listdir(path)

for file in files:
    source = os.path.join(path, file)

    
    if os.path.isdir(source):
        continue
    extension = os.path.splitext(file)[1]

    if extension in audio:
        folder="audio"

    elif extension in image:
        folder="image"

    elif extension in document:
        folder="document"

    elif extension in video:
        folder="video"

    elif extension in software:
        folder="software"

    else:
        folder="unknown"

    des=os.path.join(path, folder)

    if not os.path.exists(des):
        os.mkdir(des)

    shutil.move(source, des)
    
