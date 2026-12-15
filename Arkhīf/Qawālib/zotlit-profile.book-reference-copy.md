---
id: uM8b2Rt70WXF
name: Newsletter Reference
version: "1.3"
author: Ilmon
contract: 3
filename: "{{ zt.title | default: zt.citationKey | default: zt.key }}{% suffix %}"
language: liquid
frontmatter:
  - key: fullTitle
    expr: '"[" | append: zt.title | append: "](" | append: zt.url | append: ")"'
  - key: abstract
    expr: zt.abstract
  - key: publishDate
    expr: 'zt.date.value | date: "%Y.%m.%d"'
  - key: writers
    expr: "\"[[Marājiʿ/\" | append: zt.creators[0] | append: \"|\" | append: zt.creators[0] | append: \"]];;;[[Marājiʿ/\" | append: zt.creators[1] | append: \"|\" | append: zt.creators[1] | append: \"]];;;[[Marājiʿ/\" | append: zt.creators[2] | append: \"|\" | append: zt.creators[2] | append: \"]];;;[[Marājiʿ/\" | append: zt.creators[3] | append: \"|\" | append: zt.creators[3] | append: \"]]END\" | remove: \"[[Marājiʿ/|]]\" | replace: \";;;;;;\", \";;;\" | replace: \";;;;;;\", \";;;\" | remove: \";;;END\" | remove: \"END\" | split: \";;;\""
  - key: tags
    expr: '"noteType/reference,subjectType/" | append: zt.itemType | split: ","'
  - key: rating
    value:
      $eval: "3"
description: Very cool automatic newsletter template
match: {"and":["itemType == \"blogPost\"","type == \"Substack newsletter\""]}
---
# Mudawwanāt

![[Mudawwanāt.base#LiteratureOnThisNewsletter]]

# [Annotations]({{ zt.backlink }})

```zotquery
views:
  - type: annotations
    name: Annotations
    from: annotations
    filters: item == this.item
    sort:
      - property: attachment.dateAdded
        direction: ASC
      - property: sortIndex
        direction: ASC
```


--- zotlit:annotation ---
{% bq %}
[!Quote] [[Marājiʿ/{{ zt.parentItem.shortTitle }}|{{ zt.parentItem.shortTitle }}]] {% if zt.pageLabel and zt.pageLabel != "" %}Page [{{ zt.pageLabel }}]({{ zt.backlink }}){% else %}[Zotero]({{ zt.backlink }}){% endif %}

{{ zt.imgLink | embed }}{{ zt.text }}{% if zt.citation %} {{ zt.citation }}{% endif %}
{% if zt.comment %}

{{ zt.comment }}
{% endif %}
{% endbq %}