Although it's possible to edit and commit content with GitHubs own interface, [prose.io][1] has been tailored to be good for writing and publishing markdown content. This document will describe a workflow for creating and editing posts, without ever having to use the command line.

## Authorize

![](https://i.imgur.com/3GqfAWO.png)

Head to [prose.io][1] and sign in with your GitHub account.

## Find the Project

![](https://i.imgur.com/MaLi4YI.png)

Select the Astral Dynamics organisation from the right hand sidebar.

Then find the `AstralDynamics.github.io` project from the list and click _View Project_

![](https://i.imgur.com/bb9be0J.png)

Make sure you are on the `review` branch. It should be set by default.

## Find the `_posts` Directory

![](https://i.imgur.com/6AK2Ba2.png)

Posts won't show up unless they are inside the `_posts` directory. Find it in the list and click to enter it.

## Editing a Post

Find the post you want to edit and click it to open it inside Prose's editor. Here you can write markdown and preview the post.

![](https://i.imgur.com/21nX3to.png)

The side menu also gives you a custom editor for working with the metadata fields for each post. This will only show up if the post already has a front-matter metadata header.

## Creating a Post

Once inside the posts directory, click on the _NEW FILE_ button to create a new post.

Prose will autofill the posts name with the appropriate format for Jekyll, all you need to do is change the title.

By default a new post won't have any metadata, so you will always have to add the following to the top of the file yourself.

```
---
layout: post
title: Your Post's Title
author: your_name
---
```

[1]: https://prose.io