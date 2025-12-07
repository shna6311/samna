# 06. Templates 폴더

## 📌 목적과 역할

**Templates**는 반복적으로 사용하는 노트 양식을 보관하는 공간입니다. 템플릿을 사용하여 **일관성**을 유지하고 **시간을 절약**합니다.

## 📝 어떤 노트가 들어가나요?

### 포함되는 것:
- 프로젝트 템플릿
- 영역(Area) 템플릿
- Literature Note 템플릿
- Permanent Note 템플릿
- 회의록 템플릿
- 일일/주간 노트 템플릿

### 포함되지 않는 것:
- 실제 노트 → 해당 폴더로
- 일회성 양식 → 템플릿 불필요

## 🛠️ 작업 방식과 규칙

### 네이밍 규칙
- 형식: `[용도]-템플릿.md`

### 템플릿 작성 요령
- **가이드 포함**: 각 섹션 설명
- **유연성**: 수정 가능하게
- **일관성**: 같은 유형은 같은 구조

### Obsidian에서 템플릿 사용
1. Settings → Core plugins → Templates 활성화
2. Template folder: `06. Templates`
3. Cmd/Ctrl + P → "Insert template"

### 추천 템플릿

#### Project 템플릿
```markdown
---
tags: [project]
status: 진행중
---

# {{title}}

## 프로젝트 개요
**목표**:
**마감일**:
**완료 조건**:

## 작업 목록
- [ ]

## 관련 링크
- [[]]
```

#### Permanent Note 템플릿
```markdown
---
tags: []
created: {{date}}
---

# {{timestamp}}-{{title}}

[핵심 아이디어 설명]

## 연결
- [[]] - 왜?

## 출처/영감
-

## 발전
- 질문:
```

---

*이 폴더는 '효율'과 '일관성'에 집중합니다.*
