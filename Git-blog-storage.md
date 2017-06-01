In general *noble blog storage* is the physical storage, from which the blog content (i.e. posts, static pages and assets) is served. It may be implemented to use various backends, such as *database*, *DMS* or *Git*. *Noble* comes with *Git blog storage* implementation bundled, that uses the *Git* as a versioned storage for your blog content. If you are interested in more technical details and tutorial how to implement own *blog storage*, see the chapter [[Implementing custom blog storage]].

Note that the *Git blog storage* cannot clone the repository, it requires already cloned one placed somewhere on filesystem. This implementation also only reads files already committed to the repository, all uncommitted files and changes will be ignored.

## Reloading blog on Git changes
If you enabled the *reloading* functionality (by setting the `reloadToken` key - see [[Configuring noble]]) and you perform the reload using the reloading endpoint (see [[Exposed endpoints overview]]), this implementation will automatically fetch all new *Git* commits from the *remote origin* and forces the blog reload, so you don't need to perform these steps manually.

## Storage configuration
If you want to use the *Git blog storage* for your blog, you must properly set the keys in  `application.conf` file under the `com.norcane.noble.blogs.<blogName>.storage` namespace (see chapter [[Configuring noble]] for more details). Below is the snippet of example configuration (as used in [Minimal example blog][minimal-conf]):

```
## This is the configuration snippet, that should be normally located under the
## 'com.norcane.noble.blogs.<blogName>' namespace.
storage {

  ## Git blog storage uses the type 'git'.
  type = "git"

  ## This block configures the Git blog storage options. See the full list below.
  config {

    ## Path to the cloned Git repository on the filesystem.
    repoPath = "/path/to/git/repo"

    ## (Optional) The path within the Git repository where to serve the blog
    from. If not specified, Git repository root will be used.
    blogPath = "examples/minimal/blog/"

    ## (Optional) Name of the remote to fetch from. If not set, no updates will
    ## be fetched during reload.
    remote = "origin"

    ## The Git branch to read the blog from.
    branch = "master"
  }
}
```

List of all storage configuration options is below. All key names assume the `com.norcane.noble.blogs.<blogName>.storage.config` prefix, which is omitted for better readability.

Key | Required | Description
--- | --- | ---
`repoPath` | Yes | Path to the cloned Git repository on the filesystem.
`branch` | Yes | The *Git* branch to read the blog from.
`blogPath` | No | The path within the Git repository where to serve the blog from. This is primarily handy when you need to use single *Git* repository for more blogs. If not specified, the repository root is used.
`remote` | No | Name of the remote used to fetch the updates. If not set, no updates will be fetched during the blog reload.

## Storage structure
Each blog served using the *Git blog storage* uses the *Git repository*. The structure of the repository is similar to [jekyll][jekyll-home] and is illustrated with description on the tree view below:

```
git/repo/root/
├── _assets                            ## directory that contains all blog assets
│   └── images
│       ├── avatars
│       │   └── john-smith.jpg
│       └── bluebox.png
├── _config.yml                        ## main blog configuration YAML file
├── _posts                             ## directory that contains all blog posts
│    └── 2016-07-27-test-blog-post.md  
├── _pages                             ## directors that contains static pages
     └── static-page-example.md
```

Note the blog posts filename. The filename syntax is similar to the one used in [jekyll][jekyll-home] and is following:

```
yyyy-MM-dd-blog-post-permalink.format
```

Where:
- `yyyy` is the year when the blog post was published
- `MM` is the month when the blog post was published (as two digits of range `01-12`)
- `dd` is the day of the month when the blog post was published (as two digits of range `01-31`)
- `blog-post-permalink` is the unique name (permalink) of the blog post, which consist of words separated by dashes
- `format` specifies the format used. You can use different format for each blog post. For each  format name, the corresponding *format support* must be defined. *Noble* comes with bundled *Markdown format support*, to use it, just use the `md` as the file extension. For more details, please see the [[Markdown format support]] chapter.

## Blog configuration file
Similarly as the configuration placed in `application.conf` configures the *noble* itself, the `_config.yml` file contains the configuration of the blog itself (and optional configuration for the theme used). Below is the example blog configuration, same as used for the *Minimal* example blog [_config.yml][minimal-yaml], that contains some configuration for the [[Humane theme]].

```yaml
## Title of the blog
title: Minimal test blog

## Subtitle of the blog (optional)
subtitle: based on the Humane theme

## Name of used blog theme. This uses the default bundled theme called 'humane'
theme: humane

## Blog copyright info (optional)
copyright: Copyright © 2016-2017 John Smith

## Blog authors (at least one author per blog must be defined)
authors:

  ## Author with unique nickname 'john.smith'
  john.smith:

    ## Real name of the author
    name: John Smith

    ## Path to the author avatar/portrait image (optional)
    avatar: images/avatars/john-smith.jpg

    ## Path to the static page with more info about author (optional, Humane theme specific)
    about-page: john-smith

    ## Short biography of the author (optional)
    biography: >
      Here belongs short author biography. Some themes may provide support for some formatting
      options, for example the *Humane* theme allows to format biography using the *Markdown*
      format.
```

Below is the list of available configuration keys:

Key | Required | Description
--- | --- | ---
`title` | Yes | The blog title. Used for example as main heading and browser page title.
`subtitle` | No | The blog subtitle. Can be used for example in theme as a second heading.
`copyright` | No | Blog copyright info.
`authors` | Yes | This configuration block contains list of all blog authors. Each author must be identified by the unique ID (`john.smith` above). This ID is then used in individual blog posts to pair the correct author to it.
`authors.<authorId>.name` | Yes | Real name of the author, identified by his/her `authorId`.
`authors.<authorId>.avatar` | No | Path to the author's avatar (e.g. author's portrait), as a relative path to file saved in blog assets.
`authors.<authorId>.biography` | No | Short author biography.

Selected *blog theme* may require to specify one or more theme-specific properties. See the [[Humane theme]] chapter to see the list of *Humane theme* properties.

[minimal-conf]: https://github.com/norcane/noble/blob/master/examples/minimal/conf/application.conf
[minimal-yaml]: https://github.com/norcane/noble/blob/master/examples/minimal/blog/_config.yml
[jekyll-home]: https://jekyllrb.com
