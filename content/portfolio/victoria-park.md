+++
title = "Project: Victoria Park Neighborhood Website"
description = "The website for Victoria Park, my historic neighborhood in Mid-City Los Angeles."
[paige.pages]
disable_authors = true
disable_date = true
disable_keywords = true
disable_next = true
disable_prev = true
disable_reading_time = true
disable_series = true
disable_toc = true
+++

<div class="mx-auto mb-4 p-3 rounded-3" style="background-color: #fbfaf5; max-width: 34rem;">
{{< paige-image alt="Victoria Park Neighborhood Association logo" link="https://victoriaparkla.org" src="../assets/victoria_park_logo.png" >}}
</div>

<div class="column-gap-4 d-flex display-6 justify-content-center mb-4">
{{< paige-icon class="bi bi-globe" name="Visit victoriaparkla.org" url="https://victoriaparkla.org" >}}
{{< paige-icon class="bi bi-github" name="Source code on GitHub" url="https://github.com/pbj-writes/vic-park-la" >}}
</div>

## About

[victoriaparkla.org](https://victoriaparkla.org) is the website for Victoria Park, the historic neighborhood in Mid-City Los Angeles. The Victoria Park Neighborhood Association uses it to keep neighbors informed about safety, committees, filming, membership, and the neighborhood's history.

I built the site and I maintain it. The [source code](https://github.com/pbj-writes/vic-park-la) is public on GitHub.

## How It Works

The site is built with [Hugo](https://gohugo.io/), the same static site generator behind this portfolio. Instead of a theme, it uses a small set of custom layouts and one stylesheet, with a light and a dark mode. Neighbors who don't use Git can edit pages in the browser through [Decap CMS](https://decapcms.org/), and every edit goes through a review step before it's published. [Netlify](https://www.netlify.com/) builds and hosts the site on each change.
