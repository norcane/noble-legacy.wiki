Each *noble* installation is configured via two different mechanisms. The *noble* itself is configured using the configuration keys placed in the standard *Play's* `application.conf` file. However, configuration of blog itself is stored in *blog storage* specific format. For example the bundled *Git blog storage* uses the *YAML* file `_config.yml`, stored in the root of the *Git* repository. It may appear confusing, but imagine some *blog storage* implementation that uses database instead of *Git*. In that case, it would be more natural to have the blog configuration stored in some database table, rather than in file. If you use the bundled *Git blog storage* implementation, see the [[Git blog storage]] chapter for details about configuring your blog.

As mentioned above, *Noble* itself is configured in the same way as any *Play* application, i.e. using the `application.conf` file. This configuration file uses the [Typesafe Config][typesafe-config] mechanism, please see the link first if you aren't familiar with it.

## Example configuration

Let's describe the *noble* configuration on following example configuration, used in bundled *Minimal* example blog (you can see the full file [here][application-conf]):

```
com.norcane.noble {

  ## Available blogs configuration.
  blogs {

    ## Configuration of example blog, called 'minimal'. This blog name is just internal, so it can
    ## be anything you want.
    minimal {

      ## The path of the blog, should start with leading slash and should not end with trailing
      ## slash. This path will be relative to the path that the blogs router is set to using the
      ## 'routes' file.
      path = ""

      ## The reload token is used to authenticate the blog reload requests. If not defined, blog
      ## reloading functionality is disabled.
      reloadToken = "4a264cab-321f-4e87-8bf3-4358d9c0dd9f"

      ## This is the configuration of blog files storage, noble application is designed to support
      ## multiple different storages in pluggable way.
      storage {

        ## This example blog uses Git repository as its file storage.
        type = "git"

        ## This is the configuration of the selected storage type. For different storage types, the
        ## content of this configuration may vary.
        config {

          ## Path to the Git repository. The repository must be already cloned and available on the
          ## filesystem.
          repoPath = "."

          ## (Optional) The path within the Git repository where to serve the blog from. If not
          ## specified, Git repository root will be used.
          blogPath = "examples/minimal/blog/"

          ## The Git branch to read the blog from.
          branch = "master"
        }
      }
    }
  }
}
```

As you can see above, all *noble* configuration is defined within the `com.norcane.noble.blogs` namespace. Each configuration block inside represents configuration of single blog instance, where the key specifies the unique blog name (*minimal* here). See the table below for full list of available options and their description.

## List of available options
Each configuration key below expects to be prefixed with the `com.norcane.noble.blogs` namespace, which is omitted for better readability.

Key | Required | Description
--- | --- | ---
`<name>` | yes | Root configuration block for the single blog instance, where the `<name>` represents the unique blog name (used as ID internally)
`<name>.path` | yes | The path of the blog relative to the *noble* root context. E.g. if you set the path of *NobleRouter* in `routes` file to `/blog` and `path` to `minimal`, your blog will be served at `/blog/minimal` URI.
`<name>.reloadToken` | no | Unique token used to authorize blog reloading request. For more details about this feature, see the [[Exposed endpoints overview]] chapter.
`<name>.storage` | yes | This configuration block describes the storage, from which blog content is served.
`<name>.storage.type` | yes | Specifies the unique name of the *blog storage* type used. The bundled *Git* storage uses the `git` type. See the [[Implementing custom blog storage]] chapter for more details.
`<name>.storage.config` | yes | Represents configuration block, specific for selected *blog storage*. For options available for the bundled *Git* storage, see the [[Git blog storage]] chapter.


[typesafe-config]: https://github.com/typesafehub/config
[application-conf]: https://github.com/norcane/noble/blob/master/examples/minimal/conf/application.conf
