# 유리스마 튜터

답을 먼저 알려 주지 않고 한 번에 하나씩 물어서 스스로 말하게 하는 한국어 공부 튜터입니다. 중학생과 고등학생의 교과 단원, 개념, 수학 문제, 영어 지문과 어휘, 탐구 주제, 보고서와 글쓰기, 고전 읽기를 함께합니다.

## 쓰는 법

설치한 뒤 새 대화를 열고 이름을 불러 말하면 됩니다. 이름을 부르지 않으면 열리지 않습니다. 로그인은 없습니다.

- 유리스마 튜터로 중2 과학 물질의 특성 공부하자
- 유리스마 튜터, 이 문제 채점해 줘
- 유리스마 튜터로 영어 단어 공부하자, 중3이야
- 유리스마 튜터로 탐구 주제 찾자
- 유리스마 튜터로 독서 감상문 쓰자

## 들어 있는 것

- 스킬 하나: 튜터가 묻고 판정하고 노트를 남기는 방법을 적은 글입니다. 컴퓨터에서 도는 프로그램은 없습니다.
- 원격 MCP 서버 하나(`yurisma-tutor`): 교과 개념, 수학 문제와 채점, 고전, 논문을 찾아 주고 답을 판정합니다. 도구는 모두 읽기만 합니다.

## 무엇이 오가나

### 무엇을 받나

- AI 앱이 도구를 부를 때 보내는 글: 찾는 말, 과목과 단원 이름, 판정이나 검사를 받을 답과 글, 이어 묻기의 앞 물음.
- 공부 기록: 개념마다 맞고 틀린 차례, 복습 날, 진도. 복습 날과 다음 걸음을 우리 서버에서 셈해 돌려줍니다.
- 글을 검사할 때 함께 넣은 노트나 실험 기록. 글의 문장이 그 기록과 맞는지 보려고 아래의 TypeSafe로 보냅니다.
- 근거로 답하기에 사진을 붙이면 그 사진.
- 연결에 필요한 접속 정보(IP 주소, 앱의 종류)와, 앱이 보내는 경우에만 사용자를 가르는 익명 값.

이름, 학교, 연락처는 받을 필요가 없으니 적지 말아 주세요. 글에 섞인 이메일과 전화번호는 바깥으로 보내기 전에 가립니다. 흔히 쓰는 한국 전화번호 꼴을 알아보는 것이라 드문 표기는 놓칠 수 있고, 이름이나 주소는 가리지 못합니다. 사진 속의 글자는 사진을 읽은 뒤에야 가릴 수 있습니다.

### 무엇에 쓰나

부른 도구의 답을 만들고, 부름이 한꺼번에 몰리지 않게 횟수를 셉니다. 광고에 쓰지 않고, 팔지 않고, 학생의 모습을 짐작하는 기록을 만들지 않습니다.

### 얼마나 두나

- 학생의 글과 답, 공부 기록, 사진은 답을 만든 뒤 우리 서버에 남기지 않습니다.
- 서버 기록에 남는 것: 시각, 처리의 종류(답 만들기 · 그림 · 도구), 도구의 이름, 성공 여부, 걸린 시간, 답의 길이, 찾은 자료의 수, 사진의 수, 연결한 앱의 종류와 주소의 갈래, 안에서 거친 처리가 됐는지 · 건너뛰었는지 · 안 됐는지를 나타내는 정해진 표시. 글의 내용, 사진, IP 주소는 적지 않습니다.
- 익명 값은 알아볼 수 없게 바꿔 1분 동안의 횟수를 세는 데만 쓰고, 다음 셈을 시작할 때 지웁니다. 파일이나 기록에는 남기지 않습니다.
- 서버를 빌려 쓰는 회사는 운영을 위해 접속 기록을 자기 기준에 따라 얼마 동안 둘 수 있습니다.

### 어디로 보내나

답을 만드는 데 필요한 만큼만 아래로 보냅니다. 모두 나라 밖의 서버일 수 있습니다.

**우리가 돌리는 자료 서버**

