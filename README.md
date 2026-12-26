This fork fixes iOS support on Obsidian v1.16.2. 

## Manual install on iOS

Download and unzip [the iOS package](./dist/obsidian-file-color-ios.zip). Move the extracted `obsidian-file-color` folder to **On My iPhone/iPad → a-Shell** in Files. In a-Shell, run `pickFolder`, select your Obsidian vault folder, then run the copy command. [a-Shell folder access](https://holzschu.github.io/a-Shell_iOS/changelog/)

```sh
mkdir -p .obsidian/plugins && cp -R ~/Documents/obsidian-file-color .obsidian/plugins/
```

You can also use a file browser that shows hidden folders to copy `obsidian-file-color` into `.obsidian/plugins` inside your vault. Reopen Obsidian and enable **File Color** under **Settings → Community plugins**.
