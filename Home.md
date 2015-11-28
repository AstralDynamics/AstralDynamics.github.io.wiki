The Astral Dynamics website now uses Jekyll.

## Getting Started
* __Read the guidelines for [writing content and working with Jekyll][6]!__
* Read the guide for [working with posts][2].
* Learn how to [create and edit pages][3].
* Learn how to [manage projects][4].
* Learn how to [manage team members][5].
* For faster editing workflows you might want to get a [local Jekyll instance set up][1].

## Layout
### Home Page
##### `/index.html`
This page shows up at the root of the site, when you navigate to the base url.

### Team Page
##### `/team.md`
This page lists all the members of our team, including their avatars, bios and social media links. Team members can be updated through `_config.yml`, head to the [team wiki page][5] to find out more.

### Projects Page
##### `/projects.md`
This page lists all the projects found in the `/projects` directory. It uses the meta data found in the project files themselves to populate the list. Each project links to it's own page with a full description.

### Single Project Page
##### `/projects/:project_name`
This page has the full description for a given project. It uses the project's name as a URL parameter.

[1]: https://github.com/AstralDynamics/AstralDynamics.github.io/wiki/Local-Enviromment
[2]: https://github.com/AstralDynamics/AstralDynamics.github.io/wiki/Posts
[3]: https://github.com/AstralDynamics/AstralDynamics.github.io/wiki/Pages
[4]: https://github.com/AstralDynamics/AstralDynamics.github.io/wiki/Projects
[5]: https://github.com/AstralDynamics/AstralDynamics.github.io/wiki/Team
[6]: https://github.com/AstralDynamics/AstralDynamics.github.io/wiki/Guidelines