- 교과와 고전의 자료 찾기, 고전 대목 찾기, 교과서 그림 찾기: 찾는 말, 과목과 단원 이름, 자료의 번호.
- 수학 문제와 채점: 찾는 말과 학년, 문제의 번호, 학생의 답.
- 이 서버들은 Railway, Vercel, Modal, Amazon Web Services에서 돕니다.

**다른 회사의 서비스**

- TypeSafe: 학생의 답과 글이 근거와 맞는지 판정할 때, 근거로 답하기가 만든 답의 문장이 근거와 맞는지 확인하고 이어서 생각해 볼 물음을 고를 때, 찾은 자료를 물음에 맞는 차례로 세울 때, 진로와 탐구의 낱말을 가를 때, 탐구를 학교에서 해 볼 수 있는지 볼 때, 물음이 이 도구가 다룰 내용인지 볼 때. 그 물음과 글, 만든 답과 물음의 후보, 과목, 진로와 탐구 주제, 견줄 자료를 보냅니다.
- OpenRouter를 거친 언어 모델: 근거로 답하기와 설명 그림의 물음과 글, 붙인 사진의 원본(글자를 읽을 때만). 사진에서 읽은 글은 이메일과 전화번호를 가린 뒤 위의 찾기와 판정, 답 만들기에 물음처럼 쓰입니다. 보낸 자료를 모으지 않는 곳만 쓰도록 요청해 두었습니다.
- OpenAI: 뜻이 가까운 자료를 찾으려고 찾는 말을 숫자로 바꿀 때.

**공개 도서와 논문 자료**

- 책을 찾을 때: Gutendex(구텐베르크의 목록 서비스), 위키문헌, 한국고전종합DB, Internet Archive에 찾는 말을 보냅니다. 위키문헌에는 글의 언어(고르지 않으면 찾는 말에서 짐작한 언어)도 가고, Gutendex에는 언어를 고른 때에만 갑니다. 구텐베르크의 전체 책 목록은 통째로 받아 우리 서버에서 찾으므로 찾는 말을 보내지 않습니다.
- 논문을 찾을 때: OpenAlex와 PubMed에 찾는 말과, 정했으면 시작 연도를 보냅니다.
- 읽을 때: 고른 책이나 논문이 있는 곳에만 그 번호를 보냅니다. 구텐베르크와 그 미러, 한국고전종합DB, Internet Archive(그곳이 알려 준 파일 이름도), OpenAlex, PubMed Central입니다. 위키문헌에는 번호 대신 고른 언어판의 주소로 글의 제목을 보냅니다.

쓰고 계신 AI 앱이 대화를 어떻게 다루는지는 그 앱의 개인정보 안내를 따릅니다.

