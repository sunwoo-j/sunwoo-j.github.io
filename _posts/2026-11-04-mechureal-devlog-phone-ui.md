---
title: 지도에서 겹쳐 보이는 두 길은 어디서 만날까?
date: '2026-11-04'
categories:
- Dev Journal
tags:
- development
- map
- osm
description: 사거리와 고가도로를 구분하려면 도로를 이루는 점 가운데 어떤 점을 봐야 할까?
lang: ko
english_title: Where do the roads actually meet?
english_description: How I use shared OpenStreetMap nodes to tell a crossroads from an overpass in Unity.
translation_url: /en/posts/mechureal-devlog-phone-ui/
---

고가도로 위에 서 있으면 발밑을 지나는 길이 바로 옆 골목보다 가까울 수 있다. 그래도 아래로 내려가려면 한참 돌아 진출로를 타야 한다. 이 차이를 Unity 맵에 어떻게 남길까?

[OSM에서 가져온 도로]({{ '/posts/mechureal-devlog-osm-to-unity/' | relative_url }})를 위에서 보면 사거리도, 고가도로도 똑같이 십자 모양이다. 두 경우를 구분하려면 각 길이 지나온 점의 번호를 보면 된다.

## 같은 점을 지나가는 두 길

지도에 길이 두 개뿐이라고 가정하자. 동서로 뻗은 길은 `A → B → C`, 남북으로 뻗은 길은 `D → B → E` 순서로 점을 잇는다. 화살표는 점을 읽는 순서다.

두 길에 모두 **B**가 있다. [OSM에서 단순한 사거리를 그리는 방식](https://wiki.openstreetmap.org/wiki/Junctions)이 이렇다. B를 기준으로 길을 끊으면 AB, BC, DB, BE 네 구간이 한 점에 모인다.

이제 남북으로 뻗은 길을 고가도로로 바꿔 보자. 가운데 점을 따로 두고 `D → F → E`로 잇는다. 위에서 볼 때 F가 B와 정확히 겹쳐도 두 길이 공유하는 점은 없다. 좌표가 가깝다는 이유로 B와 F를 합치는 순간, 없던 교차로가 생긴다.

## 골목이 꺾일 때마다 길을 나눠야 할까?

반대로 길 하나가 여러 번 꺾여도 중간에 샛길이 없다면 어떻게 될까. 굽은 골목을 따라 점을 열 개 찍었다고 해서 갈림길이 여덟 개 생기지는 않는다.

그래서 Unity에 넘기는 데이터에는 도로 구간의 양 끝을 다른 길과 연결할 수 있는 점으로 두고, 그 사이에 있는 점은 길의 모양을 그릴 때 쓴다. 덕분에 골목의 굽은 모양을 손볼 때도 어느 길과 이어지는지 따로 확인할 수 있다.

## 작은 구역에서 먼저 확인할 것

맵을 다시 만들 때마다 사거리 하나와 고가도로 하나를 골라 다음 두 가지를 확인할 계획이다.

- 사거리에서 한쪽 길의 끝점만 빠져서 도로가 중간에 끊기지는 않았는가?
- 고가도로 위아래로 서로 다른 점이 유지되는가?

이 두 가지를 통과해도 화면에서는 길이 끊겨 보일 수 있다. 같은 점에 모인 도로라도 폭이 제각각이면 모서리에 틈이 남는다. [도로에 폭을 주고 건물을 세울 때]({{ '/posts/mechureal-devlog-procedural-generation/' | relative_url }}) 살펴볼 부분이다.
