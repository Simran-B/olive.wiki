# Olive Internationalization

## Creating and Submitting a Translation

Follow these steps to create your own translation of Olive.

1. You'll need Qt's language tools. Specifically Qt Linguist (`linguist`) and `lupdate`. These can be acquired in many ways depending on your platform (For convenience: [Windows](https://github.com/thurask/Qt-Linguist/releases), [Ubuntu/Mint](https://packages.ubuntu.com/trusty/qttools5-dev-tools), [Debian](https://packages.debian.org/stretch/qttools5-dev-tools), [Arch](https://wiki.archlinux.org/index.php/qt#Tools)).

2. Get a copy of the Olive Git repository. This can be by cloning/forking if you're familiar with Git, or simply downloading a ZIP and extracting if you aren't.

3. In a command line, browse to the Olive source code and run `lupdate` to generate a new language file for you to edit:

```
lupdate olive.pro -ts <ts-file>
```

`<ts-file>` is the resulting translation file that you'll be editing. It can be anything, but generally follows the pattern of `olive-LANGUAGE.ts` using [ISO 639-1 codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) (e.g. `olive-de.ts` for German).

4. Use Qt Linguist (`linguist`) to translate the TS file created above. After opening the TS file, Linguist will display all visible strings in Olive so you can provide a translation for each one. The default target language for a TS file is not always correct, so you may need to set it manually with Edit > Translation File Settings.

5. Once you've finished translating the file, that's it! It can be folded into the Olive project. The preferred method of doing this is using a Git pull request, however filing an issue with the TS file attached is also acceptable.

## Side-note

You could edit the `olive.pro` file in the text editor of your choice by adding a line after the `TRANSLATIONS += \` line in the file which contains the name of your new language file and simply running `lupdate olive.pro`.

### Exempli gratia (e.g.)

If you wanted to add a Turkish language file to work on it, you would open `olive.pro` up, find the `TRANSLATIONS += \` line in the file, put a backslash after the last language file line (`olive_sr.ts` -> `olive_sr.ts \` as an example), type `olive_tr.ts` in the line below, save your changes, run `lupdate olive.pro` and start working when you have the time if not right away.

*You can track the progress of the Bosnian and Serbian translations [here](https://github.com/elsandosgrande/olive/projects/1).*