# Privacy of Philippine

**In short: your documents are not sent anywhere.** No account, no cloud, no telemetry, no advertising, no
automatic update.

## What the software sends over the Internet

Nothing, apart from the version check you ask for (below). At startup, the software cuts network access for its own
program.

When you click, and only then, the software may open another program: your email app (contact address), your browser
(web page) or the file explorer (folder of the copies or of the images to attach).

## Updates: only if you ask

The software never checks by itself whether a newer version exists. If you choose Menu > Version (or Menu > Versions and license… >
Check for updates), then "Check now", it connects to GitHub (api.github.com), and to nothing else, to read the number of the
latest published version. It sends the name and version of the software, like any request to a website; GitHub sees
your IP address. No document, name or recipient is sent. The connection is open for the time of this check,
then closed again.

## Word, OpenDocument and text files

For these files, the software asks Microsoft Word or LibreOffice, if installed on your computer, to convert them to
PDF. This conversion happens on your computer. Word and LibreOffice are separate programs with their own settings. Before handing them a document, the software removes from a copy the
outside links it recognises (attached template, linked image) or refuses the document; this precaution cannot
guarantee that they will never call the Internet. PDFs and photos use
neither Word nor LibreOffice.

## What is stored on your computer

| File | Content | How to delete it |
|---|---|---|
| `.philippine.json` (home folder) | appearance settings: color, opacity, size, theme, font, language | delete the file |
| Windows registry, `HKCU\Software\Anthony BELKACEM EI\Philippine` | license acceptance and dates of the installed versions | uninstall and answer "Yes" to the question about settings |

The watermark text is never saved in the settings. Philippine keeps no history of your copies: the one written by earlier versions is erased at first launch.
A converted Word or text document is kept
as a PDF, without watermark, in your account's temporary folder for the session; it is deleted on closing. If the program is
interrupted (crash, shutdown), what remains is deleted at its next start (after one day for leftovers of a version older than
1.4.2.a). Images copied to be attached to a message are deleted at a later start, at least one hour afterwards.

## Command line

The command line follows the same rules as the window (no network, same temporary files). Note: your
terminal may keep the commands you type in its own history, including recipient, purpose and file names. Clear it if
needed.

## Watermarked copies

The watermark is part of the image: it cannot be removed like a layer. The hidden information of the original file
(GPS position of a photo, device, author, title) is removed. The copy carries neither the publisher's name nor the
software's. Its suggested name is that of the original followed by `_filigrane`: you can change it when saving.

A watermark makes fraudulent reuse of a copy harder and more visible; it cannot prevent it in every case. Keep your
originals.

## Contact us (Menu › Contact us)

Philippine sends nothing by itself: the message is prepared in your mail program and you send it yourself. You can attach a short
technical summary with no personal data: the Philippine version and, in ranges, your system (Windows 10, 11, Linux, Mac), memory, number
of cores, screen width, language, theme and Word converter. It is written as a short code (for example `FG1-S2R4C3E3L1T2W1-V1.4.0`) and
the window shows what it means before sending. A bug report attaches a readable
report with it, shown in the window (versions, system, fonts, theme). A bug report can go without it; feedback cannot be sent without it, so that we can
interpret it. What you type is passed to the publisher to handle your message, and for that only. If you type your address, it is written
**in clear** in the message; if you attach the technical information, an encrypted copy also follows the code. The window tells you
before sending. Philippine never reads an address from anywhere else than this field (neither your Windows account nor your mail program).

## Contact

Anthony BELKACEM EI, 200 rue de la Croix Nivert, 75015 Paris, France. Questions: apps@ohtna.fr
