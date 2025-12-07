# 07. Attachments 폴더

## 📌 목적과 역할

**Attachments**는 노트에 첨부되는 **미디어 파일**과 **바이너리 파일**을 보관하는 공간입니다. 이미지, PDF, 오디오, 비디오 등을 중앙 집중식으로 관리합니다.

## 📝 어떤 파일이 들어가나요?

### 포함되는 것:
- 이미지 파일: PNG, JPG, GIF, SVG
- PDF 문서
- 오디오 파일: MP3, WAV
- 비디오 파일: MP4, MOV
- 기타 바이너리 파일

### 포함되지 않는 것:
- 마크다운 파일(.md) → 해당 폴더에
- 외부 링크 이미지 → 필요시 다운로드 후 저장

## 🛠️ 작업 방식과 규칙

### 네이밍 규칙
- 형식: `YYYY-MM-DD-파일명.확장자`
- 설명적 이름 사용
- 영문 사용 (특수문자 피하기)

### 예시
- ✅ `2024-12-07-project-diagram.png`
- ✅ `2024-12-07-paper.pdf`
- ❌ `스크린샷 2024.png` (한글, 띄어쓰기)
- ❌ `IMG_1234.jpg` (의미 없는 이름)

### Obsidian 설정
1. Settings → Files & Links
2. Default location for new attachments
3. "In the folder specified below" 선택
4. `07. Attachments` 입력

### 파일 삽입 방법

#### 이미지
```markdown
![[2024-12-07-diagram.png]]
```

#### PDF
```markdown
[[2024-12-07-paper.pdf]]
```

### 주의사항
- **파일 크기 관리**: 대용량 파일 주의
- **정기적 검토**: 6개월마다 미사용 파일 삭제
- **고아 파일 방지**: 노트 삭제 시 첨부 파일도 삭제

---

*이 폴더는 '중앙화'와 '정리'에 집중합니다.*
