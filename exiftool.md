## Exiftool: Read and write meta information in files

### List tagnames instead of tag descriptions:
    $ exiftool -G -s FILES
Options:

 `-G`: print groupnames also; `-s`: print tagnames instead of tag descriptions

### To remove EXIF metadata:
    $ exiftran -ai [*.jpg]
    $ exiftool -overwrite_original -all= [*.jpg]
