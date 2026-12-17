---
title: '[Github Trends] 2026년 12월 3주 깃헙 트렌드'
date: 2026-12-15 09:00:00
categories:
  - GitHub-trend
tags:
  - github
  - trend
---

# GitHub Trends (12월 3주)

지난주에는 18개 중 17개가 새로 올라와서 "거의 전부 교체된 주"였습니다. 이번 주는 그 중간쯤입니다. 18개 중 7개가 지난주에도 있던 것이고, 11개가 새로 올라왔습니다. 지난주의 awesome-design-md, last30days-skill, formal-math, bitcoin 같은 것들은 빠졌습니다.

숫자는 또 커졌습니다. 18개가 받은 스타를 모두 더하면 91,192개로, 지난주의 65,372개보다 40% 가까이 많습니다. 지난주 끝에 "Qwen4 효과가 한 주 만에 끝나는지 보겠다"고 적었는데, 끝나지 않았습니다. 지난주의 로컬 추론 엔진 세 개가 그대로 남았고, 그중 magnitude는 1위가 되었습니다. 여기에 Qwen4를 돌리고 학습시키는 리파지토리 두 개가 새로 붙었습니다.

이번 주에도 새로 올라온 11개는 왜 올라왔는지를 찾아봤습니다. 이유가 글로 확인되는 것과 시점만 맞아서 짐작한 것은 나눠서 적었고, 찾아본 곳은 링크로 달아두었습니다.

<!-- more -->

### Qwen4 2주째

지난주에 "로컬 추론 엔진 네 개"로 묶었던 것 중 omlx만 빠지고 세 개가 남았습니다. 새로 올라온 두 개까지 다섯 개가 받은 스타를 더하면 25,430개로, 이번 주 전체의 4분의 1이 넘습니다. 다섯 개 모두 "클라우드 API 대신 내 컴퓨터에서 오픈 모델을 쓴다"는 쪽이고, 셋은 모델을 돌리는 엔진, 둘은 그 위에서 쓰는 앱입니다.

