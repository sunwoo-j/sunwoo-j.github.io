---
title: Bringing OpenStreetMap data into Unity
date: '2026-11-04'
categories:
- Dev Journal
tags:
- development
- map
- osm
description: How I turn streets and building footprints into Unity coordinates, using the area around Suwon City Hall as an example.
lang: en
layout: lily-post
original_url: /posts/mechureal-devlog-osm-to-unity/
permalink: /en/posts/mechureal-devlog-osm-to-unity/
previous:
  url: /en/posts/meaningful-choice-gdc-2014/
  title: Do More Options Make a Better Game? Designing Meaningful Choices
next:
  url: /en/posts/mechureal-devlog-phone-ui/
  title: Where do the roads actually meet?
---

Look at the streets near Suwon City Hall Station. On one side of Gyeongsu-daero, small buildings crowd the alleys. Across the road, a building or two can take up a whole block. I wanted that change of scale to come through in Unity. I decided to use the actual street layout and building footprints to generate the map.

<figure>
  <img src="{{ '/assets/img/osm/osm-neighborhood.png' | relative_url }}" alt="Map of Suwon City Hall Station showing alleys and building footprints on either side of Gyeongsu-daero" />
  <figcaption>Gyeongsu-daero runs just west of the station. Compare the gray shapes on either side of the road. © <a href="https://www.openstreetmap.org/copyright">OpenStreetMap contributors</a></figcaption>
</figure>

## Reading the shapes on the map

[OpenStreetMap](https://www.openstreetmap.org/about) (OSM) lets me follow a line on the map and read the coordinates of the points along it. Each point is a node. A sequence of nodes makes up a way. A relation can group several ways to describe a more complex shape, such as a building with a courtyard.

I use [OSM tags](https://wiki.openstreetmap.org/wiki/Elements) to decide which shapes to import. For example, `highway=residential` marks a residential street and `building=yes` marks a building of unspecified type. If I treated every closed loop as a building, I’d end up putting walls around the local park.

<figure>
  <img class="map-diagram" loading="lazy" src="{{ '/assets/img/osm/osm-points-and-outlines.png' | relative_url }}" alt="Diagram of roads branching at a junction and six points tracing an L-shaped building" />
  <figcaption>Roads on the left and a building footprint on the right. Each white dot represents one node.</figcaption>
</figure>

## Converting latitude and longitude to meters

The distance covered by a degree of longitude varies with latitude. Using the same scale for both coordinates would stretch the neighborhood in one direction.

I pick a reference point on the map and work out how many meters east or west and north or south each node lies from it. In Unity, east is +X and north is +Z. A point 100 meters east and 50 meters north of the reference point lands at `(100, 0, 50)` if we set its height to zero.

<figure>
  <img class="map-diagram" loading="lazy" src="{{ '/assets/img/osm/local-coordinate-example.png' | relative_url }}" alt="Point (100, 0, 50) plotted 100 meters along X and 50 meters along Z from the origin" />
  <figcaption>A view from above. The Y axis is reserved for height.</figcaption>
</figure>

## Keeping the map editable

By the time Unity reads the JSON file, the coordinates are already in meters. Each road segment has two endpoints and a separate list of points that trace its bends. For buildings, I keep the outline of the footprint. The original OSM IDs and tags make it possible to look up a feature later.

During import I shift the map so the center of its bounds sits at the Unity origin. Applying the same offset to every point keeps the spacing between roads and buildings intact.

I can now edit the roads and buildings in Unity. My next question is [where the roads actually meet]({{ '/en/posts/mechureal-devlog-phone-ui/' | relative_url }}). If every pair of crossing lines becomes a junction, the map will let you turn straight off an overpass onto the street below.
