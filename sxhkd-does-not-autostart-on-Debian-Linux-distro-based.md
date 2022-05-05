1- Add your WM (bspwm,dwm,i3,etc) to `.xsession` or `.Xsession` or `.xsessionrc` or `.xinit` file (create if not exists): 
```
#!/bin/bash
exec bspwm
```

2- Make the file executable: 
```
chmod +x .xsessionrc
```