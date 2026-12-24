---
title: '[Github Trends] 2026년 12월 4주 깃헙 트렌드'
date: 2026-12-22 09:00:00
categories:
  - GitHub-trend
tags:
  - github
  - trend
---

# GitHub Trends (12월 4주)

이번 주 트렌딩에는 리파지토리가 13개뿐입니다. 지난주 18개 중 남은 것은 Decepticon과 magnitude 두 개이고, 나머지 11개는 새로 올라왔습니다. 2주 동안 압도적으로 1등이던 orca도, 지난주의 Qwen4 묶음도 magnitude 하나만 남기고 모두 빠졌습니다.

13개가 받은 스타를 모두 더하면 67,741개로, 지난주 91,192개보다 26% 줄었습니다. 지난주 끝에 "DeepSeek-V4.1-Flash-1214가 Qwen4의 흐름을 이어받는지 보겠다"고 적었는데, 로컬 추론 엔진 쪽으로는 이어지지 않았습니다. magnitude는 받은 스타가 절반으로 줄었습니다. 대신 DeepSeek이 직접 낸 파일 시스템 3FS가 올라왔습니다. 이번 주에 가장 큰 흐름은 코딩 에이전트에 붙이는 스킬과 플러그인입니다. 다섯 개가 25,013개를 받아서 전체의 37%쯤 됩니다.

이번 주에도 새로 올라온 11개는 왜 올라왔는지를 찾아봤습니다. 이유가 글로 확인되는 것과 시점만 맞아서 짐작한 것은 나눠서 적었고, 찾아본 곳은 링크로 달아두었습니다.

<!-- more -->

### 에이전트 스킬과 플러그인

다섯 개 모두 Claude Code, Codex, Gemini 같은 코딩 에이전트에 "이럴 때는 이렇게 하라"는 지식이나 작업 절차를 얹어주는 리파지토리입니다. 하나는 영상을 만드는 스킬이고, 둘은 OpenAI와 구글이 자기 플랫폼용으로 낸 것, 둘은 개인이 모은 모음집입니다. 이번 주에는 OpenAI, 구글, Anthropic이 모두 플러그인이나 스킬, 사용법에 대한 소식을 냈습니다.

