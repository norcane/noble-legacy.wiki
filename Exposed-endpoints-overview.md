This chapter provides overview of all addresses that are accessible via the web browser and served by *noble*.

## What is my blog URL?
Each configured blog instance is served at following URL:

```
<protocol>://<host>:<port>/<nobleRoot>/<blogRoot>
```

Let's say that our example blog runs at following URL:

```
http://localhost:9000/blogs/myBlog
```

In this case, the `localhost:9000` address is the default address of any *Play* application. The `nobleRoot` path (e.g. `blogs`) in our example is the *noble* root path and is configured in the `routes` file, as below:

```
# noble root path
->          /blogs          com.norcane.noble.NobleRouter
```

As *noble* is capable to serve more blogs, each blog has its own *blog root* (e.g. `myBlog`). This path is configured in *noble* configuration placed at `application.conf` file, under the `com.norcane.noble.blogs.<myBlog>.path` key. Please see the [[Configuring noble]] chapter for more details.

## Available endpoints
All endpoints available within each blog are listed below. Each address example is relative to the actual *blog root*. If you are interested in *noble* internals, these addresses are handled by the `NobleRouter`, you can see the source code [here][noble-router].

- `/[?page=<pageNo>]`  
  The root page is the *welcome page* of your blog. All blog posts are displayed on this page, chronologically sorted with the newest first, paginated.
- `/<year>/<month>/<day>/<permalink>` (example: `/2017/03/12/my-cool-blogpost`)  
  Displays specific blog post, posted at specified date with specified permalink.
- `/<year>[?page=<pageNo>]` (example: `/2017`)  
  Displays all blog posts posted at specified year, paginated.
- `/<year>/<month>[?page=<pageNo>]` (example: `/2017/03`)  
  Displays all blog posts posted at specified year and month, paginated.
- `/<year>/<month>/<day>[?page=<pageNo>]` (example: `/2017/03/12`)  
  Displays all blog posts posted at specified year, month and day, paginated.
- `/author/<authorId>[?page=<pageNo>]` (example: `/author/john.smith`)  
  Displays all blog posts posted by specified author, paginated.
- `/tags/<tagName>[?page=<pageNo>]` (example: `/tags/scala`)  
  Displays all blog posts with specified tag, paginated.
- `/atom.xml`  
  Serves the [Atom XML feed][atom-feed].
- `/reload/<reloadToken>`  
  Forces to reload the entire blog, must be done in example if you push new blog post into the *Git* repository. The unique `reloadToken` must be provided for authorization. This token is specified in the *noble* configuration, under the `com.norcane.noble.blogs.<blogName>.reloadToken` key (see the [[Configuring noble]] chapter for more details).
- `/blog-assets/<path>`  
  Serves the blog asses (i.e. image, downloadable file) specified by its path.
- `/<staticPage>`  
  If none of the above routes are resolved, *noble* tries to find the *static page* for the given path.

The `page` query param is optional and if omitted, the first page is always displayed. The default page size is 5 blog posts.

## Reverse routing
Similar to any regular *Play* application, sometimes you'll need to link some of the above addresses in your *Twirl template* file. For this reasons, you can use the `BlogReverseRouter` ([source][reverse-router]), that provides methods for all available addresses. See the example of use below:

```twirl
@(router: com.norcane.noble.api.BlogReverseRouter)

<p>
  See all blog posts posted on <a href="@router.day(2017, 03, 12)">12-03-2017</a>.
</p>
```

[noble-router]: https://github.com/norcane/noble/blob/master/app/com/norcane/noble/NobleRouter.scala
[reverse-router]: https://github.com/norcane/noble/blob/master/sdk/noble-api/src/main/scala/com/norcane/noble/api/BlogReverseRouter.scala
[atom-feed]: https://en.wikipedia.org/wiki/Atom_(standard)
