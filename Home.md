# Temporary paste

`#!/usr/bin/python

import os
import sys
import PIL
from PIL import Image

basewidth = 300

def create_thumbnails(origin, destination):
    for folder, subs, files in os.walk(origin):
        current_directory = folder.replace(origin, destination)
        if not os.path.exists(current_directory):
            os.makedirs(current_directory)
        shrink_files(files, folder, current_directory)

def shrink_files(files, folder,  current_directory):
    for i in files:
        if i.upper().endswith(".JPG"):
            if not os.path.exists(current_directory+"/"+i+"_resized_image.jpg"):
                img = Image.open(folder+"/"+i)
                wpercent = (basewidth / float(img.size[0]))
                hsize = int((float(img.size[1]) * float(wpercent)))
                img = img.resize((basewidth, hsize), PIL.Image.ANTIALIAS)
                img.save(current_directory + "/" + i +"_resized_image.jpg")
                print ("Done " + i)

def main(argv):
    if(len(argv) != 3):
        print("tc.py <photos location> <thumbnail location>")
        return;
    create_thumbnails(argv[1], argv[2])

if __name__ == '__main__':
    sys.exit(main(sys.argv))

`