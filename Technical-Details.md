# Description Window

This is a window with text processing capabilities. Used to show information about the game. It processes a compile-time string_view and writes an appropriate number of words based on the current line length, and how much space the description window has. This is actually an algorithm that is also used to show menu items description, and dynamically writes the characters into the specified window.

**Note**: *All the flags should appear in pairs, all the effects described here will be applied to the text between these two flags*

The following flags are supported by the processor:

- `\b` tries to write all the characters between two of these flags on one line. If the character's length exceeds maximum line length, an exception is thrown
- `\n` Fill the current line with spaces until the next line is reached. `ncurses` *does* support `\n` but writing it to the window will break other characters like the box around the window.
- `*` **Make it bold**
- `**` *Make it italic*
- `***` ***Make it bold and italic***

**Note**: Combining bold and italic separately is not supported (e.g. \*testing \*\*with\*\* combination\*)

# ESC Key

There was a problem with <ESC> key which had too much timeout. This problem was fixed using `ESCDELAY` curses global variable, by setting it to `10` milliseconds (the default was `1000` milliseconds).