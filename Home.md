# Bem-vindo a wiki do projeto

## Testando Markdown

### Styling text

**This is bold text** This is not bold text

_This is italicized text_ This is not italicized text

~~This is strikethrough text~~ This is not strikethrough text

**This is bold text with _nested italicized_ text**

***This is all bold and italicized text***

This is a <sub>subscript</sub> text

This is a <sup>superscript</sup> text

### Quoting text

Text that it not a quote

> Text that is a quote

### Quoting code

Use `git status` to list all new or modified files that haven't yet been committed.

Some basic Git commands are:
```
git status
git add
git commit
```

### Links

This site was built using [GitHub Pages](https://pages.github.com/).

### Custom anchors

Some body text of this section.

<a name="my-custom-anchor-point"></a>
Some text I want to provide a direct link to, but whick doesn't have its own heading.

(... more content...)

[A link to that custom anchor](#my-custom-anchor-point)

### Lists

#### Unordered list
- Item 1
- Item 2
- Item 3

#### Ordered list
1. Item 1
2. Item 2
3. Item 3

#### Nested list
1. Item 1
2. Item 2
   - Sub item 1
   - Sub item 2
3. Item 3
   1. Sub item 1
   2. Sub item 2

### Task lists

- [x] First task
- [ ] Second task
- [x] Third task

### Uploading assets

#### Uploading an image

![app-icon](https://github.com/user-attachments/assets/bb7f91d2-3c27-4f8c-94d0-2704ac64c09b)

#### Uploading a pdf file

[Funcionalidades](https://github.com/user-attachments/files/17534704/Funcionalidades.pdf)

### Java code block

```Java
public class MyClass {
  private String field;

  public MyClass() {
    this.field = "Hello World!";
  }
}
```

### Json code block

```Json
{
  "prop1": "adfas"
  "prop2": "asçldfk"
}
```

### Collapsed sections

<details>

<summary>Tips for collapsed sections</summary>

### You can add a header

You can add text within a collapsed section.

You can add an image or a code block, too.

```rub
  puts "Hello World"
```

</details>

### Tables

| Command | Description |
| --- | --- |
| `git status` | List all _new or modified_ files |
| `git diff` | Show file differences that **haven't been** staged |
| `git commid` | Commit the changes stage |

| Left-aligned | Center-alignec | Right-aligned |
| :--- | :---: | ---: |
| git status | git status | git status |
| git diff | git diff | git diff |

## Documentação dos endpoints