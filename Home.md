# Welcome to the linux_learning wiki!

## VIM 
## CREATE Bootable Media
### VI / VIM 

#### Hotkeys and shortcuts

 - move cursor up / down / left / right

```
up = k
down = j 
left = h
right = l
ctrl + end = move to end of file
ctrl + home = move to the start of file
```
 - Insert modes

```
i = move into insert mode at cursor location
o = Insert line below and enter insert mode
O = Insert line above and enter insert mode
```

 - Undo / Redo changes

```
u = undo last change
Ctrl + r = redo last change
```

 - delete

```
dd = delete current line
3dd = Delete the following three lines (specify number of lines before dd e.g 54dd deletes the next 54 lines
Ctrl+W = Delete the word before the cursor
Ctrl+U = Delete the all chracters before the cursor
```
 - copy (yank)

```
yy = copy current line
3yy = copy the three lines below the cursor (specify number of lines to yank)
```
 - cut 


```
cc = cut current line and enter insert mode
3cc = cut following three lines and enter insert mode
```

 - paste

```
p = paste clipboard below cursor
```





### Create boot flash with DD 
Download the required .iso to your local file system or an accessible mount

Insert your USB device and find is using the DF command  
```
df | grep -i usb
```
Run the dd command making sure to edit the path to your .iso file. This can take a while depending on the speed of your flash drive and the size of the iso. 
```
sudo dd if=/path/to/distro.iso of=/dev/sdb bs=1M
```

