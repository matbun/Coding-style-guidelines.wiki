## Tools 

Also markdown linters are really useful though!
To have a good documentation.
 
**For Sublime Text**:
 
* SublimeLinter-mdl (Markdown linter)
* Spell checker: `F6` key

**For VS code**:

To render markdown press `ctrl + K, V`

* Markdown linter: https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint
* Spell checker: https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker
* Footnotes support: https://marketplace.visualstudio.com/items?itemName=bierner.markdown-footnotes
* `.md` to `.pdf`: https://marketplace.visualstudio.com/items?itemName=yzane.markdown-pdf

## Fenced code section
Always specify the language: python, bash, markdown...

````markdown
```language
[some code]
```
````

Bash:

```bash
#!/bin/bash
echo "Definitely not a safe script"
sudo rm -rf /
```

Python:

```python
answer = ('Ten for that? You must be mad!' if does_not_haggle(brian)
           else "It's worth ten if it's worth a shekel.")
```

## Footnotes

```markdown
## A section

This is some text with a footnote[^note1]. Some other text.

## References

[^note1]: This is the content of the footnote.
```

## Anchor links to headers

```markdown
# Main title

## 1. First subtitle

## 2. Second subtitle

### 2.1 A subsubtitle

### 2.2 Another subsubtitle

As I have previously state in [First section](#1-first-subtitle),
it is possible to insert anchor links in Markdown.
Also consider what I have said in the [first subsubtitle](#21-a-subsubtitle).
```