---
title: About
layout: default
nav_order: 0
---

# Carbon Engine Documentation

Welcome to the Carbon Engine documentation. Here you learn what the Carbon Engine is, how it is organized into
components, and where to find the documentation for each of them.

## About Carbon Engine

Carbon is the game engine that powers EVE Online and EVE Frontier. As such, it is heavily leaning towards developing
MMO strategy games.

The engine is organized as a set of [components](components.md), each providing specific functionality and living in
its own repository.

## Component documentation

Each component publishes its own reference documentation, versioned by release. The links below always point at the
documentation for a component's latest release; earlier releases are listed on each component's versions page.

{% for component in site.data.components %}{% if component.docs -%}
- **[{{ component.name }}](/{{ component.name }}/latest/)**: {{ component.description }}
  ([all versions](/{{ component.name }}/versions.html))
{% endif %}{% endfor %}
See the [components overview](components.md) for the full list of components.

## Guides

- [Building Carbon components](building.md)
- [vcpkg primer](vcpkg-primer.md) and [vcpkg flight rules](vcpkg-flight-rules.md)
- [Update Binaries](updatebinaries.md)
- [C++ Coding Guidelines](cpp_coding_guidelines.md)

## About this documentation

Writing documentation for a complex project like the Carbon Engine is a monumental task and never truly complete.
Therefore, this documentation continuously receives additions, edits, and corrections. Yet something may still be
unclear or amiss. If you think that is the case, please feel free to contribute via a pull request, or by raising an
issue on [this repository](https://github.com/carbonengine/documentation).
