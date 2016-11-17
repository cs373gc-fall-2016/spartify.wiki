Software engineering is an enormous field and is rapidly expanding every day. Open source software plays a special role in the software industry - it provides increasingly diverse design perspectives that would be difficult and expensive for any one organization or individual to develop and sustain long-term.

# Background

Github is a service that facilitates development of open source projects by providing an interface for developers to better understand and maintain their projects once they've been started. However, one fantastic thing about open source projects is that anyone can contribute to anything, and Github isn't designed for finding projects to contribute to, and that is the role that OpenSourcery can fulfill.
The goal of OpenSourcery is to simplify a developer's search for projects to contribute to.
The current build is [here](opensourcery.me)

# How we meet our goal

There are many reasons to choose a project to work on.
Maybe you are interested in gaining experience with a language or technology, in which case you would want to search across all projects using that technology.
Maybe you want to work on a specific topic or field- medicine, for instance, then of course you would want to look at projects involved with that topic.
Or maybe you don't what exactly to look for but know what projects it might be similar to, then you would search for connections among those projects.

The design decisions of OpenSourcery should primarily be in service of finding a project on the attributes and connections a developer would be interested in.

In the current state, the primary feature we provide that isn't readily available elsewhere is quick navigation. The layout of the pages emphasizes connections with other pages- a language's page first lists the projects it's used in, project's page emphasizes its contributors, languages and associated company, a companies page shows all of its projects and members, etc.
Incidentally having a language page is another unique feature we provide, because while projects can be searched by language on Github, there isn't a way to browse across all languages used and see which might be more used or trending, for instance.

# Future features

A key feature that we don't yet have is finding projects related to other projects. There are many cases where a project is forked, or just internally uses, another project, and this information has a lot of utility. More abstractly, projects can be similar to others based on technologies, topic, or even structure of commits, and it's not unrealistic to prefer working on a project based on the its development methodology. And this can be applied to other models, such as finding users who produce work similar to others, and finding languages that have serviced needs similarly to other languages.

The search feature is another aspect with a lot of room for expansion. Rather than simply searching by language a user might want to find all projects with a JavaScript frontend and a Python backend all at once. Or to find projects and sort them by some measure of reliability, which could be based on the companies and contributors involved. Or to find the companies and developers who are actively involved and have contributed to great things in the open source community.

Ultimately OpenSourcery is just a different view into existing data, and it is hard to predict all the possibly utilities such a thing might have, but the benefit of representing information in a new way should never be dismissed.
