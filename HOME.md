- 현재 브랜치에 원격 저장소 변경사항 가져오기 (git에서 변경 후 local에서 적용)
```
git pull origin main
```
## 작업 순서
1. 메인 브랜치 최신화: 항상 작업 시작 전에 main (또는 develop) 브랜치의 최신 코드를 가져옵니다.
```
git checkout main
git pull origin main
```
2. 기능 브랜치 생성 및 전환: 자신이 맡은 기능의 브랜치를 생성하고 해당 브랜치로 이동합니다.
```
# 예: 로그인 기능 개발 시
git checkout -b feature/login-auth
```
3. 기능 개발 및 커밋: 해당 브랜치에서 기능을 개발하고, 작은 단위로 자주 커밋합니다. 커밋 메시지는 명확하게 작성합니다
```
# 파일 수정 후
git add .
git commit -m "Add login form UI elements"
```
4. 원격 저장소에 푸시: 작업한 내용을 자신의 기능 브랜치로 원격 저장소(GitHub)에 푸시합니다.
```
git push origin feature/login-auth
```
5. 풀 리퀘스트(Pull Request) 생성: 기능 개발이 완료되면, 자신의 기능 브랜치를 main으로 병합해달라는 풀 리퀘스트를 GitHub에서 생성합니다
