---
id: xN0LrLV3wgwI
name: YouTube Course Literature
version: '1.2'
author: ilmon
description: very cool youtube course template reference
contract: 3
filename: |
  {{ zt.publicationTitle }}{{ zt.title | default: zt.key | replace: '/', '-' | replace: ':', ' -' | replace: '?', '' | replace: '|', '-' | truncate: 90, '' }}{% suffix %}
language: liquid
frontmatter:
  - key: fullTitle
    expr: '"[" | append: zt.title | append: "](" | append: zt.url | append: ")"'
    merge: replace
  - key: abstract
    expr: 'zt.abstract'
    merge: replace
  - key: teacher
    expr: '""'
    merge: replace
  - key: url
    expr: zt.url
    merge: replace
  - key: published
    expr: 'zt.authorsShort'
  - key: tags
    expr: '"noteType/literatu,subjectType/YouTubeCourse" | split: ","'
  - key: rating
    value:
      $eval: "3"
match: {"and":["itemType == \"webpage\"","publicationTitle == \"YouTube\""]}
folder: ''
---
# Introduction
--- zotlit:annotation ---
{%- assign head = zt.text | slice: 0, 20 -%}
{%- assign link = "" -%}
{%- if head contains "(" and head contains " - " -%}
  {%- assign stamp = head | split: " - " | last | split: ")" | first | strip -%}
  {%- assign p = stamp | split: ":" -%}
  {%- if p.size == 3 -%}
    {%- assign h = p[0] | times: 3600 -%}
    {%- assign m = p[1] | times: 60 -%}
    {%- assign secs = h | plus: m | plus: p[2] -%}
  {%- else -%}
    {%- assign m = p[0] | times: 60 -%}
    {%- assign secs = m | plus: p[1] -%}
  {%- endif -%}
  {%- capture link %} [▶ {{ stamp }}]({{ zt.parentItem.url }}&t={{ secs }}){% endcapture -%}
{%- endif -%}
{% bq %}
[!note] [Zotero]({{ zt.backlink }}){{ link }}

{{ zt.imgLink | embed }}{{ zt.text }}
{% if zt.comment %}

{{ zt.comment }}
{% endif %}
{% endbq %}