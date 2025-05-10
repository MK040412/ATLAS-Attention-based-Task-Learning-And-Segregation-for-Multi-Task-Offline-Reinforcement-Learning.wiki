### 논문 리뷰 Wiki

* [홈](Home)
* [논문 리뷰 작성 가이드](논문-리뷰-작성-가이드)
* [논문 리뷰 템플릿](논문-리뷰-템플릿)
* [리뷰 예시](리뷰-예시)

### 팀원별 논문 리뷰

* [박종일](박종일-논문-리뷰)
* [신혜주](신혜주-논문-리뷰)
* [임정환](임정환-논문-리뷰)
* [linkurz](linkurz-논문-리뷰)
* [민유](민유-논문-리뷰)
* [MK](MK-논문-리뷰)

### 논문 카테고리

* 강화학습
  * [논문 목록](강화학습-논문-목록)
  * [Eureka](Eureka-Human-Level-Reward-Design)
* 컴퓨터 비전
  * [논문 목록](컴퓨터-비전-논문-목록)
* 자연어 처리
  * [논문 목록](자연어-처리-논문-목록)

<div id="custom-sidebar"></div>

<script type="text/javascript">
document.addEventListener('DOMContentLoaded', function() {
  var path = window.location.pathname;
  var page = path.split('/').pop().replace('.html', '');
  
  // 팀원별 커스텀 사이드바 표시
  if (page === '박종일-논문-리뷰') {
    document.getElementById('custom-sidebar').innerHTML = `
      <h3>박종일의 논문 리뷰</h3>
      <ul>
        <li>강화학습 논문
          <ul>
            <li><a href="Eureka-Human-Level-Reward-Design">Eureka</a></li>
            <li><a href="Decision-Transformer">Decision Transformer</a></li>
          </ul>
        </li>
        <li>로보틱스 논문
          <ul>
            <li><a href="Robot-Learning-from-Demonstration">Robot Learning from Demonstration</a></li>
          </ul>
        </li>
      </ul>
    `;
  } else if (page === '신혜주-논문-리뷰') {
    document.getElementById('custom-sidebar').innerHTML = `
      <h3>신혜주의 논문 리뷰</h3>
      <ul>
        <li>컴퓨터 비전 논문
          <ul>
            <li><a href="Vision-Transformer">Vision Transformer</a></li>
            <li><a href="CLIP">CLIP</a></li>
          </ul>
        </li>
      </ul>
    `;
  }
  // 다른 팀원들의 커스텀 사이드바도 유사하게 추가...
});
</script>
```

## 2. 각 팀원의 페이지 생성

각 팀원의 페이지에는 기본 내용과 함께 해당 팀원의 논문 리뷰 목록을 포함시킵니다:

```markdown:박종일-논문-리뷰.md
# 박종일의 논문 리뷰

이 페이지는 박종일 팀원이 리뷰한 논문 목록입니다.

## 강화학습 논문

### [Eureka: Human-Level Reward Design via Coding Large Language Models](Eureka-Human-Level-Reward-Design)
- **저자**: Yecheng Jason Ma, et al.
- **학회/저널**: NeurIPS 2023
- **리뷰 날짜**: 2023-12-15

### [Decision Transformer: Reinforcement Learning via Sequence Modeling](Decision-Transformer)
- **저자**: Lili Chen, et al.
- **학회/저널**: NeurIPS 2021
- **리뷰 날짜**: 2023-12-10

## 로보틱스 논문

### [Robot Learning from Demonstration: A Survey](Robot-Learning-from-Demonstration)
- **저자**: Ahmed H. Qureshi, et al.
- **학회/저널**: International Journal of Robotics Research 2019
- **리뷰 날짜**: 2023-11-20

## 리뷰 예정 논문

- Transformer-based World Models for Reinforcement Learning
- Reinforcement Learning with Human Feedback
```

## 3. 각 팀원의 커스텀 사이드바 파일 생성 (대체 방법)

GitHub Wiki에서 JavaScript가 제대로 작동하지 않을 경우를 대비하여, 각 팀원의 커스텀 사이드바를 별도의 파일로 만들어 페이지 내에 포함시키는 방법도 고려할 수 있습니다:

```markdown:박종일-사이드바.md
### 박종일의 논문 리뷰

* 강화학습 논문
  * [Eureka](Eureka-Human-Level-Reward-Design)
  * [Decision Transformer](Decision-Transformer)
* 로보틱스 논문
  * [Robot Learning from Demonstration](Robot-Learning-from-Demonstration)
* [리뷰 예정 논문](박종일-논문-리뷰#리뷰-예정-논문)
```

그리고 박종일의 페이지에 이 사이드바를 포함시킵니다:

```markdown:박종일-논문-리뷰.md
# 박종일의 논문 리뷰

이 페이지는 박종일 팀원이 리뷰한 논문 목록입니다.

<div style="float: right; width: 25%; border: 1px solid #ddd; padding: 10px; margin-left: 15px;">
  {% include 박종일-사이드바.md %}
</div>

## 강화학습 논문
...
