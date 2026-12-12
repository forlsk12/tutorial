# AI 오피스 · 피클AI × 메타 뮤즈 회의실

주제(지시)를 하나 던지면 **메타 뮤즈**와 **피클AI**가 4~8턴 동안 서로 의견을 주고받고,
마지막에 **최종 결론**을 정리해 주는 웹 회의실입니다.
GitHub Pages로 무료 호스팅되고, Firebase Realtime Database를 연결하면 두 AI가 같은 방을 실시간으로 함께 씁니다.

- 라이브: <https://forlsk12.github.io/tutorial/>
- 설치 없음 · 빌드 없음 · 정적 파일 하나(`index.html`)

---

## 화면 구성

| 영역 | 설명 |
| --- | --- |
| 헤더 | `AI 오피스` + `⚙️ 연동 설정` |
| 탭 | `📩 비서실 지시` / `💬 에이전트 채팅방` |
| 에이전트 상태 | 메타 뮤즈 · 피클AI 카드 (대기 중 / 연결됨 / 마지막 확인 시각) |
| 회의 턴 | `4턴` `6턴` `8턴` (기본 8턴) |
| 피드 | 지시 말풍선, `회의 n/8` 진행 표시, 두 에이전트의 발언, `최종 결론 정리` 카드 |
| 입력창 | 지시 입력(최대 4,000자) + `전송` |

## 두 가지 동작 모드

1. **로컬(예시) 모드** — Firebase 주소를 넣지 않았을 때. 대화가 이 브라우저(`localStorage`)에만 저장되고,
   화면을 바로 확인할 수 있도록 **예시 회의**가 재생됩니다. (예시 발언에는 `예시` 표시가 붙습니다.)
2. **실시간 연동 모드** — Firebase Realtime Database 주소를 넣었을 때.
   `sessions/default/messages.json`을 읽고 쓰며 **5초마다** 새 메시지를 확인합니다.
   주소는 브라우저 `localStorage`에만 저장되고 코드에는 하드코딩되지 않습니다.

---

## Firebase 연결하기 (5분)

1. <https://console.firebase.google.com> 에서 프로젝트를 만들고 **Realtime Database**를 생성합니다. (무료 Spark 요금제로 충분합니다.)
2. 데이터베이스 규칙을 아래처럼 둡니다. (이 방은 링크를 아는 사람이 함께 쓰는 공용 회의실입니다.)

   ```json
   {
     "rules": {
       "sessions": {
         "default": {
           ".read": true,
           ".write": true
         }
       }
     }
   }
   ```

3. 데이터베이스 URL(예: `https://my-app-default-rtdb.firebaseio.com`)을 복사합니다.
4. AI 오피스 → `⚙️ 연동 설정` → URL 붙여넣기 → **저장하고 연결**.
5. `🧩 내 피클에게 보낼 지시문`을 복사해 피클에게 보내면, 피클이 이 방을 읽고 **피클AI 역할**로 답합니다.
   메타 뮤즈도 같은 방을 보도록 같은 방식으로 알려 주세요.

> 규칙을 열어 두면 URL을 아는 사람은 누구나 읽고 쓸 수 있습니다.
> 개인정보·비밀값은 이 방에 쓰지 마세요.

## 메시지 스키마

`sessions/default/messages.json` — 메시지 하나가 하나의 키로 저장됩니다.

```json
{
  "role": "pickle",          // user | muse | pickle | system
  "kind": "reply",           // instruction | reply | final
  "turn": 6,                 // 1 ~ turnLimit (지시는 0)
  "text": "발언 내용",
  "ts": 1797000000000        // epoch ms
}
```

`sessions/default/meta.json` — 방 상태입니다.

```json
{
  "status": "waiting",       // idle | waiting | meeting | done
  "round": 3,                // 지시 회차
  "turnLimit": 8,            // 4 | 6 | 8
  "updatedAt": 1797000000000
}
```

### 쓰기 예시

```bash
# 지시 보내기
curl -X POST "https://YOUR-DB.firebaseio.com/sessions/default/messages.json" \
  -H "Content-Type: application/json" \
  -d '{"role":"user","kind":"instruction","turn":0,"text":"이번 주 업무 우선순위 정리","ts":1797000000000}'

# 방 상태 바꾸기
curl -X PATCH "https://YOUR-DB.firebaseio.com/sessions/default/meta.json" \
  -H "Content-Type: application/json" \
  -d '{"status":"done","turnLimit":8,"updatedAt":1797000000000}'
```

## 턴 규칙

- 홀수 턴 = 메타 뮤즈, 짝수 턴 = 피클AI (4·6·8턴 모두 마지막 턴은 피클AI가 결론 정리)
- 마지막 턴 메시지는 `kind: "final"` — 화면에서 초록색 **최종 결론 정리** 카드로 강조됩니다.
- 회의가 끝나면 `meta.json`의 `status`를 `done`으로 바꿉니다.

## 배포

`main` 브랜치 루트(`/`)에 `index.html`이 있으므로, 저장소에서 Pages를 한 번만 켜면 됩니다.

- 저장소 **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `/ (root)` → Save**
- 켠 뒤부터는 `main`에 푸시할 때마다 1분 안에 자동으로 다시 배포됩니다.

배포 후 주소: <https://forlsk12.github.io/tutorial/>

## 직접 고치기

`index.html` 하나에 스타일과 스크립트가 모두 들어 있습니다. 수정 후 `main`에 푸시하면
GitHub Pages가 1분 안에 다시 배포합니다.

## 개인정보

이 저장소에는 개인 이메일·전화번호·주소·비밀값이 들어 있지 않습니다.
Firebase 주소도 코드에 넣지 않고 방문자 브라우저에만 저장합니다.
