## Example #1
Downloads PuTTY portable to the current directory.

```coffee
endl.page('http://portableapps.com/apps/internet/putty_portable')
  .find('a.download-link')
  .then (container) ->
    container.download( filenameMode: { predefined: 'putty_portable.exe' })
```

If you do `page()` after *find* or *findXpath*, it will create a new *Extractor* instance with `href` attribute of the first element from the first page as the first argument. (If you want to select another element, use `index()`)

If you do `download()` after *find* or *findXpath*, it will automatically download `href` attribute of the first element.

## Example #2
Downloads Lame for Windows and installs it silently.

```coffee
endl.page('http://lame.buanzo.org/')
  .find('a[href^="http://lame.buanzo.org/Lame_"]')
  .then (container) ->
    container.download(
      pageUrlAsReferrer: true
      directory: './downloads'
      filenameMode: { urlBasename: true }
    )
    .execute(['/VERYSILENT', '/NORESTART', '/LOG'])
```

[Thanks to this blog for providing the arguments for silent install.](http://practicalschooltech.blogspot.com.tr/2013/11/silently-installing-audacity-and-lame.html)

## Example #3
Downloads Request (NodeJS module) and change directory of ZIP to `request-master`, extract all JS files to `./unzip`.

```coffee
endl.file('https://github.com/request/request/archive/master.zip')
  .download(pageUrlAsReferrer: true, filenameMode: { contentDisposition: true })
  .extract(to: './unzip', cd: 'request-master', fileGlob: '*.js', maintainEntryPath: false)
```

## Example #4 (JSON)
This is just an example, you can use *YAML* too.

Create a file named `test.json`

```json
{
  "url": "http://www.mp3tag.de/en/download.html",
  "find": "div.download a",
  "filenameMode": ["urlBasename", "contentType"]
}
```

Require `endl` and parse it with `endl.load()`

```coffee
endl.load 'test.json'
```

Or just pass the JavaScript object:

```coffee
endl.load JSON.parse fs.readFileSync 'test.json'
```