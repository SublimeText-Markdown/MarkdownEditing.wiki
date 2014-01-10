# Complementary Packages

MarkdownEditing plays well with others. Below are multiple Sublime Text packages and apps which work well in tandem with MarkdownEditing.

## Syntax aides

* [SublimeTableEditor] makes table editing a much more pleasant experience. Several table formats are supported.
* [TypeWriter] provides a typewriter like writing environment. Excerpt from its homepage:

> __Typewriter Typing__ disables your cursor keys and all bindings that move the cursor and/or select text, leaving you only with letters, numbers, symbols, <kbd>Backspace</kbd>, <kbd>Delete</kbd> and <kbd>Enter</kbd>.

## Previewers

Although MarkdownEditing doesn't include previewing functionality there are many ways of including this in Sublime Text.

### OS agnostic

* [OmniMarkupPreviewer] opens up a browser window with a preview of the formatted document. Custom CSS can be used by modifying [here](https://github.com/timonwong/OmniMarkupPreviewer/tree/master/public). As you continue to edit markdown file, browser tab will automatically update. It doesn't require saving the file.

### Mac OS X

#### Marked

[Marked]: “Pick your favorite editor: Marked's flexible Markdown preview will show you the final output of your document as you work, and its writing tools make your life easier from concept to publish.”

* The [Marked Bonus Pack] includes a build system for [Marked].
* [sublime-text-2-marked] package avoids using build (and therefore avoids stealing <kbd>Ctrl</kbd> <kbd>B</kbd> on Windows).


[Marked]: http://markedapp.com/
[Marked Bonus Pack]: http://support.markedapp.com/kb/how-to-tips-and-tricks/marked-bonus-pack-scripts-commands-and-bundles
[sublime-text-2-marked]: https://github.com/jocelynmallon/sublime-text-2-marked
[SublimeTableEditor]: https://github.com/vkocubinsky/SublimeTableEditor
[OmniMarkupPreviewer]: https://github.com/timonwong/OmniMarkupPreviewer
[TypeWriter]: https://github.com/alehandrof/Typewriter