[개인정보 안내 (Privacy policy)](https://yurisma-tutor-production.up.railway.app/privacy) · [설명과 도움말](https://yurisma-tutor-production.up.railway.app/about) · 문의 yurismaschool@gmail.com

## 컴퓨터에 남기는 파일

채팅 앱에서는 파일을 만들지 않습니다. 학생의 컴퓨터에 파일을 쓸 수 있는 앱에서만 공부 기록을 남깁니다.

- 자리: 처음 만났을 때 옵시디언을 쓰는지 한 번 묻습니다. 쓰면 그 볼트의 「유리스마 튜터」 폴더, 아니면 문서 폴더의 「유리스마 튜터」 폴더입니다. 정한 자리는 문서 폴더의 `유리스마 튜터/볼트 위치.md` 에 적어 두고 다시 묻지 않습니다. 고민이나 일기를 털어놓을 때, 채점이나 비슷한 문제를 청할 때, 무엇을 할 수 있는지 물을 때는 이 물음을 하지 않습니다.
- 단원 수업: 공부 길을 적고, 새 단원의 첫 답을 받으면 진도 파일을 만들어 답을 판정할 때마다 고칩니다.
- 영어 지문과 어휘, 수업 영상: 진도 파일은 만들지 않고, 끝날 때 노트에 남길지 묻습니다.
- 개념노트는 저장할지 물은 뒤 남깁니다. 글과 보고서, 탐구 주제를 파일로 남길 때도 같은 자리에 씁니다.

## 출처

- 묻는 방식의 바탕: Socratic Tutor (Jane Street, MIT)
- 글쓰기의 바탕: Clarity (Addy Osmani, MIT), clarity-ko (daniel8824-del, MIT)
- 수학 문제: MathALÉA (CoopMaths), CC BY-SA
- 영어 예시 지문: 저작권이 풀린 책을 고쳐 쓴 글. 글마다 지은이와 책을 적었습니다.

라이선스 전문은 `LICENSE` 에 있습니다.

## In English

Yurisma Tutor is a Korean-language Socratic tutor for middle and high school study. It opens when the student calls it by name, asks one question at a time, and does not hand over answers first. It bundles one skill (written instructions only, no code runs on your computer) and one remote MCP server. All tools are read-only and no sign-in is needed.

- **Data received:** the text an AI app sends when it calls a tool (search text, subject and unit names, answers or writing to be checked, the previous question), study records used on our server to calculate review dates and next steps (right and wrong results, review dates, progress), notes or experiment records passed in to check a report against (sent to TypeSafe), photos attached to a question, connection data such as IP address and app type, and an anonymous user value only if the app sends one.
- **Masking:** email addresses and phone numbers in common Korean formats are masked before text leaves our server. Unusual formats can be missed, names and addresses are not detected, and text inside a photo can be masked only after the photo has been read.
- **Use:** to produce the tool's result and to limit bursts of calls. No advertising, no sale of data, no user profiles.
- **Retention:** text, study records, and photos are not kept on our server after the result is returned. Our logs hold the time, kind of processing (written answer, diagram, or tool call), tool name, success or failure, duration, result length, number of items found, number of photos, app type and connection route, and fixed codes for steps that succeeded, were skipped, or failed. They do not hold content, photos, or IP addresses. The anonymous value is hashed, used only in memory to count calls per minute, and cleared when the next count starts. Our hosting providers may keep connection logs for a limited time under their own policies.
- **Our own servers:** curriculum and classics search, page search (search text, subject and unit names, item IDs), and math problems and checking (search text, grade, problem ID, the student's answer), hosted on Railway, Vercel, Modal, and Amazon Web Services.
- **Third parties:** TypeSafe (judging answers and writing, checking the sentences of an answer our tool has written and choosing follow-up questions, ranking results, sorting career and research words, checking whether a research topic is feasible at school, checking whether a question is in scope; it receives the question or writing, the generated answer and candidate questions, subject, career and research topic, and the material to compare); language models through OpenRouter (written answers, diagrams, and reading attached photos, which are sent as they are for text recognition only; the recognized text is masked and then used like a question in search, judging, and answering; we request providers that do not collect data); OpenAI (turning search text into embeddings). 
- **Public sources:** book searches send the search text to Gutendex, Wikisource, Korean Classics DB, and Internet Archive (Wikisource also gets the language, guessed from the search text if not chosen; Gutendex gets it only if chosen); the full Project Gutenberg catalog is downloaded and searched on our server, so no search text is sent for it. Paper searches send the search text and, if set, the start year to OpenAlex and PubMed. Reading a work sends its ID to the place that holds it: Project Gutenberg or its mirror, Korean Classics DB, Internet Archive (with the file name that service returned), OpenAlex, or PubMed Central. For Wikisource, the title is sent to the chosen language edition.

**Files:** in chat apps the tutor creates no files. In apps that can write files on the student's computer, it asks once whether the student uses Obsidian and keeps study records in a folder named 유리스마 튜터, either in that vault or in Documents. The chosen location is written to a small file in Documents and is not asked again; the question is skipped when the student shares a worry or diary, asks for grading or similar problems, or asks what the tutor can do. Unit lessons keep a study plan and, from the first answer in a new unit, a progress file that is updated as answers are checked. English reading, vocabulary, and video lessons create no progress file and ask at the end before adding a note. Concept notes are saved only after asking.
