# 논문 리뷰 Wiki

이 Wiki는 팀원들이 리뷰한 논문을 효과적으로 공유하고 관리하기 위한 공간입니다. 논문 리뷰를 통해 최신 연구 동향을 파악하고 팀 내 지식 공유를 촉진하는 것을 목표로 합니다.

## 시작하기

- [논문 리뷰 작성 가이드](논문-리뷰-작성-가이드)
- [논문 리뷰 템플릿](논문-리뷰-템플릿)
- [리뷰 예시](리뷰-예시)

## 논문 리뷰 목록

### 강화학습
- [Eureka: Human-Level Reward Design via Coding Large Language Models](Eureka-Human-Level-Reward-Design)
- [기타 강화학습 논문들](강화학습-논문-목록)

### 컴퓨터 비전
- [컴퓨터 비전 논문들](컴퓨터-비전-논문-목록)

### 자연어 처리
- [자연어 처리 논문들](자연어-처리-논문-목록)

## 참여 방법

1. [논문 리뷰 작성 가이드](논문-리뷰-작성-가이드)를 읽고 템플릿을 확인합니다.
2. 리뷰할 논문을 선택하고 Wiki에 새 페이지를 생성합니다.
3. 템플릿에 따라 논문 리뷰를 작성합니다.
4. 작성이 완료되면 적절한 카테고리의 목록 페이지에 링크를 추가합니다.


## ATLAS 저장소에 Wiki 추가하기 위한 명령어

ATLAS 프로젝트에 논문 리뷰 Wiki를 추가하려면 다음 명령어를 사용하세요:

1. 먼저 GitHub 웹사이트에서 Wiki 기능을 활성화합니다:
   - 저장소 페이지 → Settings → Features → Wikis 옵션 활성화

2. Wiki 저장소를 로컬에 클론합니다:

```bash
git clone https://github.com/your-username/ATLAS-Attention-based-Task-Learning-And-Segregation-for-Multi-Task-Offline-Reinforcement-Learning.wiki.git
```

3. Wiki 디렉토리로 이동합니다:

```bash
cd ATLAS-Attention-based-Task-Learning-And-Segregation-for-Multi-Task-Offline-Reinforcement-Learning.wiki
```

4. 위에서 제공한 마크다운 파일들을 생성합니다:

```bash
touch Home.md 논문-리뷰-작성-가이드.md 논문-리뷰-템플릿.md 리뷰-예시.md 강화학습-논문-목록.md 컴퓨터-비전-논문-목록.md 자연어-처리-논문-목록.md _Sidebar.md
```

5. 각 파일에 제공된 내용을 복사하여 붙여넣습니다.

6. 변경사항을 커밋하고 푸시합니다:

```bash
git add .
git commit -m "논문 리뷰 Wiki 초기 설정"
git push origin master