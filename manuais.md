---
layout: default
title: Manuais
permalink: /manuais/
---
<section class="abertura">
  <h1>Manuais</h1>
  <p>Manuais de referência sobre agentes de IA e liderança na era da IA.</p>
</section>

<ul class="lista">
  {%- assign manuais = site.pages | where: "layout", "manual" | sort: "ordem" %}
  {%- for manual in manuais %}
  <li>
    <a class="cartao" href="{{ manual.url | relative_url }}">
      <p class="meta">Manual · {% include data.html data=manual.data %}</p>
      <h3>{{ manual.title }}</h3>
      <p class="resumo">{{ manual.resumo }}</p>
      <span class="ler">Ler manual →</span>
    </a>
  </li>
  {%- endfor %}
</ul>
