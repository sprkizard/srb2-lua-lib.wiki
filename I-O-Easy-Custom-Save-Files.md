## Easy Custom Save Files 

Easy Custom Saves (ECS for short) is a tiny Lua script library that does exactly what the title says!

### What can I use it for?
Save files, individual game settings, custom flags, etc

### How do I use it?
For scripters: all you need to do is create any global (or local) table `rawset(_G, "GlobalTable", {})`, and save it with I_WriteSaveFile- and that's it! The script will automatically parse what is fed into it.

To save a file you need to supply both a filename and table:
`I_WriteSaveFile("save.dat", GlobalTable)`

To read a file you need to return the file back to the table itself:
`GlobalTable = I_ReadSaveFile("save.dat")`

Now you can easily save game data using I/O! (... the same as using one of hundreds of the same asset from unity's asset store)