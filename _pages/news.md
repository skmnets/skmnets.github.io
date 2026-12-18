---
layout: skm
title: News
permalink: /news/
description: "Academic news."
---

<section class="news">{% assign updates = site.news | sort: 'date' | reverse %}{% for item in updates %}<div class="update"><time datetime="{{ item.date | date: '%Y-%m-%d' }}">{{ item.date | date: '%b %Y' }}</time><div>{{ item.content | markdownify }}</div></div>{% endfor %}</section>
