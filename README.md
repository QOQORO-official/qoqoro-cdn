# QOQORO for your website

**A word processor with real pages, in your web page, with one `<script>` tag.**
Nothing to install and no server: it is WebAssembly and runs in the visitor's browser.

**[Try it in your browser](https://qoqoro-official.github.io/qoqoro-cdn/)**

```html
<script src="https://cdn.jsdelivr.net/gh/QOQORO-official/qoqoro-cdn@main/qoqoro.js"></script>
<div id="notes" style="height:100vh"></div>
<script>QOQORO.mount('#notes', { mode: 'editor' });</script>
```

> **Looking for the app?** QOQORO for **Windows, Linux and Android**, and the server for all your devices, are in
> **[QOQORO-official/qoqoro](https://github.com/QOQORO-official/qoqoro)**. Its plugins, with their Luau code, are in
> [qoqoro-plugins](https://github.com/QOQORO-official/qoqoro-plugins).

## What you can embed

| `mode` | What your visitors get | Needs |
|---|---|---|
| `editor` | QoWrite, the word processor | nothing |
| `sheet` | QoqoroSheet, the spreadsheet: `.xlsx`, `.csv`, charts, Luau programs | nothing |
| `workspace` | the files of a QOQORO server: notes, slides, diagrams, spreadsheets | [a QOQORO server](https://github.com/QOQORO-official/qoqoro#server-on-linux) |

The editor has pages with margins, headers and footers, tables, pictures and text boxes with text around them, equations,
handwriting and stickers, buttons that run small programs, Japanese and right-to-left text, themes, and layouts for
computer, tablet and phone.

## The editor

```html
<script src="https://cdn.jsdelivr.net/gh/QOQORO-official/qoqoro-cdn@main/qoqoro.js"></script>
<div id="notes" style="height:100vh"></div>
<script type="module">
  const editor = QOQORO.mount('#notes', {
    mode: 'editor',
    filename: 'report.qnote',     // the name when a visitor presses Save
    // document: '<?xml …?><qnote …>…</qnote>',   // or the address of a .qnote file
    // height: '600px',           // 100% of the element when left out
  });
  await editor.ready;

  const xml = await editor.save();   // the document, as text you can keep anywhere
  await editor.load(xml);            // put a document in (text or an address)
  // editor.destroy();               // take the editor off the page
</script>
```

**Save** in the editor downloads the note as a `.qnote` file, **Open** reads one from the computer. To keep notes in your
own database, use `editor.save()` and store the text it gives you.

## The spreadsheet

```html
<script src="https://cdn.jsdelivr.net/gh/QOQORO-official/qoqoro-cdn@main/qoqoro.js"></script>
<div id="sheet" style="height:100vh"></div>
<script type="module">
  const sheet = QOQORO.mount('#sheet', { mode: 'sheet' });
  await sheet.ready;
  await sheet.load('https://example.com/data.xlsx');   // an address that allows your site, a Blob, a File or an ArrayBuffer
</script>
```

With a QOQORO server the sheet opens a file of the vault and saves it back:

```js
const sheet = QOQORO.mount('#sheet', { mode: 'sheet', server: 'https://notes.example.com', path: 'data/gas.xlsx' });
sheet.open('data/other.csv');
sheet.save();
```

## The workspace

```js
QOQORO.mount('#notes', { mode: 'workspace', server: 'https://notes.example.com' });
```

The visitor signs in to your server and sees its folders and files. The server must know your site: put its address into
`QNOTE_CORS_ORIGINS` ([how](https://github.com/QOQORO-official/qoqoro/blob/main/docs/server.md#settings)). An `https`
page can only use an `https` server.

## Programs in Luau

```html
<script src="https://cdn.jsdelivr.net/gh/QOQORO-official/qoqoro-cdn@main/qoqoro.js"></script>
<script src="https://cdn.jsdelivr.net/gh/QOQORO-official/qoqoro-cdn@main/qoqoro-luau.js"></script>
<div id="notes" style="height:100vh"></div>
<script type="module">
  const editor = QOQORO.mount('#notes', { mode: 'editor' });
  await editor.ready;

  const result = await QOQORO.luau.run(`
    Selection:InsertHeading("Summary", wdStyleHeading2)
    for index, paragraph in ActiveDocument.Paragraphs do
      Selection:TypeText(\`{index}: {paragraph.Text}\n\`)
    end
  `);
  // { ok: true, applied: true, status: '…', output: [...] }

  await QOQORO.luau.run('print(#ActiveDocument.Paragraphs)', { apply: false });   // only look, change nothing
</script>
```

[Luau](https://luau.org) with the objects you know from Word: `ActiveDocument`, `Selection`, `Paragraphs`, `Tables`. A
program is one step for Undo and cannot reach the network, the computer or your page. Longer programs to read and copy
are in [qoqoro-plugins](https://github.com/QOQORO-official/qoqoro-plugins).

## Reference

```ts
QOQORO.mount(target, options)  // → handle; target: an element or a selector
QOQORO.EMPTY_DOCUMENT          // an empty note
QOQORO.version, QOQORO.base    // the version, and where it was loaded from

handle.ready                   // Promise<handle>
handle.iframe                  // the frame, for its size or focus
handle.mode                    // 'editor' | 'sheet' | 'workspace'
handle.destroy()

// editor
handle.load(textOrAddress)     // Promise
handle.save()                  // Promise<string>
// sheet
handle.load(addressOrBlob, name?)   // without a server
handle.open(path), handle.save()    // with a server
// with qoqoro-luau.js
QOQORO.luau.run(source, { apply?: boolean, path?: string })
```

## What is different from the app

An embedded editor works on its own, so what needs a server or a page of its own is not there: QOQORO Maid, plugins,
diagrams and spreadsheets inside a note, and the PDF reader. The [apps](https://github.com/QOQORO-official/qoqoro) have
all of it.

## Versions

`@main` is always the newest version; browsers may keep `qoqoro.js` for up to a week. To stay on one version, use a commit:

```html
<script src="https://cdn.jsdelivr.net/gh/QOQORO-official/qoqoro-cdn@<commit>/qoqoro.js"></script>
```

The files belong together: never mix files of two versions. You can also copy the whole folder to your own web space.

## Browsers

Tested with current Chrome and Edge, on computers and Android. Other current browsers with WebAssembly should work.

## License

Free to use under the [Apache License 2.0](LICENSE). Fonts and libraries of others:
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
