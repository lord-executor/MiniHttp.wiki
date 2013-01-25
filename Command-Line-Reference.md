The minimalistic nature of the server is also reflected in its command line parameters. There are only very few of them. The calling convention is pretty much standard:

```bash
MiniHttp.exe [options] [webroot]
```

The last argument can simply be the path to your web-root. This also has the nice side effect of allowing you to drag-and-drop a folder onto the binary which will start MiniHttp with its default settings and that folder as your web-root.

## Options

--root=__path__ (short form -r)
: The path to the directory the server will use as your web-root. Defaults to the current directory.
--port=__port__ (short form -p)
: The port on which MiniHttp will serve requests. Defaults to port **8888**.
