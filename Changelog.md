### next release

- [ ] maybe some other stuff currently in _flux_ :)
- [ ] revamped UI (work in progress by @tonyarnold)
- [ ] split/join lines with optional configurable separator (spaces by default)
- [x] smarter code snippets (@author, @clipboard, @cursor, @date, @time expansions)
- [x] actions supporting additional input arguments (example: duplicate line `n` times where `n` is a user defined value
- [x] Keyboard driven column mode selection (__experimental__)  
- [x] Keyboard driven non-contiguous selections  
`SaveSelection` `LoadSelection` and `ClearSelection` can be used to mark/unmark non-contiguous blocks of text which can then be selected and operated on with other actions that operate on text
- [x] `XCSurroundLineWithTextSnippetAction` apply a pasteboard snippet to each line of the selection
- [x] `XCAddPrefixToTextAction` and `XCAddSuffixToTextAction` applies a prefix/suffix to the text selection (supports multiple non-contiguous selections, applying the substitution to each one of them)

###v0.2 (2015-03-20)

- [x] `CopyActiveDocumentDirectoryAction` and `CopyActiveDocumentFilePathAction` generate notification center alerts on execution (experimental - may end up being too spammy) 
- [x] `OpenActiveDocumentDirectoryInTerminalAction`
- [x] `CopyActiveDocumentDirectoryAction`
- [x] `CopyActiveDocumentFilePathAction`
- [x] `TrimWhitespaceAction`
- [x] `DeleteBlankLinesAction`
- [x] `SurroundWith` NSString with format template `[NSString stringWithFormat:...]` template
- [x] `SurroundWith` code block template `/* ... *`
- [x] Special hotkey support to present/dismiss the action bar (double press `CMD`)
- [x] Special hotkey support to repeat the last action (double press `ALT`)

* [FIX] Window positioning issues

###0.1 (2015-03-18)

* First public release