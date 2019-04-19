# Olive Internationalization

## Creating and Submitting a Translation

Follow these steps to create your own translation of Olive.

1. You'll need Qt's language tools. Specifically Qt Linguist (`linguist`) and `lupdate`. These can be acquired in many ways depending on your platform (For convenience: [Windows](https://github.com/thurask/Qt-Linguist/releases), [Ubuntu/Mint](https://packages.ubuntu.com/trusty/qttools5-dev-tools), [Debian](https://packages.debian.org/stretch/qttools5-dev-tools), [Arch](https://wiki.archlinux.org/index.php/qt#Tools)).

2. Get a copy of the Olive Git repository. This can be by cloning/forking if you're familiar with Git, or simply downloading a ZIP and extracting if you aren't.

3. In a command line, browse to the Olive source code run `qmake` and then `lupdate` to generate a new language file for you to edit:

```
qmake
```
If the command line spits out something along the lines of 'qmake' No such file or directory. You will have to download Qt from [here](https://www.qt.io/download) and run the command again.

```
lupdate olive.pro -ts <ts-file>
```

`<ts-file>` is the resulting translation file that you'll be editing. It can be anything, but generally follows the pattern of `olive-LANGUAGE.ts` using [ISO 639-1 codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) (e.g. `olive-de.ts` for German).

4. Use Qt Linguist (`linguist`) to translate the TS file created above. After opening the TS file, Linguist will display all visible strings in Olive so you can provide a translation for each one. The default target language for a TS file is not always correct, so you may need to set it manually with Edit > Translation File Settings.

5. While translating, you can test your translation in Olive. Firstly, you'll need to convert the TS file into a QM file (essentially a more optimized version of the TS file that can be loaded at runtime). To do this, run the following command:

```
lrelease <ts-file> -qm <qm-file>
```

`<ts-file>` is the TS file you're currently working on and `<qm-file>` is the filename of the QM file you wish to generate. Like `lupdate`, `lrelease` should come with Qt Linguist automatically.

After generating a QM file, you can set Olive to load it by running it from command line with the following parameter:

```
olive-editor --translation <qm-file>
```

This will tell Olive to load your translation for that session instead of whatever is configured.

6. Once you've finished translating the file, that's it! It can be folded into the Olive project. The preferred method of doing this is using a Git pull request, however filing an issue with the TS file attached is also acceptable.