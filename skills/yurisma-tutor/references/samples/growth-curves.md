# 빛 · 온도 · 물 · 공기에 따른 자람의 곡선

그래프. 칸마다 곡선 하나와 그 뜻 한 줄을 둘 때

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 236" font-family="Pretendard, -apple-system, sans-serif">
<rect width="100%" height="100%" fill="#fff"/>
<rect x="2" y="4" width="156" height="228" rx="6" fill="#fff" stroke="#e2e2e2"/><rect x="162" y="4" width="156" height="228" rx="6" fill="#fff" stroke="#e2e2e2"/><rect x="322" y="4" width="156" height="228" rx="6" fill="#fff" stroke="#e2e2e2"/><rect x="482" y="4" width="156" height="228" rx="6" fill="#fff" stroke="#e2e2e2"/>
<!-- 칸마다 같은 축: 왼쪽 아래 (칸 x + 22, 140), 가로 끝 칸 x + 140, 세로 위 50. 세로 = 자람 -->
<g font-size="11.3" font-weight="600" fill="#151515" text-anchor="middle"><text x="80" y="26">빛</text><text x="240" y="26">온도</text><text x="400" y="26">물</text><text x="560" y="26">공기(이산화탄소)</text></g>
<g stroke="#929292" stroke-width="1" fill="none">
<path d="M24 50 L24 140 L142 140"/><path d="M184 50 L184 140 L302 140"/><path d="M344 50 L344 140 L462 140"/><path d="M504 50 L504 140 L622 140"/>
</g>
<g font-size="9.4" fill="#6b6b6b">
<text x="28" y="56">자람</text><text x="188" y="56">자람</text><text x="348" y="56">자람</text><text x="508" y="56">자람</text>
<text x="24" y="154">적다</text><text x="142" y="154" text-anchor="end">많다</text>
<text x="184" y="154">낮다</text><text x="302" y="154" text-anchor="end">높다</text>
<text x="344" y="154">적다</text><text x="462" y="154" text-anchor="end">많다</text>
<text x="504" y="154">적다</text><text x="622" y="154" text-anchor="end">많다</text>
</g>
<g fill="none" stroke="#1a3ec8" stroke-width="2.2" stroke-linecap="round">
<!-- 빛: 늘수록 오르다 평평해짐 -->
<path d="M26 138 C42 92 62 74 138 70"/>
<!-- 온도: 시작 → 가장 빠름 → 멈춤 (더운 쪽이 더 가파름) -->
<path d="M190 140 C214 110 232 68 256 66 C268 66 278 92 290 140"/>
<!-- 물: 알맞을 때 가장 높음 -->
<path d="M346 136 C370 70 418 70 458 132"/>
<!-- 공기: 늘수록 오르다 평평해짐 -->
<path d="M506 132 C522 96 546 80 618 76"/>
</g>
<g font-size="9.4" fill="#1a3ec8">
<text x="138" y="64" text-anchor="end">더 늘어도 그대로</text>
<text x="256" y="60" text-anchor="middle">잘 자라는 온도</text>
<circle cx="190" cy="140" r="3" fill="#1a3ec8"/><circle cx="290" cy="140" r="3" fill="#1a3ec8"/>
<text x="402" y="64" text-anchor="middle">알맞은 물</text>
<text x="618" y="70" text-anchor="end">더 늘어도 그대로</text>
</g>
<g font-size="11.3" font-weight="600" fill="#151515" text-anchor="middle">
<text x="80" y="180">늘수록 잘 자라다 멈춘다</text><text x="240" y="180">잘 자라는 온도가 있다</text><text x="400" y="180">알맞을 때 가장 잘 자란다</text><text x="560" y="180">늘수록 잘 자라다 멈춘다</text>
</g>
<g font-size="10.35" fill="#6b6b6b" text-anchor="middle">
<text x="80" y="198">너무 가리면 덜 자란다</text><text x="80" y="214">많다고 계속 늘지 않는다</text>
<text x="240" y="198">너무 낮거나 높으면 멈춘다</text><text x="240" y="214">너무 더우면 상하기도 한다</text>
<text x="400" y="198">물이 모자라면 잎이 시든다</text><text x="400" y="214">넘치면 뿌리가 숨을 못 쉰다</text>
<text x="560" y="198">창을 닫으면 줄어든다</text><text x="560" y="214">많다고 계속 늘지 않는다</text>
</g>
</svg>
```
