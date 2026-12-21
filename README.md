# Git 내용 정리

## 1. git add -A: 저장소 전체의 새 파일, 수정, 삭제 사항을 스테이징
## 2. git add .: 현재 디렉터리와 하위 경로의 새 파일, 수정, 삭제 사항을 스테이징

## 3. git pull --no-rebase --no-ff origin main (git pull 충돌)

- ### pull: 원격 변경 사항을 가져와 현재 브랜치 통합
- ### --no-rebase: rebase 대신 merge 방식 사용
- ### no-ff: Fast-forward 가능해도 병합이 필요하면 Merge Commit 생성
- ### origin: 원격 저장소 이름, main: 원격에서 가져올 브랜치 이름

## 4. git rebase
