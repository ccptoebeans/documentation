---
title: Components
has_toc: false
---

The carbon engine is organized as a set of components, each providing specific functionality. In order to assemble a
full runtime environment, [a process called "Update Binaries"](updatebinaries.md) is currently used by games built with 
Carbon.

The following table provides an overview of available open-source components and their purpose. Components that
publish their documentation link to the documentation for their latest release; documentation for earlier releases
is listed on each component's versions page.

{% comment %}
Component documentation is published by each component's CI to the GitHub Pages site of its own repository, so it lives
next to this site on the same host (e.g. /documentation/ and /scheduler/). Links are root-relative so they also work
for forks published under a different owner. The list of components is maintained in _data/components.yml.
{% endcomment %}
| Component | Description | Documentation | Repository |
|-----------|-------------|---------------|------------|
{% for component in site.data.components -%}
| {{ component.name }} | {{ component.description }} | {% if component.docs %}[latest](/{{ component.name }}/latest/) &middot; [all versions](/{{ component.name }}/versions.html){% endif %} | [<img src="images/github-mark.svg" alt="GitHub repository" width="32" height="32">](https://github.com/carbonengine/{{ component.name }}/) |
{% endfor %}