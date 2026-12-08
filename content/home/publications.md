+++
# Publications section on homepage.
widget = "pages"
headless = true
active = true
weight = 31

title = "[Publications](/publications/)"
subtitle = """*Selected Peer-Reviewed Publications and Preprints*"""

[content]
  page_type = "publication"
  count = 5
  offset = 0
  order = "desc"
  sort_by = "Params.serial"

  [content.archive]
    enable = true
    link = "/publications/"
    text = "More"

  [content.filters]
    tag = ""
    category = ""
    publication_type = ""
    author = ""
    exclude_featured = true

[design]
  # 1 = List, 2 = Compact, 3 = Card, 4 = Citation
  view = 4

[advanced]
  css_style = ""
  css_class = "home-publications-cards"
+++

\* indicates equal contribution.
