---
title: OpenStreetMap 데이터를 Unity로 옮기기
date: '2026-11-04'
categories:
- Dev Journal
tags:
- development
- map
- osm
description: 수원시청 주변 지도를 예로 들어 도로와 건물의 위치를 Unity 좌표로 옮기는 과정을 정리했다.
lang: ko
english_title: Bringing OpenStreetMap data into Unity
english_description: How I turn streets and building footprints into Unity coordinates, using the area around Suwon City Hall as an example.
translation_url: /en/posts/mechureal-devlog-osm-to-unity/
---

수원시청역 주변을 지도에서 보면 큰길 하나를 사이에 두고 동네 모양이 꽤 다르다. 왼쪽엔 작은 건물이 골목을 따라 다닥다닥 붙어 있고, 오른쪽엔 건물 한두 채가 한 블록을 차지하기도 한다. 이런 차이를 Unity에서 살리고 싶었다. 블록마다 길을 내고 건물을 하나씩 배치하는 대신 실제 도로와 건물의 위치를 읽어 맵을 생성해 보기로 했다.

<figure>
  <img src="{{ '/assets/img/osm/osm-neighborhood.png' | relative_url }}" alt="경수대로 양쪽의 골목과 건물 크기를 비교할 수 있는 수원시청역 일대 지도" />
  <figcaption>수원시청역에서 서쪽으로 가면 경수대로가 나온다. 도로 양쪽의 회색 건물들을 비교해 보자. © <a href="https://www.openstreetmap.org/copyright">OpenStreetMap 기여자</a></figcaption>
</figure>

## 지도에서 가져올 것

[OpenStreetMap](https://www.openstreetmap.org/about)(OSM)에서는 지도에 그려진 선을 따라가며 그 선을 이루는 점들의 좌표를 읽을 수 있다. 점 하나를 노드(node), 노드를 순서대로 이은 선을 웨이(way)라고 한다. 여러 선을 묶어 안뜰이 있는 건물처럼 복잡한 모양을 나타낼 때는 릴레이션(relation)을 쓸 수 있다.

어떤 선을 가져올지는 [OSM 태그](https://wiki.openstreetmap.org/wiki/Elements)를 보고 정한다. 가령 `highway=residential`은 주택가 도로를, `building=yes`는 건물을 가리킨다. 선이 닫혀 있다는 이유만으로 건물로 처리하면 동네 공원에도 벽을 세우게 된다.

<figure>
  <img class="map-diagram" loading="lazy" src="{{ '/assets/img/osm/osm-points-and-outlines.png' | relative_url }}" alt="교차점에서 갈라지는 도로와 여섯 꼭짓점을 이은 ㄴ자 건물의 개념도" />
  <figcaption>왼쪽은 도로, 오른쪽은 건물 바닥의 윤곽이다. 흰 점 하나가 노드 하나에 해당한다.</figcaption>
</figure>

## 위도와 경도를 미터로 바꾸기

지도 위에서 경도 1도가 가리키는 거리는 위도에 따라 달라진다. 위도와 경도에 같은 수를 곱해 그대로 평면에 옮기면 동네가 한쪽으로 늘어난다.

그래서 지도 안에 기준점을 하나 잡고, 각 노드가 거기서 동서로 몇 미터, 남북으로 몇 미터 떨어져 있는지 계산한다. Unity에서는 동쪽을 +X, 북쪽을 +Z로 잡았다. 기준점에서 동쪽으로 100m, 북쪽으로 50m 떨어진 점은 높이를 0으로 두면 `(100, 0, 50)`에 놓인다.

<figure>
  <img class="map-diagram" loading="lazy" src="{{ '/assets/img/osm/local-coordinate-example.png' | relative_url }}" alt="원점에서 X축으로 100m, Z축으로 50m 이동한 점의 좌표 (100, 0, 50)" />
  <figcaption>위에서 내려다본 장면이다. 높이에는 Y축을 쓴다.</figcaption>
</figure>

## Unity에서 다시 편집할 수 있게

Unity가 읽는 JSON에는 미터로 환산한 좌표가 들어 있다. 도로는 구간마다 양 끝의 연결점과 중간에 길이 꺾이는 지점을 나눠 담고, 건물은 바닥의 외곽선을 저장한다. 나중에 원본을 찾아볼 수 있게 OSM 식별 번호와 태그도 남겨 둔다.

이 파일을 Unity로 가져올 때는 지도 전체가 원점 근처에 오도록 범위의 중심만큼 좌표를 한 번 더 옮긴다. 여기서 모든 점을 똑같이 옮겨야 길과 건물 사이의 간격이 그대로 유지된다.

이렇게 가져온 도로와 건물은 Unity 안에서 편집할 수 있다. 다음으로 확인할 건 [길이 만나는 지점]({{ '/posts/mechureal-devlog-phone-ui/' | relative_url }})이다. 위에서 두 선이 겹쳐 보이는 곳마다 교차로를 만들면 고가도로 한가운데서 아래쪽 길로 꺾을 수 있게 된다.
