## Useful hints that everyone need to know to maintain this repository
### How to create .gif screenshot on Linux?

Create a few screenshots with your favorite tool and resize it *(imagemagick)*:

`mogrify -resize 640x480 *.png`

Next make gif from all images:

`convert -delay 50 -loop 0 *.png screenshot.gif`

