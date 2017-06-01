*Format support* in *noble* is the implementation of particular format support, that can be used for *blog posts* and *static pages* content. By default, *noble* comes with the *Markdown format support* bundled, that allows you to use the [Markdown][markdown] format. This particular implementation uses the *noble's* [MarkdownService][markdown-service] and its configuration can be customized, as shown later in this chapter.

## How to use this format support?
Depending on the *blog storage* you use, you must set the format of your *blog post* or *static page* to `md`. If you use the bundled [[Git blog storage]], just save your file with the `.md` file extension and you're ready to go.

## Blog post file structure
*Markdown* formatted *blog post* consists of two parts, the [Yaml][yaml] *front matter* and *Markdown* content itself. The *front matter* is delimited by the `---` lines and contains the *blog post* metadata, such the author, tags, title, etc. You can see the example blog post below:


```markdown
---
title: Test blog post title     # Blog post title
author: john.smith              # Must be the nickname of author defined in _config.yml
date: 2016-07-27                # Optional. If not specified, taken from file name.
tags: noble blog norcane        # Use + instead of spaces for multi word tags (e.g. foo+bar)
---

Hello world!

Inline image below:

![blue box image](@@assets@@/images/bluebox.png)

```

Note the `@@assets@@` string. This is the *placeholder* and *noble* currently support only this one, but support for configurable set of own placeholders is planned. Use this one every time you want to link some *blog asset*, *noble* will automatically replace it with proper address.

Here is the list of all *front matter* properties:

Key | Required | Description
--- | --- | ---
`title` | No | The title of the blog post. If you don't specify any, the blog post title passed from the *blog storage* is used (e.g. the `blog post permalink` filename path when the [[Git blog storage]] is used).
` author` | Yes | Unique ID of the blog post author. For this ID, author configuration must be present in the *blog configuration* (e.g. `authors` section in the `_config.yml` file when the [[Git blog storage]] is used).
`date` | No | Date when the blog post was published, in format `yyyy-MM-dd`. If you don't specify any, the date passed from the *blog storage* is used (e.g. the `yyyy-MM-dd` filename part when the [[Git blog storage]] is used).
`tags` | Yes | List of tags, separated with spaces. If you need to use tag containing space, use the `+` plus sign instead (i.e. `foo+bar` instead of `foo bar`).

## Static page file structure
Structure of the *static page* is similar to the *blog post*. You can see the example of static page below:

```markdown
---
title: Test static page
permalink: test-static-page
---

This is the testing *static page*
```

Below is the list of all available *front matter* properties:

Key | Required | Description
--- | --- | ---
`title` | No | The title of the static page. If you don't specify any, the static page title passed from the *blog storage* is used (e.g. the static page filename when the [[Git blog storage]] is used).
`permalink` | No | The permalink used (used as the part of the URL). If you don't specify any, the static page permalink passed from the *blog storage* is used (e.g. the static page filename when the [[Git blog storage]] is used).

## Configuring Markdown parser
The default implementation of `MarkdownService`, [FlexmarkMarkdownService][flexmark-service] bundled with *noble* uses the [flexmark-java][flexmark] *Markdown* library. We respect that the choice of the default configuration options, or even of this library doesn't need to fit anyone. For that reason, you can override the configuration of the *flexmark-java* or use another *Markdown* library.

> Please note that is is more advanced topic and requires some knowledge of *noble* modular architecture. Refer the [[Modular architecture]] chapter for more details.

Below is the list of steps to achieve this:

1. **Implement the MarkdownService**  
   You can either extend the `FlexmarkMarkdownService` to override the *flexmark* configuration, or roll your own implementation to use different *Markdown* parser.
1. **Override the default MarkdownService implementation**
   In order to register your implementation, you must override the default one in your *Noble module* (see the [[Modular architecture]] chapter for more details about this topic):

   ```scala
   overrideBinding[MarkdownService].to[MyMarkdownService]
   ```

[flexmark]: https://github.com/vsch/flexmark-java
[flexmark-service]: https://github.com/norcane/noble/blob/master/app/com/norcane/noble/services/impl/FlexmarkMarkdownService.scala
[guice-module]: https://github.com/google/guice/wiki/GettingStarted
[markdown]: https://en.wikipedia.org/wiki/Markdown
[markdown-service]: https://github.com/norcane/noble/blob/master/app/com/norcane/noble/services/MarkdownService.scala
[yaml]: http://yaml.org
