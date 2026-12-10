---
title: '[Github Trends] 2026년 12월 2주 깃헙 트렌드'
date: 2026-12-09 09:00:00
categories:
  - GitHub-trend
tags:
  - github
  - trend
---

# GitHub Trends (12월 2주)

지난주에는 15개 중 13개가 그대로 남아서 "목록이 거의 바뀌지 않은 주"라고 적었습니다. 이번 주는 정반대입니다. 18개 중에 지난주에도 있던 것은 [last30days-skill](https://github.com/mvanhorn/last30days-skill) 하나뿐이고, 나머지 17개가 전부 새로 올라왔습니다. ( 지난주의 plannotator, stitch-skills, modern-web-guidance-src, nod, obsidian-skills가 모두 빠졌습니다. )

숫자도 커졌습니다. 18개가 받은 스타를 모두 더하면 65,372개로, 지난주 15개의 합인 26,449개의 두 배 반 가까이 됩니다. 주제를 하나 꼽자면 "큰 모델을 내 컴퓨터에서 돌리기"입니다. 로컬 추론 엔진이 네 개나 올라왔는데, 찾아보니 모두 같은 사건 하나에서 시작된 흐름이었습니다.

이번 주에는 새로 올라온 리파지토리마다 왜 트렌딩에 올랐는지도 찾아봤습니다. 릴리스 기록과 기사, 커뮤니티 글을 뒤졌고, 출처에서 계기가 직접 확인되는 것은 **확인**, 시점이 맞아서 그렇게 보이는 것은 **추정**으로 표시했습니다. 출처는 항목마다 링크로 달아두었습니다.

<!-- more -->

### [7. stablyai / orca](https://github.com/stablyai/orca)

순위는 7위지만 이번 주에 받은 스타가 17,137개로 압도적인 1등인 TypeScript 리파지토리입니다. 2위보다 두 배 이상 많고, 지난 몇 주 동안 비교 기준으로 삼아온 2018년의 deno( 8,792개 )를 넘은 것도 11월 3주의 astryx 이후 3주 만입니다. 올해 3월에 만들어져 전체 스타가 16만 개를 넘습니다.

README의 한 줄 소개는 "에이전트 IDE 안의 봇"입니다. 내가 이미 쓰고 있는 Claude Code나 Codex 구독을 그대로 가져와서 돌리는 것이 핵심이고, Slack이나 Linear, GitHub에서 봇에게 버그를 고쳐달라고 하면 테스트까지 마친 PR을 받아볼 수 있다고 합니다. 큰 작업을 하나 맡기면 에이전트가 일을 나눠서 각자의 워크트리에서 일하는 하위 에이전트들을 띄우고, 결과를 모아서 돌려주는 기능도 있습니다.

기능 목록이 꽤 깁니다. 에이전트가 만든 diff에서 바뀐 줄을 집어 메모를 남겨 되돌려보내고, 실패한 CI나 PR 리뷰 코멘트를 다시 에이전트에게 넘기고, 노트북을 덮어도 원격 서버나 클라우드 VM에서 계속 돌아가게 하고, 모바일 앱으로 "에이전트가 당신을 기다린다"는 알림을 받습니다. 봇의 성격과 기억이 `SOUL.md`, `MEMORY.md`라는 평범한 마크다운 파일이라 직접 읽고 고칠 수 있다는 점도 눈에 띕니다.

릴리스 번호가 v1.4.301이고 오늘만 두 번 나왔습니다. 정말 매일 내보내는 것 같네요. ( Homebrew로 설치할 때 그냥 `orca`라고 치면 Plotly의 전혀 다른 프로그램이 깔리니 꼭 전체 이름을 쓰라는 안내가 있는데, 이런 친절함이 좋았습니다. ) MIT 라이선스입니다.

**왜 떴을까 ( 확인 )** 이번 주에 따로 터진 일이 있다기보다, 11월 하순에 나온 봇 기능이 3주째 힘을 받고 있습니다. 11월 21일 무렵 나온 v1.4.269에서 봇이 돌아가는 에이전트가 여덟 가지 더 늘고, 그룹방에서 봇끼리 일을 넘겨주게 되었습니다( [v1.4.269 릴리스 노트](https://newreleases.io/project/github/stablyai/orca/release/v1.4.269) ). [Trendshift 기록](https://trendshift.io/repositories/26256)을 보면 11월 20일부터 매일 900~3,200개씩 스타를 받았고, 11월 25일에는 전체 2위까지 올랐습니다.

### 로컬 추론 엔진 네 개

이번 주에 가장 눈에 띄는 흐름입니다. 네 개가 받은 스타를 더하면 14,094개입니다.

네 개가 한꺼번에 올라온 이유는 같습니다. 12월 4일 알리바바가 Qwen4의 첫 오픈 웨이트 모델인 Qwen4-35B-A3B를 Apache 2.0 라이선스로 공개했고( [The New Stack](https://thenewstack.io/alibaba-qwen4-open-weights/) ), 네 엔진 모두 며칠 안에 이 모델을 돌릴 수 있게 업데이트를 내놓았습니다. 35B 중 3B만 쓰는 MoE 모델이라, 아래에서 보듯 이 엔진들이 풀려는 문제에 딱 맞는 모델이기도 합니다.

**[6. Niko1221 / Strata](https://github.com/Niko1221/Strata)** 는 8,036개로 이번 주에 두 번째로 많이 받았습니다. "큰 AI 모델을 일반 소비자용 하드웨어에서"라는 소개처럼, 윈도우와 리눅스, 맥에 설치 파일 하나로 깔고 모델을 고르면 바로 대화를 시작할 수 있게 만든 C++ 앱입니다. 모델마다 12GiB, 24GiB, 32GiB 그래픽카드에 맞춘 "팩"을 따로 준비해두고, 6GiB 그래픽카드나 16GiB 맥에서도 시작은 할 수 있다고 합니다. 9월에 만들어졌고 MIT 라이선스입니다.

**왜 떴을까 ( 확인 )** Qwen4가 나온 12월 4일 당일 v0.2.26으로 바로 지원했습니다( [Linux Compatible](https://www.linuxcompatible.org/story/strata-0226-adds-qwen435ba3b-support-with-new-engine-and-speed-extras/) ). 다음 날에는 하루에 787개를 받았다는 기사도 나왔는데, 12GB 그래픽카드에서 125B 모델을 돌린 결과가 화제가 된 것과 꾸준한 업데이트를 이유로 꼽았습니다( [Blockchain.News](https://blockchain.news/news/strata-ai-github-trending) ).

**[3. magnitudedev / magnitude](https://github.com/magnitudedev/magnitude)** 는 3,172개를 받은 Rust 리파지토리입니다. README의 FAQ가 이 분야를 이해하는 데 도움이 되었습니다. 요즘 큰 오픈 모델은 대부분 수백 개의 "전문가(expert)"로 나뉜 MoE 구조이고, 토큰 하나를 만들 때 그중 5% 정도만 쓰입니다. 그래서 공통 레이어와 자주 쓰는 전문가는 GPU에, 그다음은 RAM에, 나머지는 SSD에 두고, 다음에 필요할 전문가를 미리 예측해서 끌어올리는 방식으로 메모리보다 큰 모델을 돌린다고 합니다. Pi, OpenCode, Hermes, Codex 같은 에이전트에 한 번에 연결해준다는 것도 내세우고 있습니다.

**왜 떴을까 ( 확인 )** 12월 8일 Wccftech가 "알리바바의 무료 Qwen4가 RTX 5090에서 초당 710토큰"이라는 기사를 냈습니다. magnitude v0.3.20에서 RTX 3060은 초당 46토큰에서 77토큰으로, RTX 5090은 241토큰에서 710토큰으로 빨라졌다는 개발자 측정치입니다( [Wccftech](https://wccftech.com/alibabas-free-qwen4-ai-now-runs-at-a-blistering-710-tokens-per-second-on-an-rtx-5090-while-even-the-rtx-3060-manages-77/) ).

**[4. jesdga95 / basalt](https://github.com/jesdga95/basalt)** 는 1,879개를 받은 C++ 리파지토리이고 방향이 정반대입니다. 아무 하드웨어나가 아니라 NVIDIA Blackwell GPU에서만 돌아갑니다. 빌드할 때 어떤 모델을 넣을지 직접 고르게 되어 있고, VRAM에 들어가지 않는 MoE 전문가는 시스템 RAM에 둡니다. 서버가 OpenAI API와 Anthropic API를 둘 다 지원한다는 점도 적어둘 만합니다.

**왜 떴을까 ( 확인 )** v0.7.0에서 Qwen4-35B-A3B를 지원했고, 이 릴리스와 함께 트렌딩에 올랐다는 글이 12월 6일에 나왔습니다( [explainx.ai](https://explainx.ai/blog/basalt-local-inference-engine-nvidia-blackwell-rtx-5090-qwen4-v0-7-0-december-2026) ).

**[8. jundot / omlx](https://github.com/jundot/omlx)** 는 1,007개를 받은 Python 리파지토리로 애플 실리콘 맥 전용 추론 서버입니다. 맥 메뉴 막대에서 관리하고, KV 캐시를 메모리(뜨거운 층)와 SSD(차가운 층)에 나눠 두어서 대화 중간에 맥락이 바뀌어도 이전 맥락을 다시 계산하지 않는다고 합니다. 만든 사람이 "Claude Code 같은 도구로 실제 코딩을 할 때 로컬 LLM을 쓸 만하게 만들고 싶었다"고 적어두었네요. ( README에 한국어 번역도 있습니다. )

**왜 떴을까 ( 추정 )** 12월 4일 0.8.5에서 맥용 Qwen4 지원이 들어갔고( [ai-tldr](https://ai-tldr.dev/releases/jundot-omlx-0-8-5/index.md) ), 그날부터 하루에 받는 스타가 33개에서 70개, 195개, 278개로 뛰었습니다( [Trendshift](https://trendshift.io/repositories/22928) ). 시점은 정확히 맞지만 이유를 직접 말해주는 글은 찾지 못했습니다.

네 개를 나란히 놓고 보니 공통점이 보입니다. 모두 "GPU 메모리에 다 들어가지 않는 모델을 어떻게 RAM과 SSD로 나눠 들고 있을 것인가"를 풀고 있습니다. 그리고 모두 그 결과를 에이전트에 연결하는 것을 목표로 삼고 있습니다.

### 에이전트를 위한 디자인

**[2. VoltAgent / awesome-design-md](https://github.com/VoltAgent/awesome-design-md)** 는 코드가 아니라 마크다운 파일 모음입니다. 7,273개로 세 번째로 많이 받았고, 전체 스타가 13만 개를 넘습니다. `DESIGN.md`라는 파일 하나에 디자인 시스템을 글로 적어두고 에이전트에게 "이런 느낌으로 페이지를 만들어줘"라고 하는 방식인데, 실제 웹사이트들을 분석해서 뽑아낸 `DESIGN.md`를 모아두었습니다. `AGENTS.md`가 "프로젝트를 어떻게 만들지"를 코딩 에이전트에게 알려준다면, `DESIGN.md`는 "어떻게 보여야 하는지"를 알려준다는 표가 이해하기 쉬웠습니다.

**왜 떴을까 ( 못 찾음 )** 릴리스 기록과 Hacker News, Reddit, GeekNews를 찾아봤지만 이번 주에 따로 일어난 일은 찾지 못했습니다. `DESIGN.md`에 대한 관심이 꾸준히 이어진 것으로 보입니다.

**[1. thesysdev / openui](https://github.com/thesysdev/openui)** 는 1위이고 5,688개를 받았습니다. 모델이 글자 대신 화면을 바로 만들어내는 "생성형 UI"의 공개 표준을 표방하는 TypeScript 프레임워크입니다. 중심에는 OpenUI Lang이라는 작은 언어가 있는데, 스트리밍으로 흘러오는 도중에도 바로 그릴 수 있게 만들었고 같은 내용을 JSON으로 쓸 때보다 토큰을 최대 67% 덜 쓴다고 합니다. React, Vue, Svelte, Angular에 SwiftUI와 Jetpack Compose까지 렌더러가 있고, 같은 출력을 Slack이나 Teams, Discord의 메시지 카드로도 그려줍니다. 2주 전의 ag-ui가 "에이전트와 화면 사이의 이벤트"를 맞추자는 것이었다면, 이쪽은 "화면 자체"를 맞추자는 쪽이네요.

**왜 떴을까 ( 추정 )** 12월 7일 Vue와 Svelte 런타임 1.3.0이 나왔고( [The Terminal](https://theterminal.space/software/openui-67-percent-fewer-tokens-benchmark-converted) ), 12월 8일부터 20일까지 상금이 최대 3만 달러인 빌드어톤 "Burn the Chat"을 열었습니다( [burnthechat.com](https://burnthechat.com) ). 다만 The Terminal 기사도 왜 스타가 몰렸는지는 README에 나와 있지 않다고 적었습니다.

### [5. andrewyng / openworker](https://github.com/andrewyng/openworker)

2,300개를 받은 Python 리파지토리입니다. 리파지토리 설명 칸이 비어 있지만 README를 보면 두 가지입니다. 일상 업무를 해주는 데스크톱 앱과, 그런 에이전트 앱을 직접 만들 수 있는 Harness SDK입니다. SDK는 npm의 TypeScript 패키지로도, Rust 엔진을 그대로 넣는 방식으로도 쓸 수 있고, 에이전트 루프와 도구 호출, 승인, 스트리밍을 맡아준다고 합니다.

데스크톱 앱은 지난주의 nod와 결이 비슷합니다. 내 컴퓨터에서 돌고, 내 모델 키를 쓰거나 Ollama로 로컬 모델을 쓰고, 어떤 동작에 내 승인이 필요한지를 정해둘 수 있습니다. 명령은 NVIDIA OpenShell 샌드박스 안에서 돌릴 수 있고, Slack에서 `@OpenWorker`라고 부르면 내 데스크톱에서 일을 하고 답을 스레드에 남깁니다. 특정 일을 위한 "전문 동료"를 붙일 수 있는데 보안 쪽이 먼저 나왔다고 합니다. 아직 오픈 베타이고, 윈도우 빌드는 코드 서명이 안 되어 있어서 경고가 뜬다는 것까지 솔직하게 적혀 있습니다. MIT 라이선스입니다.

**왜 떴을까 ( 추정, 근거는 강함 )** 12월 4일 앤드루 응이 DeepLearning.AI에서 "Agent Harness Engineering" 강좌를 열었다고 The Batch에 알렸습니다( [The Batch 12월 4일 호](https://www.deeplearning.ai/the-batch/tag/dec-04-2026) ). 이 강좌가 바로 이 리파지토리의 Harness SDK로 에이전트를 만드는 내용입니다( [강좌 페이지](https://www.deeplearning.ai/short-courses/agent-harness-engineering/) ).

### [11. anthropics / formal-math](https://github.com/anthropics/formal-math)

804개로 받은 스타는 적지만 가장 오래 들여다본 리파지토리입니다. Anthropic이 공개한 Lean 4 형식 증명 모음이고, 하위 폴더 하나하나가 따로 빌드되는 Lean 프로젝트입니다. CI가 각 프로젝트를 고정된 툴체인으로 빌드해서 `sorry`( 증명을 비워둔 자리 )가 없는지 확인하고, Palomar라는 레지스트리의 수락 검사까지 돌린다고 합니다.

놀란 것은 README의 표에 적힌 명제들입니다. 리만 제타 함수의 영점 중 3분의 2 이상이 단순 영점이고 임계선 위에 있다는 논문의 형식화와, 3SUM과 APSP 알고리즘의 새 상한 형식화는 사람이 쓴 논문을 옮긴 것입니다. 그런데 나머지 네 개는 저자가 "Claude"로 되어 있고, 그 안에는 지수 시간 가설(ETH)을 반박한다는 것, VP ≠ VNP, 그리고 가분 복소 힐베르트 공간에서 불변 부분공간 문제의 답이 "아니다"라는 것이 들어 있습니다.

적힌 대로라면 하나하나가 수십 년 묵은 문제입니다. 저는 이 증명을 직접 검증할 능력이 없으니, 리파지토리가 주장하는 것은 "Lean으로 기계 검증을 통과했다"는 것이라는 점만 적어두겠습니다. 다만 형식 증명은 "명제를 제대로 옮겼는가"가 늘 핵심이라서, 이번 주 스타 수보다는 앞으로 수학자들이 `Challenge.lean`을 어떻게 읽는지가 더 궁금해집니다. Apache 2.0 라이선스입니다.

**왜 떴을까 ( 확인 )** 12월 2일 이 리파지토리에 불변 부분공간 문제의 반례를 담은 논문과 Lean 증명이 올라왔고( [Interesting Engineering](https://interestingengineering.com/culture/claude-counterexample-hilbert-space-invariant-subspace-problem) ), Hacker News에도 올라왔습니다( [HN](https://news.ycombinator.com/item?id=50734752) ). 위에서 궁금하다고 적은 것의 첫 답도 벌써 나왔습니다. 12월 7일 무렵 테렌스 타오가 이 증명을 읽어 내려가는 영상을 올렸는데, 구성이 생각보다 초보적이고 돌이켜보면 말이 된다고 평했습니다( [영상 받아쓰기](https://sozai.app/transcript/negative-answer-invariant-subspace-problem/) ). 그래도 아직 동료 심사를 거친 결과는 아닙니다.

### 그 밖의 것들

에이전트 쪽에서는 아이디어나 계획, 코드베이스를 설명하면 인터랙티브 HTML 다이어그램이나 한 페이지짜리 답으로 만들어주는 에이전트 스킬 [tt-a1i/archify](https://github.com/tt-a1i/archify)( 14위, 4,283개 ), Cursor의 플러그인 명세와 공식 플러그인 모음인 [cursor/plugins](https://github.com/cursor/plugins)( 12위, 1,782개 ), 여러 에이전트 도구의 세션 기록을 모아 다음 에이전트가 쓸 지식으로 바꿔준다는 [Asymptote-Labs/agent-beacon](https://github.com/Asymptote-Labs/agent-beacon)( 17위, 604개 ), Figma MCP 서버 사용 안내인 [figma/mcp-server-guide](https://github.com/figma/mcp-server-guide)( 16위, 256개 )가 있습니다.

이 네 개는 이유가 분명하지 않았습니다. archify는 12월 6일 v3.3.5가 나왔고( [whatsnew.fyi](https://whatsnew.fyi/product/archify) ), cursor/plugins는 Cursor 릴리스 노트가 이어지는 Grok Build 변경 기록을 보면 11월 30일부터 12월 5일 사이에 CLI에서 Cursor 플러그인 마켓을 둘러보고 설치하는 기능이 들어갔습니다( [변경 기록](https://grok.com/product/build/changelog) ). figma/mcp-server-guide는 11월 30일 스킬 업데이트가 병합되고( [PR #140](https://github.com/figma/mcp-server-guide/pull/140) ) 12월 5일 트렌딩 11위에 올랐습니다( [Trendoday](https://trendoday.com/github/repo/figma/mcp-server-guide) ). 셋 다 시점만 맞는 **추정**입니다. agent-beacon은 11월 2일 Product Hunt에서 그날 1위를 한 뒤( [Product Hunt](https://www.producthunt.com/products/asymptotelabs?launch=beacon-sh) ) 관심이 이어진 것으로 보이지만, 이번 주에 따로 일어난 일은 찾지 못했습니다.

유일하게 남은 [last30days-skill](https://github.com/mvanhorn/last30days-skill)은 6위에서 15위로 내려왔고 4,898개에서 3,692개를 받았습니다. 그래도 세 주 연속이고, 이번 주 18개 중 여섯 번째로 많이 받았습니다.

에이전트가 아닌 것은 네 개입니다.

[bitcoin/bitcoin](https://github.com/bitcoin/bitcoin)( 9위, 1,486개 )이 올라온 것은 반가우면서도 처음엔 이유를 잘 몰랐습니다. 11월 20일에 v31.3이 나오긴 했지만, 찾아보니 양자 컴퓨터 이야기가 있었습니다. 12월 2일 미국 NSA가 양자내성 암호로 바로 옮기라고 권고했고, 다음 날 비트코인 값이 크게 떨어졌습니다. 같은 날 Matt Corallo, Pieter Wuille 등 Core 개발자 아홉 명이 2027년 1월 말까지 양자내성 서명 제안을 내겠다고 밝혔습니다( [ForkLog](https://forklog.com/en/week-in-review-bitcoin-drops-to-41000-as-u-s-authorities-urge-move-to-post-quantum-cryptography/), [Cryptonews](https://cryptonews.com/news/bitcoin-core-devs-post-quantum-proposals-january-2027/) ). 이 소동이 리파지토리 스타로 이어졌다는 것은 **추정**입니다.

시크릿과 인증서를 관리하는 [Infisical](https://github.com/Infisical/infisical)( 10위, 2,408개 )도 같은 흐름으로 보입니다. 12월 4일 양자내성 인증서와 서명 기능을 발표했고( [Infisical 블로그](https://infisical.com/blog/post-quantum-cryptography-migration) ), 바로 그날부터 7일까지 트렌딩에 올랐습니다( [Trendshift](https://trendshift.io/repositories/4044) ). 시점이 정확히 맞지만 **추정**입니다.

직접 호스팅하는 WhatsApp CRM [wacrm](https://github.com/ArnasDon/wacrm)( 13위, 1,051개 )은 이유를 찾지 못했습니다. 스타는 4,300개인데 포크가 7,800개가 넘는, 가져다 고쳐 쓰는 템플릿 성격의 리파지토리입니다.

웹 브라우저로도 접속할 수 있는 원격 데스크톱 [crossdesk](https://github.com/kunkundi/crossdesk)( 18위, 2,514개 )는 이유가 분명합니다( **확인** ). 중국에서 많이 쓰는 넷이즈의 원격 제어 앱 UU 원격이 12월 1일부터 유료 회원제를 시작했고( [IT之家](https://www.ithome.com/1/035/041.htm) ), 대신 쓸 무료 오픈소스로 CrossDesk가 여러 곳에서 소개되었습니다( [异次元软件世界](https://www.iplaysoft.com/crossdesk.html) ).

### 숫자로 보면

이번 주에 받은 스타 수를 그려봤습니다. 주황색이 로컬 추론 엔진이고, 점선이 2018년 6월 1위였던 deno의 8,792개입니다.

![2026년 12월 2주 트렌딩 리파지토리별 주간 스타 수](/images/2026/12/github-trends-w2-stars.svg)

orca 하나가 17,137개로 점선을 크게 넘었고, Strata( 8,036개 )와 awesome-design-md( 7,273개 )가 점선 가까이 따라붙었습니다. 지난 두 주 동안 5,000개 언저리에서 1등이 정해지던 것과는 분위기가 많이 다릅니다.

순위와 받은 스타 수가 따로 노는 것은 이번 주에도 마찬가지입니다. 스타를 가장 많이 받은 orca가 7위이고, 1위 openui는 네 번째로 많이 받았습니다. 지난주에 "트렌딩의 순서는 주간 스타 수만으로 정하는 것은 아닌 것 같다"고 적었는데, 이번 주에도 같은 생각입니다.

한 주는 거의 그대로, 그다음 한 주는 거의 전부 교체. 다음 주에는 orca와 로컬 추론 엔진들이 얼마나 남아 있는지, Qwen4 효과가 한 주 만에 끝나는지 보겠습니다.

끝.
