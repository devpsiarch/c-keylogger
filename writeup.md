# Intercepting events on windows
I was thinking about would someone go about creating a keylogger in c, for that we need to listen for all keystrokes events that happen on the OS and log them somewhere then send them back to us ... very evil.

# Disclamer
This is for educational purposes only, i do not take responsibility for what you do with the information provided here.

so how would we go about this in windows ? 
# On windows 
We need the **Windows 32 api** for that , we need to install a hook, which will intercept all systemcalls before they are taken care of.

You can search your way throught in the docs (which i recommend) and build your own. after that check my implimetation for it.

# resource 
I read this artical, its neet: [r3zz.io/posts/windows-hooks/]
