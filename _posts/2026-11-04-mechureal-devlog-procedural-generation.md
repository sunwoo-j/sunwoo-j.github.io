---
title: Unity에서 OSM 도로에 폭을 주고 건물 세우기
date: '2026-11-04'
categories:
- Dev Journal
tags:
- development
- map
- osm
description: 도로의 중심선과 건물 외곽선으로 메시를 만들고, 지도에 높이가 빠진 건물은 층수와 유형을 참고해 채웠다.
lang: ko
english_title: Giving roads width and buildings height in Unity
english_description: Generating meshes from OSM road centerlines and building footprints, including buildings with no recorded height.
translation_url: /en/posts/mechureal-devlog-procedural-generation/
---

아래 왼쪽 그림에서 보라색 선은 길이고 초록색 테두리는 건물이다. 이 상태에서도 골목이 어디로 이어지는지 대강 짐작할 수 있다. 그런데 막상 그 골목에 섰을 때 어떤 풍경이 보일지는 알기 어렵다. 길이 얼마나 넓은지, 양옆에 몇 층짜리 건물이 서 있는지에 따라 눈앞에 보이는 게 달라진다.

<figure>
  <img src="{{ '/assets/img/osm/unity-outlines-and-meshes.webp' | relative_url }}" alt="왼쪽에는 도로 중심선과 초록색 건물 외곽선, 오른쪽에는 Unity에서 생성한 도로와 높이가 다른 건물들" />
  <figcaption>Unity에서 본 도로와 건물의 윤곽(왼쪽), 메시를 생성한 모습(오른쪽). 지도 데이터 © <a href="https://www.openstreetmap.org/copyright">OpenStreetMap 기여자</a></figcaption>
</figure>

## 선 하나로 길 만들기

도로의 중심선을 따라 좌우로 폭을 주면 길 양쪽의 가장자리가 생긴다. 예를 들어 폭 6m짜리 직선 도로라면 중심선에서 양쪽으로 3m씩 떨어진 곳에 점을 찍으면 된다. 시작점과 끝점에서 두 점씩, 꼭짓점 네 개를 삼각형 두 개로 이어 붙이면 직사각형 노면이 된다. 이렇게 꼭짓점과 삼각형으로 만든 표면이 메시(mesh)다.

까다로운 곳은 모퉁이다. 종이 띠 두 장을 직각으로 꺾어 놓는다고 생각하면 쉽다. 두 띠의 중심선 끝을 맞대면 안쪽은 서로 겹치고 바깥쪽은 한 귀퉁이가 빈다. [도로가 같은 점에 연결돼 있어도]({{ '/posts/mechureal-devlog-phone-ui/' | relative_url }}) 노면에 틈이 생길 수 있는 이유다.

## 높이가 없는 건물은 몇 층으로 할까?

건물은 바닥의 외곽선을 따라 벽을 올리고 윗면을 덮는다. 이때 벽을 얼마나 올릴지는 건물마다 다르게 정했다.

| 지도에 있는 정보 | Unity에서 쓸 높이 |
| --- | --- |
| 건물 높이 | 지도에 기록된 값 |
| 층수만 있음 | 층수 × 설정한 층당 높이 |
| 높이와 층수가 모두 없음 | 건물 유형별 기본 높이 |

예를 들어 지도에 4층이라고만 적혀 있고 층당 높이를 3m로 설정했다면 Unity에서는 12m까지 벽을 올린다. 같은 건물이라도 1층에 층고가 높은 상가가 있다면 실제 높이와는 차이가 날 수 있다. 지도와 비교할 때는 어느 건물에 이런 추정값을 썼는지부터 살펴봐야 한다.

## 길을 넓히고 나서

좁은 골목을 한 번에 2m 넓히면 중심선을 그대로 둬도 양쪽 가장자리가 1m씩 건물에 가까워진다. 원래 간격이 50cm였다면 길이 벽을 뚫고 들어간다. 도로만 따로 띄워 놓고 보면 놓치기 쉬운 부분이다.

지금은 Unity에서 도로의 모양과 폭을 손볼 수 있고, 원본 속성을 다시 불러와도 그 두 값은 유지된다. 다음에는 골목 하나를 골라 폭을 조절해 가며 모퉁이의 틈과 건물 벽까지 남는 거리를 함께 확인해 보려 한다.
