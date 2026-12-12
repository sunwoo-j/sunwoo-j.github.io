---
title: What can OSM tell us about a building?
date: '2026-11-10'
categories: [Dev Journal]
tags: [development, map, osm]
description: Comparing building data from Ingye-dong and Songdo to decide what the map generator should do when tags are missing.
lang: en
layout: lily-post
original_url: /posts/mechureal-devlog-osm-building-classification/
permalink: /en/posts/mechureal-devlog-osm-building-classification/
previous:
  url: /en/posts/mechureal-devlog-procedural-generation/
  title: Giving roads width and buildings height in Unity
---

Picture a restaurant with apartments upstairs. The glass door facing the street takes you straight into the restaurant. To reach the apartments, you walk around the corner and look for a door to the stairwell. If my map generator sees a restaurant and fills the entire ground floor with shop windows, where does that second door go?

[Last time]({{ '/en/posts/mechureal-devlog-procedural-generation/' | relative_url }}), I used building footprints and heights to generate walls and roofs. Before cutting windows and doors into those walls, I wanted to know how much OpenStreetMap (OSM) could tell me about the buildings themselves.

## Which object has the tag?
{: #osm-evidence }

In my extract of Ingye-dong, Suwon, the outline of the NC department store had two tags, `building=yes` and `shop=department_store`. The [building tag](https://wiki.openstreetmap.org/wiki/Key:building) alone told me very little. Reading the shop tag on the same outline gave me a good reason to try a department store facade.

A restaurant mapped as a single point inside the outline is a different case. I associate that business with the building and, if there's a [level tag](https://wiki.openstreetmap.org/wiki/Key:level), place it on the specified floor. I also look for a mapped [entrance](https://wiki.openstreetmap.org/wiki/Key:entrance). A point in the middle of a restaurant tells me very little about which wall the door belongs on.

## Running the same rules on two neighborhoods

I ran a first pass using only building tags. Then I added facility tags on the same object and checked some facility names. I also used floor counts and footprint shapes to narrow down the possible facades. These counts cover just the areas I extracted.

| Classification step | Ingye-dong, Suwon | Songdo, Incheon |
| --- | ---: | ---: |
| All buildings | 4,596 | 1,546 |
| Broad use identified from building tags alone | 720 | 1,227 |
| Broad use identified after adding facility data | 753 | 1,255 |
| More specific type, such as an apartment block | 322 | 869 |
| Enough detail to suggest a facade | 139 | 305 |

The extra information helped me classify 33 more buildings in Ingye-dong and 28 in Songdo. What stood out was the gap between the two neighborhoods. In Ingye-dong, 3,843 of the 4,596 buildings still had no known use. However many specialized facades I made, most of that neighborhood would get the default one.

## A street full of defaults

That made the default facade the first one worth designing. I look for a wall facing the street and check whether another building blocks the view. Then I space windows along that wall according to its length and the number of floors. If I find a ground-floor shop later, I can replace just that part of the wall.

Even a long, narrow footprint and a high floor count only suggest the shape of an apartment block. They tell me nothing about whether the ground floor is open for parking. I decided to **store the generator’s guesses separately from the mapped facts**. For the building I started with, that means keeping the restaurant’s location and leaving the stairwell entrance unknown until I have evidence for it.

## What changes at street level?
{: #building-taxonomy }

Here are a few common examples from my notes on Korean buildings. Even among homes, the ground-floor layout changes how you get from the sidewalk to the front door.

| Building type | What to check when generating the map |
| --- | --- |
| Detached house | Is there a path from the gate across the yard to the front door? |
| Low-rise apartments with parking underneath | Can you still walk to the shared entrance when the parking spaces are full? |
| Apartment complex | Do paths connect the main gate to the entrance of each block? |
| Row of shops | Which doors open straight onto the sidewalk, and where is the shared stairwell? |
| Shops with apartments above | Do residents and customers share an entrance or use separate doors? |

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)
