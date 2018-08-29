Welcome to the calmPress wiki!

The wiki is right now open to everybody to edit and improve it.

# What is calmPress

calmPress is a minimal fork of WordPress, with the goals of creating a more secure and private enviroment while maintaining as much compatibility as possible with the WordPress UI and internal working, and code level compatibility to be able to use plugins and themes written for WordPress on calmPress as well.

## What does it mean to the site owner

We are going to have a sane release schedules, one that you can plan for in advance. Security/bug fix releases are going to contain only that (as much as we will be able to control it, we will have only limited control over what comes from WordPress), all releases will be LTS releases with an EOL date known in advance.

We are not going to avoid breaking changes, but they will be added only at major releases, with enough advance warning to let you plan and allocate resources for proper testing before upgrading.

## What does it mean for the site administrator

We are going to introduce essential tools which so far admins had to install as plugins. In general the idea is that a calmPress install should not need any additional plugin to be able to perform common tasks which you would expect any modern tool on the web to support.

This includes but is not limited to
* Backup and restore
* Basic SEO
* Forms

In addition the goal is to be secure out of the box. Frankly, this means that some tasks are going to take more time than what it takes in a typical WordPress install, but we think that it will still be much more effective in time and cost than fixing a hacked site.

## what does it mean to the author (content creator)

We are going to focus on making a CMS. Authors should be able to just write text and not worry about generated HTML and similar technical trivia. We feel that if a user needs to know anything about HTML/CSS/JS in order to author web content, than it is a bug that needs to be fixed, and not by the lazy way of just allowing him to raw edit the generated HTML.

That said, the experience shows that while 95% of a site's pages benefits from having a CMS framework, there is still 5% of the pages (numbers pulled out of thin air) that just do not qualify as "content" and they are more of a one off specifically crafted pages. Instead of pretending that the schism do not exists we are going to adopt a page builder into the framework to answer this use case.

## What does it mean for developers

We are going to introduce new APIs as wrappers around the core WordPress API to make them more consistent and to be able to get the most from modern PHP.
