To make a dedicated project page, use the template
[`_content/_projects/2000-01-01-template.md`](https://github.com/adasegroup/adasegroup.github.io/blob/master/_content/_projects/2000-01-01-template.md).
It contains all the information about the requirements for the project page.
Put it in [`_content/_projects`](https://github.com/adasegroup/adasegroup.github.io/blob/master/_content/_projects/)
or in a separate directory for the group of the projects, e.g `_content/_projects/3ddl`.
Note that the parent directory of the project file does not affect the url.

If you want to simply add your project to the [list of publications](http://adase.group/publications/),
add the entry in the [`_data/adase/homeless_projects.yml`](https://github.com/adasegroup/adasegroup.github.io/blob/master/_data/adase/homeless_projects.yml)
using the example.

If you want to verify your changes locally, [setup](How-to-Run-the-Site-Locally) the container with the environment,
run the container with `gulp imagemin` instead of `gulp` to recompile the assets, and then run the container as usual.
