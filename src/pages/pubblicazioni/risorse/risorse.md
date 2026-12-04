---
title: 'Risorse e Link Utili'
layout: 'page.njk'
permalink: '/risorse/'
description:
  'Elenco di siti web, musei, riviste e associazioni in ambito archeologico e
  storico.'

eleventyNavigation:
  key: Risorse
  parent: Home
---

# Siti Web e Associazioni

<div class="flow">
    <p>
        Di seguito un elenco di link a istituti, musei, riviste e associazioni utili per
        approfondire le ricerche e le tematiche archeologiche.
    </p>
    {%- for group in risorse.links -%}
        <h2>{{- group.category -}}</h2>
        <ol class="flow">
            {%- for item in group.items -%}
            <li>
                <strong><a href="{{- item.url -}}" target="_blank" rel="noopener noreferrer">{{- item.name -}}</a></strong>
                {%- if item.location -%}&nbsp;{{- item.location -}}{%- endif -%}
                {%- if item.description -%}<br><em>{{- item.description -}}</em>{%- endif -%}
            </li>
            {%- endfor -%}
        </ol>
    {%- endfor -%}
</div>
