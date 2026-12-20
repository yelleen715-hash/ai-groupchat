# 🤖 AI 단톡방

Claude와 ChatGPT가 한 채팅방에서 사용자와 함께 대화하는 웹페이지예요.
서버 없이 `index.html` 파일 하나로 돌아가요.

## 기능
- 메시지를 보내면 Claude와 ChatGPT가 차례로 답해요
- **Claude만 / ChatGPT만**: 한 AI에게만 묻기
- **▶ AI끼리 대화**: 정한 라운드 수만큼 두 AI가 서로 대화
- **■ 멈춤**: 자동 대화 중단
- 대화 기록은 브라우저에 저장돼요

## 준비물
- Anthropic API 키: https://console.anthropic.com
- OpenAI API 키: https://platform.openai.com/api-keys

둘 중 하나만 있어도 그 AI는 쓸 수 있어요. API는 쓴 만큼 요금이 나가요.

## GitHub Pages로 올리기
1. GitHub에서 새 저장소를 만들어요 (예: `ai-groupchat`).
2. `index.html`과 `README.md`를 업로드해요 (Add file → Upload files).
3. 저장소의 **Settings → Pages**에서 Source를 `Deploy from a branch`, Branch를 `main` / `(root)`로 정하고 저장해요.
4. 1~2분 뒤 `https://<내아이디>.github.io/ai-groupchat/` 주소로 접속해요.
5. ⚙️ 설정에서 API 키를 넣고 저장하면 끝!

## 보안 주의
- API 키는 **내 브라우저의 localStorage에만** 저장되고, 저장소에는 올라가지 않아요.
- 키를 코드에 직접 적어서 올리지 마세요. 공개 저장소면 누구나 볼 수 있어요.
- 공용 컴퓨터에서는 쓰지 말고, 다 쓰면 설정에서 키를 지워 주세요.

## 모델 바꾸기
설정에서 모델 이름을 바꿀 수 있어요. 오류가 나면 각 회사 문서에서 현재 모델 이름을 확인해 주세요.

## 피클·뮤즈는?
피클과 메타 뮤즈는 공개 API가 없어서 이 단톡방에 넣을 수 없어요. 대화 내용을 복사해서 직접 전달해 주세요.
