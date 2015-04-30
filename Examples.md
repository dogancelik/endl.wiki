## Example #1
Downloads PuTTY portable to the current directory.

```coffee
endl.page('http://portableapps.com/apps/internet/putty_portable')
  .find('.sf-download a')
  .page(pageUrlAsReferrer: true)
  .find('.direct-download')
  .download(pageUrlAsReferrer: true, filenameMode: { urlBasename: true })
```

If you do `load()` after *find* or *findXpath*, it will automatically load `href` attribute of the first element. (If you want to select another element, use `index()`)

If you do `download()` after *find* or *findXpath*, it will automatically download `href` attribute of the first element.

## Example #2
Downloads Lame for Windows and installs it silently.

```coffee
extractor.page('http://lame.buanzo.org/')
  .find('a[href^="http://lame.buanzo.org/Lame_"]')
  .download(
    pageUrlAsReferrer: true
    fileDirectory: './downloads'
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

## Example #4 (CSON)
This is just an example, you can use *JSON* too.

This example will download multiple files. It will extract the first item. It will install the second item.

```cson
[
  {
    url: 'http://www.mp3tag.de/en/download.html'
    find: 'div.download a'
    filenameMode: ['urlBasename', 'contentType']
  }
  {
    url: 'http://slimerjs.org/download.html'
    find: 'a.btn'
    findIndex: 4,
    filename: 'slimerjs.zip'
    extract:
      to: 'C:/slimerjs',
      cdRegex: '^slimerjs'
      fileGlob: '*.png'
      maintainEntryPath: false
  }
  {
    download: 'http://rammichael.com/downloads/7tt_setup.exe'
    execute: ['/S']
  }
]
```

To use CSON in *endl* (if your CSON filename is `test.cson`):
```
endl l test.cson
```
or in `.js` or `.coffee` script:
```coffee
endl = require 'endl'

endl.load('test.cson')
```