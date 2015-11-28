Here's a list of best practices we'll follow for all content authoring regarding the site.

## Branch
In order to make sure that all site content feels cohesive, we'll use a `review` branch for staging edits and flattening out any creases in writing/markdown style.

Once you have created a new post, or edited an old one on `review`, let me know and I'll review it and merge it into `master`. __The only way any code should end up on `master` is through a merge from `review`.__

## Hemingway
[Hemingway][1] is a web based tool that will identify confusing patterns in your writing. Use it to make sure you aren't using superflous words, unnecessary phrases, or sentences with too many clauses.

## Markdown
We're using the [kramdown][2] engine for parsing file markup. It is a large superset of the original markdown syntax, borrowing concepts from many other projects.

Here's a quick taste of the things you can do with it.

```md
# H1 Heading
## H2 Heading
### H3 Heading

__Bold Text__
_Italic Text_

[link text](http://someurl.com)
![image alt text](http://pics.com/image.jpg)
[reference link][1]
[1]: http://someurl.com

`inline code`

{% highlight lang %}
highlighted code blocks
{% endhighlight %}

* un
* ordered
* lists

1. ordered
2. lists

| Table | Example |
| ----- | ------- |
| table | content |
```

There's a lot more that it adds, all [described on the syntax page][3].

## Images & Multimedia
If you want to use non-text content within a post or page, reference the following table.

| Type | Site | Guide |
| ---- | ---- | ----- |
| Images | [imgur][4] | Click upload at the top of the screen, then use the direct link from the sharing menu. |
| Videos | [youtube][5] | Click share, then copy the embed HTML and paste it into your markdown document. |
| Audio | [soundcloud][6] | Click share, then embed, then copy the HTML into your document. |

[1]: http://www.hemingwayapp.com/
[2]: http://kramdown.gettalong.org
[3]: http://kramdown.gettalong.org/syntax.html
[4]: https://imgur.com
[5]: https://youtube.com
[6]: https://soundcloud.com
