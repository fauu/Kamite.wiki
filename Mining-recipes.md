# Screenshot script (Linux/wlroots and Xorg)

The [`/fauu/Kamite/contrib/anki-screenshot.sh`](/contrib/anki-screenshot.sh) script (for
Linux/wlroots and Xorg) is convenient for enhancing mined cards with images. 
When executed, it uses an external program to take a screenshot of a
screen area (either user-selected or defined earlier), scales it down to a
configured size, converts it to the storage-efficient WebP format, and adds it
to the latest Anki card.

The script also takes an optional parameter whose value will be inserted into
the latest card’s Sentence field. This can be used to automatically update the
card with text present in Kamite. Below is a [config](#config) excerpt
illustrating how to achieve this.

```sh
commands {
  custom = [
    ${CUSTOM_COMMANDS.ankiScreenshot}
  ]
}

CUSTOM_COMMANDS {
  ankiScreenshot {
    symbol = ASS
    name = Anki screenshot
    command = ["/path/to/anki-screenshot.sh", "-s", "{effectiveText}"]
  }
}
```

This configuration will add a button labeled “ASS” to the command palette
that will execute the Anki Screenshot script, supplying it with Kamite’s
`effectiveText` (see
[Custom commands](https://github.com/fauu/Kamite/#custom-commands-launching-external-executables)).

See near the top of the script file for the list of required dependencies and
for the configuration options.