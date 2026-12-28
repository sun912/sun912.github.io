# sunnie side up

블로그를 [ssu-log.github.io](https://ssu-log.github.io/)로 옮겼습니다. 새 글과 기존 글 수정은 [공식 저장소](https://github.com/ssu-log/ssu-log.github.io)에서 진행합니다.

이 저장소는 예전 주소를 방문하는 독자를 위해 유지합니다. GitHub Pages가 master 브랜치에서 Jekyll로 빌드할 때 `_layouts/moved.html`이 홈, CKA 실습 노트 목차와 1편을 같은 경로의 새 주소로 연결합니다. 기존 그림과 YAML 파일의 직접 링크도 유지합니다.

<details>
<summary>이전 블로그 구성 기록</summary>

GitHub Pages와 Jekyll로 운영하는 개인 프로젝트 블로그입니다. 저장소 루트에 index.html, about.html, language.js, translate-posts.js, translator-worker.js, _config.yml, _posts 폴더를 두고 Settings → Pages에서 Deploy from a branch, master, /(root)를 선택하세요.

## 아이템 하나당 글 하나

직접 만든 아이템 하나를 _posts/YYYY-MM-DD-project.md 파일 하나로 기록합니다. 첫 문단은 목록에 보이는 요약입니다. 같은 아이템에 관한 새 내용은 기존 파일에 이어서 적으면 됩니다.

```markdown
---
title: "아이템 이름"
topics: "Python · FastAPI"
---

무엇을 만들었는지 한두 문장으로 소개합니다.

## 만든 이유

## 구현 과정

## 배운 점
```

글을 쓸 때는 GitHub 저장소에서 Add file → Create new file을 선택하세요. Markdown 파일의 변경 사항을 커밋하면 Pages가 다시 빌드됩니다. 공개할 내용만 커밋하세요. 비공개 사이트의 데이터베이스는 연동되지 않습니다.

## 표지 일러스트

Apricot Bay 시안의 태양과 수면 반사광은 index.html에 SVG로 포함되어 있습니다. 첫 화면은 정지 상태로 시작하고 스크롤 위치에 맞춰 일출이 진행됩니다.

## 영어 모드

한국어 글을 영어 모드에서 열면 브라우저가 원문을 보존한 채 화면에 표시하는 글만 번역합니다. 지원되는 브라우저의 Translator API 또는 기기에서 실행하는 Xenova/opus-mt-ko-en 모델을 사용합니다. 후자는 처음에 jsDelivr와 Hugging Face에서 런타임과 모델을 내려받습니다. 글 자체를 번역 서버에 전송하지 않습니다. 번역에 실패하면 원문이 남고 Retry 버튼이 나타납니다. 코드 블록과 인라인 코드, URL은 번역하지 않습니다. 번역을 제외할 HTML에는 translate="no"를 지정하세요.

</details>
