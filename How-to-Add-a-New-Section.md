In [`_data/adase`](https://github.com/adasegroup/adasegroup.github.io/tree/master/_data/adase) there are three files,
`nav_bar.yml`, `title_nav_bar.yml`, and `footer_nav_bar.yml`,
each responsible for, respectively,
the links in the header,
[[img/how_to_add_a_new_section/header.jpg]]
the same links in the header at the home page and also the links in the title page,
[[img/how_to_add_a_new_section/title.jpg]]
and the links in the footer.
[[img/how_to_add_a_new_section/footer.jpg]]

To add the link to a page into these lists, you need to first find the URL of your page.
Look [here](https://jekyllrb.com/docs/pages/), [here](https://jekyllrb.com/docs/permalinks/),
[here](https://github.com/adasegroup/adasegroup.github.io/blob/08d62218fd14811143567c2350296dccd64a28d5/_config.yml#L84),
and [here](https://github.com/adasegroup/adasegroup.github.io/blob/08d62218fd14811143567c2350296dccd64a28d5/_config.yml#L103)
for how Jekyll builds the URLs of the pages,
or simply build the site locally and find your page in the `_site` directory — the URL is the relative path to the page.
Then, add the URL into the respective `*nav_bar.yml` file.
