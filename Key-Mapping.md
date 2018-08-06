**Credit: [r/Crostini](https://www.reddit.com/r/Crostini/comments/94wenl/how_to_get_other_chromeos_keyboard_shortcuts/)**

**[Sommelier Documentation: Accelerators](https://chromium.googlesource.com/chromiumos/platform2/+/master/vm_tools/sommelier/#accelerators)**

## Enable Common Window Shortcuts in the Terminal app                                                                                                                                                          
                                                                                                                                                                                                               
The default "Terminal" app has a tendency to gobble up all keystrokes, and so common shortcuts like `Alt+=` (Minimize/Maximize) or `Ctrl+W` don't work when it's focused.                                      
                                                                                                                                                                                                               
Fortunately, the "Terminal" app is actually a repackaging of the same `hterm` app used for the Crosh and Secure Shell apps, and `hterm` has pretty good support for adding keybindings.                        
                                                                                                                                                                                                               
To get the common shortcuts back, you'll have to set keybindings that will _pass_ the keys back to Chrome OS.                                                                                                  
                                                                                                                                                                                                               
1. Open a **Terminal** window.                                                                                                                                                                                 
2. Hit **`Control+Shift+P`** to open the application's preferences.                                                                                                                                            
3. Go to the **keybindings** section.                                                                                                                                                                          
4. In the textbox for the config, set it to something like this:                                                                                                                                               
                                                                                                                                                                                                               
        {                                                                                                                                                                                                      
                "Alt-187": "PASS",                                                                                                                                                                             
                "Alt-189": "PASS",                                                                                                                                                                             
                "Alt-219": "PASS",                                                                                                                                                                             
                "Alt-221": "PASS",                                                                                                                                                                             
                "Ctrl-Shift-W": "PASS"                                                                                                                                                                         
        }                                                                                                                                                                                                      
                                                                                                                                                                                                               
Once you've focused out of the textbox, your config should be applied. You have common shortcuts back:                                                                                                         
                                                                                                                                                                                                               
- Maximize (`Alt + =`)                                                                                                                                                                                         
- Minimize (`Alt + -`)                                                                                                                                                                                         
- Dock window left/right (`Alt + [`, `Alt + ]`)                                                                                                                                                                
- Close window (`Ctrl+Shift+W`).                                                                                                                                                                               
                                                                                                                                                                                                               
Note that we use the "Close all tabs" `Ctrl-Shift-W` shortcut instead of the `Ctrl+W` default, since some folks might have a reason for passing that to the terminal. You can set it to `Ctrl-W` if you want.       
                                                                                                                                                                                                               
You can also set your own shortcuts, like setting `Shift+Enter` as escape if you're using vim. The `hterm` docs has [a handy page dedicated to the topic](http://goo.gl/LWRndr) and you can use http://keycode.info/ to get keycode values if you need them. 