**[1. magnitudedev / magnitude](https://github.com/magnitudedev/magnitude)** 는 내 그래픽카드 메모리보다 큰 모델을 돌려주는 로컬 추론 엔진입니다. 요즘 큰 오픈 모델은 대부분 MoE 구조라서 토큰 하나를 만들 때 전체의 일부만 쓰는데, 자주 쓰는 부분은 GPU에, 나머지는 RAM과 SSD에 두고 다음에 필요할 부분을 미리 끌어올리는 방식입니다. 돌린 모델은 Codex나 OpenCode 같은 코딩 에이전트에 바로 연결할 수 있습니다. 지난주 3위에서 1위로 올라왔고, 받은 스타도 3,172개에서 8,440개로 두 배 반이 넘게 늘었습니다.

이번 주에는 글이 계속 나왔습니다. 12월 9일 dev.to에는 249GB인 DeepSeek V4.1 Flash를 48GB 맥에서 초당 7토큰쯤으로 돌리는 원리를 설명한 [글](https://dev.to/ianwieds/a-552b-model-on-a-48-gb-mac-isnt-a-memory-problem-its-a-guessing-problem-509n)이 올라왔고, 12월 14일 Technology.org는 "SSD에서 큰 모델을 돌려 GitHub 트렌딩 1위"라는 [기사](https://www.technology.org/2026/12/14/magnitude-open-source-inference-engine-gpu-ram-ssd-github-trending/)에서 관심이 몰린 이유로 메모리 값이 오른 것을 꼽았습니다. NVMe SSD가 그만큼의 RAM보다 훨씬 싸다는 것이죠. 그 사이에 CLI 릴리스가 0.3.20부터 0.3.31까지 열두 번 나왔고, 마지막 0.3.31은 12월 14일에 공개된 DeepSeek-V4.1-Flash-1214를 바로 목록에 넣었습니다.

**[6. jesdga95 / basalt](https://github.com/jesdga95/basalt)** 는 NVIDIA Blackwell 그래픽카드( RTX 50 시리즈 등 )에서만 돌아가는 로컬 추론 엔진입니다. 아무 하드웨어에서나 돌리는 대신 한 세대의 GPU에 맞춰 속도를 끌어올리는 쪽이고, 띄운 서버는 OpenAI API와 Anthropic API 형식을 둘 다 받아서 기존 도구를 그대로 붙일 수 있습니다. 4위에서 6위로 내려왔지만, 받은 스타는 1,879개에서 3,262개로 늘었습니다.

![basalt의 웹 화면. 초당 토큰 수와 요청 기록을 보여준다](https://raw.githubusercontent.com/jesdga95/basalt/7bfd9828d1e3884098b591988b09e1d44c4429a0/docs/img/frontend.webp)

이번 주에 v0.7.2와 v0.7.3이 나오면서 Qwen4를 12GB와 16GB 그래픽카드에서도 돌릴 수 있게 되었습니다. 12월 12일에는 "RTX 5090 한 장에서 35B 모델로 초당 473토큰, 이게 이 리파지토리가 트렌딩에 계속 보이는 이유"라는 [X 글](https://x.com/OwnYourCompute/status/2131856617792749803)도 올라왔고, 지난주에 소개한 explainx의 [글](https://explainx.ai/blog/basalt-local-inference-engine-nvidia-blackwell-rtx-5090-qwen4-v0-7-0-december-2026)도 주간 트렌딩에 올라 있다고 내용을 덧붙였습니다. ( 473토큰은 커뮤니티에서 나온 가장 좋은 기록이라는 점은 감안해야겠네요. )

**[9. Niko1221 / Strata](https://github.com/Niko1221/Strata)** 는 설치 파일 하나로 깔고 모델을 고르면 바로 대화할 수 있게 해주는 로컬 AI 앱이고, 안에 자체 추론 엔진이 들어 있습니다. 모델마다 12GiB, 24GiB, 32GiB 그래픽카드에 맞춘 묶음을 따로 준비해둔 것이 특징입니다. 6위에서 9위로, 받은 스타는 8,036개에서 7,858개로 거의 그대로입니다. 지난주보다 조금 줄어든 것은 이 묶음에서 Strata 하나뿐입니다.

![Strata 앱에서 모델과 대화하는 화면](https://raw.githubusercontent.com/Niko1221/Strata/a88dd186889428aff77f9c1d2ad24974d06e2957/docs/media/app-chat.png)

**[10. PurpleDoubleD / locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored)** 는 로컬 모델로 대화하고, 이미지와 영상을 만들고, 코딩 에이전트까지 쓸 수 있게 한 데스크톱 앱입니다. 3,737개를 받았습니다. 설치하고 모델을 고르면 끝이고, 도커나 터미널, 설정 파일을 만질 일이 없다는 것을 내세웁니다. 대화는 RAM 8GB인 PC에서도 돌아가고, 이미지는 VRAM 6~8GB, 큰 영상 모델은 12GB 이상을 잡으라고 적혀 있습니다. 로컬은 무료이고, GPU가 부족하면 같은 앱에서 유료 클라우드로 돌릴 수 있게 해두었습니다. 올해 3월에 만들어졌고 AGPL-3.0 라이선스입니다.

![locally-uncensored에서 대화하며 이미지를 만드는 모습](https://raw.githubusercontent.com/PurpleDoubleD/locally-uncensored/b535fbfd5212b80448679696bb3f177ba429bf04/docs/demo.gif)

이유는 분명했습니다. 12월 8일 나온 3.1.6의 "추가된 것" 첫 줄이 "Qwen 4를 모델 목록에, 원본과 검열 해제판 둘 다"이고, 이 릴리스를 소개한 [AI/TLDR](https://ai-tldr.dev/releases/purpledoubled-locally-uncensored-3-1-6/)은 "Qwen 4는 이번 주 로컬 사용자들이 시험해보는 모델이고, 이 릴리스로 터미널을 모르는 사람도 그걸 돌릴 수 있다"고 적었습니다. 그날 하루에만 1,094개를 받았네요. Qwen4가 Apache 2.0으로 풀리면서 검열을 걷어낸 변형이 쏟아졌다는 [Cybernews 기사](https://cybernews.com/security/qwen4-35b-sparks-uncensored-ai-boom-millions-downloads/)도 같은 날 나왔습니다.

**[12. unslothai / unsloth](https://github.com/unslothai/unsloth)** 는 오픈 모델을 내려받아 돌리고, 내 데이터로 파인튜닝까지 할 수 있는 데스크톱 앱입니다. 2,133개를 받았고, 전체 스타가 8만 개를 넘는 오래된 프로젝트입니다. 원래는 LLM 파인튜닝을 빠르고 메모리를 덜 쓰게 해주는 Python 라이브러리로 알려졌는데, 지금은 윈도우, 맥, 리눅스 설치 파일이 있는 앱이 되었습니다. 이렇게 돌린 로컬 모델을 Claude Code나 Codex에 붙이는 방법도 문서로 정리해두었습니다. Apache 2.0 라이선스입니다.

![Unsloth 데스크톱 앱에서 Qwen4 모델을 고른 화면](https://raw.githubusercontent.com/unslothai/unsloth/8c34ad18012484807fa4b03acc3bf8f3f7582661/images/unsloth-desktop-qwen4.png)

이번 주 릴리스 네 개의 제목이 전부 Qwen4입니다. 12월 10일 릴리스에서 RTX 5090 기준 초당 250토큰이 400~450토큰으로 빨라졌고, 12월 11일에는 GGUF 파일을 그대로 학습시키는 기능이 들어갔습니다. [문서](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training)에는 Qwen4-35B-A3B를 VRAM 8GB와 RAM 32GB로 파인튜닝할 수 있다고 적혀 있고, [AlphaSignal](https://alphasignal.ai/news/unsloth-now-fine-tunes-35b-models-on-8gb-consumer-gpus)도 같은 날 이 내용을 기사로 냈습니다. 다만 이게 스타의 이유라고 적어둔 글은 찾지 못해서, 시점이 맞는다는 짐작입니다.

지난주에는 "GPU에 다 들어가지 않는 모델을 어떻게 나눠 들 것인가"가 공통점이었는데, 이번 주에는 같은 생각이 학습 쪽( unsloth )과 일반 사용자용 앱 쪽( locally-uncensored )까지 번졌습니다.

### [8. stablyai / orca](https://github.com/stablyai/orca)

orca는 내가 이미 쓰고 있는 Claude Code나 Codex 구독으로 코딩 봇을 여러 개 띄워 일을 맡기는 도구입니다. Slack이나 Linear, GitHub에서 봇에게 버그를 고쳐달라고 하면, 봇이 작업해서 테스트까지 마친 PR을 돌려줍니다.

![orca에서 봇에게 일을 맡기는 화면](https://raw.githubusercontent.com/stablyai/orca/353a1efe4889e8b63d622b7936b7b75870465b67/docs/assets/readme-features/bots.webp)

순위는 8위지만 이번 주에도 받은 스타가 20,076개로 압도적인 1등입니다. 지난주 17,137개보다 더 늘었고, 두 번째로 많이 받은 magnitude의 두 배가 넘습니다. deno( 8,792개 )를 넘은 것은 이번 주 18개 중 orca 하나뿐이고, 2주 연속입니다. 이번 주에도 거의 매일 릴리스가 나왔습니다.

### [4. RinDig / icm-architect](https://github.com/RinDig/icm-architect)

icm-architect는 에이전트에게 맡길 일을 "폴더 구조"로 설계해주는 에이전트 스킬입니다. 하려는 일을 설명하면 단계마다 번호를 붙인 폴더, 각 단계에서 무엇을 읽고 무엇을 만들지 적은 마크다운 파일, 그리고 에이전트가 맨 처음 읽을 `AGENTS.md`를 만들어줍니다. 이미 어질러진 폴더나 저장소를 주면 파일을 분류해서 그 구조로 옮겨주기도 합니다. 4,326개를 받았습니다.

[![Jake Van Clief의 영상 "Stop Building AI Agents. One Folder Helped Me Make $753,000 in 3 Months"](https://img.youtube.com/vi/KLRIjQHptxo/hqdefault.jpg)](https://www.youtube.com/watch?v=KLRIjQHptxo)

코드 없이 `SKILL.md`와 마크다운 파일 몇 개로 되어 있어서, Claude Code, Codex, Gemini CLI, Cursor처럼 스킬을 읽는 에이전트라면 어디에든 넣을 수 있습니다. 바탕에는 "Interpretable Context Methodology"라는 [논문](https://arxiv.org/abs/2603.16021)이 있는데, 여러 에이전트를 엮는 코드를 짜는 대신 번호 붙은 폴더로 순서를, 폴더 계층으로 맥락의 범위를, 마크다운 파일로 상태를 표현하자는 것입니다. 단계마다 사람이나 스크립트의 확인을 두고, 기억이 없는 에이전트가 파일만 읽고 지금 상태를 말할 수 있는지로 결과를 검사한다는 것이 재미있었습니다. ( 이 블로그의 트렌드 글도 비슷한 방식으로 쓰고 있어서 더 눈에 들어왔네요. ) 올해 7월에 만들어졌고 MIT 라이선스입니다.

이번 주에 올라온 이유는 분명합니다. 12월 9일 이 방법론을 만든 Jake Van Clief가 "AI 에이전트 만들기를 그만두세요. 폴더 하나로 석 달에 75만 3천 달러를 벌었습니다"라는 [영상](https://www.youtube.com/watch?v=KLRIjQHptxo)을 올렸고, 영상 설명의 "영상에서 언급한 것" 첫 줄이 이 리파지토리입니다. 닷새 만에 조회수가 38만 회를 넘었습니다. 리파지토리 자체는 10월 이후로 커밋이 없었으니, 영상 하나로 올라온 셈입니다.

### [14. hindsightai / hindsight](https://github.com/hindsightai/hindsight)

hindsight는 AI 에이전트에 붙이는 장기 기억 서버입니다. 에이전트가 대화나 작업에서 겪은 일을 보내 저장해두면(retain), 다음 작업 때 관련된 기억을 찾아 돌려주고(recall), 쌓인 기억을 되짚어 정리된 관찰로 만들어둡니다(reflect). 기존 LLM 호출을 두 줄로 감싸서 붙이거나, MCP 서버로 코딩 에이전트에 연결할 수 있습니다. "대화를 기억하는 것"보다 "겪은 일에서 배우는 것"을 내세웁니다.

![hindsight의 세 가지 동작: 저장(retain), 꺼내기(recall), 되돌아보기(reflect)](https://raw.githubusercontent.com/hindsightai/hindsight/9da82330b849a3f947edfe2e3295e4273a89d739/hindsight-docs/static/img/hindsight-overview.webp)

8,313개로 이번 주에 세 번째로 많이 받았습니다. 작년 10월에 만들어졌고 MIT 라이선스입니다.

12월 1일에는 회사 이름이 Vectorize에서 Hindsight AI로 바뀌면서 리파지토리도 지금 주소로 옮겨왔습니다( [발표](https://hindsight.ai/blog/vectorize-is-now-hindsight-ai) ). 12월 14일에 올라온 1주년 [블로그 글](https://github.com/hindsightai/hindsight/blob/main/hindsight-docs/blog/2026-12-14-happy-birthday-hindsight.mdx)에는 "이번 주에 Mem0를 넘어 오픈소스 에이전트 기억 분야에서 스타가 가장 많은 프로젝트가 되었다"고 적혀 있습니다. 그런데 무엇이 이번 주에 스타를 몰아왔는지는 찾지 못했습니다. 이름을 바꾼 소식이나 Mem0를 넘었다는 것이 이유일 수도 있지만, 이건 제 짐작입니다.

### [2. mksglu / context-mode](https://github.com/mksglu/context-mode)

context-mode는 Claude Code 같은 코딩 에이전트의 컨텍스트 창이 도구 출력으로 가득 차지 않게 해주는 플러그인입니다. 에이전트가 큰 파일을 읽거나 긴 로그를 내는 명령을 돌리면 보통 그 결과가 통째로 컨텍스트에 들어가는데, 이 플러그인은 그 일을 로컬 샌드박스에서 돌리고 전체 출력은 내 컴퓨터의 SQLite에 넣어둔 뒤 에이전트가 찾는 부분만 돌려줍니다. 10KB 넘는 출력에서 돌려주는 양이 중간값 기준 99.4% 줄었다고 합니다. 에이전트 열한 개를 지원하고, 4,998개를 받았습니다. 라이선스는 Elastic License 2.0이라 오픈소스가 아니라 "소스 공개"입니다.

![context-mode의 측정 결과. 도구별 원래 출력 크기와 에이전트에게 돌려준 크기를 비교한 막대그래프](https://raw.githubusercontent.com/mksglu/context-mode/09b0c66492674f670892beef0a42a48c5300d0a6/docs/assets/readme/fig-saving-light.png)

재미있는 것은 이 리파지토리가 날마다 스타 수를 [파일](https://github.com/mksglu/context-mode/blob/main/docs/assets/readme/data/adoption-history.json)로 남겨둔다는 점입니다. 그걸 보면 12월 9일까지는 하루에 110개 남짓이었다가 10일 292개, 11일 462개, 12일부터는 하루 1,000개가 넘게 받았습니다. 그런데 10일에 무슨 일이 있었는지는 찾지 못했습니다. 그 주에 나온 릴리스는 버그 수정뿐이었고, Hacker News에도 이번 주에 올라온 글은 없었습니다.

### 에이전트가 아닌 것들

**[3. langbot-app / LangBot](https://github.com/langbot-app/LangBot)** 은 ChatGPT, DeepSeek, Claude 같은 모델이나 Dify, n8n으로 만든 에이전트를 Discord, Slack, Telegram, 위챗, QQ 같은 채팅방에 봇으로 붙여주는 플랫폼입니다. 커뮤니티 질문에 문서를 보고 답하거나, 사내 메신저에서 문서를 찾아주거나, 고객 문의에 답하는 봇을 만들 때 씁니다. 5,089개를 받았고, 2022년에 만들어져 Apache 2.0 라이선스입니다. 이번 주에 소개 문구를 "채팅 안에서 일하는 AI 에이전트"로 다시 쓰고, 맥과 윈도우용 데스크톱 앱 베타와 v4.12.2를 냈습니다. 시점은 맞지만 이게 이유라고 적어둔 곳은 없어서 짐작입니다.

![LangBot 관리 화면](https://raw.githubusercontent.com/langbot-app/LangBot/fe58761a5df06343eca9d59d6847d6675c6db34d/res/langbot-overview.png)

**[5. BitterSecurity / Decepticon](https://github.com/BitterSecurity/Decepticon)** 은 모의 해킹(레드팀) 작업을 AI 에이전트가 계획하고 실행하게 하는 도구입니다. 도커로 띄운 샌드박스 안에서 에이전트가 터미널과 브라우저를 쓰고, 필요하면 BloodHound( 액티브 디렉터리 공격 경로 분석 ), Sliver( C2 서버 ), Ghidra( 바이너리 분석 )도 띄워서 씁니다. 방어 쪽 조사를 하는 블루팀 모드도 있습니다. 4,770개를 받았습니다. README가 "또 AI 해커야? nmap 돌리고 보고서 쓰는 거겠지"로 시작하는 게 재미있습니다. 12월 8일 README에 "유료로 팔던 웹 작업 공간을 무료로, 직접 호스팅할 수 있는 도커 이미지로 풀겠다"는 예고가 올라왔는데( [PR #1313](https://github.com/BitterSecurity/Decepticon/pull/1313) ), 에이전트가 이 도구들을 쓰는 모습을 브라우저 한 화면에서 볼 수 있게 한 것이라고 합니다. 아직 나온 것은 아니고, 시점이 맞아서 짐작한 것입니다. ( 보안 도구이니 쓸 때는 허락받은 대상에만 써야겠죠. )

![Decepticon 웹 작업 공간 미리보기. 에이전트가 쓰는 터미널과 작업 기록이 한 화면에 보인다](https://raw.githubusercontent.com/BitterSecurity/Decepticon/37498c82d828f00a3c81211ae6f0ae5fa859e984/assets/web-preview/01-workspace.png)

**[7. koala73 / worldmonitor](https://github.com/koala73/worldmonitor)** 는 전 세계 뉴스와 분쟁, 군용기 항적, 해상 요충지, 시장, 국가별 불안정 지수를 지도 하나에 모아 실시간으로 보여주는 대시보드입니다. 여러 뉴스 피드를 AI로 요약해 브리핑도 만들어주고, 웹과 데스크톱 앱, 터미널( `npx worldmonitor` ), MCP 서버로 쓸 수 있습니다. 3,140개를 받았고 전체 스타가 9만 개를 넘습니다. 12월 9일과 11일에 트렌딩에 올라 있다는 글( [AI Frontier Post](https://aifrontierpost.com/articles/world-monitor-global-intelligence-dashboard-tutorial/), [Crazy Coders Lab](https://crazycoderslab.com/worldmonitor-open-source-global-intelligence-dashboard-terminal-mcp-server-sdk-github-2026/) )은 있지만 이유는 적혀 있지 않았고, 릴리스도 버그 수정뿐이었습니다. 이번 주에 따로 무슨 일이 있었다기보다 원래 꾸준히 많이 받는 리파지토리인 것 같은데, 이것도 짐작입니다.

![World Monitor 대시보드. 세계 지도 위에 사건과 위험 신호가 표시된다](https://raw.githubusercontent.com/koala73/worldmonitor/f9f57b1a0514f6c04af8de589013dc1459810b0f/docs/images/worldmonitor-7-mar-2026.jpg)

**[17. ethanplusai / sellbird](https://github.com/ethanplusai/sellbird)** 는 B2B 영업 메일을 대신 보내주는 도구입니다. 내 고객이 될 만한 회사를 찾고, 그 회사의 결정권자와 이메일 주소를 확인한 뒤, 한 사람씩 다른 메일을 써서 보내고 답장까지 처리합니다. 내 컴퓨터에서 내 Claude나 ChatGPT 요금제로 돌아가고, 기본으로는 내가 승인하기 전에 아무것도 나가지 않습니다. 2,250개를 받았습니다. 11월에 Harvey에서 이름을 바꿨는데, Harvey라는 이름의 AI 회사가 따로 있기 때문입니다. 이번 주에 2,271개쯤 받았다는 [글](https://explainx.ai/blog/sellbird-open-source-cold-email-agent-claude-code-codex-subscription-risks-december-2026)은 있지만 이유는 찾지 못했습니다.

![Claude 안에서 sellbird에게 오늘 처리할 일을 묻는 화면](https://raw.githubusercontent.com/ethanplusai/sellbird/b9787e43dd06f75fb000b42aab8cd611fd93abb4/docs/screenshots/in-claude-light.png)

**[15. forcedotcom / sf-skills](https://github.com/forcedotcom/sf-skills)** 는 Claude Code나 Codex 같은 에이전트가 Salesforce 앱을 만들 수 있게 Apex, Flow, LWC, SOQL, 권한 설정 같은 Salesforce 개발 지식을 담은 스킬 모음이고, Salesforce가 직접 냈습니다. README의 데모에서는 자연어 요청 하나로 Lightning 앱을 만들어 Salesforce에 배포까지 합니다. 412개를 받았습니다. 이번 주에 1.74.0과 1.75.0이 나왔고, 1.75.0에서는 스킬 155개가 새로 나오거나 바뀌었습니다. [AlphaSignal](https://alphasignal.ai/repo/salesforce-releases-sf-skills-so-coding-agents-master-its-platform-rules)이 "한 주에 200개 넘게 받았다"고 다뤘지만 이유는 적혀 있지 않아서, 릴리스 시점으로 짐작만 합니다.

![Claude Code가 sf-skills로 Salesforce Lightning 앱을 만들고 배포하는 데모](https://raw.githubusercontent.com/forcedotcom/sf-skills/fab973be4785b7f18d776479b74636c62490bb04/docs/media/development-demos/claude-salesforce-development-2.5.0.gif)

**[18. xtool-org / xtool](https://github.com/xtool-org/xtool)** 은 맥 없이 리눅스나 윈도우(WSL)에서 iOS 앱을 빌드하고, 서명해서 아이폰에 설치까지 해주는 명령줄 도구입니다. Xcode 대신 SwiftPM 패키지를 iOS 앱으로 만들어주고, 애플 개발자 계정 작업도 명령으로 처리합니다. 1,687개를 받았고, 이번 주에 가장 반가웠습니다. 지금 베타인 2.0에서는 핫 리로드와 Xcode 프로젝트 빌드, 맥 앱 컴파일까지 들어갔다고 합니다. 12월 들어 트렌딩에 오른 날 하루 531개를 받았다는 [The Terminal 기사](https://theterminal.space/software/xtool-2-beta-xcode-projects-2-3x-claim-linux-storyboards-missing)는 있지만, 2.0 베타는 11월에 나왔고 이번 주에는 커밋이 거의 없어서 왜 지금인지는 찾지 못했습니다.

![VS Code에서 xtool로 iOS 앱을 빌드하는 화면](https://raw.githubusercontent.com/xtool-org/xtool/27c3022a2c029a18c3ce25915b4233caf823d6a0/Documentation/xtool.docc/Resources/Cover.png)

### 남은 것들

지난주 1위였던 [openui](https://github.com/thesysdev/openui)는 모델이 글 대신 화면( UI )을 바로 만들어 내게 하는 "생성형 UI" 프레임워크입니다. 11위로 내려왔고 5,688개에서 3,628개를 받았습니다. 앤드루 응의 [openworker](https://github.com/andrewyng/openworker)는 내 컴퓨터에서 내 모델 키로 일하는 데스크톱 AI 동료 앱인데, 5위에서 13위로, 2,300개에서 1,799개로 줄었습니다. 아이디어나 코드베이스를 인터랙티브 다이어그램으로 그려주는 에이전트 스킬 [archify](https://github.com/tt-a1i/archify)는 14위에서 16위로 내려왔지만 4,283개에서 5,274개로 오히려 늘었습니다. 셋 다 README는 다시 읽지 않았고, 자세한 설명은 지난주 글에 있습니다.

### 숫자로 보면

이번 주에 받은 스타 수를 그려봤습니다. 주황색이 Qwen4 묶음 다섯 개이고, 회색 눈금은 지난주에도 있던 것들의 지난주 스타 수, 점선은 2018년 6월 1위였던 deno의 8,792개입니다.

![2026년 12월 3주 트렌딩 리파지토리별 주간 스타 수](/images/2026/12/github-trends-w3-stars.svg)

orca 하나가 20,076개로 점선을 크게 넘었고, magnitude( 8,440개 ), hindsight( 8,313개 ), Strata( 7,858개 )가 점선 바로 아래에 모여 있습니다. 지난주에 남은 7개가 받은 스타는 42,495개에서 50,337개로 늘었고, 새로 올라온 11개가 40,855개를 받았습니다.

이번 주에는 순위와 받은 스타 수가 지난주보다는 조금 덜 따로 놉니다. 1위 magnitude가 두 번째로 많이 받았습니다. 그래도 가장 많이 받은 orca는 8위, 세 번째로 많이 받은 hindsight는 14위입니다.

Qwen4 효과는 2주째에 오히려 커졌습니다. 다음 주에는 12월 14일에 나온 DeepSeek-V4.1-Flash-1214가 이 흐름을 이어받는지 보겠습니다.

끝.
