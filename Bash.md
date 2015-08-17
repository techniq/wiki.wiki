## Strip extension ([source](http://stackoverflow.com/questions/7119223/file-name-without-extension-in-bash-for-loop))
*Example*: `foo.png => foo`
```
for file in *.png; do
    echo $(basename $file .png)
done;
```
or 
```
for file in *.png; do
    echo ${file%%.*}
done;
```
example
```
for file in *.png; do
    convert -flatten $file ${file%%.*}-flatten.png
done;
```


## Extract extension from filenames ([source](http://stackoverflow.com/questions/7119223/file-name-without-extension-in-bash-for-loop))
*Example*: `foo.png => png`
```
for file in *.png; do
    echo "${file##*.}"
done;
```
### Ignore files with a specific extension
```
for file in *; do
    [ "${file##*.}" != "txt" ] && echo $file
done
```

http://stackoverflow.com/questions/965053/extract-filename-and-extension-in-bash