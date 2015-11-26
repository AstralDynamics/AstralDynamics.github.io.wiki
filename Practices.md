# Practices
Here's a list of best practices we'll follow for all content authoring regarding the site.

## Hemingway
[Hemingway][1] is a web based tool that will identify confusing patterns in your writing. Use it to make sure you aren't using superflous words, unnecessary phrases, or sentences with too many clauses.

## Markdown
We're using the [kramdown][2] engine for parsing file markup. It is a large superset of the original markdown syntax, borrowing concepts from many other projects.

## Branch
In order to make sure that all site content feels cohesive, we'll use a `review` branch for staging edits and flattening out any creases in writing/markdown style.

Once you have created a new post, or edited an old one on `review`, let me know and I'll review it, then merge it into `master`. __The only way any code should end up on `master` is through a merge from `review`.__

[1]: http://www.hemingwayapp.com/
[2]: http://kramdown.gettalong.org
