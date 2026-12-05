# Mallo Plan

## 한국어

Mallo Plan은 **AI와 함께 바이브코딩의 결과물을 안정적으로 만들도록 돕는 기획 스킬**입니다. 사용자는 만들고 싶은 것, 사용 상황, 예시 결과를 설명합니다. 에이전트는 그 말을 구현할 수 있는 **기본 계획서와 프로젝트 지침**으로 바꿉니다.

**진행 순서**

1. 만들 것을 설명한 문서가 있으면 공유받고, 없으면 대략적인 설명을 듣습니다. 요청에 이미 들어 있으면 건너뜁니다.
2. 추가로 확인이 필요한 것들을 질문합니다. 각 다음 질문 전에는 이해한 내용을 한 문장으로 되짚습니다. 질문마다 고를 수 있는 선택지(추천안 표시)나 답변 예시를 함께 주고, 다른 답도 자유롭게 받습니다.
3. 문서를 쓰기 전에 지금까지 파악된 내용이 맞는지를 한 번 확인합니다.
4. 계획서(`plan.md`)와 짧은 `AGENTS.md`를 준비하고, 코딩 도구에 붙여 넣을 두세 줄의 시작 문구를 알려 줍니다. 단계가 여러 개인 작업에는 `TODO.md`를 더합니다. 위치를 정해 주지 않았으면 현재 폴더의 `mallo-plan/<프로젝트-이름>/`에 둡니다.
5. 문서 위치를 알려 주고, 여기서 만들지 다른 곳에서 만들지 물은 뒤 그에 맞는 다음 단계를 안내합니다.

**원칙**

- **질문은 추가 정보가 필요할 때만.** 시작할 때 자료를 받는 것과 쓰기 전에 한 번 확인하는 것 외에는, 대화와 예시에서 답을 먼저 찾습니다. 화면이 필요하고 스타일이 미정이면 용도에 맞는 권장안을 주고 취향을 확인합니다. 화면이 없는 도구는 결과 형식이나 잘못된 입력을 처리하는 방식으로 바로 넘어갑니다.
- **기술 선택은 에이전트가.** 실제 사용할 환경에서 이미 쓸 수 있는 도구부터 확인합니다. 새 도구가 필요한 기능을 제공하거나 구현·반복 작업을 크게 줄여 주면 설치 부담을 감안해도 채택합니다. 사용자가 알아야 하는 차이는 “처음 한 번 설치하면 돼요”, “자료는 이 PC에서만 처리해요”처럼 설명합니다. 사용자가 물으면 선택 이유를 풀어서 설명합니다. [기술 선택 기준](references/architecture.md)
- **보안은 기능에 맞춰 자동 적용.** 자료의 저장·전송, 개인정보 노출, API 키, 로그인·권한, DB, 공개 서비스의 악용 방지를 기본으로 점검합니다. 실제 자료를 쓰거나 공개하는 데 필요한 조건이 미정이면 가상 자료로 가능한 작업을 이어가고, 해당 기능에 확인 조건을 붙입니다. 기술별 추가 조사와 검증 기준은 [보안 문서](references/security.md)에 있습니다.
- **산출물은 바로 쓸 수 있게.** 작은 작업도 한 장의 계획과 짧은 `AGENTS.md`로 시작합니다. 계획서는 무엇을 만들고 어떻게 확인하는지를, `AGENTS.md`는 매번 꼭 지켜야 하는 규칙과 작업 습관을 담습니다. 같은 내용을 두 문서에 적지 않습니다. 시작 문구는 읽을 파일과 첫 단계만 알려 줍니다. `TODO.md`는 단계가 둘 이상이거나 미정인 결정이 일부 작업을 막을 때만 만듭니다. 프로젝트에 지침이 이미 있으면 그 파일에 안내와 규칙을 추가합니다. [인계 규칙](references/handoff.md)

## English

Mallo Plan is a planning skill that helps you **get reliable results when vibe coding with AI**. Users describe what they want to build, how they will use it, and an example of the expected result. The agent turns that into a **starter plan and project instructions**.

