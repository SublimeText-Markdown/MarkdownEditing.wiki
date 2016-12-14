# Tips and Tricks

* Sublime Text has a _Distraction Free_ mode which is great with Markdown writing. Key binding for it: <kbd>Shift</kbd> <kbd>F11</kbd> on Windows/Linux, <kbd>⌘</kbd> <kbd>Ctrl</kbd> <kbd>Shift</kbd> <kbd>F</kbd> on Mac OS X.
* See [this excellent list][macstories] on Macstories for more tips and tricks.


# Complementary Packages

MarkdownEditing plays well with others. Below are multiple Sublime Text packages and apps which work well in tandem with MarkdownEditing.

* [OpenUrl][]: Markdown files usually contains URLs. If you want to open URLs under the cursor with a keybinding, you may want to install OpenUrl plugin. It will work on local files, too.

* [TypeWriter][]: TypeWriter provides a typewriter like writing environment. Excerpt from its homepage:

    > __Typewriter Typing__ disables your cursor keys and all bindings that move the cursor and/or select text, leaving you only with letters, numbers, symbols, <kbd>Backspace</kbd>, <kbd>Delete</kbd> and <kbd>Enter</kbd>.

* [FullScreenStatus][]: If you install FullScreenStatus plugin, MarkdownEditing will provide an extra functionality for Distraction Free mode. When you switch to Distraction Free mode, your current line will always be vertically centered as you edit. You can enable this functionality for normal mode, too, via settings.

## Syntax aides

* [SublimeTableEditor]: Makes table editing a much more pleasant experience. Several table formats are supported.

## Previewers

Although MarkdownEditing doesn't include previewing functionality there are many ways of including this in Sublime Text.

### OS agnostic

* [OmniMarkupPreviewer]: Opens up a browser window with a preview of the formatted document. Custom CSS can be used by modifying [here](https://github.com/timonwong/OmniMarkupPreviewer/tree/master/public). As you continue to edit markdown file, browser tab will automatically update. It doesn't require saving the file.

### Mac OS X

#### Marked

[Marked]: “Pick your favorite editor: Marked's flexible Markdown preview will show you the final output of your document as you work, and its writing tools make your life easier from concept to publish.”

* The [Marked Bonus Pack] includes a build system for [Marked].
* [sublime-text-2-marked] package avoids using build (and therefore avoids stealing <kbd>Ctrl</kbd> <kbd>B</kbd> on Windows).

### Windows

#### MarkdownBuddy

In the flavor of Marked, but for windows, [Markdown Buddy] is an overlay that you point at a file, and it will show you the formatting of your document as you work.

## Other Markdown-related packges

https://packagecontrol.io/search/markdown

[Markdown Buddy]: http://thinkshui.net/software/markdownbuddy/
[Marked]: http://markedapp.com/
[Marked Bonus Pack]: http://support.markedapp.com/kb/how-to-tips-and-tricks/marked-bonus-pack-scripts-commands-and-bundles
[sublime-text-2-marked]: https://github.com/jocelynmallon/sublime-text-2-marked
[SublimeTableEditor]: https://github.com/vkocubinsky/SublimeTableEditor
[OmniMarkupPreviewer]: https://github.com/timonwong/OmniMarkupPreviewer
[TypeWriter]: https://github.com/alehandrof/Typewriter
[macstories]: http://www.macstories.net/roundups/sublime-text-2-and-markdown-tips-tricks-and-links/
[FullScreenStatus]: https://github.com/maliayas/SublimeText_FullScreenStatus
[OpenUrl]: https://github.com/noahcoad/open-url