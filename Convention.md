## 브랜치 종류

- main (release)
- develop
- feature
- hotfix
- infra

main ─┬─ develop ─┬─ featureㅤ
      └─ hotfix   └─ infra

## 브랜치 네이밍
- feature/이슈번호

## 브랜치 머지 전략
- Merge

## 커밋 메세지 컨벤션
- :sparkles: 새로운 기능 추가, 구현 커밋
- :art: 디자인 수정 커밋
- :memo: 문서 파일 추가 및 수정 커밋
- :bug: 버그 수정 커밋
- :recycle: 리팩토링 커밋
- :fire: 핫픽스 커밋
- :tada: 릴리즈 태그 커밋

예시) :rocket: release tag v1.0.0

## PR 규칙
- PR 템플릿에 맞춰서 작성
- 2명 어푸르브

```feature_pull_request_template.md
### 연관된 이슈
(close #19)
### 작업 내용
### 스크린샷(선택)
```

```bug_pull_request_template.md
### 연관된 이슈
(close #19)
### 버그원인
### 해결방안
### 참고사항
(이 버그를 수정함으로 영향을 미치는 범위)
### 스크린샷(선택)
```

```feauture_issue_template.md
### 이슈 설명
### todo
### 스크린샷(optional)
```

```bug_issue_template.md
### 버그설명
### 버그재현방법
### 스크린샷 혹은 영상
### 디바이스 정보
### 추가사항
```
## 코드 컨벤션
```
린트 빡세게 안걸기
indent 4

if { 
} else {
}

guard let {
} else {
}

```

