---
title: Giving roads width and buildings height in Unity
date: '2026-11-04'
categories:
- Dev Journal
tags:
- development
- map
- osm
description: Generating meshes from OSM road centerlines and building footprints, including buildings with no recorded height.
lang: en
layout: lily-post
original_url: /posts/mechureal-devlog-procedural-generation/
permalink: /en/posts/mechureal-devlog-procedural-generation/
previous:
  url: /en/posts/mechureal-devlog-phone-ui/
  title: Where do the roads actually meet?
next:
  url: /en/posts/mechureal-devlog-osm-building-classification/
  title: What can OSM tell us about a building?
---

The purple lines on the left are streets. The green outlines are buildings. It’s easy enough to trace an alley from one end to the other in that view. It’s much harder to tell what you’ll see from street level. That depends on how wide the alley is and how tall the buildings are on either side.

<figure>
  <img src="{{ '/assets/img/osm/unity-outlines-and-meshes.webp' | relative_url }}" alt="Road centerlines and green building footprints on the left, with generated streets and buildings of varying heights on the right" />
  <figcaption>Roads and building outlines in Unity (left) and the generated meshes (right). Map data © <a href="https://www.openstreetmap.org/copyright">OpenStreetMap contributors</a></figcaption>
</figure>

## Building a road from a line

Take a straight section of road six meters wide. At each end, mark a point three meters to the left of the centerline and another three meters to the right. Join those four vertices into two triangles and you have a rectangular patch of road. That surface of vertices and triangles is a mesh.

Corners are trickier. Imagine laying two strips of paper at right angles so the ends of their centerlines touch. The strips overlap on the inside of the turn and leave a gap on the outside. That’s how a road can have a hole in it even when [the two segments share a node]({{ '/en/posts/mechureal-devlog-phone-ui/' | relative_url }}).

## How high should the walls go?

For each building I raise walls along the outline of its footprint and cover the top. How high to go depends on what the map can tell me.

| Available map data | Height in Unity |
| --- | --- |
| Building height | Recorded height |
| Floor count only | Floor count × configured height per floor |
| Neither height nor floor count | Default height for the building type |

For example, suppose the map lists four floors and I set each floor to three meters. Unity will raise the walls to twelve meters. A shop with a high ceiling on the ground floor could make the actual building taller. When comparing the scene to the real street, I’d start by checking which buildings use estimates like this one.

## What happens when I widen an alley?

Adding two meters to the width of an alley moves each edge one meter closer to the buildings, even if the centerline stays put. If the original gap was only half a meter, the road now runs right through a wall. That’s easy to miss when you’re looking at the road on its own.

I can edit the shape and width of the street in Unity and keep both changes when I refresh the source attributes. Next I want to vary the width of a single alley and check both the gaps at its corners and the space left between the road and the walls.
