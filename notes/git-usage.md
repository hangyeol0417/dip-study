# Git 사용법 정리 (dip-study)

## 1. 처음 한 번만

```powershell
git config --global user.name "이름"
git config --global user.email "이메일"
```

## 2. 새 컴퓨터에서 저장소 받기 (clone)

```powershell
git clone https://github.com/hangyeol0417/dip-study.git
cd dip-study
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

- Private 저장소라 처음에 브라우저 로그인 창이 뜨면 GitHub 계정으로 승인한다.
- 노트북 커널은 새로 만든 venv를 선택한다.

## 3. 작업 흐름

| 시점         | 명령어                                            |
| ------------ | ------------------------------------------------- |
| 작업 시작 전 | `git pull`                                        |
| 작업 끝낸 후 | `git add .` → `git commit -m "설명"` → `git push` |

```powershell
git pull

# ... 작업 ...

git add .
git status
git commit -m "ch09 실습 추가"
git push
```

## 4. 자주 쓰는 명령어

| 명령어              | 설명                    |
| ------------------- | ----------------------- |
| `git status`        | 변경된 파일 확인        |
| `git log --oneline` | 커밋 기록 보기          |
| `git diff`          | 수정 내용 비교          |
| `git remote -v`     | 연결된 원격 저장소 확인 |

## 5. 주의사항

- `venv/` 폴더는 올리지 않는다 (`.gitignore`에 등록됨).
- 패키지를 새로 설치했다면 `pip freeze > requirements.txt`로 갱신한 뒤 커밋한다.
- 교재 PDF는 올리지 않는다 (`*.pdf`가 `.gitignore`에 등록됨).
- 한 파일이 100MB를 넘으면 push가 거부된다.
- push하지 않은 채 다른 컴퓨터에서 수정하면 충돌이 날 수 있다.
- 인증 실패 시 비밀번호가 아니라 브라우저 로그인 또는 Personal Access Token을 사용한다.

## 6. 자주 나는 오류

| 오류                           | 해결                                                 |
| ------------------------------ | ---------------------------------------------------- |
| `Authentication failed`        | `cmdkey /delete:git:https://github.com` 후 다시 push |
| `remote origin already exists` | `git remote set-url origin 새주소`                   |
| pull이 거부됨                  | 먼저 `git add .` → `git commit`을 하고 다시 pull     |
