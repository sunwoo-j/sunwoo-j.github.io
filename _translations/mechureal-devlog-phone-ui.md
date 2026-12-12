---
title: Where do the roads actually meet?
date: '2026-11-04'
categories:
- Dev Journal
tags:
- development
- map
- osm
description: How I use shared OpenStreetMap nodes to tell a crossroads from an overpass in Unity.
lang: en
layout: lily-post
original_url: /posts/mechureal-devlog-phone-ui/
permalink: /en/posts/mechureal-devlog-phone-ui/
previous:
  url: /en/posts/mechureal-devlog-osm-to-unity/
  title: Bringing OpenStreetMap data into Unity
next:
  url: /en/posts/mechureal-devlog-procedural-generation/
  title: Giving roads width and buildings height in Unity
---

Stand on an overpass and the street under your feet might be closer than the next alley. Getting to it could still mean a long detour to the nearest ramp. How do I preserve that detail in a Unity map?

Seen from above, two [roads imported from OSM]({{ '/en/posts/mechureal-devlog-osm-to-unity/' | relative_url }}) can form the same cross whether they meet at street level or pass over one another. The clue is in the node IDs.

## Two roads through the same point

Imagine a map with just two roads. The east–west road follows the points `A → B → C`. The north–south road follows `D → B → E`. The arrows indicate the order in which we read the points.

Both roads pass through **B**. This is [how OSM represents a simple crossroads](https://wiki.openstreetmap.org/wiki/Junctions). Splitting the roads at B gives us four segments (AB, BC, DB and BE) that all meet at the same point.

Now put the north–south road on an overpass. Give it a separate middle point so it runs through `D → F → E`. Even if F sits directly above B, the roads have no node in common. Merging nearby points in a top-down view would invent a junction.

## Does every bend need its own segment?

Take a winding alley with no side streets. I might need ten points to draw it. That still leaves me with a single stretch of road and no decisions to make along the way.

In the data I pass to Unity, each road segment has endpoints where other roads can connect. The points in between trace the bends. That lets me adjust the shape of the alley while keeping track of what connects at either end.

## Two checks for a small test area

I plan to pick one crossroads and one overpass and check them each time I regenerate the map.

- Do all four segments still share an endpoint at the crossroads?
- Do the upper and lower roads still have separate nodes at the overpass?

Even if both checks pass, there might still be a visible break in the road. Streets of different widths can meet at the same point and leave a gap at the corner. That’s one of the things to look for when [generating road surfaces and buildings]({{ '/en/posts/mechureal-devlog-procedural-generation/' | relative_url }}).
