## Procedural content

If you use just procedural geometries and don't load any textures, webpages should work straight from the file system, just double-click on HTML file in a file manager and it should appear working in the browser (accessed as `file:///example`).

## Content loaded from external files

If you load models or textures from external files, due to browsers' "[same origin policy](http://en.wikipedia.org/wiki/Same_origin_policy)" security restrictions, loading from a file system will fail with a security exception.

There are two ways how to solve this:

1. Change security for local files in a browser (access page as `file:///example`)

2. Run files from a local server (access page as `http://localhost/example`)

If you use option 1, be aware that you may open yourself to some vulnerabilities if using the same browser for a regular web surfing. You may want to create a separate browser profile / shortcut used just for local development to be safe.

***

### Change local files security policy in Chrome

Start Chrome executable with a command line flag:

```
chrome --allow-file-access-from-files
```

On Windows, the easiest is probably to create a special shortcut which has added flag (right-click on shortcut -> properties -> target).

### Change local files security policy in Firefox

1. Go to `about:config`
2. Find `security.fileuri.strict_origin_policy` parameter
3. Set it to `false`

***

### Run local server

The simplest probably is to use Python's built-in http server. 

If you have [Python](http://python.org/) installed, it should be enough to run this from a command line:

```bash
# Python 2.x
python -m SimpleHTTPServer
```

```bash
# Python 3.x
python -m http.server
```

This will serve files from the current directory at localhost under port 8000:

http://localhost:8000/

If you have Ruby installed, you can get the same result running this instead:

```bash
ruby -r webrick -e "s = WEBrick::HTTPServer.new(:Port => 8000, :DocumentRoot => Dir.pwd); trap('INT') { s.shutdown }; s.start"
```

Of course, you can use any other regular full-fledged web server like [Apache](http://www.apachefriends.org/en/xampp.html) or [nginx](http://nginx.org/).