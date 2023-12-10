To install EpiFusion, go to the [releases page](https://github.com/ciarajudge/EpiFusion/releases) of the Github repository and download the latest executable (jar) file. It really is that simple - you can start using the program straight away by running the file with Java. Consider carefully which directory you place the file in, as every time you wish to use EpiFusion you'll have to call it with its file path. You can also call EpiFusion from any working directory on your system by creating a symbolic link.

### Creating a symbolic link
As above, download an EpiFusion jar file and place it wherever you'd like on your system. Somewhere like `/usr/local/bin` could do the trick.
Open a terminal window and type
```
echo $PATH
```
Navigate to one of the filepaths that appears, again it will probably be something like `/usr/local/bin`. Then type
```
ln -s /path/to/wherever/EpiFusion/jarfile/is EpiFusion
```
Now you should be able to call EpiFusion from anywhere in your system.