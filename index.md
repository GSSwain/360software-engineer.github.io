---
layout: home
title: 360° Software Engineer
---

# Software Development Lifecycle Roles

Welcome to 360° Software Engineer, your comprehensive guide to understanding the various roles in modern software development. This resource helps you understand the responsibilities, skills, and tools used by different professionals in the software development lifecycle.

## Available Roles

{% assign sorted_roles = site.roles | sort: 'order' %}
{% for role in sorted_roles %}
### [{{ role.title }}]({{ role.url | relative_url }})
{{ role.excerpt | strip_html | truncatewords: 30 }}
{% endfor %}

## About This Site

This site aims to provide a 360-degree view of software development roles, helping professionals understand how different roles interact and contribute to successful software delivery. Whether you're starting your career in software development or looking to understand other roles better, this resource will give you valuable insights into the modern software development lifecycle.