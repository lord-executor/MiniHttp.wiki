Welcome to the MiniHttp wiki!

## A word on security
MiniHttp is **not** the type of web server you want to make accessible anywhere except your local, firewalled network. It has virtually no security features whatsoever! It is a *development* web server that you can use for prototyping and other local tasks. If you should have the need for someone outside of your local network to be able to look at your prototypes, just send them all the files including the very small server binary.

## Why MiniHttp
I created MiniHttp because I had a need that I couldn't easily satisfy with anything I could find 'out there' - that is not to say, that it necessarily doesn't/didn't exist, just that I couldn't find it. The need was: creating a rather substantial HTML/CSS/JavaScript prototype for a project. I didn't want the overhead of developing directly in the project's eventual target environment (ASP.NET MVC3) since that would have required some significant ground work. Plus, I just wanted to build a prototype. I mean, how hard can it be? My requirements were simple: a web server, that doesn't need an installation, preferrably consists of a single executable and has at least the capability to server static files from the local file system. Since I've created HTML prototypes before and I always get annoyed at the amount of duplication, I also wanted the server to be extendible enough so that I could add a little *templating* capability.

Suffice it to say, that after about half a day of searching, I still hadn't found anything that I considered acceptable. And being a developer, I did what any developer would have done: make it myself.

## MiniHttp Features
* Extendible [architecture](wiki/Architecture)
* Serving static files from the local file system
* 404 handling
* 500 server error handling
* A [templating processor](wiki/Templating-Processor) that provides functionality similar to *server-side includes*
* A [variable processor](wiki/Variable-Processor)
* Can be used as a standalone server or as a library to be included in other projects

## Documentation
TODO

### Using the Server
[Command Line Reference](wiki/Command-Line-Reference)
TODO

### Extending the Server
TODO

## Downloads
Binary releases are provided through a Dropbox account
* [Latest stable version - Windows build](https://www.dropbox.com/s/q57v90uztza4kgd/MiniHttp-0.8.2-win.7z) (v 0.8.2)
* [Latest stable version - Mono build](https://www.dropbox.com/s/litgbxg8cyfey92/MiniHttp-0.8.2-mono.7z) (v 0.8.2)
* [All releases](https://www.dropbox.com/sh/vnx55yek7umlrya/A6NM1v_a7a)

[Release Notes / Change Log](wiki/Release-Notes)