## Commit Message Guideline

| commit type | contents |
| --- | --- |
| feat | 기능(새로운 기능) |
| fix | 버그 및 오류 수정 |
| build | build 관련 수정 |
| chore | 기타 변경사항 |
| design | UI 디자인 수정 |
| rename | 파일, 폴더명 혹은 디렉토리 위치 수정 |
| remove | 파일 삭제 |
| style | drawable, theme, color 수정 |
| refactor | 코드 개선 |
| docs | 문서(readme) 작성 |
| release | 버전 릴리즈 |
- 온점은 찍지 않는다.
- 현재 시제로 작성한다.(-ed, -ing 금지)
- 해당 커밋과 관련된 이슈의 번호를 같이 작성한다.

```markdown
feat/#90: add MainActivity
```

## Branch Guideline
### **- master 브랜치(배포용)**
### **- develop 브랜치(개발용)**
### **- feature/#이슈번호(각자 기능 개발할 때 생성할 브랜치 이름 양식)**

- 각자 브랜치 생성 후 develop 브랜치에 merge하고 실제 배포는 master 브랜치에서 진행한다.
- 브랜치 이름은 이슈 번호로 지정한다.