**How it runs**

1. It asks for a document that describes what you want to build, or a rough description if you have none. This is skipped when the request already includes one.
2. It asks about anything that still needs to be confirmed. Before each next question, it restates what it understood in one sentence. Each question comes with options to pick from, with a recommendation marked, or an example answer, and any other answer is welcome.
3. Before writing the documents, it checks once that what it has understood so far is correct.
4. It prepares the plan (`plan.md`) and a short `AGENTS.md`, and gives you a two-or-three-line start message to paste into your coding tool. Work with several steps also gets a `TODO.md`. With no location given, they go in `mallo-plan/<project-name>/` under the current folder.
5. It tells you where the documents are, asks whether you will build here or somewhere else, and gives the matching next step.

**Principles**

- **Ask only when more information is needed.** Apart from collecting material at the start and confirming once before writing, look for answers in the conversation and examples first. If the project needs a screen and its style is still open, recommend a direction suited to the task and ask about preferences. For tools without a screen, move on to decisions such as the output format or how to handle invalid inputs.
- **Let the agent make technical choices.** Check which tools are already usable where the project will run. Add a tool when a needed capability or substantial savings in implementation or recurring work justify the setup. Explain practical differences in everyday terms, such as “You'll need a one-time setup” or “Your data is processed only on this PC.” Explain the reasoning when asked. [Technology choices](references/architecture.md)
- **Apply security automatically as features require it.** Review how data is stored and transferred, where personal information could be exposed, how API keys and permissions are handled, how the database is protected, and how to prevent abuse of public services. If requirements for using real data or making a feature public are unclear, continue with synthetic data where possible and record what must be confirmed for that feature. See the [security guide](references/security.md) for additional research and verification criteria.
- **Make deliverables ready to use.** Even a small task starts with a one-page plan and a short `AGENTS.md`. The plan says what to build and how to check it. `AGENTS.md` holds the rules that must always be followed and the working habits. Nothing is written in both. The start message only names the files to read and the first step. A `TODO.md` is added only when the work has more than one milestone or a pending decision blocks part of it. If the project already has instructions, add the pointer and rules there. [Handoff rules](references/handoff.md)

## Reference map / 참고 문서

| Reference / 문서 | When to read it / 읽는 시점 |
| --- | --- |
| [Interview / 질문 흐름](references/interview.md) | At intake and after an answer changes the scope / 처음 요청을 파악할 때와 답변으로 범위가 바뀔 때 |
| [Handoff / 계획서와 프로젝트 지침](references/handoff.md) | When drafting the starter plan, project rules, and task list / 계획서·규칙·할 일 목록을 작성할 때 |
| [Screen example / 화면 예시](references/examples.md) | When the request has visual output and a full example helps / 화면이 있는 요청에서 전체 예시가 필요할 때 |
| [Architecture / 아키텍처](references/architecture.md) | When choosing a runtime, toolset, or system boundary / 실행 환경·기술·시스템 경계를 정할 때 |
| [Patterns / 엔지니어링 패턴](references/patterns.md) | When a concrete problem needs a pattern / 구체적인 구조 문제가 있어 패턴을 검토할 때 |
| [Visual design / 시각 디자인](references/visual-design.md) | When the deliverable has a visual component / 시각 결과물이 필요할 때 |
| [Security / 보안](references/security.md) | Read the baseline during intake, then the applicable sections as features emerge / 시작할 때 공통 기준을 읽고 기능이 확인되면 관련 절을 읽을 때 |

[SKILL.md](SKILL.md) defines when the skill applies, the language policy, the question flow, when to read each reference, and handoff checks. / [SKILL.md](SKILL.md)에는 스킬 적용 조건, 언어 규칙, 질문 흐름, 참고 문서를 읽는 시점, 인계 점검 기준이 있습니다. [Agent Skills specification / Agent Skills 명세](https://agentskills.io/specification)