**[2. Leonxlnx / cinetic](https://github.com/Leonxlnx/cinetic)** 은 코딩 에이전트가 제품 출시 영상이나 기능 소개 영상을 코드로 만들게 해주는 모션 디자인 스킬입니다. 에이전트에게 "이런 출시 영상을 만들어줘" 하고 간단한 기획을 주면, 이 스킬을 따라 대본을 쓰고, 그림을 움직이고, 음악에 맞춰 편집하고, 내보낸 영상까지 검사합니다. 결과물로 영상과 함께 그 영상을 만든 코드가 남아서, 코드 한 줄을 고쳐 색이나 문구를 바꿀 수 있다는 것을 내세웁니다. 렌더링은 Remotion이나 파이썬과 FFmpeg로 합니다. 6,203개를 받았고, 9월에 만들어진 MIT 라이선스 리파지토리입니다.

![cinetic v3로 만든 출시 영상의 한 장면](https://raw.githubusercontent.com/Leonxlnx/cinetic/1a3b25601cc390525eee35bdb5052751f8d0197f/cinetic-v3-launch.gif)

이유는 분명합니다. 12월 16일에 [v3.0.0](https://github.com/Leonxlnx/cinetic/releases/tag/v3.0.0)이 나왔고, 이 릴리스에서 Codex와 Claude Code 플러그인이 함께 나와 명령 두 줄로 설치할 수 있게 되었습니다. README 맨 위의 1분짜리 출시 영상도 이 스킬로 만든 것이라고 합니다. 12월 18일 [explainx](https://explainx.ai/blog/cinetic-motion-design-skill-v3-coding-agents-launch-films-github-trending-guide-december-2026)는 "12월 16일 v3가 나왔고, 이번 주 GitHub 트렌딩에 올랐다"고 적었습니다.

**[3. openai / plugins](https://github.com/openai/plugins)** 는 OpenAI가 직접 관리하는 Codex용 플러그인 예제 모음입니다. 플러그인마다 폴더 하나에 설명 파일( `.codex-plugin/plugin.json` )과 스킬, MCP 서버 설정, 훅 같은 것들이 들어 있고, 이 리파지토리 자체가 Codex의 기본 플러그인 마켓플레이스 역할도 합니다. Figma, Notion, iOS 앱 만들기, Expo, Remotion 같은 플러그인이 있습니다. 3,891개를 받았습니다. 이번 주 커밋은 보안 플러그인 Daybreak의 버전을 올린 것 정도라서 리파지토리 안에서는 이유가 보이지 않습니다. 12월 15일 나온 Codex CLI 0.178.0에서 클라우드 채팅에 `$`를 치면 설치한 플러그인의 스킬을 고를 수 있게 되었는데( [Codex 변경 기록](https://learn.chatgpt.com/docs/changelog) ), 시점은 맞지만 이게 이유라고 적어둔 곳은 없어서 짐작입니다.

**[4. shanraisshan / claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)** 는 Claude Code를 잘 쓰는 방법을 모아둔 문서 리파지토리입니다. 서브에이전트, 명령, 스킬, 훅 같은 기능마다 권장하는 쓰는 법과 이 리파지토리 안에 실제로 만들어둔 예제를 나란히 연결해 두었고, Claude Code를 만든 Boris Cherny와 Anthropic 사람들이 X에 올린 팁 84개를 원래 글 링크와 함께 정리했습니다. README 위에 "Claude Code로 언제 갱신했다"는 배지가 붙어 있어서 거의 매일 고쳐집니다. 4,857개를 받았습니다.

12월 18일 [blockchain.news](https://blockchain.news/news/shanraisshan-claude-code-best-practice-github-trending)가 "24시간 동안 1,179개를 받아 73,171개"라고 썼지만 왜인지는 적지 않았습니다. 같은 주 12월 16일에 Anthropic의 Lydia Hallie가 [Claude Code 사용법을 다시 생각해보자는 글](https://claude.dev/blog/rethinking-claude-code-best-practices/)을 올렸는데, 이 리파지토리를 언급하지는 않아서 시점만 겹친 짐작입니다.

**[7. google-gemini / gemini-skills](https://github.com/google-gemini/gemini-skills)** 는 코딩 에이전트가 Gemini API로 앱을 만들 때 최신 모델 이름과 SDK 쓰는 법을 틀리지 않게 해주는 구글의 공식 스킬 모음입니다. 모델은 학습한 시점 이후에 나온 자기 자신의 새 버전이나 바뀐 SDK를 모르는데, 이 스킬을 넣으면 그걸 알려주는 방식입니다. 구글이 직접 재보니 이 스킬을 넣었을 때 올바른 API 코드를 쓰는 비율이 Gemini 3 Flash는 87%, Gemini 3.1 Pro는 96%였다고 합니다. 2,247개를 받았습니다.

이번 주는 구글이 모델을 연달아 낸 주였습니다. 12월 15일에 음악 모델 [Lyria 4](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/)와 [Gemini Decision 2](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)가, 12월 18일에 [Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)이 나왔고, 이 리파지토리는 그때마다 같은 날 스킬을 고쳤습니다( [PR #111](https://github.com/google-gemini/gemini-skills/pull/111), [PR #112](https://github.com/google-gemini/gemini-skills/pull/112) ). 이게 이유로 보이지만, 구글의 발표 글에 이 리파지토리가 걸려 있지는 않아서 짐작으로 둡니다.

**[9. mattpocock / skills](https://github.com/mattpocock/skills)** 는 TypeScript 강의로 유명한 Matt Pocock이 매일 쓰는 에이전트 스킬 모음입니다. 큰 절차를 통째로 맡기는 도구들과 달리, 작고 고쳐 쓰기 쉬운 스킬을 필요한 만큼 조합해 쓰라는 쪽이고, Claude Code, Codex, Copilot, Gemini CLI에 플러그인으로 설치할 수 있습니다. 11월 2주에 8위로 올라왔다가 다시 올라왔고, 이번 주에 7,815개를 받았습니다. 전체 스타가 35만 개가 넘습니다. 릴리스는 10월 이후 없고 이번 주 커밋도 스킬 이름을 바꾸는 정도라서, 왜 지금인지는 찾지 못했습니다( 릴리스, 커밋, Hacker News를 찾아봤습니다 ). 하루 1,000개 안팎으로 꾸준히 받는 리파지토리라서 그 자체로 트렌딩에 걸린 것 같네요.

### [6. Ray-lea / Argus](https://github.com/Ray-lea/Argus)

윈도우 기본 작업 관리자를 대신하는 작업 관리자 앱입니다. 프로세스를 앱별, 트리, 목록으로 보고 끝내는 기본 기능에, CPU 코어별 사용률과 온도, 디스크 SMART 상태, 어떤 프로세스가 어떤 파일과 포트를 잡고 있는지까지 보여줍니다. 지난 30일 동안의 자원 사용 기록을 남겨서 "어제 오후 3시에 뭐가 CPU를 먹었나"를 되돌아볼 수 있는 게 가장 큰 차이입니다. 설정을 켜면 단축키도 이 앱이 가져갑니다. Rust로 윈도우 API를 직접 부르고 화면은 GPUI Kit으로 그렸습니다.

![Argus의 프로세스 화면. 위쪽에 CPU, 메모리, 디스크, 네트워크 그래프가 있다](https://raw.githubusercontent.com/Ray-lea/Argus/44461ebd2980238940e4406cdfa9691e69db6ed2/docs/images/screenshot-light.png)

순위는 6위지만 받은 스타는 11,237개로 이번 주에 가장 많습니다. deno( 8,792개 )를 넘은 두 개 중 하나입니다. README에는 페이지 전환과 정렬이 28~52ms로, 기본 작업 관리자( 127~871ms )보다 몇 배 빠르다는 표가 있습니다. 10월에 만들어졌고 AGPL-3.0입니다. README가 중국어 위주인데도 이만큼 받은 게 눈에 띕니다.

이번 주에 시작된 것은 아닙니다. 12월 12일 자 [일간 트렌딩 정리](https://github.com/OnClickListener2048/github-trending-daily/issues/47)에 이미 15,655개( 그날 +1,408 )로 4위에 올라 있었고, 12월 17일에는 [掘金( 주에진 )](https://juejin.cn/post/7720145116908011570)에 "12월 GitHub에서 터진 2.07만 스타 작업 관리자"라는 글이 올라왔습니다. 같은 날 v0.9.0과 v0.9.1, 21일에 v0.9.2가 나왔습니다. 지난주부터 이어진 관심에 중국 개발자 커뮤니티의 글과 잦은 릴리스가 겹친 것으로 보이지만, 하나의 계기를 적어둔 곳은 없어서 짐작입니다.

### [1. BitterSecurity / Decepticon](https://github.com/BitterSecurity/Decepticon)

모의 해킹(레드팀) 작업을 AI 에이전트가 계획하고 실행하게 하는 도구입니다. 도커로 띄운 샌드박스 안에서 에이전트가 터미널과 브라우저를 쓰고, 필요하면 BloodHound, Sliver, Ghidra 같은 보안 도구도 띄워서 씁니다. 지난주 5위에서 1위가 되었고, 받은 스타도 4,770개에서 8,514개로 거의 두 배가 되었습니다.

이번 주에 새 릴리스는 없었습니다. 마지막 릴리스는 10월의 v2.2.2입니다. 대신 기사가 나왔습니다. 12월 15일 [blockchain.news](https://blockchain.news/news/bittersecurity-decepticon-github-trending)는 "24시간에 1,689개, 나흘 연속 트렌딩"이라고 썼습니다. 이 기사는 "유료였던 웹 작업 공간이 무료 도커 이미지로 나왔다"고도 적었는데, 사실과 다릅니다. 지난주 글에서 "README에 예고가 올라왔다"고 적었던 그 내용인데, 12월 18일 [README 수정](https://github.com/BitterSecurity/Decepticon/commit/2ec157e61f7ea8f4e75770e6c31b21cb01c5da46)에서 "웹 작업 공간을 다음 릴리스처럼 소개하지 않는다"며 그 문장을 지웠습니다. 지금 README에는 Rust 포팅, 데스크톱 앱 같은 다섯 가지 계획만 남아 있습니다. 트렌딩에 오른 것이 기사를 부르고, 기사가 다시 스타를 부른 것 같지만, 이것도 짐작입니다.

### 그 밖의 것들

**[8. deepseek-ai / 3FS](https://github.com/deepseek-ai/3FS)** 는 DeepSeek이 모델 학습과 추론에 쓰는 분산 파일 시스템입니다. 수천 개의 SSD와 RDMA 네트워크를 묶어 여러 서버가 하나의 저장소처럼 쓰게 해주고, 평범한 파일 시스템처럼 마운트해서 쓸 수 있습니다. 학습 데이터를 무작위로 읽어오거나, 체크포인트를 빠르게 저장하거나, 추론 때 KV 캐시를 메모리 대신 SSD에 두는 데 씁니다. 830개를 받았습니다.

![3FS의 구조도. 메타데이터 서비스와 청크 서버가 RDMA로 연결된다](https://raw.githubusercontent.com/deepseek-ai/3FS/a17ef08a098acd5427c9179dbed7c3d82335e3f7/docs/images/3fs_architecture.png)

2025년 2월에 공개된 리파지토리인데, 12월 18일에 `vnext`라는 새 브랜치가 커밋 하나로 올라오고 기본 브랜치가 되었습니다. 이레이저 코딩과 KV 캐시 전용 클라이언트가 추가되었고, 새 논문도 함께 들어갔습니다. README에는 300대 규모의 3FS에 KV 캐시 약 100PiB를 두고, DeepSeek-V4-Flash에서 캐시 적중률이 95%쯤 된다는 숫자가 있습니다. 12월 20일 Hacker News에 올라온 [글](https://news.ycombinator.com/item?id=50979897)이 295점을 받았습니다. 같은 주에 [DeepSeek-V4.1-Flash-1214](https://news.ycombinator.com/item?id=50889013) 공개 글이 2,373점을 받았으니, DeepSeek에 대한 관심이 큰 때에 새 버전이 나온 셈입니다.

**[12. horizon-rust / horizon](https://github.com/horizon-rust/horizon)** 은 마인크래프트 자바 에디션의 클라이언트와 서버를 Rust로 처음부터 다시 만든 것입니다. 마인크래프트 파일은 들어 있지 않아서 정품을 갖고 있어야 하고, 내가 산 게임에서 필요한 것을 만들어 씁니다. 기존 세이브를 그대로 열고, 일반 서버에도 들어갈 수 있고, 자체 모드 시스템과 셰이더도 있습니다. 3,261개를 받았습니다.

![Horizon으로 마인크래프트를 하는 화면](https://raw.githubusercontent.com/horizon-rust/horizon/f66d00dd91300a0affb8a47c1163c0ded288d744/docs/media/readme/hero-lookout.webp)

12월 20일에 마인크래프트 26.4와 26.4.1을 지원하는 [커밋](https://github.com/horizon-rust/horizon/commit/fdbb47cf967b)이 들어갔습니다. 시점은 맞지만 이게 이유라고 적어둔 곳은 없어서 짐작입니다. 10월에 나온 기사들 이후로 꾸준히 오르던 리파지토리입니다. ( 게임 하나를 통째로 다시 만든다는 게 Rust 사람들다운 패기네요. )

**[13. fastrepl / anarlog](https://github.com/fastrepl/anarlog)** 는 회의에 봇을 들여보내지 않고 회의록을 써주는 메모 앱입니다. Zoom 같은 회의에 녹음 봇을 참가시키는 대신 내 컴퓨터의 오디오를 듣고, 받아쓰기도 내 컴퓨터에서 할 수 있고, 메모는 로컬 SQLite에 저장합니다. 유료 앱 Granola의 오픈소스 대안이라고 소개하고, 쓰는 AI 모델은 내 키로 고릅니다. 2,079개를 받았습니다.

![anarlog로 회의 메모를 쓰는 데모](https://raw.githubusercontent.com/fastrepl/anarlog/a1fad5e7520bb09197a9099dd7a10092c20e9e9d/assets/readme/anarlog-2.0-demo.gif)

원래 Hyprnote였다가 Char를 거쳐 지금 이름이 되었는데, anarlog는 granola의 철자를 뒤섞은 이름이라고 합니다( ["Granola, rearranged"](https://anarlog.so/blog/char-is-now-anarlog) ). 이번 주에 데스크톱 2.0.16부터 2.0.20까지 매일 릴리스가 나왔고, 블로그에는 [Zoom이 외부 녹음 봇을 정리한다는 글](https://anarlog.so/blog/zoom-rtms-meeting-bots/)도 올렸습니다. "봇 없이"를 내세우는 앱에는 좋은 때이지만, 이게 이유라고 적어둔 곳은 없어서 짐작입니다.

**[11. NousResearch / hermes-agent](https://github.com/NousResearch/hermes-agent)** 는 내 노트북이나 서버에 띄워두고 터미널이나 텔레그램, 디스코드, 슬랙에서 말을 거는 개인용 AI 에이전트입니다. 내 취향과 지난 대화를 기억하고, 한 번 해본 복잡한 작업은 다시 쓸 수 있는 스킬로 만들어 두고, 정해둔 시간에 알아서 일을 돌립니다. 모델은 OpenRouter, OpenAI, 내 서버 등에서 고릅니다. 3,412개를 받았고, 전체 스타는 27만 개가 넘습니다. 12월 8일에 [v1.0.0](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0)이 나와 데스크톱과 웹 앱이 새로 바뀌었고, 이번 주에도 v1.0.7과 v1.0.8이 나왔습니다. 하나의 계기라기보다 1.0 이후의 릴리스가 이어진 것으로 보이는데, 이것도 짐작입니다.

**[5. twobirdsfly / Hentai-Park](https://github.com/twobirdsfly/Hentai-Park)** 는 여러 성인 사이트의 콘텐츠를 한곳에서 찾아보는 크로스플랫폼 클라이언트이고, 18세 이상만 쓰라고 적혀 있습니다. 9,060개로 이번 주에 두 번째로 많이 받았습니다. 12월 12일 자 [일간 트렌딩 정리](https://github.com/OnClickListener2048/github-trending-daily/issues/47)에 이미 하루 1,638개로 2위에 올라 있었고, 이번 주에도 거의 매일 릴리스가 나왔습니다. 기사나 커뮤니티 글은 찾지 못해서, 왜 지금인지는 짐작도 어렵습니다.

### 남은 것들

[magnitude](https://github.com/magnitudedev/magnitude)는 모델을 GPU, RAM, SSD에 나눠 올려서 내 그래픽카드 메모리보다 큰 모델을 돌려주는 로컬 추론 엔진입니다. 지난주 1위에서 10위로 내려왔고, 받은 스타도 8,440개에서 4,335개로 절반쯤 되었습니다. 그래도 릴리스는 0.3.32부터 0.3.48까지 이번 주에만 17번 나왔고, 12월 18일 0.3.39에서는 Mistral 5( Nano 95B-A7B, Flash 422B-A24B )를 바로 넣었습니다. README는 다시 읽지 않았고, 자세한 설명은 지난주 글에 있습니다.

### 숫자로 보면

이번 주에 받은 스타 수를 그려봤습니다. 주황색이 에이전트 스킬과 플러그인 다섯 개이고, 회색 눈금은 지난주에도 있던 것들의 지난주 스타 수, 점선은 2018년 6월 1위였던 deno의 8,792개입니다.

![2026년 12월 4주 트렌딩 리파지토리별 주간 스타 수](/images/2026/12/github-trends-w4-stars.svg)

2주 연속 혼자 점선을 넘던 orca가 빠지자, 점선을 넘은 것은 Argus( 11,237개 )와 Hentai-Park( 9,060개 ) 두 개가 되었고, Decepticon( 8,514개 )이 점선 바로 아래에 있습니다. 지난주에 남은 두 개가 받은 스타는 13,210개에서 12,849개로 거의 그대로이고, 새로 올라온 11개가 54,892개를 받았습니다.

이번 주에도 순위와 받은 스타 수는 따로 놉니다. 1위 Decepticon은 세 번째로 많이 받았고, 가장 많이 받은 Argus는 6위, 두 번째로 많이 받은 Hentai-Park는 5위입니다.

로컬 추론 엔진의 주가 지나가고, 코딩 에이전트에 붙이는 스킬과 플러그인의 주가 되었습니다. 다음 주는 연말이라 새 릴리스가 줄어들 텐데, 그래도 이 스킬 흐름이 이어지는지 보겠습니다.

끝.
