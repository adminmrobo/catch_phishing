**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 가짜 사이트를 잡아라 — 피싱 사이트 탐지 연구실 (catch_phishing_lab)

> AI를 활용한 피싱 사이트 탐지 · 연구실 모델 대회 해설 (6장 + 목차)

UCI Website Phishing 데이터(웹사이트 1,353개, 단서 9개, 정답 3종)로 **피싱 사이트 탐지 모델 대회**를 엽니다. 인턴 시아(로지스틱 회귀) · 인턴 모아(의사결정나무) · 조수 하루(그래디언트 부스팅)가 출전하고, 박사(심사위원장) · 주판봇(채점) · 초파리 연구원(검증)이 심사하며, 미공개 식구 X1~X3이 방청석에서 질문 카드를 듭니다. 단서 아홉 개를 하나씩 쉽게 풀고, 데이터를 검진하고, 예선의 데이터 누수를 적발한 뒤, 네 라운드로 심사하고 직접 사이트를 넣어 봅니다.

- 사이트: https://adminmrobo.github.io/catch_phishing/
- 저장소: https://github.com/adminmrobo/catch_phishing
- 분야: 인공지능 (지도학습 · 분류 · 평가)

글 · 안상선 (www.ahnboat.xyz) · (주)M-Robo 대표

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## 목차

| 장 | 파일 | 중챕터 |
|---|---|---|
| 목차 | `index.html` | 3줄 요약 · 대회의 식구 · 대회 안내 · 목차 · 데이터와 저장소 |
| 1 피싱 사이트와 대회 개막 | `ch1_phishing.html` | 피싱의 흔적 · 규칙 하나로 잡아 보기 · 정답 세 가지 · 시험지 봉인과 층화 |
| 2 아홉 가지 단서 | `ch2_clues.html` | 변수 사전 · 페이지가 하는 일 · 주소와 신분증 · 평판과 나이 · 설명서와 반대인 방향 · 대결(단서 하나 vs 아홉) |
| 3 데이터 건강검진 | `ch3_checkup.html` | 빈 값·허용값 · IQR과 Z(대결: 이상치를 지우면?) · 똑같은 행 46%와 정답 충돌 · Isolation Forest·LOF |
| 4 출전 모델과 예선 | `ch4_models.html` | SMOTE · 시아의 로지스틱 회귀 · 모아의 의사결정나무 · 하루의 그래디언트 부스팅 · 예선 누수 적발 |
| 5 본선 · 심사 · 시상 | `ch5_final.html` | 정확도 · 의심 사이트(macro F1) · 5겹 교차검증 · 처음 보는 단서 조합 · 시상식 · 참고 기록 |
| 6 실전 연습장 | `ch6_practice.html` | 사이트 검사 창구 · 검사 라인 · Colab에서 다시 치르기 · 현장에 옮기면 |

## 대회 결과 (코드 재현)

| 출전자 | 모델 | 정확도 | macro F1 | 교차검증 평균 | 처음 보는 조합 |
|---|---|---|---|---|---|
| 조수 하루 (우승) | 그래디언트 부스팅 | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| 인턴 모아 | 의사결정나무 | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| 인턴 시아 | 로지스틱 회귀 | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

의심 사이트 F1은 모아(0.7907)가, 교차검증 흔들림은 시아(표준편차 0.0073)가 가장 좋았습니다. 원래 노트북 순서(SMOTE를 나누기 전에 적용)의 예선 기록은 데이터 누수로 무효 처리했습니다.

## 폴더

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 데이터

원래 실습은 다른 저장소의 CSV를 불러왔지만, 이 시리즈부터는 이 저장소에 같은 데이터를 옮겨 두고 여기서 읽습니다.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> 출처: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — 라이선스 CC BY 4.0 (출처 표시 조건으로 공유·변형 가능)
>
> 소개 논문: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## 숫자 표시 원칙

- 데이터 파일로 직접 센 값과 코드를 다시 돌린 값은 "코드 재현"(scikit-learn 1.9.1 · imbalanced-learn 0.14.2), 강의 노트북에 찍혀 있던 값은 "강의 노트북 값", 설명을 위해 만든 값과 그림은 "설명용"으로 표시했습니다.
- 버전 차이로 노트북 값과 소수점 셋째 자리부터 다른 곳이 있습니다. 대조표는 5장 5-6에 있습니다. 노트북에서 로지스틱 회귀 0.8007 · 에이다부스트 0.8081이던 정확도가 재현에서는 0.8081 · 0.8007로 서로 바뀌어 나왔고, 원인은 확인하지 못했습니다.
- 데이터 설명서는 단서 값 1을 "정상 쪽 신호"로 적었지만, 이 데이터에서는 web_traffic만 그 방향이고, 예/아니오 단서인 having_IP_Address를 빼면 일곱 단서가 반대 방향(상관계수 음수)입니다. 해설은 원인을 단정하지 않고 관찰만 적었습니다(2장 2-4).
- 페이지 속 사이트 화면과 이름(연구실은행 · 연구실상점 · lab-bank.example 등)은 모두 지어낸 것입니다.

## 저작권

캐릭터 이름·설정·그림의 저작권은 안상선에게 있으며 허락 없이 쓸 수 없습니다. 데이터는 원 출처의 CC BY 4.0을 따릅니다.

---

<a id="en"></a>

# Catch the Fake Sites — Phishing Site Detection Lab (catch_phishing_lab)

> Using AI to detect phishing sites · commentary on a lab model competition (6 chapters + contents)

Using the UCI Website Phishing data (1,353 websites, 9 clues, 3 labels), we hold a **phishing site detection model contest**. Intern Sia (logistic regression), Intern Moa (decision tree), and assistant Haru (gradient boosting) compete. The Doctor (chief judge), AbaBot (scoring), and the Fruit Fly Researcher (verification) judge, and secret family members X1 to X3 raise question cards from the audience. We explain the nine clues one at a time, examine the data, catch the preliminary round's data leakage, judge in four rounds, and then let you enter your own sites.

- Site: https://adminmrobo.github.io/catch_phishing/index.en.html
- Repository: https://github.com/adminmrobo/catch_phishing
- Field: Artificial intelligence (supervised learning · classification · evaluation)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector at the top of the menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. Opening a translated address keeps you there.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Ch. | Files | Mid-chapter |
|---|---|---|
| Contents | `index.html` | Three-line summary · Cast of the competition · Competition guide · Contents · Data and repository |
| 1 Phishing sites and the tournament opens | `ch1_phishing.html` | Traces of phishing · trying a single rule · three kinds of answers · sealing the test set and stratification |
| 2 Nine clues | `ch2_clues.html` | Variable dictionary · what the page does · address and ID · reputation and age · the direction opposite the manual · showdown (one clue vs nine) |
| 3 Data checkup | `ch3_checkup.html` | Missing values and allowed values · IQR and Z (showdown: what if we delete the outliers?) · 46% identical rows and conflicting labels · Isolation Forest and LOF |
| 4 Contest models and preliminaries | `ch4_models.html` | SMOTE · Sia's logistic regression · Moa's decision tree · Haru's gradient boosting · catching qualifier leakage |
| 5 Finals · judging · awards | `ch5_final.html` | Accuracy · suspicious sites (macro F1) · 5-fold cross-validation · unseen clue combinations · awards ceremony · reference records |
| 6 Practice arena | `ch6_practice.html` | Site inspection desk · inspection line · re-running in Colab · taking it to the field |

## Competition results (reproduced by code)

| Contestants | Model | Accuracy | macro F1 | Cross-validation average | Unseen combinations |
|---|---|---|---|---|---|
| Assistant Haru (winner) | Gradient boosting | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Intern Moa | Decision tree | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Intern Sia | Logistic regression | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

Moa (0.7907) had the best suspicious-site F1, and Sia (std 0.0073) had the least cross-validation variation. The qualifier records from the original notebook order (SMOTE applied before the split) were voided for data leakage.

## Folder

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Data

The original exercises loaded a CSV from another repository, but from this series on, the same data is copied into this repository and read from here.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Source: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — License CC BY 4.0 (may be shared and adapted with attribution)
>
> Introductory paper: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## How numbers are labeled

- Values counted directly from the data file or re-run with code are marked "code reproduction" (scikit-learn 1.9.1 · imbalanced-learn 0.14.2); values printed in the lecture notebook are marked "lecture notebook value"; values and figures made for explanation are marked "illustrative".
- Due to version differences, some values differ from the notebook starting at the third decimal place. The comparison table is in 5-6. In the notebook, logistic regression 0.8007 and AdaBoost 0.8081 accuracies were swapped in the reproduction (0.8081 and 0.8007); the cause has not been identified.
- The data documentation describes clue value 1 as a "legitimate-side signal", but in this data only web_traffic runs that way, and without the yes/no clue having_IP_Address, seven clues run in the opposite direction (negative correlation). The commentary records the observation without asserting a cause (2-4).
- The site screens and names on the pages (Lab Bank · Lab Shop · lab-bank.example, etc.) are all invented.

## Copyright

Copyright in the character names, settings, and illustrations belongs to Ahn Sangsun and may not be used without permission. The data follows the original source's CC BY 4.0.

---

<a id="zh"></a>

# 抓住假网站 — 钓鱼网站检测研究室 (catch_phishing_lab)

> 用AI检测钓鱼网站 · 研究室模型大赛解说（第6章 + 目录）

用UCI Website Phishing数据（网站1,353个、线索9个、答案3类）开启**钓鱼网站检测模型大赛**。实习生西娅（逻辑回归）· 实习生茉雅（决策树）· 助手Haru（梯度提升）参赛，博士（评审长）· 算盘宝（计分）· 果蝇研究员（验证）担任评审，未公开的家人X1~X3在旁听席举提问卡。逐一讲解九个线索，检查数据，查出预选中的数据泄漏，然后经过四轮评审，最后亲手输入网站试试。

- 网站：https://adminmrobo.github.io/catch_phishing/index.zh.html
- 仓库：https://github.com/adminmrobo/catch_phishing
- 领域：人工智能（监督学习 · 分类 · 评估）

作者 · 安相善 (www.ahnboat.xyz) · M-Robo公司CEO

## 语言

本系列有韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框，或右下角🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是支持的语言，会切换到该语言版。通过译本地址进入则直接打开。
- 在地址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 小节 |
|---|---|---|
| 目录 | `index.html` | 三行摘要 · 比赛的家人 · 比赛说明 · 目录 · 数据与仓库 |
| 1 钓鱼网站与比赛开幕 | `ch1_phishing.html` | 钓鱼的痕迹 · 用一条规则试试 · 三种答案 · 封存试卷与分层 |
| 2 九个线索 | `ch2_clues.html` | 变量词典 · 页面在做什么 · 地址与身份证 · 信誉与年龄 · 与说明书相反的方向 · 对决（一个线索 vs 九个） |
| 3 数据体检 | `ch3_checkup.html` | 空值与允许值 · IQR与Z（对决：删掉异常值会怎样？）· 完全相同的行46%与答案冲突 · Isolation Forest·LOF |
| 4 参赛模型与预选 | `ch4_models.html` | SMOTE · 西娅的逻辑回归 · 茉雅的决策树 · Haru的梯度提升 · 查出预选泄漏 |
| 5 决赛 · 评审 · 颁奖 | `ch5_final.html` | 准确率 · 可疑网站（macro F1）· 5折交叉验证 · 没见过的线索组合 · 颁奖典礼 · 参考记录 |
| 6 实战练习场 | `ch6_practice.html` | 网站检查台 · 检查线 · 在Colab重新比一次 · 搬到实际工作中 |

## 比赛结果（代码复现）

| 参赛者 | 模型 | 准确率 | macro F1 | 交叉验证平均 | 没见过的组合 |
|---|---|---|---|---|---|
| 助手Haru（冠军） | 梯度提升 | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| 实习生茉雅 | 决策树 | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| 实习生西娅 | 逻辑回归 | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

可疑网站F1由茉雅（0.7907）最高，交叉验证波动由西娅（标准差0.0073）最小。按原笔记本顺序（先SMOTE再划分）的预选成绩因数据泄漏被判无效。

## 文件夹

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 数据

原来的实习用的是其他仓库的CSV，但从本系列起，把同样的数据放在这个仓库里并在此读取。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> 出处：Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — 许可 CC BY 4.0（注明出处即可共享与改编）
>
> 介绍论文：Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## 数字标注原则

- 直接从数据文件统计的值和重新运行代码得到的值标为"代码复现"（scikit-learn 1.9.1 · imbalanced-learn 0.14.2），讲课笔记本上显示的值标为"讲课笔记本值"，为说明而做的值与图标为"说明用"。
- 因版本差异，有些地方与笔记本值在小数点第三位起不同。对照表在5章5-6。笔记本中逻辑回归0.8007 · AdaBoost 0.8081的准确率，在复现中变成了0.8081 · 0.8007，互换了位置，原因未能确认。
- 数据说明书把线索值1写成"正常方向的信号"，但在这份数据中只有web_traffic是这个方向；如果去掉是/否线索having_IP_Address，其余七个线索是反方向（相关系数为负）。解说不断定原因，只记录观察结果（第2章2-4）。
- 页面中的网站界面与名称（研究室银行 · 研究室商店 · lab-bank.example 等）都是虚构的。

## 版权

角色名、设定与插图的版权归安相善所有，未经许可不得使用。数据遵循原出处的CC BY 4.0。

---

<a id="ja"></a>

# 偽サイトを捕まえろ — フィッシングサイト検知研究室（catch_phishing_lab）

> AIを活用したフィッシングサイト検知・研究室のモデル大会の解説（6章＋目次）

UCI Website Phishingデータ（サイト1,353件・手がかり9つ・正解3種）で**フィッシングサイト検知モデル大会**を開きます。インターンのシア（ロジスティック回帰）・インターンのモア（決定木）・助手のハル（勾配ブースティング）が出場し、博士（審査委員長）・アバボット（採点）・ショウジョウバエ研究員（検証）が審査し、非公開の家族X1〜X3が傍聴席で質問カードを掲げます。手がかり9つを一つずつ平易に解き、データを健診し、予選でデータリークを摘発したのち、4ラウンドで審査し、実際にサイトを入れてみます。

- サイト：https://adminmrobo.github.io/catch_phishing/index.ja.html
- リポジトリ：https://github.com/adminmrobo/catch_phishing
- 分野：人工知能（教師あり学習・分類・評価）

執筆・アン・サンソン（www.ahnboat.xyz）・（株）M-Robo代表

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合にその言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 中章 |
|---|---|---|
| 目次 | `index.html` | 3行要約・大会の家族・大会の案内・目次・データとリポジトリ |
| 1 フィッシングサイトと大会の開幕 | `ch1_phishing.html` | フィッシングの痕跡・ルール一つで見てみる・正解3種・試験問題の封印と層化 |
| 2 9つの手がかり | `ch2_clues.html` | 変数辞書・ページの役割・住所と身分証・評判と年齢・説明書と反対の向き・対決（手がかり一つ vs 九つ） |
| 3 データ健診 | `ch3_checkup.html` | 空欄・許容値・IQRとZ（対決：外れ値を消したら？）・同じ行46%と正解の衝突・Isolation Forest・LOF |
| 4 出場モデルと予選 | `ch4_models.html` | SMOTE・シアのロジスティック回帰・モアの決定木・ハルの勾配ブースティング・予選のリーク摘発 |
| 5 本選・審査・表彰 | `ch5_final.html` | 正解率・疑いサイト（macro F1）・5分割交差検証・初見の手がかりの組み合わせ・表彰式・参考記録 |
| 6 実戦の練習場 | `ch6_practice.html` | サイト検査窓口・検査ライン・Colabでもう一度・現場に移すと |

## 大会の結果（コード再現）

| 出場者 | Model | 正解率 | macro F1 | Unseen combinations | Winning round |
|---|---|---|---|---|---|
| 助手のハル（優勝） | Gradient boosting | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Intern Moa | Decision tree | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Intern Sia | Logistic regression | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

疑いサイトのF1はモア（0.7907）が、交差検証のぶれはシア（標準偏差0.0073）がもっとも良い結果でした。元のノートブックの順番（SMOTEを分割前に適用）の予選記録は、データリークのため無効処理しました。

## フォルダ

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## データ

元の実習は別のリポジトリのCSVを読み込んでいましたが、このシリーズからはこのリポジトリに同じデータを置いて、ここから読みます。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> 出典：Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — ライセンス CC BY 4.0（出典表示の条件で共有・改変可能）
>
> 紹介論文：Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## 数字の表示の原則

- データファイルから直接数えた値とコードを再実行した値は「コード再現」（scikit-learn 1.9.1・imbalanced-learn 0.14.2）、講義ノートブックに記されていた値は「講義ノートブックの値」、説明のために作った値と図は「説明用」と表示しました。
- バージョンの違いにより、ノートブックの値と小数第3位以下で異なる箇所があります。対照表は5章5-6にあります。ノートブックでロジスティック回帰0.8007・アダブースト0.8081だった正解率が、再現ではそれぞれ0.8081・0.8007と入れ替わって出ました。原因は確認できていません。
- データの説明書では手がかりの値1を「正常側のシグナル」と書いていますが、このデータではweb_trafficだけがその向きで、はい/いいえの手がかりであるhaving_IP_Addressを除くと、7つの手がかりは反対の向き（相関係数が負）です。解説は原因を断定せず、観察のみを記しました（2章2-4）。
- ページ内のサイト画面や名前（研究室銀行・研究室ショップ・lab-bank.example など）はすべて架空のものです。

## 著作権

キャラクターの名前・設定・絵の著作権はアン・サンソンにあり、許可なく使用できません。データは原出典のCC BY 4.0に従います。

---

<a id="uz"></a>

# Soxta saytni tuting — fishing saytni aniqlash laboratoriyasi (catch_phishing_lab)

> Sunʼiy intellekt yordamida fishing saytni aniqlash · laboratoriya model musobaqasi izohi (6 bob + mundarija)

UCI Website Phishing maʼlumoti (1 353 ta veb-sayt, 9 ta belgi, 3 xil javob) bilan **fishing sayti aniqlash modeli musobaqasi** oʻtkaziladi. Stajyor Sia (logistik regressiya) · stajyor Moa (qaror daraxti) · yordamchi Haru (gradient boosting) ishtirok etadi; Doktor (hakamlar boshligʻi) · AbaBot (baholash) · Meva pashshasi tadqiqotchisi (tekshiruv) hakamlik qiladi; oshkor etilmagan X1–X3 tomoshabinlar orasida savol kartalarini koʻtaradi. Toʻqqizta belgini sodda tushuntiramiz, maʼlumotni tekshiramiz, saralashdagi maʼlumot sizib chiqishini aniqlaymiz, toʻrt raundda baholaymiz va oʻzingiz sayt kiritib koʻrasiz.

- Sayt: https://adminmrobo.github.io/catch_phishing/index.uz.html
- Ombor: https://github.com/adminmrobo/catch_phishing
- Soha: sunʼiy intellekt (nazoratli oʻrganish · tasniflash · baholash)

Muallif: Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manzili orqali kirsangiz, shu holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| bob | Fayllar | Kichik boʻlim |
|---|---|---|
| Mundarija | `index.html` | 3 jumlada xulosa · musobaqa ishtirokchilari · musobaqa tavsifi · mundarija · maʼlumot va ombor |
| 1 Fishing saytlar va musobaqa boshlanishi | `ch1_phishing.html` | Fishing izlari · bitta qoida bilan tahmin qilish · uchta javob · imtihon varaqini qatlamlab yopish |
| 2 To'qqiz belgi | `ch2_clues.html` | Oʻzgaruvchilar lugʻati · sahifa nima qiladi · manzil va shaxsiy guvohnoma · obroʻ va yosh · tavsifga teskari yoʻnalish · bellashuv (bitta belgi va toʻqqiztasi) |
| 3 Ma'lumot salomatligi tekshiruvi | `ch3_checkup.html` | Boʻsh qiymatlar va ruxsat etilgan qiymatlar · IQR va Z (bellashuv: chetga chiqqanlarni oʻchirsak-chi?) · 46% bir xil qatorlar va javoblar ziddiyati · Isolation Forest, LOF |
| 4 Ishtirokchilar va saralash | `ch4_models.html` | SMOTE · Sianing logistik regressiyasi · Moaning qaror daraxti · Haruning gradient boostingi · saralashdagi sizib chiqishni aniqlash |
| 5 Yarim final · Hakamlik · Mukofot | `ch5_final.html` | Aniqlik · shubhali saytlar (macro F1) · 5 qatlamli kross-validatsiya · yangi belgilar birikmasi · mukofot marosimi · maʼlumotnoma natijalar |
| 6 Amaliy mashq | `ch6_practice.html` | Sayt tekshiruv oynasi · tekshiruv yoʻlagi · Colabda qayta topshirish · amaliyotga koʻchirsak |

## Musobaqa natijalari (kodni qayta ishga tushirish)

| Ishtirokchi | Model | aniqlik | macro F1 | Kross-validatsiya oʻrtachasi | Birinchi koʻrilgan birikma |
|---|---|---|---|---|---|
| Yordamchi Haru (gʻolib) | Gradiyent kuchaytirish | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Stajyor Moa | Qaror daraxti | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Stajyor Sia | Logistik regressiya | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

Shubhali sayt F1 boʻyicha Moa (0.7907), kross-validatsiya tebranishi boʻyicha Sia (standart og‘ish 0.0073) eng yaxshi chiqdi. Asl daftar tartibi (SMOTE ni boʻlishdan oldin qoʻllash) boʻyicha saralash natijasi maʼlumot sizib chiqishi sababli bekor qilindi.

## Papka

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Maʼlumot

Asl mashgʻulot boshqa ombordagi CSV ni oʻqigan edi, bu seriyada esa xuddi shu maʼlumot shu omborga koʻchirilib, shu yerdan oʻqiladi.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Manba: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — litsenziya CC BY 4.0 (manbani koʻrsatish sharti bilan ulashish va oʻzgartirish mumkin)
>
> Tanishtiruvchi maqola: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## Raqamlarni koʻrsatish tamoyili

- Maʼlumot faylidan toʻgʻridan-toʻgʻri sanalgan va kodni qayta ishga tushirgandan olingan qiymatlar "kodni qayta ishga tushirish" (scikit-learn 1.9.1 · imbalanced-learn 0.14.2), ma'ruza daftarida yozilgan qiymatlar "ma'ruza daftari qiymati", tushuntirish uchun yaratilgan qiymat va rasmlar "tushuntirish uchun" deb belgilangan.
- Versiya farqi tufayli ba'zi joylarda daftardagi qiymatlar o'nlik kasrning uchinchi raqamidan boshlab farq qiladi. Solishtirish jadvali 5-bob 5-6 da. Daftarda logistik regressiya 0.8007, AdaBoost 0.8081 edi, qayta hisobda ular o'rin almashgan holda 0.8081 va 0.8007 chiqdi; sababini aniqlay olmadik.
- Maʼlumot tavsifi belgi qiymati 1 ni "oddiy tomon signali" deb yozgan, ammo bu maʼlumotda faqat web_traffic shu yoʻnalishda. Ha/yoʻq belgisi having_IP_Address ni chiqarib tashlasak, qolgan yetti belgi teskari yoʻnalishda (korrelyatsiya manfiy). Tahlil sababni tasdiqlamaydi, faqat kuzatuvni yozadi (2-bob 2-4).
- Sahifadagi sayt koʻrinishlari va nomlar (Laboratoriya banki · Laboratoriya doʻkoni · lab-bank.example va h.k.) barchasi oʻylab topilgan.

## Mualliflik huquqi

Qahramon nomlari, sozlamalari va rasmlarning mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatib boʻlmaydi. Maʼlumot asl manbaning CC BY 4.0 shartlariga boʻysunadi.

---

<a id="ru"></a>

# Поймай поддельные сайты — Лаборатория обнаружения фишинговых сайтов (catch_phishing_lab)

> Обнаружение фишинговых сайтов с помощью ИИ · разбор модельного турнира лаборатории (6 глав + оглавление)

Состязание **моделей обнаружения фишинговых сайтов** на данных UCI Website Phishing (1 353 сайта, 9 признаков, 3 класса меток). Стажёрка Сия (логистическая регрессия), стажёр Моа (дерево решений), ассистент Хару (градиентный бустинг) — участники; Доктор (председатель жюри), АбаБот (подсчёт баллов) и Исследователь-дрозофила (проверка) — судьи; сотрудники X1–X3 (Секрет) задают вопросы из зала. Объясняем девять признаков по одному, проверяем данные, находим утечку данных в отборочном туре, проводим четыре раунда оценки и даём подать свой сайт.

- Сайт: https://adminmrobo.github.io/catch_phishing/index.ru.html
- Репозиторий: https://github.com/adminmrobo/catch_phishing
- Область: искусственный интеллект (обучение с учителем · классификация · оценка)

Автор · Ахн Сансун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Эту серию можно читать на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 языка или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоперевод: при первом входе на корейскую страницу, если язык браузера поддерживается, страница переходит на соответствующую языковую версию. Если открыт адрес перевода, он открывается сразу.
- Добавьте к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Оглавление

| глава | Файлы | Подглава |
|---|---|---|
| Оглавление | `index.html` | Краткое изложение в 3 строках · участники турнира · правила турнира · оглавление · данные и репозиторий |
| 1 Фишинговые сайты и открытие турнира | `ch1_phishing.html` | Следы фишинга · попытка одним правилом · три класса ответов · запечатывание и стратификация экзаменационной выборки |
| 2 Девять признаков | `ch2_clues.html` | Словарь переменных · что делает страница · адрес и удостоверение · репутация и возраст · направление, противоположное описанию · поединок (один признак против девяти) |
| 3 Медосмотр данных | `ch3_checkup.html` | Пропуски и допустимые значения · IQR и Z (поединок: что будет, если удалить выбросы?) · 46 % одинаковых строк и конфликт ответов · Isolation Forest и LOF |
| 4 Участники и отбор | `ch4_models.html` | SMOTE · логистическая регрессия Сии · дерево решений Моа · градиентный бустинг Хару · выявление утечки в отборе |
| 5 Финал · Жюри · Награды | `ch5_final.html` | Точность · подозрительные сайты (macro F1) · 5-кратная перекрёстная проверка · незнакомые сочетания признаков · церемония · справочные результаты |
| 6 Практикум | `ch6_practice.html` | Окно проверки сайтов · линия проверки · повтор в Colab · перенос на практику |

## Результаты турнира (воспроизведение кодом)

| Участник | Модель | Точность | macro F1 | Среднее кросс-валидации | Новые комбинации |
|---|---|---|---|---|---|
| Ассистент Хару (победитель) | Градиентный бустинг | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Стажёрка Моа | Дерево решений | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Стажёрка Сия | Метка | Метка (label, правильный ответ) | Правильный ответ, приписанный каждому сайту. В этих данных — столбец Result (1 легитимный · 0 подозрительный · −1 фишинговый). | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

По F1 подозрительных сайтов лучший результат у Моа (0,7907), по разбросу перекрёстной проверки лучший у Сии (стандартное отклонение 0,0073). Результаты отбора в исходном порядке блокнота (SMOTE применён до разделения) аннулированы из-за утечки данных.

## Папка

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## данные

В исходной практике CSV загружался из другого репозитория, а в этой серии те же данные лежат в этом репозитории и читаются отсюда.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Источник: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — лицензия CC BY 4.0 (распространять и изменять можно при указании источника)
>
> Статья-введение: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## Принцип отображения чисел

- Значения, подсчитанные непосредственно из файла данных и пересчитанные кодом, помечены «Воспроизведение кодом» (scikit-learn 1.9.1 · imbalanced-learn 0.14.2); значения, записанные в учебном блокноте, — «Значение блокнота»; значения и рисунки для пояснений — «Пояснение».
- Из-за разницы версий в некоторых местах значения отличаются от блокнота начиная с третьего знака после запятой. Таблица сравнения находится в 5-6 главы 5. В блокноте точность логистической регрессии 0,8007 и AdaBoost 0,8081 поменялись местами при воспроизведении (0,8081 и 0,8007); причину мы не установили.
- В описании данных значение признака 1 названо «сигналом законного сайта», но в этих данных это верно только для web_traffic; если убрать бинарный признак having_IP_Address, остальные семь признаков действуют в обратном направлении (отрицательная корреляция). Разбор не делает окончательных выводов о причине, а только фиксирует наблюдение (глава 2, 2-4).
- Изображения сайтов на страницах и их названия (например, Лаборатория-банк, Лаборатория-магазин, lab-bank.example) полностью вымышлены.

## Авторские права

Права на имена, сеттинг и иллюстрации персонажей принадлежат Ахн Сансуну, их нельзя использовать без разрешения. Данные распространяются по лицензии CC BY 4.0 исходного источника.

---

<a id="vi"></a>

# Bắt những trang giả — Phòng nghiên cứu phát hiện trang lừa đảo (catch_phishing_lab)

> Phát hiện trang web lừa đảo bằng AI · Giải thích cuộc thi mô hình của phòng nghiên cứu (6 chương + mục lục)

Với dữ liệu UCI Website Phishing (1.353 trang web, 9 đặc trưng, 3 nhãn), chúng tôi mở **cuộc thi mô hình phát hiện trang web lừa đảo**. Thực tập sinh Sia (hồi quy logistic), thực tập sinh Moa (cây quyết định) và trợ lý Haru (gradient boosting) tham gia; Tiến sĩ (chủ tọa), AbaBot (chấm điểm) và Nhà nghiên cứu Ruồi giấm (kiểm chứng) chấm; người nhà bí mật X1~X3 giơ thẻ câu hỏi từ khán đài. Chúng ta sẽ giải thích từng đặc trưng trong chín đặc trưng, khám dữ liệu, bắt rò rỉ trong vòng loại, chấm bốn vòng và cuối cùng tự đưa trang web vào thử.

- Trang: https://adminmrobo.github.io/catch_phishing/index.vi.html
- Kho mã: https://github.com/adminmrobo/catch_phishing
- Lĩnh vực: Trí tuệ nhân tạo (học có giám sát · phân loại · đánh giá)

Tác giả · Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn trong hộp 🌐 ngôn ngữ trên thanh menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Tệp | Mục nhỏ |
|---|---|---|
| Mục lục | `index.html` | Tóm tắt 3 dòng · Người nhà của cuộc thi · Hướng dẫn cuộc thi · Mục lục · Dữ liệu và kho mã |
| 1 Trang lừa đảo và khai mạc cuộc thi | `ch1_phishing.html` | Dấu vết lừa đảo · Thử bằng một quy tắc · Ba loại đáp án · Niêm phong và phân tầng đề thi |
| 2 Chín đặc trưng | `ch2_clues.html` | Từ điển biến số · Trang đó làm gì · Địa chỉ và giấy tờ · Uy tín và tuổi · Chiều ngược với mô tả · Đối đầu (một đặc trưng so với chín) |
| 3 Khám sức khỏe dữ liệu | `ch3_checkup.html` | Giá trị trống và kiểu giá trị · IQR và Z (đối đầu: xóa ngoại lai thì sao?) · 46% dòng trùng nhau và mâu thuẫn nhãn · Isolation Forest, LOF |
| 4 Mô hình thi đấu và vòng loại | `ch4_models.html` | SMOTE · Hồi quy logistic của Sia · Cây quyết định của Moa · Gradient boosting của Haru · Bắt rò rỉ vòng loại |
| 5 Chung kết · Chấm điểm · Trao giải | `ch5_final.html` | Độ chính xác · Trang nghi ngờ (macro F1) · Kiểm định chéo 5 lần · Tổ hợp đặc trưng chưa từng thấy · Lễ trao giải · Số liệu tham khảo |
| 6 Phòng luyện thực hành | `ch6_practice.html` | Quầy kiểm tra trang web · Dây chuyền kiểm tra · Chạy lại trên Colab · Áp dụng vào thực tế |

## Kết quả cuộc thi (tái tạo bằng mã)

| Thí sinh | Mô hình | Độ chính xác | macro F1 | Trung bình kiểm định chéo | Tổ hợp chưa từng thấy |
|---|---|---|---|---|---|
| Trợ lý Haru (vô địch) | Gradient boosting | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Thực tập sinh Moa | Cây quyết định | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Thực tập sinh Sia | Hồi quy logistic | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

F1 cho trang nghi ngờ tốt nhất là của Moa (0,7907), còn độ dao động kiểm định chéo nhỏ nhất là của Sia (độ lệch chuẩn 0,0073). Kết quả vòng loại theo thứ tự sổ tay gốc (áp dụng SMOTE trước khi chia dữ liệu) đã bị vô hiệu do rò rỉ dữ liệu.

## Thư mục

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Dữ liệu

Bài thực hành gốc đọc CSV từ kho mã khác, nhưng từ loạt bài này chúng tôi chép cùng dữ liệu vào kho này và đọc tại đây.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Nguồn: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — Giấy phép CC BY 4.0 (được chia sẻ và chỉnh sửa khi ghi rõ nguồn)
>
> Bài báo giới thiệu: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## Nguyên tắc ghi số liệu

- Các giá trị đếm trực tiếp từ tệp dữ liệu và giá trị chạy lại bằng mã được ghi là "Tái tạo bằng mã" (scikit-learn 1.9.1 · imbalanced-learn 0.14.2); giá trị in sẵn trong sổ tay giảng được ghi là "Sổ tay giảng"; giá trị và hình minh họa tạo để giải thích được ghi là "Minh họa".
- Do khác biệt phiên bản, có chỗ khác với sổ tay từ chữ số thập phân thứ ba trở đi. Bảng đối chiếu nằm ở 5-6 chương 5. Trong sổ tay, hồi quy logistic 0,8007 và AdaBoost 0,8081, nhưng khi chạy lại chúng đổi chỗ thành 0,8081 và 0,8007; chúng tôi chưa xác định được nguyên nhân.
- Mô tả dữ liệu ghi giá trị đặc trưng 1 là "tín hiệu phía hợp pháp", nhưng trong dữ liệu này chỉ web_traffic đi đúng chiều đó; bỏ đặc trưng có/không having_IP_Address thì bảy đặc trưng còn lại đi ngược chiều (tương quan âm). Bài giải thích chỉ ghi quan sát, không khẳng định nguyên nhân (2-4 chương 2).
- Hình ảnh và tên trang web trong trang (Ngân hàng phòng nghiên cứu · Cửa hàng phòng nghiên cứu · lab-bank.example, v.v.) đều là hư cấu.

## Bản quyền

Bản quyền tên nhân vật, thiết lập và hình vẽ thuộc về Ahn Sangsun và không được sử dụng khi chưa có phép. Dữ liệu tuân theo CC BY 4.0 của nguồn gốc.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Catch the Fake Sites — Phishing Site Detection Lab (catch_phishing_lab)

> Using AI to detect phishing sites · commentary on a lab model competition (6 chapters + contents)

Using the UCI Website Phishing data (1,353 websites, 9 clues, 3 labels), we hold a **phishing site detection model contest**. Intern Sia (logistic regression), Intern Moa (decision tree), and assistant Haru (gradient boosting) compete. The Doctor (chief judge), AbaBot (scoring), and the Fruit Fly Researcher (verification) judge, and secret family members X1 to X3 raise question cards from the audience. We explain the nine clues one at a time, examine the data, catch the preliminary round's data leakage, judge in four rounds, and then let you enter your own sites.

- Site: https://adminmrobo.github.io/catch_phishing/index.en.html
- Repository: https://github.com/adminmrobo/catch_phishing
- Field: Artificial intelligence (supervised learning · classification · evaluation)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector at the top of the menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. Opening a translated address keeps you there.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Ch. | Files | Mid-chapter |
|---|---|---|
| Contents | `index.html` | Three-line summary · Cast of the competition · Competition guide · Contents · Data and repository |
| 1 Phishing sites and the tournament opens | `ch1_phishing.html` | Traces of phishing · trying a single rule · three kinds of answers · sealing the test set and stratification |
| 2 Nine clues | `ch2_clues.html` | Variable dictionary · what the page does · address and ID · reputation and age · the direction opposite the manual · showdown (one clue vs nine) |
| 3 Data checkup | `ch3_checkup.html` | Missing values and allowed values · IQR and Z (showdown: what if we delete the outliers?) · 46% identical rows and conflicting labels · Isolation Forest and LOF |
| 4 Contest models and preliminaries | `ch4_models.html` | SMOTE · Sia's logistic regression · Moa's decision tree · Haru's gradient boosting · catching qualifier leakage |
| 5 Finals · judging · awards | `ch5_final.html` | Accuracy · suspicious sites (macro F1) · 5-fold cross-validation · unseen clue combinations · awards ceremony · reference records |
| 6 Practice arena | `ch6_practice.html` | Site inspection desk · inspection line · re-running in Colab · taking it to the field |

## Competition results (reproduced by code)

| Contestants | Model | Accuracy | macro F1 | Cross-validation average | Unseen combinations |
|---|---|---|---|---|---|
| Assistant Haru (winner) | Gradient boosting | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Intern Moa | Decision tree | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Intern Sia | Logistic regression | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

Moa (0.7907) had the best suspicious-site F1, and Sia (std 0.0073) had the least cross-validation variation. The qualifier records from the original notebook order (SMOTE applied before the split) were voided for data leakage.

## Folder

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Data

The original exercises loaded a CSV from another repository, but from this series on, the same data is copied into this repository and read from here.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Source: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — License CC BY 4.0 (may be shared and adapted with attribution)
>
> Introductory paper: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## How numbers are labeled

- Values counted directly from the data file or re-run with code are marked "code reproduction" (scikit-learn 1.9.1 · imbalanced-learn 0.14.2); values printed in the lecture notebook are marked "lecture notebook value"; values and figures made for explanation are marked "illustrative".
- Due to version differences, some values differ from the notebook starting at the third decimal place. The comparison table is in 5-6. In the notebook, logistic regression 0.8007 and AdaBoost 0.8081 accuracies were swapped in the reproduction (0.8081 and 0.8007); the cause has not been identified.
- The data documentation describes clue value 1 as a "legitimate-side signal", but in this data only web_traffic runs that way, and without the yes/no clue having_IP_Address, seven clues run in the opposite direction (negative correlation). The commentary records the observation without asserting a cause (2-4).
- The site screens and names on the pages (Lab Bank · Lab Shop · lab-bank.example, etc.) are all invented.

## Copyright

Copyright in the character names, settings, and illustrations belongs to Ahn Sangsun and may not be used without permission. The data follows the original source's CC BY 4.0.

---

<a id="en"></a>

# Catch the Fake Sites — Phishing Site Detection Lab (catch_phishing_lab)

> Using AI to detect phishing sites · commentary on a lab model competition (6 chapters + contents)

Using the UCI Website Phishing data (1,353 websites, 9 clues, 3 labels), we hold a **phishing site detection model contest**. Intern Sia (logistic regression), Intern Moa (decision tree), and assistant Haru (gradient boosting) compete. The Doctor (chief judge), AbaBot (scoring), and the Fruit Fly Researcher (verification) judge, and secret family members X1 to X3 raise question cards from the audience. We explain the nine clues one at a time, examine the data, catch the preliminary round's data leakage, judge in four rounds, and then let you enter your own sites.

- Site: https://adminmrobo.github.io/catch_phishing/index.en.html
- Repository: https://github.com/adminmrobo/catch_phishing
- Field: Artificial intelligence (supervised learning · classification · evaluation)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector at the top of the menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. Opening a translated address keeps you there.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Ch. | Files | Mid-chapter |
|---|---|---|
| Contents | `index.html` | Three-line summary · Cast of the competition · Competition guide · Contents · Data and repository |
| 1 Phishing sites and the tournament opens | `ch1_phishing.html` | Traces of phishing · trying a single rule · three kinds of answers · sealing the test set and stratification |
| 2 Nine clues | `ch2_clues.html` | Variable dictionary · what the page does · address and ID · reputation and age · the direction opposite the manual · showdown (one clue vs nine) |
| 3 Data checkup | `ch3_checkup.html` | Missing values and allowed values · IQR and Z (showdown: what if we delete the outliers?) · 46% identical rows and conflicting labels · Isolation Forest and LOF |
| 4 Contest models and preliminaries | `ch4_models.html` | SMOTE · Sia's logistic regression · Moa's decision tree · Haru's gradient boosting · catching qualifier leakage |
| 5 Finals · judging · awards | `ch5_final.html` | Accuracy · suspicious sites (macro F1) · 5-fold cross-validation · unseen clue combinations · awards ceremony · reference records |
| 6 Practice arena | `ch6_practice.html` | Site inspection desk · inspection line · re-running in Colab · taking it to the field |

## Competition results (reproduced by code)

| Contestants | Model | Accuracy | macro F1 | Cross-validation average | Unseen combinations |
|---|---|---|---|---|---|
| Assistant Haru (winner) | Gradient boosting | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Intern Moa | Decision tree | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Intern Sia | Logistic regression | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

Moa (0.7907) had the best suspicious-site F1, and Sia (std 0.0073) had the least cross-validation variation. The qualifier records from the original notebook order (SMOTE applied before the split) were voided for data leakage.

## Folder

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Data

The original exercises loaded a CSV from another repository, but from this series on, the same data is copied into this repository and read from here.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Source: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — License CC BY 4.0 (may be shared and adapted with attribution)
>
> Introductory paper: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## How numbers are labeled

- Values counted directly from the data file or re-run with code are marked "code reproduction" (scikit-learn 1.9.1 · imbalanced-learn 0.14.2); values printed in the lecture notebook are marked "lecture notebook value"; values and figures made for explanation are marked "illustrative".
- Due to version differences, some values differ from the notebook starting at the third decimal place. The comparison table is in 5-6. In the notebook, logistic regression 0.8007 and AdaBoost 0.8081 accuracies were swapped in the reproduction (0.8081 and 0.8007); the cause has not been identified.
- The data documentation describes clue value 1 as a "legitimate-side signal", but in this data only web_traffic runs that way, and without the yes/no clue having_IP_Address, seven clues run in the opposite direction (negative correlation). The commentary records the observation without asserting a cause (2-4).
- The site screens and names on the pages (Lab Bank · Lab Shop · lab-bank.example, etc.) are all invented.

## Copyright

Copyright in the character names, settings, and illustrations belongs to Ahn Sangsun and may not be used without permission. The data follows the original source's CC BY 4.0.

---

<a id="zh"></a>

# 抓住假网站 — 钓鱼网站检测研究室 (catch_phishing_lab)

> 用AI检测钓鱼网站 · 研究室模型大赛解说（第6章 + 目录）

用UCI Website Phishing数据（网站1,353个、线索9个、答案3类）开启**钓鱼网站检测模型大赛**。实习生西娅（逻辑回归）· 实习生茉雅（决策树）· 助手Haru（梯度提升）参赛，博士（评审长）· 算盘宝（计分）· 果蝇研究员（验证）担任评审，未公开的家人X1~X3在旁听席举提问卡。逐一讲解九个线索，检查数据，查出预选中的数据泄漏，然后经过四轮评审，最后亲手输入网站试试。

- 网站：https://adminmrobo.github.io/catch_phishing/index.zh.html
- 仓库：https://github.com/adminmrobo/catch_phishing
- 领域：人工智能（监督学习 · 分类 · 评估）

作者 · 安相善 (www.ahnboat.xyz) · M-Robo公司CEO

## 语言

本系列有韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框，或右下角🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是支持的语言，会切换到该语言版。通过译本地址进入则直接打开。
- 在地址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 小节 |
|---|---|---|
| 目录 | `index.html` | 三行摘要 · 比赛的家人 · 比赛说明 · 目录 · 数据与仓库 |
| 1 钓鱼网站与比赛开幕 | `ch1_phishing.html` | 钓鱼的痕迹 · 用一条规则试试 · 三种答案 · 封存试卷与分层 |
| 2 九个线索 | `ch2_clues.html` | 变量词典 · 页面在做什么 · 地址与身份证 · 信誉与年龄 · 与说明书相反的方向 · 对决（一个线索 vs 九个） |
| 3 数据体检 | `ch3_checkup.html` | 空值与允许值 · IQR与Z（对决：删掉异常值会怎样？）· 完全相同的行46%与答案冲突 · Isolation Forest·LOF |
| 4 参赛模型与预选 | `ch4_models.html` | SMOTE · 西娅的逻辑回归 · 茉雅的决策树 · Haru的梯度提升 · 查出预选泄漏 |
| 5 决赛 · 评审 · 颁奖 | `ch5_final.html` | 准确率 · 可疑网站（macro F1）· 5折交叉验证 · 没见过的线索组合 · 颁奖典礼 · 参考记录 |
| 6 实战练习场 | `ch6_practice.html` | 网站检查台 · 检查线 · 在Colab重新比一次 · 搬到实际工作中 |

## 比赛结果（代码复现）

| 参赛者 | 模型 | 准确率 | macro F1 | 交叉验证平均 | 没见过的组合 |
|---|---|---|---|---|---|
| 助手Haru（冠军） | 梯度提升 | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| 实习生茉雅 | 决策树 | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| 实习生西娅 | 逻辑回归 | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

可疑网站F1由茉雅（0.7907）最高，交叉验证波动由西娅（标准差0.0073）最小。按原笔记本顺序（先SMOTE再划分）的预选成绩因数据泄漏被判无效。

## 文件夹

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 数据

原来的实习用的是其他仓库的CSV，但从本系列起，把同样的数据放在这个仓库里并在此读取。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> 出处：Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — 许可 CC BY 4.0（注明出处即可共享与改编）
>
> 介绍论文：Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## 数字标注原则

- 直接从数据文件统计的值和重新运行代码得到的值标为"代码复现"（scikit-learn 1.9.1 · imbalanced-learn 0.14.2），讲课笔记本上显示的值标为"讲课笔记本值"，为说明而做的值与图标为"说明用"。
- 因版本差异，有些地方与笔记本值在小数点第三位起不同。对照表在5章5-6。笔记本中逻辑回归0.8007 · AdaBoost 0.8081的准确率，在复现中变成了0.8081 · 0.8007，互换了位置，原因未能确认。
- 数据说明书把线索值1写成"正常方向的信号"，但在这份数据中只有web_traffic是这个方向；如果去掉是/否线索having_IP_Address，其余七个线索是反方向（相关系数为负）。解说不断定原因，只记录观察结果（第2章2-4）。
- 页面中的网站界面与名称（研究室银行 · 研究室商店 · lab-bank.example 等）都是虚构的。

## 版权

角色名、设定与插图的版权归安相善所有，未经许可不得使用。数据遵循原出处的CC BY 4.0。

---

<a id="ja"></a>

# 偽サイトを捕まえろ — フィッシングサイト検知研究室（catch_phishing_lab）

> AIを活用したフィッシングサイト検知・研究室のモデル大会の解説（6章＋目次）

UCI Website Phishingデータ（サイト1,353件・手がかり9つ・正解3種）で**フィッシングサイト検知モデル大会**を開きます。インターンのシア（ロジスティック回帰）・インターンのモア（決定木）・助手のハル（勾配ブースティング）が出場し、博士（審査委員長）・アバボット（採点）・ショウジョウバエ研究員（検証）が審査し、非公開の家族X1〜X3が傍聴席で質問カードを掲げます。手がかり9つを一つずつ平易に解き、データを健診し、予選でデータリークを摘発したのち、4ラウンドで審査し、実際にサイトを入れてみます。

- サイト：https://adminmrobo.github.io/catch_phishing/index.ja.html
- リポジトリ：https://github.com/adminmrobo/catch_phishing
- 分野：人工知能（教師あり学習・分類・評価）

執筆・アン・サンソン（www.ahnboat.xyz）・（株）M-Robo代表

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合にその言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 中章 |
|---|---|---|
| 目次 | `index.html` | 3行要約・大会の家族・大会の案内・目次・データとリポジトリ |
| 1 フィッシングサイトと大会の開幕 | `ch1_phishing.html` | フィッシングの痕跡・ルール一つで見てみる・正解3種・試験問題の封印と層化 |
| 2 9つの手がかり | `ch2_clues.html` | 変数辞書・ページの役割・住所と身分証・評判と年齢・説明書と反対の向き・対決（手がかり一つ vs 九つ） |
| 3 データ健診 | `ch3_checkup.html` | 空欄・許容値・IQRとZ（対決：外れ値を消したら？）・同じ行46%と正解の衝突・Isolation Forest・LOF |
| 4 出場モデルと予選 | `ch4_models.html` | SMOTE・シアのロジスティック回帰・モアの決定木・ハルの勾配ブースティング・予選のリーク摘発 |
| 5 本選・審査・表彰 | `ch5_final.html` | 正解率・疑いサイト（macro F1）・5分割交差検証・初見の手がかりの組み合わせ・表彰式・参考記録 |
| 6 実戦の練習場 | `ch6_practice.html` | サイト検査窓口・検査ライン・Colabでもう一度・現場に移すと |

## 大会の結果（コード再現）

| 出場者 | Model | 正解率 | macro F1 | Unseen combinations | Winning round |
|---|---|---|---|---|---|
| 助手のハル（優勝） | Gradient boosting | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Intern Moa | Decision tree | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Intern Sia | Logistic regression | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

疑いサイトのF1はモア（0.7907）が、交差検証のぶれはシア（標準偏差0.0073）がもっとも良い結果でした。元のノートブックの順番（SMOTEを分割前に適用）の予選記録は、データリークのため無効処理しました。

## フォルダ

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## データ

元の実習は別のリポジトリのCSVを読み込んでいましたが、このシリーズからはこのリポジトリに同じデータを置いて、ここから読みます。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> 出典：Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — ライセンス CC BY 4.0（出典表示の条件で共有・改変可能）
>
> 紹介論文：Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## 数字の表示の原則

- データファイルから直接数えた値とコードを再実行した値は「コード再現」（scikit-learn 1.9.1・imbalanced-learn 0.14.2）、講義ノートブックに記されていた値は「講義ノートブックの値」、説明のために作った値と図は「説明用」と表示しました。
- バージョンの違いにより、ノートブックの値と小数第3位以下で異なる箇所があります。対照表は5章5-6にあります。ノートブックでロジスティック回帰0.8007・アダブースト0.8081だった正解率が、再現ではそれぞれ0.8081・0.8007と入れ替わって出ました。原因は確認できていません。
- データの説明書では手がかりの値1を「正常側のシグナル」と書いていますが、このデータではweb_trafficだけがその向きで、はい/いいえの手がかりであるhaving_IP_Addressを除くと、7つの手がかりは反対の向き（相関係数が負）です。解説は原因を断定せず、観察のみを記しました（2章2-4）。
- ページ内のサイト画面や名前（研究室銀行・研究室ショップ・lab-bank.example など）はすべて架空のものです。

## 著作権

キャラクターの名前・設定・絵の著作権はアン・サンソンにあり、許可なく使用できません。データは原出典のCC BY 4.0に従います。

---

<a id="uz"></a>

# Soxta saytni tuting — fishing saytni aniqlash laboratoriyasi (catch_phishing_lab)

> Sunʼiy intellekt yordamida fishing saytni aniqlash · laboratoriya model musobaqasi izohi (6 bob + mundarija)

UCI Website Phishing maʼlumoti (1 353 ta veb-sayt, 9 ta belgi, 3 xil javob) bilan **fishing sayti aniqlash modeli musobaqasi** oʻtkaziladi. Stajyor Sia (logistik regressiya) · stajyor Moa (qaror daraxti) · yordamchi Haru (gradient boosting) ishtirok etadi; Doktor (hakamlar boshligʻi) · AbaBot (baholash) · Meva pashshasi tadqiqotchisi (tekshiruv) hakamlik qiladi; oshkor etilmagan X1–X3 tomoshabinlar orasida savol kartalarini koʻtaradi. Toʻqqizta belgini sodda tushuntiramiz, maʼlumotni tekshiramiz, saralashdagi maʼlumot sizib chiqishini aniqlaymiz, toʻrt raundda baholaymiz va oʻzingiz sayt kiritib koʻrasiz.

- Sayt: https://adminmrobo.github.io/catch_phishing/index.uz.html
- Ombor: https://github.com/adminmrobo/catch_phishing
- Soha: sunʼiy intellekt (nazoratli oʻrganish · tasniflash · baholash)

Muallif: Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manzili orqali kirsangiz, shu holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| bob | Fayllar | Kichik boʻlim |
|---|---|---|
| Mundarija | `index.html` | 3 jumlada xulosa · musobaqa ishtirokchilari · musobaqa tavsifi · mundarija · maʼlumot va ombor |
| 1 Fishing saytlar va musobaqa boshlanishi | `ch1_phishing.html` | Fishing izlari · bitta qoida bilan tahmin qilish · uchta javob · imtihon varaqini qatlamlab yopish |
| 2 To'qqiz belgi | `ch2_clues.html` | Oʻzgaruvchilar lugʻati · sahifa nima qiladi · manzil va shaxsiy guvohnoma · obroʻ va yosh · tavsifga teskari yoʻnalish · bellashuv (bitta belgi va toʻqqiztasi) |
| 3 Ma'lumot salomatligi tekshiruvi | `ch3_checkup.html` | Boʻsh qiymatlar va ruxsat etilgan qiymatlar · IQR va Z (bellashuv: chetga chiqqanlarni oʻchirsak-chi?) · 46% bir xil qatorlar va javoblar ziddiyati · Isolation Forest, LOF |
| 4 Ishtirokchilar va saralash | `ch4_models.html` | SMOTE · Sianing logistik regressiyasi · Moaning qaror daraxti · Haruning gradient boostingi · saralashdagi sizib chiqishni aniqlash |
| 5 Yarim final · Hakamlik · Mukofot | `ch5_final.html` | Aniqlik · shubhali saytlar (macro F1) · 5 qatlamli kross-validatsiya · yangi belgilar birikmasi · mukofot marosimi · maʼlumotnoma natijalar |
| 6 Amaliy mashq | `ch6_practice.html` | Sayt tekshiruv oynasi · tekshiruv yoʻlagi · Colabda qayta topshirish · amaliyotga koʻchirsak |

## Musobaqa natijalari (kodni qayta ishga tushirish)

| Ishtirokchi | Model | aniqlik | macro F1 | Kross-validatsiya oʻrtachasi | Birinchi koʻrilgan birikma |
|---|---|---|---|---|---|
| Yordamchi Haru (gʻolib) | Gradiyent kuchaytirish | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Stajyor Moa | Qaror daraxti | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Stajyor Sia | Logistik regressiya | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

Shubhali sayt F1 boʻyicha Moa (0.7907), kross-validatsiya tebranishi boʻyicha Sia (standart og‘ish 0.0073) eng yaxshi chiqdi. Asl daftar tartibi (SMOTE ni boʻlishdan oldin qoʻllash) boʻyicha saralash natijasi maʼlumot sizib chiqishi sababli bekor qilindi.

## Papka

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Maʼlumot

Asl mashgʻulot boshqa ombordagi CSV ni oʻqigan edi, bu seriyada esa xuddi shu maʼlumot shu omborga koʻchirilib, shu yerdan oʻqiladi.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Manba: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — litsenziya CC BY 4.0 (manbani koʻrsatish sharti bilan ulashish va oʻzgartirish mumkin)
>
> Tanishtiruvchi maqola: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## Raqamlarni koʻrsatish tamoyili

- Maʼlumot faylidan toʻgʻridan-toʻgʻri sanalgan va kodni qayta ishga tushirgandan olingan qiymatlar "kodni qayta ishga tushirish" (scikit-learn 1.9.1 · imbalanced-learn 0.14.2), ma'ruza daftarida yozilgan qiymatlar "ma'ruza daftari qiymati", tushuntirish uchun yaratilgan qiymat va rasmlar "tushuntirish uchun" deb belgilangan.
- Versiya farqi tufayli ba'zi joylarda daftardagi qiymatlar o'nlik kasrning uchinchi raqamidan boshlab farq qiladi. Solishtirish jadvali 5-bob 5-6 da. Daftarda logistik regressiya 0.8007, AdaBoost 0.8081 edi, qayta hisobda ular o'rin almashgan holda 0.8081 va 0.8007 chiqdi; sababini aniqlay olmadik.
- Maʼlumot tavsifi belgi qiymati 1 ni "oddiy tomon signali" deb yozgan, ammo bu maʼlumotda faqat web_traffic shu yoʻnalishda. Ha/yoʻq belgisi having_IP_Address ni chiqarib tashlasak, qolgan yetti belgi teskari yoʻnalishda (korrelyatsiya manfiy). Tahlil sababni tasdiqlamaydi, faqat kuzatuvni yozadi (2-bob 2-4).
- Sahifadagi sayt koʻrinishlari va nomlar (Laboratoriya banki · Laboratoriya doʻkoni · lab-bank.example va h.k.) barchasi oʻylab topilgan.

## Mualliflik huquqi

Qahramon nomlari, sozlamalari va rasmlarning mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatib boʻlmaydi. Maʼlumot asl manbaning CC BY 4.0 shartlariga boʻysunadi.

---

<a id="ru"></a>

# Поймай поддельные сайты — Лаборатория обнаружения фишинговых сайтов (catch_phishing_lab)

> Обнаружение фишинговых сайтов с помощью ИИ · разбор модельного турнира лаборатории (6 глав + оглавление)

Состязание **моделей обнаружения фишинговых сайтов** на данных UCI Website Phishing (1 353 сайта, 9 признаков, 3 класса меток). Стажёрка Сия (логистическая регрессия), стажёр Моа (дерево решений), ассистент Хару (градиентный бустинг) — участники; Доктор (председатель жюри), АбаБот (подсчёт баллов) и Исследователь-дрозофила (проверка) — судьи; сотрудники X1–X3 (Секрет) задают вопросы из зала. Объясняем девять признаков по одному, проверяем данные, находим утечку данных в отборочном туре, проводим четыре раунда оценки и даём подать свой сайт.

- Сайт: https://adminmrobo.github.io/catch_phishing/index.ru.html
- Репозиторий: https://github.com/adminmrobo/catch_phishing
- Область: искусственный интеллект (обучение с учителем · классификация · оценка)

Автор · Ахн Сансун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Эту серию можно читать на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 языка или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоперевод: при первом входе на корейскую страницу, если язык браузера поддерживается, страница переходит на соответствующую языковую версию. Если открыт адрес перевода, он открывается сразу.
- Добавьте к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Оглавление

| глава | Файлы | Подглава |
|---|---|---|
| Оглавление | `index.html` | Краткое изложение в 3 строках · участники турнира · правила турнира · оглавление · данные и репозиторий |
| 1 Фишинговые сайты и открытие турнира | `ch1_phishing.html` | Следы фишинга · попытка одним правилом · три класса ответов · запечатывание и стратификация экзаменационной выборки |
| 2 Девять признаков | `ch2_clues.html` | Словарь переменных · что делает страница · адрес и удостоверение · репутация и возраст · направление, противоположное описанию · поединок (один признак против девяти) |
| 3 Медосмотр данных | `ch3_checkup.html` | Пропуски и допустимые значения · IQR и Z (поединок: что будет, если удалить выбросы?) · 46 % одинаковых строк и конфликт ответов · Isolation Forest и LOF |
| 4 Участники и отбор | `ch4_models.html` | SMOTE · логистическая регрессия Сии · дерево решений Моа · градиентный бустинг Хару · выявление утечки в отборе |
| 5 Финал · Жюри · Награды | `ch5_final.html` | Точность · подозрительные сайты (macro F1) · 5-кратная перекрёстная проверка · незнакомые сочетания признаков · церемония · справочные результаты |
| 6 Практикум | `ch6_practice.html` | Окно проверки сайтов · линия проверки · повтор в Colab · перенос на практику |

## Результаты турнира (воспроизведение кодом)

| Участник | Модель | Точность | macro F1 | Среднее кросс-валидации | Новые комбинации |
|---|---|---|---|---|---|
| Ассистент Хару (победитель) | Градиентный бустинг | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Стажёрка Моа | Дерево решений | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Стажёрка Сия | Метка | Метка (label, правильный ответ) | Правильный ответ, приписанный каждому сайту. В этих данных — столбец Result (1 легитимный · 0 подозрительный · −1 фишинговый). | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

По F1 подозрительных сайтов лучший результат у Моа (0,7907), по разбросу перекрёстной проверки лучший у Сии (стандартное отклонение 0,0073). Результаты отбора в исходном порядке блокнота (SMOTE применён до разделения) аннулированы из-за утечки данных.

## Папка

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## данные

В исходной практике CSV загружался из другого репозитория, а в этой серии те же данные лежат в этом репозитории и читаются отсюда.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Источник: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — лицензия CC BY 4.0 (распространять и изменять можно при указании источника)
>
> Статья-введение: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## Принцип отображения чисел

- Значения, подсчитанные непосредственно из файла данных и пересчитанные кодом, помечены «Воспроизведение кодом» (scikit-learn 1.9.1 · imbalanced-learn 0.14.2); значения, записанные в учебном блокноте, — «Значение блокнота»; значения и рисунки для пояснений — «Пояснение».
- Из-за разницы версий в некоторых местах значения отличаются от блокнота начиная с третьего знака после запятой. Таблица сравнения находится в 5-6 главы 5. В блокноте точность логистической регрессии 0,8007 и AdaBoost 0,8081 поменялись местами при воспроизведении (0,8081 и 0,8007); причину мы не установили.
- В описании данных значение признака 1 названо «сигналом законного сайта», но в этих данных это верно только для web_traffic; если убрать бинарный признак having_IP_Address, остальные семь признаков действуют в обратном направлении (отрицательная корреляция). Разбор не делает окончательных выводов о причине, а только фиксирует наблюдение (глава 2, 2-4).
- Изображения сайтов на страницах и их названия (например, Лаборатория-банк, Лаборатория-магазин, lab-bank.example) полностью вымышлены.

## Авторские права

Права на имена, сеттинг и иллюстрации персонажей принадлежат Ахн Сансуну, их нельзя использовать без разрешения. Данные распространяются по лицензии CC BY 4.0 исходного источника.

---

<a id="vi"></a>

# Bắt những trang giả — Phòng nghiên cứu phát hiện trang lừa đảo (catch_phishing_lab)

> Phát hiện trang web lừa đảo bằng AI · Giải thích cuộc thi mô hình của phòng nghiên cứu (6 chương + mục lục)

Với dữ liệu UCI Website Phishing (1.353 trang web, 9 đặc trưng, 3 nhãn), chúng tôi mở **cuộc thi mô hình phát hiện trang web lừa đảo**. Thực tập sinh Sia (hồi quy logistic), thực tập sinh Moa (cây quyết định) và trợ lý Haru (gradient boosting) tham gia; Tiến sĩ (chủ tọa), AbaBot (chấm điểm) và Nhà nghiên cứu Ruồi giấm (kiểm chứng) chấm; người nhà bí mật X1~X3 giơ thẻ câu hỏi từ khán đài. Chúng ta sẽ giải thích từng đặc trưng trong chín đặc trưng, khám dữ liệu, bắt rò rỉ trong vòng loại, chấm bốn vòng và cuối cùng tự đưa trang web vào thử.

- Trang: https://adminmrobo.github.io/catch_phishing/index.vi.html
- Kho mã: https://github.com/adminmrobo/catch_phishing
- Lĩnh vực: Trí tuệ nhân tạo (học có giám sát · phân loại · đánh giá)

Tác giả · Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn trong hộp 🌐 ngôn ngữ trên thanh menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Tệp | Mục nhỏ |
|---|---|---|
| Mục lục | `index.html` | Tóm tắt 3 dòng · Người nhà của cuộc thi · Hướng dẫn cuộc thi · Mục lục · Dữ liệu và kho mã |
| 1 Trang lừa đảo và khai mạc cuộc thi | `ch1_phishing.html` | Dấu vết lừa đảo · Thử bằng một quy tắc · Ba loại đáp án · Niêm phong và phân tầng đề thi |
| 2 Chín đặc trưng | `ch2_clues.html` | Từ điển biến số · Trang đó làm gì · Địa chỉ và giấy tờ · Uy tín và tuổi · Chiều ngược với mô tả · Đối đầu (một đặc trưng so với chín) |
| 3 Khám sức khỏe dữ liệu | `ch3_checkup.html` | Giá trị trống và kiểu giá trị · IQR và Z (đối đầu: xóa ngoại lai thì sao?) · 46% dòng trùng nhau và mâu thuẫn nhãn · Isolation Forest, LOF |
| 4 Mô hình thi đấu và vòng loại | `ch4_models.html` | SMOTE · Hồi quy logistic của Sia · Cây quyết định của Moa · Gradient boosting của Haru · Bắt rò rỉ vòng loại |
| 5 Chung kết · Chấm điểm · Trao giải | `ch5_final.html` | Độ chính xác · Trang nghi ngờ (macro F1) · Kiểm định chéo 5 lần · Tổ hợp đặc trưng chưa từng thấy · Lễ trao giải · Số liệu tham khảo |
| 6 Phòng luyện thực hành | `ch6_practice.html` | Quầy kiểm tra trang web · Dây chuyền kiểm tra · Chạy lại trên Colab · Áp dụng vào thực tế |

## Kết quả cuộc thi (tái tạo bằng mã)

| Thí sinh | Mô hình | Độ chính xác | macro F1 | Trung bình kiểm định chéo | Tổ hợp chưa từng thấy |
|---|---|---|---|---|---|
| Trợ lý Haru (vô địch) | Gradient boosting | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Thực tập sinh Moa | Cây quyết định | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Thực tập sinh Sia | Hồi quy logistic | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

F1 cho trang nghi ngờ tốt nhất là của Moa (0,7907), còn độ dao động kiểm định chéo nhỏ nhất là của Sia (độ lệch chuẩn 0,0073). Kết quả vòng loại theo thứ tự sổ tay gốc (áp dụng SMOTE trước khi chia dữ liệu) đã bị vô hiệu do rò rỉ dữ liệu.

## Thư mục

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Dữ liệu

Bài thực hành gốc đọc CSV từ kho mã khác, nhưng từ loạt bài này chúng tôi chép cùng dữ liệu vào kho này và đọc tại đây.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Nguồn: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — Giấy phép CC BY 4.0 (được chia sẻ và chỉnh sửa khi ghi rõ nguồn)
>
> Bài báo giới thiệu: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## Nguyên tắc ghi số liệu

- Các giá trị đếm trực tiếp từ tệp dữ liệu và giá trị chạy lại bằng mã được ghi là "Tái tạo bằng mã" (scikit-learn 1.9.1 · imbalanced-learn 0.14.2); giá trị in sẵn trong sổ tay giảng được ghi là "Sổ tay giảng"; giá trị và hình minh họa tạo để giải thích được ghi là "Minh họa".
- Do khác biệt phiên bản, có chỗ khác với sổ tay từ chữ số thập phân thứ ba trở đi. Bảng đối chiếu nằm ở 5-6 chương 5. Trong sổ tay, hồi quy logistic 0,8007 và AdaBoost 0,8081, nhưng khi chạy lại chúng đổi chỗ thành 0,8081 và 0,8007; chúng tôi chưa xác định được nguyên nhân.
- Mô tả dữ liệu ghi giá trị đặc trưng 1 là "tín hiệu phía hợp pháp", nhưng trong dữ liệu này chỉ web_traffic đi đúng chiều đó; bỏ đặc trưng có/không having_IP_Address thì bảy đặc trưng còn lại đi ngược chiều (tương quan âm). Bài giải thích chỉ ghi quan sát, không khẳng định nguyên nhân (2-4 chương 2).
- Hình ảnh và tên trang web trong trang (Ngân hàng phòng nghiên cứu · Cửa hàng phòng nghiên cứu · lab-bank.example, v.v.) đều là hư cấu.

## Bản quyền

Bản quyền tên nhân vật, thiết lập và hình vẽ thuộc về Ahn Sangsun và không được sử dụng khi chưa có phép. Dữ liệu tuân theo CC BY 4.0 của nguồn gốc.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 抓住假网站 — 钓鱼网站检测研究室 (catch_phishing_lab)

> 用AI检测钓鱼网站 · 研究室模型大赛解说（第6章 + 目录）

用UCI Website Phishing数据（网站1,353个、线索9个、答案3类）开启**钓鱼网站检测模型大赛**。实习生西娅（逻辑回归）· 实习生茉雅（决策树）· 助手Haru（梯度提升）参赛，博士（评审长）· 算盘宝（计分）· 果蝇研究员（验证）担任评审，未公开的家人X1~X3在旁听席举提问卡。逐一讲解九个线索，检查数据，查出预选中的数据泄漏，然后经过四轮评审，最后亲手输入网站试试。

- 网站：https://adminmrobo.github.io/catch_phishing/index.zh.html
- 仓库：https://github.com/adminmrobo/catch_phishing
- 领域：人工智能（监督学习 · 分类 · 评估）

作者 · 安相善 (www.ahnboat.xyz) · M-Robo公司CEO

## 语言

本系列有韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框，或右下角🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是支持的语言，会切换到该语言版。通过译本地址进入则直接打开。
- 在地址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 小节 |
|---|---|---|
| 目录 | `index.html` | 三行摘要 · 比赛的家人 · 比赛说明 · 目录 · 数据与仓库 |
| 1 钓鱼网站与比赛开幕 | `ch1_phishing.html` | 钓鱼的痕迹 · 用一条规则试试 · 三种答案 · 封存试卷与分层 |
| 2 九个线索 | `ch2_clues.html` | 变量词典 · 页面在做什么 · 地址与身份证 · 信誉与年龄 · 与说明书相反的方向 · 对决（一个线索 vs 九个） |
| 3 数据体检 | `ch3_checkup.html` | 空值与允许值 · IQR与Z（对决：删掉异常值会怎样？）· 完全相同的行46%与答案冲突 · Isolation Forest·LOF |
| 4 参赛模型与预选 | `ch4_models.html` | SMOTE · 西娅的逻辑回归 · 茉雅的决策树 · Haru的梯度提升 · 查出预选泄漏 |
| 5 决赛 · 评审 · 颁奖 | `ch5_final.html` | 准确率 · 可疑网站（macro F1）· 5折交叉验证 · 没见过的线索组合 · 颁奖典礼 · 参考记录 |
| 6 实战练习场 | `ch6_practice.html` | 网站检查台 · 检查线 · 在Colab重新比一次 · 搬到实际工作中 |

## 比赛结果（代码复现）

| 参赛者 | 模型 | 准确率 | macro F1 | 交叉验证平均 | 没见过的组合 |
|---|---|---|---|---|---|
| 助手Haru（冠军） | 梯度提升 | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| 实习生茉雅 | 决策树 | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| 实习生西娅 | 逻辑回归 | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

可疑网站F1由茉雅（0.7907）最高，交叉验证波动由西娅（标准差0.0073）最小。按原笔记本顺序（先SMOTE再划分）的预选成绩因数据泄漏被判无效。

## 文件夹

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 数据

原来的实习用的是其他仓库的CSV，但从本系列起，把同样的数据放在这个仓库里并在此读取。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> 出处：Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — 许可 CC BY 4.0（注明出处即可共享与改编）
>
> 介绍论文：Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## 数字标注原则

- 直接从数据文件统计的值和重新运行代码得到的值标为"代码复现"（scikit-learn 1.9.1 · imbalanced-learn 0.14.2），讲课笔记本上显示的值标为"讲课笔记本值"，为说明而做的值与图标为"说明用"。
- 因版本差异，有些地方与笔记本值在小数点第三位起不同。对照表在5章5-6。笔记本中逻辑回归0.8007 · AdaBoost 0.8081的准确率，在复现中变成了0.8081 · 0.8007，互换了位置，原因未能确认。
- 数据说明书把线索值1写成"正常方向的信号"，但在这份数据中只有web_traffic是这个方向；如果去掉是/否线索having_IP_Address，其余七个线索是反方向（相关系数为负）。解说不断定原因，只记录观察结果（第2章2-4）。
- 页面中的网站界面与名称（研究室银行 · 研究室商店 · lab-bank.example 等）都是虚构的。

## 版权

角色名、设定与插图的版权归安相善所有，未经许可不得使用。数据遵循原出处的CC BY 4.0。

---

<a id="en"></a>

# Catch the Fake Sites — Phishing Site Detection Lab (catch_phishing_lab)

> Using AI to detect phishing sites · commentary on a lab model competition (6 chapters + contents)

Using the UCI Website Phishing data (1,353 websites, 9 clues, 3 labels), we hold a **phishing site detection model contest**. Intern Sia (logistic regression), Intern Moa (decision tree), and assistant Haru (gradient boosting) compete. The Doctor (chief judge), AbaBot (scoring), and the Fruit Fly Researcher (verification) judge, and secret family members X1 to X3 raise question cards from the audience. We explain the nine clues one at a time, examine the data, catch the preliminary round's data leakage, judge in four rounds, and then let you enter your own sites.

- Site: https://adminmrobo.github.io/catch_phishing/index.en.html
- Repository: https://github.com/adminmrobo/catch_phishing
- Field: Artificial intelligence (supervised learning · classification · evaluation)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector at the top of the menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. Opening a translated address keeps you there.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Ch. | Files | Mid-chapter |
|---|---|---|
| Contents | `index.html` | Three-line summary · Cast of the competition · Competition guide · Contents · Data and repository |
| 1 Phishing sites and the tournament opens | `ch1_phishing.html` | Traces of phishing · trying a single rule · three kinds of answers · sealing the test set and stratification |
| 2 Nine clues | `ch2_clues.html` | Variable dictionary · what the page does · address and ID · reputation and age · the direction opposite the manual · showdown (one clue vs nine) |
| 3 Data checkup | `ch3_checkup.html` | Missing values and allowed values · IQR and Z (showdown: what if we delete the outliers?) · 46% identical rows and conflicting labels · Isolation Forest and LOF |
| 4 Contest models and preliminaries | `ch4_models.html` | SMOTE · Sia's logistic regression · Moa's decision tree · Haru's gradient boosting · catching qualifier leakage |
| 5 Finals · judging · awards | `ch5_final.html` | Accuracy · suspicious sites (macro F1) · 5-fold cross-validation · unseen clue combinations · awards ceremony · reference records |
| 6 Practice arena | `ch6_practice.html` | Site inspection desk · inspection line · re-running in Colab · taking it to the field |

## Competition results (reproduced by code)

| Contestants | Model | Accuracy | macro F1 | Cross-validation average | Unseen combinations |
|---|---|---|---|---|---|
| Assistant Haru (winner) | Gradient boosting | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Intern Moa | Decision tree | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Intern Sia | Logistic regression | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

Moa (0.7907) had the best suspicious-site F1, and Sia (std 0.0073) had the least cross-validation variation. The qualifier records from the original notebook order (SMOTE applied before the split) were voided for data leakage.

## Folder

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Data

The original exercises loaded a CSV from another repository, but from this series on, the same data is copied into this repository and read from here.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Source: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — License CC BY 4.0 (may be shared and adapted with attribution)
>
> Introductory paper: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## How numbers are labeled

- Values counted directly from the data file or re-run with code are marked "code reproduction" (scikit-learn 1.9.1 · imbalanced-learn 0.14.2); values printed in the lecture notebook are marked "lecture notebook value"; values and figures made for explanation are marked "illustrative".
- Due to version differences, some values differ from the notebook starting at the third decimal place. The comparison table is in 5-6. In the notebook, logistic regression 0.8007 and AdaBoost 0.8081 accuracies were swapped in the reproduction (0.8081 and 0.8007); the cause has not been identified.
- The data documentation describes clue value 1 as a "legitimate-side signal", but in this data only web_traffic runs that way, and without the yes/no clue having_IP_Address, seven clues run in the opposite direction (negative correlation). The commentary records the observation without asserting a cause (2-4).
- The site screens and names on the pages (Lab Bank · Lab Shop · lab-bank.example, etc.) are all invented.

## Copyright

Copyright in the character names, settings, and illustrations belongs to Ahn Sangsun and may not be used without permission. The data follows the original source's CC BY 4.0.

---

<a id="zh"></a>

# 抓住假网站 — 钓鱼网站检测研究室 (catch_phishing_lab)

> 用AI检测钓鱼网站 · 研究室模型大赛解说（第6章 + 目录）

用UCI Website Phishing数据（网站1,353个、线索9个、答案3类）开启**钓鱼网站检测模型大赛**。实习生西娅（逻辑回归）· 实习生茉雅（决策树）· 助手Haru（梯度提升）参赛，博士（评审长）· 算盘宝（计分）· 果蝇研究员（验证）担任评审，未公开的家人X1~X3在旁听席举提问卡。逐一讲解九个线索，检查数据，查出预选中的数据泄漏，然后经过四轮评审，最后亲手输入网站试试。

- 网站：https://adminmrobo.github.io/catch_phishing/index.zh.html
- 仓库：https://github.com/adminmrobo/catch_phishing
- 领域：人工智能（监督学习 · 分类 · 评估）

作者 · 安相善 (www.ahnboat.xyz) · M-Robo公司CEO

## 语言

本系列有韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框，或右下角🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是支持的语言，会切换到该语言版。通过译本地址进入则直接打开。
- 在地址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 小节 |
|---|---|---|
| 目录 | `index.html` | 三行摘要 · 比赛的家人 · 比赛说明 · 目录 · 数据与仓库 |
| 1 钓鱼网站与比赛开幕 | `ch1_phishing.html` | 钓鱼的痕迹 · 用一条规则试试 · 三种答案 · 封存试卷与分层 |
| 2 九个线索 | `ch2_clues.html` | 变量词典 · 页面在做什么 · 地址与身份证 · 信誉与年龄 · 与说明书相反的方向 · 对决（一个线索 vs 九个） |
| 3 数据体检 | `ch3_checkup.html` | 空值与允许值 · IQR与Z（对决：删掉异常值会怎样？）· 完全相同的行46%与答案冲突 · Isolation Forest·LOF |
| 4 参赛模型与预选 | `ch4_models.html` | SMOTE · 西娅的逻辑回归 · 茉雅的决策树 · Haru的梯度提升 · 查出预选泄漏 |
| 5 决赛 · 评审 · 颁奖 | `ch5_final.html` | 准确率 · 可疑网站（macro F1）· 5折交叉验证 · 没见过的线索组合 · 颁奖典礼 · 参考记录 |
| 6 实战练习场 | `ch6_practice.html` | 网站检查台 · 检查线 · 在Colab重新比一次 · 搬到实际工作中 |

## 比赛结果（代码复现）

| 参赛者 | 模型 | 准确率 | macro F1 | 交叉验证平均 | 没见过的组合 |
|---|---|---|---|---|---|
| 助手Haru（冠军） | 梯度提升 | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| 实习生茉雅 | 决策树 | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| 实习生西娅 | 逻辑回归 | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

可疑网站F1由茉雅（0.7907）最高，交叉验证波动由西娅（标准差0.0073）最小。按原笔记本顺序（先SMOTE再划分）的预选成绩因数据泄漏被判无效。

## 文件夹

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 数据

原来的实习用的是其他仓库的CSV，但从本系列起，把同样的数据放在这个仓库里并在此读取。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> 出处：Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — 许可 CC BY 4.0（注明出处即可共享与改编）
>
> 介绍论文：Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## 数字标注原则

- 直接从数据文件统计的值和重新运行代码得到的值标为"代码复现"（scikit-learn 1.9.1 · imbalanced-learn 0.14.2），讲课笔记本上显示的值标为"讲课笔记本值"，为说明而做的值与图标为"说明用"。
- 因版本差异，有些地方与笔记本值在小数点第三位起不同。对照表在5章5-6。笔记本中逻辑回归0.8007 · AdaBoost 0.8081的准确率，在复现中变成了0.8081 · 0.8007，互换了位置，原因未能确认。
- 数据说明书把线索值1写成"正常方向的信号"，但在这份数据中只有web_traffic是这个方向；如果去掉是/否线索having_IP_Address，其余七个线索是反方向（相关系数为负）。解说不断定原因，只记录观察结果（第2章2-4）。
- 页面中的网站界面与名称（研究室银行 · 研究室商店 · lab-bank.example 等）都是虚构的。

## 版权

角色名、设定与插图的版权归安相善所有，未经许可不得使用。数据遵循原出处的CC BY 4.0。

---

<a id="ja"></a>

# 偽サイトを捕まえろ — フィッシングサイト検知研究室（catch_phishing_lab）

> AIを活用したフィッシングサイト検知・研究室のモデル大会の解説（6章＋目次）

UCI Website Phishingデータ（サイト1,353件・手がかり9つ・正解3種）で**フィッシングサイト検知モデル大会**を開きます。インターンのシア（ロジスティック回帰）・インターンのモア（決定木）・助手のハル（勾配ブースティング）が出場し、博士（審査委員長）・アバボット（採点）・ショウジョウバエ研究員（検証）が審査し、非公開の家族X1〜X3が傍聴席で質問カードを掲げます。手がかり9つを一つずつ平易に解き、データを健診し、予選でデータリークを摘発したのち、4ラウンドで審査し、実際にサイトを入れてみます。

- サイト：https://adminmrobo.github.io/catch_phishing/index.ja.html
- リポジトリ：https://github.com/adminmrobo/catch_phishing
- 分野：人工知能（教師あり学習・分類・評価）

執筆・アン・サンソン（www.ahnboat.xyz）・（株）M-Robo代表

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合にその言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 中章 |
|---|---|---|
| 目次 | `index.html` | 3行要約・大会の家族・大会の案内・目次・データとリポジトリ |
| 1 フィッシングサイトと大会の開幕 | `ch1_phishing.html` | フィッシングの痕跡・ルール一つで見てみる・正解3種・試験問題の封印と層化 |
| 2 9つの手がかり | `ch2_clues.html` | 変数辞書・ページの役割・住所と身分証・評判と年齢・説明書と反対の向き・対決（手がかり一つ vs 九つ） |
| 3 データ健診 | `ch3_checkup.html` | 空欄・許容値・IQRとZ（対決：外れ値を消したら？）・同じ行46%と正解の衝突・Isolation Forest・LOF |
| 4 出場モデルと予選 | `ch4_models.html` | SMOTE・シアのロジスティック回帰・モアの決定木・ハルの勾配ブースティング・予選のリーク摘発 |
| 5 本選・審査・表彰 | `ch5_final.html` | 正解率・疑いサイト（macro F1）・5分割交差検証・初見の手がかりの組み合わせ・表彰式・参考記録 |
| 6 実戦の練習場 | `ch6_practice.html` | サイト検査窓口・検査ライン・Colabでもう一度・現場に移すと |

## 大会の結果（コード再現）

| 出場者 | Model | 正解率 | macro F1 | Unseen combinations | Winning round |
|---|---|---|---|---|---|
| 助手のハル（優勝） | Gradient boosting | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Intern Moa | Decision tree | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Intern Sia | Logistic regression | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

疑いサイトのF1はモア（0.7907）が、交差検証のぶれはシア（標準偏差0.0073）がもっとも良い結果でした。元のノートブックの順番（SMOTEを分割前に適用）の予選記録は、データリークのため無効処理しました。

## フォルダ

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## データ

元の実習は別のリポジトリのCSVを読み込んでいましたが、このシリーズからはこのリポジトリに同じデータを置いて、ここから読みます。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> 出典：Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — ライセンス CC BY 4.0（出典表示の条件で共有・改変可能）
>
> 紹介論文：Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## 数字の表示の原則

- データファイルから直接数えた値とコードを再実行した値は「コード再現」（scikit-learn 1.9.1・imbalanced-learn 0.14.2）、講義ノートブックに記されていた値は「講義ノートブックの値」、説明のために作った値と図は「説明用」と表示しました。
- バージョンの違いにより、ノートブックの値と小数第3位以下で異なる箇所があります。対照表は5章5-6にあります。ノートブックでロジスティック回帰0.8007・アダブースト0.8081だった正解率が、再現ではそれぞれ0.8081・0.8007と入れ替わって出ました。原因は確認できていません。
- データの説明書では手がかりの値1を「正常側のシグナル」と書いていますが、このデータではweb_trafficだけがその向きで、はい/いいえの手がかりであるhaving_IP_Addressを除くと、7つの手がかりは反対の向き（相関係数が負）です。解説は原因を断定せず、観察のみを記しました（2章2-4）。
- ページ内のサイト画面や名前（研究室銀行・研究室ショップ・lab-bank.example など）はすべて架空のものです。

## 著作権

キャラクターの名前・設定・絵の著作権はアン・サンソンにあり、許可なく使用できません。データは原出典のCC BY 4.0に従います。

---

<a id="uz"></a>

# Soxta saytni tuting — fishing saytni aniqlash laboratoriyasi (catch_phishing_lab)

> Sunʼiy intellekt yordamida fishing saytni aniqlash · laboratoriya model musobaqasi izohi (6 bob + mundarija)

UCI Website Phishing maʼlumoti (1 353 ta veb-sayt, 9 ta belgi, 3 xil javob) bilan **fishing sayti aniqlash modeli musobaqasi** oʻtkaziladi. Stajyor Sia (logistik regressiya) · stajyor Moa (qaror daraxti) · yordamchi Haru (gradient boosting) ishtirok etadi; Doktor (hakamlar boshligʻi) · AbaBot (baholash) · Meva pashshasi tadqiqotchisi (tekshiruv) hakamlik qiladi; oshkor etilmagan X1–X3 tomoshabinlar orasida savol kartalarini koʻtaradi. Toʻqqizta belgini sodda tushuntiramiz, maʼlumotni tekshiramiz, saralashdagi maʼlumot sizib chiqishini aniqlaymiz, toʻrt raundda baholaymiz va oʻzingiz sayt kiritib koʻrasiz.

- Sayt: https://adminmrobo.github.io/catch_phishing/index.uz.html
- Ombor: https://github.com/adminmrobo/catch_phishing
- Soha: sunʼiy intellekt (nazoratli oʻrganish · tasniflash · baholash)

Muallif: Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manzili orqali kirsangiz, shu holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| bob | Fayllar | Kichik boʻlim |
|---|---|---|
| Mundarija | `index.html` | 3 jumlada xulosa · musobaqa ishtirokchilari · musobaqa tavsifi · mundarija · maʼlumot va ombor |
| 1 Fishing saytlar va musobaqa boshlanishi | `ch1_phishing.html` | Fishing izlari · bitta qoida bilan tahmin qilish · uchta javob · imtihon varaqini qatlamlab yopish |
| 2 To'qqiz belgi | `ch2_clues.html` | Oʻzgaruvchilar lugʻati · sahifa nima qiladi · manzil va shaxsiy guvohnoma · obroʻ va yosh · tavsifga teskari yoʻnalish · bellashuv (bitta belgi va toʻqqiztasi) |
| 3 Ma'lumot salomatligi tekshiruvi | `ch3_checkup.html` | Boʻsh qiymatlar va ruxsat etilgan qiymatlar · IQR va Z (bellashuv: chetga chiqqanlarni oʻchirsak-chi?) · 46% bir xil qatorlar va javoblar ziddiyati · Isolation Forest, LOF |
| 4 Ishtirokchilar va saralash | `ch4_models.html` | SMOTE · Sianing logistik regressiyasi · Moaning qaror daraxti · Haruning gradient boostingi · saralashdagi sizib chiqishni aniqlash |
| 5 Yarim final · Hakamlik · Mukofot | `ch5_final.html` | Aniqlik · shubhali saytlar (macro F1) · 5 qatlamli kross-validatsiya · yangi belgilar birikmasi · mukofot marosimi · maʼlumotnoma natijalar |
| 6 Amaliy mashq | `ch6_practice.html` | Sayt tekshiruv oynasi · tekshiruv yoʻlagi · Colabda qayta topshirish · amaliyotga koʻchirsak |

## Musobaqa natijalari (kodni qayta ishga tushirish)

| Ishtirokchi | Model | aniqlik | macro F1 | Kross-validatsiya oʻrtachasi | Birinchi koʻrilgan birikma |
|---|---|---|---|---|---|
| Yordamchi Haru (gʻolib) | Gradiyent kuchaytirish | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Stajyor Moa | Qaror daraxti | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Stajyor Sia | Logistik regressiya | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

Shubhali sayt F1 boʻyicha Moa (0.7907), kross-validatsiya tebranishi boʻyicha Sia (standart og‘ish 0.0073) eng yaxshi chiqdi. Asl daftar tartibi (SMOTE ni boʻlishdan oldin qoʻllash) boʻyicha saralash natijasi maʼlumot sizib chiqishi sababli bekor qilindi.

## Papka

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Maʼlumot

Asl mashgʻulot boshqa ombordagi CSV ni oʻqigan edi, bu seriyada esa xuddi shu maʼlumot shu omborga koʻchirilib, shu yerdan oʻqiladi.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Manba: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — litsenziya CC BY 4.0 (manbani koʻrsatish sharti bilan ulashish va oʻzgartirish mumkin)
>
> Tanishtiruvchi maqola: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## Raqamlarni koʻrsatish tamoyili

- Maʼlumot faylidan toʻgʻridan-toʻgʻri sanalgan va kodni qayta ishga tushirgandan olingan qiymatlar "kodni qayta ishga tushirish" (scikit-learn 1.9.1 · imbalanced-learn 0.14.2), ma'ruza daftarida yozilgan qiymatlar "ma'ruza daftari qiymati", tushuntirish uchun yaratilgan qiymat va rasmlar "tushuntirish uchun" deb belgilangan.
- Versiya farqi tufayli ba'zi joylarda daftardagi qiymatlar o'nlik kasrning uchinchi raqamidan boshlab farq qiladi. Solishtirish jadvali 5-bob 5-6 da. Daftarda logistik regressiya 0.8007, AdaBoost 0.8081 edi, qayta hisobda ular o'rin almashgan holda 0.8081 va 0.8007 chiqdi; sababini aniqlay olmadik.
- Maʼlumot tavsifi belgi qiymati 1 ni "oddiy tomon signali" deb yozgan, ammo bu maʼlumotda faqat web_traffic shu yoʻnalishda. Ha/yoʻq belgisi having_IP_Address ni chiqarib tashlasak, qolgan yetti belgi teskari yoʻnalishda (korrelyatsiya manfiy). Tahlil sababni tasdiqlamaydi, faqat kuzatuvni yozadi (2-bob 2-4).
- Sahifadagi sayt koʻrinishlari va nomlar (Laboratoriya banki · Laboratoriya doʻkoni · lab-bank.example va h.k.) barchasi oʻylab topilgan.

## Mualliflik huquqi

Qahramon nomlari, sozlamalari va rasmlarning mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatib boʻlmaydi. Maʼlumot asl manbaning CC BY 4.0 shartlariga boʻysunadi.

---

<a id="ru"></a>

# Поймай поддельные сайты — Лаборатория обнаружения фишинговых сайтов (catch_phishing_lab)

> Обнаружение фишинговых сайтов с помощью ИИ · разбор модельного турнира лаборатории (6 глав + оглавление)

Состязание **моделей обнаружения фишинговых сайтов** на данных UCI Website Phishing (1 353 сайта, 9 признаков, 3 класса меток). Стажёрка Сия (логистическая регрессия), стажёр Моа (дерево решений), ассистент Хару (градиентный бустинг) — участники; Доктор (председатель жюри), АбаБот (подсчёт баллов) и Исследователь-дрозофила (проверка) — судьи; сотрудники X1–X3 (Секрет) задают вопросы из зала. Объясняем девять признаков по одному, проверяем данные, находим утечку данных в отборочном туре, проводим четыре раунда оценки и даём подать свой сайт.

- Сайт: https://adminmrobo.github.io/catch_phishing/index.ru.html
- Репозиторий: https://github.com/adminmrobo/catch_phishing
- Область: искусственный интеллект (обучение с учителем · классификация · оценка)

Автор · Ахн Сансун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Эту серию можно читать на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 языка или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоперевод: при первом входе на корейскую страницу, если язык браузера поддерживается, страница переходит на соответствующую языковую версию. Если открыт адрес перевода, он открывается сразу.
- Добавьте к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Оглавление

| глава | Файлы | Подглава |
|---|---|---|
| Оглавление | `index.html` | Краткое изложение в 3 строках · участники турнира · правила турнира · оглавление · данные и репозиторий |
| 1 Фишинговые сайты и открытие турнира | `ch1_phishing.html` | Следы фишинга · попытка одним правилом · три класса ответов · запечатывание и стратификация экзаменационной выборки |
| 2 Девять признаков | `ch2_clues.html` | Словарь переменных · что делает страница · адрес и удостоверение · репутация и возраст · направление, противоположное описанию · поединок (один признак против девяти) |
| 3 Медосмотр данных | `ch3_checkup.html` | Пропуски и допустимые значения · IQR и Z (поединок: что будет, если удалить выбросы?) · 46 % одинаковых строк и конфликт ответов · Isolation Forest и LOF |
| 4 Участники и отбор | `ch4_models.html` | SMOTE · логистическая регрессия Сии · дерево решений Моа · градиентный бустинг Хару · выявление утечки в отборе |
| 5 Финал · Жюри · Награды | `ch5_final.html` | Точность · подозрительные сайты (macro F1) · 5-кратная перекрёстная проверка · незнакомые сочетания признаков · церемония · справочные результаты |
| 6 Практикум | `ch6_practice.html` | Окно проверки сайтов · линия проверки · повтор в Colab · перенос на практику |

## Результаты турнира (воспроизведение кодом)

| Участник | Модель | Точность | macro F1 | Среднее кросс-валидации | Новые комбинации |
|---|---|---|---|---|---|
| Ассистент Хару (победитель) | Градиентный бустинг | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Стажёрка Моа | Дерево решений | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Стажёрка Сия | Метка | Метка (label, правильный ответ) | Правильный ответ, приписанный каждому сайту. В этих данных — столбец Result (1 легитимный · 0 подозрительный · −1 фишинговый). | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

По F1 подозрительных сайтов лучший результат у Моа (0,7907), по разбросу перекрёстной проверки лучший у Сии (стандартное отклонение 0,0073). Результаты отбора в исходном порядке блокнота (SMOTE применён до разделения) аннулированы из-за утечки данных.

## Папка

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## данные

В исходной практике CSV загружался из другого репозитория, а в этой серии те же данные лежат в этом репозитории и читаются отсюда.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Источник: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — лицензия CC BY 4.0 (распространять и изменять можно при указании источника)
>
> Статья-введение: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## Принцип отображения чисел

- Значения, подсчитанные непосредственно из файла данных и пересчитанные кодом, помечены «Воспроизведение кодом» (scikit-learn 1.9.1 · imbalanced-learn 0.14.2); значения, записанные в учебном блокноте, — «Значение блокнота»; значения и рисунки для пояснений — «Пояснение».
- Из-за разницы версий в некоторых местах значения отличаются от блокнота начиная с третьего знака после запятой. Таблица сравнения находится в 5-6 главы 5. В блокноте точность логистической регрессии 0,8007 и AdaBoost 0,8081 поменялись местами при воспроизведении (0,8081 и 0,8007); причину мы не установили.
- В описании данных значение признака 1 названо «сигналом законного сайта», но в этих данных это верно только для web_traffic; если убрать бинарный признак having_IP_Address, остальные семь признаков действуют в обратном направлении (отрицательная корреляция). Разбор не делает окончательных выводов о причине, а только фиксирует наблюдение (глава 2, 2-4).
- Изображения сайтов на страницах и их названия (например, Лаборатория-банк, Лаборатория-магазин, lab-bank.example) полностью вымышлены.

## Авторские права

Права на имена, сеттинг и иллюстрации персонажей принадлежат Ахн Сансуну, их нельзя использовать без разрешения. Данные распространяются по лицензии CC BY 4.0 исходного источника.

---

<a id="vi"></a>

# Bắt những trang giả — Phòng nghiên cứu phát hiện trang lừa đảo (catch_phishing_lab)

> Phát hiện trang web lừa đảo bằng AI · Giải thích cuộc thi mô hình của phòng nghiên cứu (6 chương + mục lục)

Với dữ liệu UCI Website Phishing (1.353 trang web, 9 đặc trưng, 3 nhãn), chúng tôi mở **cuộc thi mô hình phát hiện trang web lừa đảo**. Thực tập sinh Sia (hồi quy logistic), thực tập sinh Moa (cây quyết định) và trợ lý Haru (gradient boosting) tham gia; Tiến sĩ (chủ tọa), AbaBot (chấm điểm) và Nhà nghiên cứu Ruồi giấm (kiểm chứng) chấm; người nhà bí mật X1~X3 giơ thẻ câu hỏi từ khán đài. Chúng ta sẽ giải thích từng đặc trưng trong chín đặc trưng, khám dữ liệu, bắt rò rỉ trong vòng loại, chấm bốn vòng và cuối cùng tự đưa trang web vào thử.

- Trang: https://adminmrobo.github.io/catch_phishing/index.vi.html
- Kho mã: https://github.com/adminmrobo/catch_phishing
- Lĩnh vực: Trí tuệ nhân tạo (học có giám sát · phân loại · đánh giá)

Tác giả · Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn trong hộp 🌐 ngôn ngữ trên thanh menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Tệp | Mục nhỏ |
|---|---|---|
| Mục lục | `index.html` | Tóm tắt 3 dòng · Người nhà của cuộc thi · Hướng dẫn cuộc thi · Mục lục · Dữ liệu và kho mã |
| 1 Trang lừa đảo và khai mạc cuộc thi | `ch1_phishing.html` | Dấu vết lừa đảo · Thử bằng một quy tắc · Ba loại đáp án · Niêm phong và phân tầng đề thi |
| 2 Chín đặc trưng | `ch2_clues.html` | Từ điển biến số · Trang đó làm gì · Địa chỉ và giấy tờ · Uy tín và tuổi · Chiều ngược với mô tả · Đối đầu (một đặc trưng so với chín) |
| 3 Khám sức khỏe dữ liệu | `ch3_checkup.html` | Giá trị trống và kiểu giá trị · IQR và Z (đối đầu: xóa ngoại lai thì sao?) · 46% dòng trùng nhau và mâu thuẫn nhãn · Isolation Forest, LOF |
| 4 Mô hình thi đấu và vòng loại | `ch4_models.html` | SMOTE · Hồi quy logistic của Sia · Cây quyết định của Moa · Gradient boosting của Haru · Bắt rò rỉ vòng loại |
| 5 Chung kết · Chấm điểm · Trao giải | `ch5_final.html` | Độ chính xác · Trang nghi ngờ (macro F1) · Kiểm định chéo 5 lần · Tổ hợp đặc trưng chưa từng thấy · Lễ trao giải · Số liệu tham khảo |
| 6 Phòng luyện thực hành | `ch6_practice.html` | Quầy kiểm tra trang web · Dây chuyền kiểm tra · Chạy lại trên Colab · Áp dụng vào thực tế |

## Kết quả cuộc thi (tái tạo bằng mã)

| Thí sinh | Mô hình | Độ chính xác | macro F1 | Trung bình kiểm định chéo | Tổ hợp chưa từng thấy |
|---|---|---|---|---|---|
| Trợ lý Haru (vô địch) | Gradient boosting | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Thực tập sinh Moa | Cây quyết định | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Thực tập sinh Sia | Hồi quy logistic | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

F1 cho trang nghi ngờ tốt nhất là của Moa (0,7907), còn độ dao động kiểm định chéo nhỏ nhất là của Sia (độ lệch chuẩn 0,0073). Kết quả vòng loại theo thứ tự sổ tay gốc (áp dụng SMOTE trước khi chia dữ liệu) đã bị vô hiệu do rò rỉ dữ liệu.

## Thư mục

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Dữ liệu

Bài thực hành gốc đọc CSV từ kho mã khác, nhưng từ loạt bài này chúng tôi chép cùng dữ liệu vào kho này và đọc tại đây.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Nguồn: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — Giấy phép CC BY 4.0 (được chia sẻ và chỉnh sửa khi ghi rõ nguồn)
>
> Bài báo giới thiệu: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## Nguyên tắc ghi số liệu

- Các giá trị đếm trực tiếp từ tệp dữ liệu và giá trị chạy lại bằng mã được ghi là "Tái tạo bằng mã" (scikit-learn 1.9.1 · imbalanced-learn 0.14.2); giá trị in sẵn trong sổ tay giảng được ghi là "Sổ tay giảng"; giá trị và hình minh họa tạo để giải thích được ghi là "Minh họa".
- Do khác biệt phiên bản, có chỗ khác với sổ tay từ chữ số thập phân thứ ba trở đi. Bảng đối chiếu nằm ở 5-6 chương 5. Trong sổ tay, hồi quy logistic 0,8007 và AdaBoost 0,8081, nhưng khi chạy lại chúng đổi chỗ thành 0,8081 và 0,8007; chúng tôi chưa xác định được nguyên nhân.
- Mô tả dữ liệu ghi giá trị đặc trưng 1 là "tín hiệu phía hợp pháp", nhưng trong dữ liệu này chỉ web_traffic đi đúng chiều đó; bỏ đặc trưng có/không having_IP_Address thì bảy đặc trưng còn lại đi ngược chiều (tương quan âm). Bài giải thích chỉ ghi quan sát, không khẳng định nguyên nhân (2-4 chương 2).
- Hình ảnh và tên trang web trong trang (Ngân hàng phòng nghiên cứu · Cửa hàng phòng nghiên cứu · lab-bank.example, v.v.) đều là hư cấu.

## Bản quyền

Bản quyền tên nhân vật, thiết lập và hình vẽ thuộc về Ahn Sangsun và không được sử dụng khi chưa có phép. Dữ liệu tuân theo CC BY 4.0 của nguồn gốc.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 偽サイトを捕まえろ — フィッシングサイト検知研究室（catch_phishing_lab）

> AIを活用したフィッシングサイト検知・研究室のモデル大会の解説（6章＋目次）

UCI Website Phishingデータ（サイト1,353件・手がかり9つ・正解3種）で**フィッシングサイト検知モデル大会**を開きます。インターンのシア（ロジスティック回帰）・インターンのモア（決定木）・助手のハル（勾配ブースティング）が出場し、博士（審査委員長）・アバボット（採点）・ショウジョウバエ研究員（検証）が審査し、非公開の家族X1〜X3が傍聴席で質問カードを掲げます。手がかり9つを一つずつ平易に解き、データを健診し、予選でデータリークを摘発したのち、4ラウンドで審査し、実際にサイトを入れてみます。

- サイト：https://adminmrobo.github.io/catch_phishing/index.ja.html
- リポジトリ：https://github.com/adminmrobo/catch_phishing
- 分野：人工知能（教師あり学習・分類・評価）

執筆・アン・サンソン（www.ahnboat.xyz）・（株）M-Robo代表

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合にその言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 中章 |
|---|---|---|
| 目次 | `index.html` | 3行要約・大会の家族・大会の案内・目次・データとリポジトリ |
| 1 フィッシングサイトと大会の開幕 | `ch1_phishing.html` | フィッシングの痕跡・ルール一つで見てみる・正解3種・試験問題の封印と層化 |
| 2 9つの手がかり | `ch2_clues.html` | 変数辞書・ページの役割・住所と身分証・評判と年齢・説明書と反対の向き・対決（手がかり一つ vs 九つ） |
| 3 データ健診 | `ch3_checkup.html` | 空欄・許容値・IQRとZ（対決：外れ値を消したら？）・同じ行46%と正解の衝突・Isolation Forest・LOF |
| 4 出場モデルと予選 | `ch4_models.html` | SMOTE・シアのロジスティック回帰・モアの決定木・ハルの勾配ブースティング・予選のリーク摘発 |
| 5 本選・審査・表彰 | `ch5_final.html` | 正解率・疑いサイト（macro F1）・5分割交差検証・初見の手がかりの組み合わせ・表彰式・参考記録 |
| 6 実戦の練習場 | `ch6_practice.html` | サイト検査窓口・検査ライン・Colabでもう一度・現場に移すと |

## 大会の結果（コード再現）

| 出場者 | Model | 正解率 | macro F1 | Unseen combinations | Winning round |
|---|---|---|---|---|---|
| 助手のハル（優勝） | Gradient boosting | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Intern Moa | Decision tree | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Intern Sia | Logistic regression | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

疑いサイトのF1はモア（0.7907）が、交差検証のぶれはシア（標準偏差0.0073）がもっとも良い結果でした。元のノートブックの順番（SMOTEを分割前に適用）の予選記録は、データリークのため無効処理しました。

## フォルダ

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## データ

元の実習は別のリポジトリのCSVを読み込んでいましたが、このシリーズからはこのリポジトリに同じデータを置いて、ここから読みます。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> 出典：Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — ライセンス CC BY 4.0（出典表示の条件で共有・改変可能）
>
> 紹介論文：Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## 数字の表示の原則

- データファイルから直接数えた値とコードを再実行した値は「コード再現」（scikit-learn 1.9.1・imbalanced-learn 0.14.2）、講義ノートブックに記されていた値は「講義ノートブックの値」、説明のために作った値と図は「説明用」と表示しました。
- バージョンの違いにより、ノートブックの値と小数第3位以下で異なる箇所があります。対照表は5章5-6にあります。ノートブックでロジスティック回帰0.8007・アダブースト0.8081だった正解率が、再現ではそれぞれ0.8081・0.8007と入れ替わって出ました。原因は確認できていません。
- データの説明書では手がかりの値1を「正常側のシグナル」と書いていますが、このデータではweb_trafficだけがその向きで、はい/いいえの手がかりであるhaving_IP_Addressを除くと、7つの手がかりは反対の向き（相関係数が負）です。解説は原因を断定せず、観察のみを記しました（2章2-4）。
- ページ内のサイト画面や名前（研究室銀行・研究室ショップ・lab-bank.example など）はすべて架空のものです。

## 著作権

キャラクターの名前・設定・絵の著作権はアン・サンソンにあり、許可なく使用できません。データは原出典のCC BY 4.0に従います。

---

<a id="en"></a>

# Catch the Fake Sites — Phishing Site Detection Lab (catch_phishing_lab)

> Using AI to detect phishing sites · commentary on a lab model competition (6 chapters + contents)

Using the UCI Website Phishing data (1,353 websites, 9 clues, 3 labels), we hold a **phishing site detection model contest**. Intern Sia (logistic regression), Intern Moa (decision tree), and assistant Haru (gradient boosting) compete. The Doctor (chief judge), AbaBot (scoring), and the Fruit Fly Researcher (verification) judge, and secret family members X1 to X3 raise question cards from the audience. We explain the nine clues one at a time, examine the data, catch the preliminary round's data leakage, judge in four rounds, and then let you enter your own sites.

- Site: https://adminmrobo.github.io/catch_phishing/index.en.html
- Repository: https://github.com/adminmrobo/catch_phishing
- Field: Artificial intelligence (supervised learning · classification · evaluation)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector at the top of the menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. Opening a translated address keeps you there.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Ch. | Files | Mid-chapter |
|---|---|---|
| Contents | `index.html` | Three-line summary · Cast of the competition · Competition guide · Contents · Data and repository |
| 1 Phishing sites and the tournament opens | `ch1_phishing.html` | Traces of phishing · trying a single rule · three kinds of answers · sealing the test set and stratification |
| 2 Nine clues | `ch2_clues.html` | Variable dictionary · what the page does · address and ID · reputation and age · the direction opposite the manual · showdown (one clue vs nine) |
| 3 Data checkup | `ch3_checkup.html` | Missing values and allowed values · IQR and Z (showdown: what if we delete the outliers?) · 46% identical rows and conflicting labels · Isolation Forest and LOF |
| 4 Contest models and preliminaries | `ch4_models.html` | SMOTE · Sia's logistic regression · Moa's decision tree · Haru's gradient boosting · catching qualifier leakage |
| 5 Finals · judging · awards | `ch5_final.html` | Accuracy · suspicious sites (macro F1) · 5-fold cross-validation · unseen clue combinations · awards ceremony · reference records |
| 6 Practice arena | `ch6_practice.html` | Site inspection desk · inspection line · re-running in Colab · taking it to the field |

## Competition results (reproduced by code)

| Contestants | Model | Accuracy | macro F1 | Cross-validation average | Unseen combinations |
|---|---|---|---|---|---|
| Assistant Haru (winner) | Gradient boosting | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Intern Moa | Decision tree | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Intern Sia | Logistic regression | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

Moa (0.7907) had the best suspicious-site F1, and Sia (std 0.0073) had the least cross-validation variation. The qualifier records from the original notebook order (SMOTE applied before the split) were voided for data leakage.

## Folder

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Data

The original exercises loaded a CSV from another repository, but from this series on, the same data is copied into this repository and read from here.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Source: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — License CC BY 4.0 (may be shared and adapted with attribution)
>
> Introductory paper: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## How numbers are labeled

- Values counted directly from the data file or re-run with code are marked "code reproduction" (scikit-learn 1.9.1 · imbalanced-learn 0.14.2); values printed in the lecture notebook are marked "lecture notebook value"; values and figures made for explanation are marked "illustrative".
- Due to version differences, some values differ from the notebook starting at the third decimal place. The comparison table is in 5-6. In the notebook, logistic regression 0.8007 and AdaBoost 0.8081 accuracies were swapped in the reproduction (0.8081 and 0.8007); the cause has not been identified.
- The data documentation describes clue value 1 as a "legitimate-side signal", but in this data only web_traffic runs that way, and without the yes/no clue having_IP_Address, seven clues run in the opposite direction (negative correlation). The commentary records the observation without asserting a cause (2-4).
- The site screens and names on the pages (Lab Bank · Lab Shop · lab-bank.example, etc.) are all invented.

## Copyright

Copyright in the character names, settings, and illustrations belongs to Ahn Sangsun and may not be used without permission. The data follows the original source's CC BY 4.0.

---

<a id="zh"></a>

# 抓住假网站 — 钓鱼网站检测研究室 (catch_phishing_lab)

> 用AI检测钓鱼网站 · 研究室模型大赛解说（第6章 + 目录）

用UCI Website Phishing数据（网站1,353个、线索9个、答案3类）开启**钓鱼网站检测模型大赛**。实习生西娅（逻辑回归）· 实习生茉雅（决策树）· 助手Haru（梯度提升）参赛，博士（评审长）· 算盘宝（计分）· 果蝇研究员（验证）担任评审，未公开的家人X1~X3在旁听席举提问卡。逐一讲解九个线索，检查数据，查出预选中的数据泄漏，然后经过四轮评审，最后亲手输入网站试试。

- 网站：https://adminmrobo.github.io/catch_phishing/index.zh.html
- 仓库：https://github.com/adminmrobo/catch_phishing
- 领域：人工智能（监督学习 · 分类 · 评估）

作者 · 安相善 (www.ahnboat.xyz) · M-Robo公司CEO

## 语言

本系列有韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框，或右下角🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是支持的语言，会切换到该语言版。通过译本地址进入则直接打开。
- 在地址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 小节 |
|---|---|---|
| 目录 | `index.html` | 三行摘要 · 比赛的家人 · 比赛说明 · 目录 · 数据与仓库 |
| 1 钓鱼网站与比赛开幕 | `ch1_phishing.html` | 钓鱼的痕迹 · 用一条规则试试 · 三种答案 · 封存试卷与分层 |
| 2 九个线索 | `ch2_clues.html` | 变量词典 · 页面在做什么 · 地址与身份证 · 信誉与年龄 · 与说明书相反的方向 · 对决（一个线索 vs 九个） |
| 3 数据体检 | `ch3_checkup.html` | 空值与允许值 · IQR与Z（对决：删掉异常值会怎样？）· 完全相同的行46%与答案冲突 · Isolation Forest·LOF |
| 4 参赛模型与预选 | `ch4_models.html` | SMOTE · 西娅的逻辑回归 · 茉雅的决策树 · Haru的梯度提升 · 查出预选泄漏 |
| 5 决赛 · 评审 · 颁奖 | `ch5_final.html` | 准确率 · 可疑网站（macro F1）· 5折交叉验证 · 没见过的线索组合 · 颁奖典礼 · 参考记录 |
| 6 实战练习场 | `ch6_practice.html` | 网站检查台 · 检查线 · 在Colab重新比一次 · 搬到实际工作中 |

## 比赛结果（代码复现）

| 参赛者 | 模型 | 准确率 | macro F1 | 交叉验证平均 | 没见过的组合 |
|---|---|---|---|---|---|
| 助手Haru（冠军） | 梯度提升 | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| 实习生茉雅 | 决策树 | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| 实习生西娅 | 逻辑回归 | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

可疑网站F1由茉雅（0.7907）最高，交叉验证波动由西娅（标准差0.0073）最小。按原笔记本顺序（先SMOTE再划分）的预选成绩因数据泄漏被判无效。

## 文件夹

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 数据

原来的实习用的是其他仓库的CSV，但从本系列起，把同样的数据放在这个仓库里并在此读取。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> 出处：Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — 许可 CC BY 4.0（注明出处即可共享与改编）
>
> 介绍论文：Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## 数字标注原则

- 直接从数据文件统计的值和重新运行代码得到的值标为"代码复现"（scikit-learn 1.9.1 · imbalanced-learn 0.14.2），讲课笔记本上显示的值标为"讲课笔记本值"，为说明而做的值与图标为"说明用"。
- 因版本差异，有些地方与笔记本值在小数点第三位起不同。对照表在5章5-6。笔记本中逻辑回归0.8007 · AdaBoost 0.8081的准确率，在复现中变成了0.8081 · 0.8007，互换了位置，原因未能确认。
- 数据说明书把线索值1写成"正常方向的信号"，但在这份数据中只有web_traffic是这个方向；如果去掉是/否线索having_IP_Address，其余七个线索是反方向（相关系数为负）。解说不断定原因，只记录观察结果（第2章2-4）。
- 页面中的网站界面与名称（研究室银行 · 研究室商店 · lab-bank.example 等）都是虚构的。

## 版权

角色名、设定与插图的版权归安相善所有，未经许可不得使用。数据遵循原出处的CC BY 4.0。

---

<a id="ja"></a>

# 偽サイトを捕まえろ — フィッシングサイト検知研究室（catch_phishing_lab）

> AIを活用したフィッシングサイト検知・研究室のモデル大会の解説（6章＋目次）

UCI Website Phishingデータ（サイト1,353件・手がかり9つ・正解3種）で**フィッシングサイト検知モデル大会**を開きます。インターンのシア（ロジスティック回帰）・インターンのモア（決定木）・助手のハル（勾配ブースティング）が出場し、博士（審査委員長）・アバボット（採点）・ショウジョウバエ研究員（検証）が審査し、非公開の家族X1〜X3が傍聴席で質問カードを掲げます。手がかり9つを一つずつ平易に解き、データを健診し、予選でデータリークを摘発したのち、4ラウンドで審査し、実際にサイトを入れてみます。

- サイト：https://adminmrobo.github.io/catch_phishing/index.ja.html
- リポジトリ：https://github.com/adminmrobo/catch_phishing
- 分野：人工知能（教師あり学習・分類・評価）

執筆・アン・サンソン（www.ahnboat.xyz）・（株）M-Robo代表

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合にその言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 中章 |
|---|---|---|
| 目次 | `index.html` | 3行要約・大会の家族・大会の案内・目次・データとリポジトリ |
| 1 フィッシングサイトと大会の開幕 | `ch1_phishing.html` | フィッシングの痕跡・ルール一つで見てみる・正解3種・試験問題の封印と層化 |
| 2 9つの手がかり | `ch2_clues.html` | 変数辞書・ページの役割・住所と身分証・評判と年齢・説明書と反対の向き・対決（手がかり一つ vs 九つ） |
| 3 データ健診 | `ch3_checkup.html` | 空欄・許容値・IQRとZ（対決：外れ値を消したら？）・同じ行46%と正解の衝突・Isolation Forest・LOF |
| 4 出場モデルと予選 | `ch4_models.html` | SMOTE・シアのロジスティック回帰・モアの決定木・ハルの勾配ブースティング・予選のリーク摘発 |
| 5 本選・審査・表彰 | `ch5_final.html` | 正解率・疑いサイト（macro F1）・5分割交差検証・初見の手がかりの組み合わせ・表彰式・参考記録 |
| 6 実戦の練習場 | `ch6_practice.html` | サイト検査窓口・検査ライン・Colabでもう一度・現場に移すと |

## 大会の結果（コード再現）

| 出場者 | Model | 正解率 | macro F1 | Unseen combinations | Winning round |
|---|---|---|---|---|---|
| 助手のハル（優勝） | Gradient boosting | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Intern Moa | Decision tree | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Intern Sia | Logistic regression | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

疑いサイトのF1はモア（0.7907）が、交差検証のぶれはシア（標準偏差0.0073）がもっとも良い結果でした。元のノートブックの順番（SMOTEを分割前に適用）の予選記録は、データリークのため無効処理しました。

## フォルダ

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## データ

元の実習は別のリポジトリのCSVを読み込んでいましたが、このシリーズからはこのリポジトリに同じデータを置いて、ここから読みます。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> 出典：Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — ライセンス CC BY 4.0（出典表示の条件で共有・改変可能）
>
> 紹介論文：Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## 数字の表示の原則

- データファイルから直接数えた値とコードを再実行した値は「コード再現」（scikit-learn 1.9.1・imbalanced-learn 0.14.2）、講義ノートブックに記されていた値は「講義ノートブックの値」、説明のために作った値と図は「説明用」と表示しました。
- バージョンの違いにより、ノートブックの値と小数第3位以下で異なる箇所があります。対照表は5章5-6にあります。ノートブックでロジスティック回帰0.8007・アダブースト0.8081だった正解率が、再現ではそれぞれ0.8081・0.8007と入れ替わって出ました。原因は確認できていません。
- データの説明書では手がかりの値1を「正常側のシグナル」と書いていますが、このデータではweb_trafficだけがその向きで、はい/いいえの手がかりであるhaving_IP_Addressを除くと、7つの手がかりは反対の向き（相関係数が負）です。解説は原因を断定せず、観察のみを記しました（2章2-4）。
- ページ内のサイト画面や名前（研究室銀行・研究室ショップ・lab-bank.example など）はすべて架空のものです。

## 著作権

キャラクターの名前・設定・絵の著作権はアン・サンソンにあり、許可なく使用できません。データは原出典のCC BY 4.0に従います。

---

<a id="uz"></a>

# Soxta saytni tuting — fishing saytni aniqlash laboratoriyasi (catch_phishing_lab)

> Sunʼiy intellekt yordamida fishing saytni aniqlash · laboratoriya model musobaqasi izohi (6 bob + mundarija)

UCI Website Phishing maʼlumoti (1 353 ta veb-sayt, 9 ta belgi, 3 xil javob) bilan **fishing sayti aniqlash modeli musobaqasi** oʻtkaziladi. Stajyor Sia (logistik regressiya) · stajyor Moa (qaror daraxti) · yordamchi Haru (gradient boosting) ishtirok etadi; Doktor (hakamlar boshligʻi) · AbaBot (baholash) · Meva pashshasi tadqiqotchisi (tekshiruv) hakamlik qiladi; oshkor etilmagan X1–X3 tomoshabinlar orasida savol kartalarini koʻtaradi. Toʻqqizta belgini sodda tushuntiramiz, maʼlumotni tekshiramiz, saralashdagi maʼlumot sizib chiqishini aniqlaymiz, toʻrt raundda baholaymiz va oʻzingiz sayt kiritib koʻrasiz.

- Sayt: https://adminmrobo.github.io/catch_phishing/index.uz.html
- Ombor: https://github.com/adminmrobo/catch_phishing
- Soha: sunʼiy intellekt (nazoratli oʻrganish · tasniflash · baholash)

Muallif: Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manzili orqali kirsangiz, shu holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| bob | Fayllar | Kichik boʻlim |
|---|---|---|
| Mundarija | `index.html` | 3 jumlada xulosa · musobaqa ishtirokchilari · musobaqa tavsifi · mundarija · maʼlumot va ombor |
| 1 Fishing saytlar va musobaqa boshlanishi | `ch1_phishing.html` | Fishing izlari · bitta qoida bilan tahmin qilish · uchta javob · imtihon varaqini qatlamlab yopish |
| 2 To'qqiz belgi | `ch2_clues.html` | Oʻzgaruvchilar lugʻati · sahifa nima qiladi · manzil va shaxsiy guvohnoma · obroʻ va yosh · tavsifga teskari yoʻnalish · bellashuv (bitta belgi va toʻqqiztasi) |
| 3 Ma'lumot salomatligi tekshiruvi | `ch3_checkup.html` | Boʻsh qiymatlar va ruxsat etilgan qiymatlar · IQR va Z (bellashuv: chetga chiqqanlarni oʻchirsak-chi?) · 46% bir xil qatorlar va javoblar ziddiyati · Isolation Forest, LOF |
| 4 Ishtirokchilar va saralash | `ch4_models.html` | SMOTE · Sianing logistik regressiyasi · Moaning qaror daraxti · Haruning gradient boostingi · saralashdagi sizib chiqishni aniqlash |
| 5 Yarim final · Hakamlik · Mukofot | `ch5_final.html` | Aniqlik · shubhali saytlar (macro F1) · 5 qatlamli kross-validatsiya · yangi belgilar birikmasi · mukofot marosimi · maʼlumotnoma natijalar |
| 6 Amaliy mashq | `ch6_practice.html` | Sayt tekshiruv oynasi · tekshiruv yoʻlagi · Colabda qayta topshirish · amaliyotga koʻchirsak |

## Musobaqa natijalari (kodni qayta ishga tushirish)

| Ishtirokchi | Model | aniqlik | macro F1 | Kross-validatsiya oʻrtachasi | Birinchi koʻrilgan birikma |
|---|---|---|---|---|---|
| Yordamchi Haru (gʻolib) | Gradiyent kuchaytirish | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Stajyor Moa | Qaror daraxti | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Stajyor Sia | Logistik regressiya | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

Shubhali sayt F1 boʻyicha Moa (0.7907), kross-validatsiya tebranishi boʻyicha Sia (standart og‘ish 0.0073) eng yaxshi chiqdi. Asl daftar tartibi (SMOTE ni boʻlishdan oldin qoʻllash) boʻyicha saralash natijasi maʼlumot sizib chiqishi sababli bekor qilindi.

## Papka

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Maʼlumot

Asl mashgʻulot boshqa ombordagi CSV ni oʻqigan edi, bu seriyada esa xuddi shu maʼlumot shu omborga koʻchirilib, shu yerdan oʻqiladi.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Manba: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — litsenziya CC BY 4.0 (manbani koʻrsatish sharti bilan ulashish va oʻzgartirish mumkin)
>
> Tanishtiruvchi maqola: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## Raqamlarni koʻrsatish tamoyili

- Maʼlumot faylidan toʻgʻridan-toʻgʻri sanalgan va kodni qayta ishga tushirgandan olingan qiymatlar "kodni qayta ishga tushirish" (scikit-learn 1.9.1 · imbalanced-learn 0.14.2), ma'ruza daftarida yozilgan qiymatlar "ma'ruza daftari qiymati", tushuntirish uchun yaratilgan qiymat va rasmlar "tushuntirish uchun" deb belgilangan.
- Versiya farqi tufayli ba'zi joylarda daftardagi qiymatlar o'nlik kasrning uchinchi raqamidan boshlab farq qiladi. Solishtirish jadvali 5-bob 5-6 da. Daftarda logistik regressiya 0.8007, AdaBoost 0.8081 edi, qayta hisobda ular o'rin almashgan holda 0.8081 va 0.8007 chiqdi; sababini aniqlay olmadik.
- Maʼlumot tavsifi belgi qiymati 1 ni "oddiy tomon signali" deb yozgan, ammo bu maʼlumotda faqat web_traffic shu yoʻnalishda. Ha/yoʻq belgisi having_IP_Address ni chiqarib tashlasak, qolgan yetti belgi teskari yoʻnalishda (korrelyatsiya manfiy). Tahlil sababni tasdiqlamaydi, faqat kuzatuvni yozadi (2-bob 2-4).
- Sahifadagi sayt koʻrinishlari va nomlar (Laboratoriya banki · Laboratoriya doʻkoni · lab-bank.example va h.k.) barchasi oʻylab topilgan.

## Mualliflik huquqi

Qahramon nomlari, sozlamalari va rasmlarning mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatib boʻlmaydi. Maʼlumot asl manbaning CC BY 4.0 shartlariga boʻysunadi.

---

<a id="ru"></a>

# Поймай поддельные сайты — Лаборатория обнаружения фишинговых сайтов (catch_phishing_lab)

> Обнаружение фишинговых сайтов с помощью ИИ · разбор модельного турнира лаборатории (6 глав + оглавление)

Состязание **моделей обнаружения фишинговых сайтов** на данных UCI Website Phishing (1 353 сайта, 9 признаков, 3 класса меток). Стажёрка Сия (логистическая регрессия), стажёр Моа (дерево решений), ассистент Хару (градиентный бустинг) — участники; Доктор (председатель жюри), АбаБот (подсчёт баллов) и Исследователь-дрозофила (проверка) — судьи; сотрудники X1–X3 (Секрет) задают вопросы из зала. Объясняем девять признаков по одному, проверяем данные, находим утечку данных в отборочном туре, проводим четыре раунда оценки и даём подать свой сайт.

- Сайт: https://adminmrobo.github.io/catch_phishing/index.ru.html
- Репозиторий: https://github.com/adminmrobo/catch_phishing
- Область: искусственный интеллект (обучение с учителем · классификация · оценка)

Автор · Ахн Сансун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Эту серию можно читать на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 языка или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоперевод: при первом входе на корейскую страницу, если язык браузера поддерживается, страница переходит на соответствующую языковую версию. Если открыт адрес перевода, он открывается сразу.
- Добавьте к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Оглавление

| глава | Файлы | Подглава |
|---|---|---|
| Оглавление | `index.html` | Краткое изложение в 3 строках · участники турнира · правила турнира · оглавление · данные и репозиторий |
| 1 Фишинговые сайты и открытие турнира | `ch1_phishing.html` | Следы фишинга · попытка одним правилом · три класса ответов · запечатывание и стратификация экзаменационной выборки |
| 2 Девять признаков | `ch2_clues.html` | Словарь переменных · что делает страница · адрес и удостоверение · репутация и возраст · направление, противоположное описанию · поединок (один признак против девяти) |
| 3 Медосмотр данных | `ch3_checkup.html` | Пропуски и допустимые значения · IQR и Z (поединок: что будет, если удалить выбросы?) · 46 % одинаковых строк и конфликт ответов · Isolation Forest и LOF |
| 4 Участники и отбор | `ch4_models.html` | SMOTE · логистическая регрессия Сии · дерево решений Моа · градиентный бустинг Хару · выявление утечки в отборе |
| 5 Финал · Жюри · Награды | `ch5_final.html` | Точность · подозрительные сайты (macro F1) · 5-кратная перекрёстная проверка · незнакомые сочетания признаков · церемония · справочные результаты |
| 6 Практикум | `ch6_practice.html` | Окно проверки сайтов · линия проверки · повтор в Colab · перенос на практику |

## Результаты турнира (воспроизведение кодом)

| Участник | Модель | Точность | macro F1 | Среднее кросс-валидации | Новые комбинации |
|---|---|---|---|---|---|
| Ассистент Хару (победитель) | Градиентный бустинг | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Стажёрка Моа | Дерево решений | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Стажёрка Сия | Метка | Метка (label, правильный ответ) | Правильный ответ, приписанный каждому сайту. В этих данных — столбец Result (1 легитимный · 0 подозрительный · −1 фишинговый). | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

По F1 подозрительных сайтов лучший результат у Моа (0,7907), по разбросу перекрёстной проверки лучший у Сии (стандартное отклонение 0,0073). Результаты отбора в исходном порядке блокнота (SMOTE применён до разделения) аннулированы из-за утечки данных.

## Папка

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## данные

В исходной практике CSV загружался из другого репозитория, а в этой серии те же данные лежат в этом репозитории и читаются отсюда.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Источник: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — лицензия CC BY 4.0 (распространять и изменять можно при указании источника)
>
> Статья-введение: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## Принцип отображения чисел

- Значения, подсчитанные непосредственно из файла данных и пересчитанные кодом, помечены «Воспроизведение кодом» (scikit-learn 1.9.1 · imbalanced-learn 0.14.2); значения, записанные в учебном блокноте, — «Значение блокнота»; значения и рисунки для пояснений — «Пояснение».
- Из-за разницы версий в некоторых местах значения отличаются от блокнота начиная с третьего знака после запятой. Таблица сравнения находится в 5-6 главы 5. В блокноте точность логистической регрессии 0,8007 и AdaBoost 0,8081 поменялись местами при воспроизведении (0,8081 и 0,8007); причину мы не установили.
- В описании данных значение признака 1 названо «сигналом законного сайта», но в этих данных это верно только для web_traffic; если убрать бинарный признак having_IP_Address, остальные семь признаков действуют в обратном направлении (отрицательная корреляция). Разбор не делает окончательных выводов о причине, а только фиксирует наблюдение (глава 2, 2-4).
- Изображения сайтов на страницах и их названия (например, Лаборатория-банк, Лаборатория-магазин, lab-bank.example) полностью вымышлены.

## Авторские права

Права на имена, сеттинг и иллюстрации персонажей принадлежат Ахн Сансуну, их нельзя использовать без разрешения. Данные распространяются по лицензии CC BY 4.0 исходного источника.

---

<a id="vi"></a>

# Bắt những trang giả — Phòng nghiên cứu phát hiện trang lừa đảo (catch_phishing_lab)

> Phát hiện trang web lừa đảo bằng AI · Giải thích cuộc thi mô hình của phòng nghiên cứu (6 chương + mục lục)

Với dữ liệu UCI Website Phishing (1.353 trang web, 9 đặc trưng, 3 nhãn), chúng tôi mở **cuộc thi mô hình phát hiện trang web lừa đảo**. Thực tập sinh Sia (hồi quy logistic), thực tập sinh Moa (cây quyết định) và trợ lý Haru (gradient boosting) tham gia; Tiến sĩ (chủ tọa), AbaBot (chấm điểm) và Nhà nghiên cứu Ruồi giấm (kiểm chứng) chấm; người nhà bí mật X1~X3 giơ thẻ câu hỏi từ khán đài. Chúng ta sẽ giải thích từng đặc trưng trong chín đặc trưng, khám dữ liệu, bắt rò rỉ trong vòng loại, chấm bốn vòng và cuối cùng tự đưa trang web vào thử.

- Trang: https://adminmrobo.github.io/catch_phishing/index.vi.html
- Kho mã: https://github.com/adminmrobo/catch_phishing
- Lĩnh vực: Trí tuệ nhân tạo (học có giám sát · phân loại · đánh giá)

Tác giả · Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn trong hộp 🌐 ngôn ngữ trên thanh menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Tệp | Mục nhỏ |
|---|---|---|
| Mục lục | `index.html` | Tóm tắt 3 dòng · Người nhà của cuộc thi · Hướng dẫn cuộc thi · Mục lục · Dữ liệu và kho mã |
| 1 Trang lừa đảo và khai mạc cuộc thi | `ch1_phishing.html` | Dấu vết lừa đảo · Thử bằng một quy tắc · Ba loại đáp án · Niêm phong và phân tầng đề thi |
| 2 Chín đặc trưng | `ch2_clues.html` | Từ điển biến số · Trang đó làm gì · Địa chỉ và giấy tờ · Uy tín và tuổi · Chiều ngược với mô tả · Đối đầu (một đặc trưng so với chín) |
| 3 Khám sức khỏe dữ liệu | `ch3_checkup.html` | Giá trị trống và kiểu giá trị · IQR và Z (đối đầu: xóa ngoại lai thì sao?) · 46% dòng trùng nhau và mâu thuẫn nhãn · Isolation Forest, LOF |
| 4 Mô hình thi đấu và vòng loại | `ch4_models.html` | SMOTE · Hồi quy logistic của Sia · Cây quyết định của Moa · Gradient boosting của Haru · Bắt rò rỉ vòng loại |
| 5 Chung kết · Chấm điểm · Trao giải | `ch5_final.html` | Độ chính xác · Trang nghi ngờ (macro F1) · Kiểm định chéo 5 lần · Tổ hợp đặc trưng chưa từng thấy · Lễ trao giải · Số liệu tham khảo |
| 6 Phòng luyện thực hành | `ch6_practice.html` | Quầy kiểm tra trang web · Dây chuyền kiểm tra · Chạy lại trên Colab · Áp dụng vào thực tế |

## Kết quả cuộc thi (tái tạo bằng mã)

| Thí sinh | Mô hình | Độ chính xác | macro F1 | Trung bình kiểm định chéo | Tổ hợp chưa từng thấy |
|---|---|---|---|---|---|
| Trợ lý Haru (vô địch) | Gradient boosting | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Thực tập sinh Moa | Cây quyết định | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Thực tập sinh Sia | Hồi quy logistic | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

F1 cho trang nghi ngờ tốt nhất là của Moa (0,7907), còn độ dao động kiểm định chéo nhỏ nhất là của Sia (độ lệch chuẩn 0,0073). Kết quả vòng loại theo thứ tự sổ tay gốc (áp dụng SMOTE trước khi chia dữ liệu) đã bị vô hiệu do rò rỉ dữ liệu.

## Thư mục

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Dữ liệu

Bài thực hành gốc đọc CSV từ kho mã khác, nhưng từ loạt bài này chúng tôi chép cùng dữ liệu vào kho này và đọc tại đây.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Nguồn: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — Giấy phép CC BY 4.0 (được chia sẻ và chỉnh sửa khi ghi rõ nguồn)
>
> Bài báo giới thiệu: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## Nguyên tắc ghi số liệu

- Các giá trị đếm trực tiếp từ tệp dữ liệu và giá trị chạy lại bằng mã được ghi là "Tái tạo bằng mã" (scikit-learn 1.9.1 · imbalanced-learn 0.14.2); giá trị in sẵn trong sổ tay giảng được ghi là "Sổ tay giảng"; giá trị và hình minh họa tạo để giải thích được ghi là "Minh họa".
- Do khác biệt phiên bản, có chỗ khác với sổ tay từ chữ số thập phân thứ ba trở đi. Bảng đối chiếu nằm ở 5-6 chương 5. Trong sổ tay, hồi quy logistic 0,8007 và AdaBoost 0,8081, nhưng khi chạy lại chúng đổi chỗ thành 0,8081 và 0,8007; chúng tôi chưa xác định được nguyên nhân.
- Mô tả dữ liệu ghi giá trị đặc trưng 1 là "tín hiệu phía hợp pháp", nhưng trong dữ liệu này chỉ web_traffic đi đúng chiều đó; bỏ đặc trưng có/không having_IP_Address thì bảy đặc trưng còn lại đi ngược chiều (tương quan âm). Bài giải thích chỉ ghi quan sát, không khẳng định nguyên nhân (2-4 chương 2).
- Hình ảnh và tên trang web trong trang (Ngân hàng phòng nghiên cứu · Cửa hàng phòng nghiên cứu · lab-bank.example, v.v.) đều là hư cấu.

## Bản quyền

Bản quyền tên nhân vật, thiết lập và hình vẽ thuộc về Ahn Sangsun và không được sử dụng khi chưa có phép. Dữ liệu tuân theo CC BY 4.0 của nguồn gốc.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Soxta saytni tuting — fishing saytni aniqlash laboratoriyasi (catch_phishing_lab)

> Sunʼiy intellekt yordamida fishing saytni aniqlash · laboratoriya model musobaqasi izohi (6 bob + mundarija)

UCI Website Phishing maʼlumoti (1 353 ta veb-sayt, 9 ta belgi, 3 xil javob) bilan **fishing sayti aniqlash modeli musobaqasi** oʻtkaziladi. Stajyor Sia (logistik regressiya) · stajyor Moa (qaror daraxti) · yordamchi Haru (gradient boosting) ishtirok etadi; Doktor (hakamlar boshligʻi) · AbaBot (baholash) · Meva pashshasi tadqiqotchisi (tekshiruv) hakamlik qiladi; oshkor etilmagan X1–X3 tomoshabinlar orasida savol kartalarini koʻtaradi. Toʻqqizta belgini sodda tushuntiramiz, maʼlumotni tekshiramiz, saralashdagi maʼlumot sizib chiqishini aniqlaymiz, toʻrt raundda baholaymiz va oʻzingiz sayt kiritib koʻrasiz.

- Sayt: https://adminmrobo.github.io/catch_phishing/index.uz.html
- Ombor: https://github.com/adminmrobo/catch_phishing
- Soha: sunʼiy intellekt (nazoratli oʻrganish · tasniflash · baholash)

Muallif: Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manzili orqali kirsangiz, shu holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| bob | Fayllar | Kichik boʻlim |
|---|---|---|
| Mundarija | `index.html` | 3 jumlada xulosa · musobaqa ishtirokchilari · musobaqa tavsifi · mundarija · maʼlumot va ombor |
| 1 Fishing saytlar va musobaqa boshlanishi | `ch1_phishing.html` | Fishing izlari · bitta qoida bilan tahmin qilish · uchta javob · imtihon varaqini qatlamlab yopish |
| 2 To'qqiz belgi | `ch2_clues.html` | Oʻzgaruvchilar lugʻati · sahifa nima qiladi · manzil va shaxsiy guvohnoma · obroʻ va yosh · tavsifga teskari yoʻnalish · bellashuv (bitta belgi va toʻqqiztasi) |
| 3 Ma'lumot salomatligi tekshiruvi | `ch3_checkup.html` | Boʻsh qiymatlar va ruxsat etilgan qiymatlar · IQR va Z (bellashuv: chetga chiqqanlarni oʻchirsak-chi?) · 46% bir xil qatorlar va javoblar ziddiyati · Isolation Forest, LOF |
| 4 Ishtirokchilar va saralash | `ch4_models.html` | SMOTE · Sianing logistik regressiyasi · Moaning qaror daraxti · Haruning gradient boostingi · saralashdagi sizib chiqishni aniqlash |
| 5 Yarim final · Hakamlik · Mukofot | `ch5_final.html` | Aniqlik · shubhali saytlar (macro F1) · 5 qatlamli kross-validatsiya · yangi belgilar birikmasi · mukofot marosimi · maʼlumotnoma natijalar |
| 6 Amaliy mashq | `ch6_practice.html` | Sayt tekshiruv oynasi · tekshiruv yoʻlagi · Colabda qayta topshirish · amaliyotga koʻchirsak |

## Musobaqa natijalari (kodni qayta ishga tushirish)

| Ishtirokchi | Model | aniqlik | macro F1 | Kross-validatsiya oʻrtachasi | Birinchi koʻrilgan birikma |
|---|---|---|---|---|---|
| Yordamchi Haru (gʻolib) | Gradiyent kuchaytirish | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Stajyor Moa | Qaror daraxti | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Stajyor Sia | Logistik regressiya | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

Shubhali sayt F1 boʻyicha Moa (0.7907), kross-validatsiya tebranishi boʻyicha Sia (standart og‘ish 0.0073) eng yaxshi chiqdi. Asl daftar tartibi (SMOTE ni boʻlishdan oldin qoʻllash) boʻyicha saralash natijasi maʼlumot sizib chiqishi sababli bekor qilindi.

## Papka

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Maʼlumot

Asl mashgʻulot boshqa ombordagi CSV ni oʻqigan edi, bu seriyada esa xuddi shu maʼlumot shu omborga koʻchirilib, shu yerdan oʻqiladi.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Manba: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — litsenziya CC BY 4.0 (manbani koʻrsatish sharti bilan ulashish va oʻzgartirish mumkin)
>
> Tanishtiruvchi maqola: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## Raqamlarni koʻrsatish tamoyili

- Maʼlumot faylidan toʻgʻridan-toʻgʻri sanalgan va kodni qayta ishga tushirgandan olingan qiymatlar "kodni qayta ishga tushirish" (scikit-learn 1.9.1 · imbalanced-learn 0.14.2), ma'ruza daftarida yozilgan qiymatlar "ma'ruza daftari qiymati", tushuntirish uchun yaratilgan qiymat va rasmlar "tushuntirish uchun" deb belgilangan.
- Versiya farqi tufayli ba'zi joylarda daftardagi qiymatlar o'nlik kasrning uchinchi raqamidan boshlab farq qiladi. Solishtirish jadvali 5-bob 5-6 da. Daftarda logistik regressiya 0.8007, AdaBoost 0.8081 edi, qayta hisobda ular o'rin almashgan holda 0.8081 va 0.8007 chiqdi; sababini aniqlay olmadik.
- Maʼlumot tavsifi belgi qiymati 1 ni "oddiy tomon signali" deb yozgan, ammo bu maʼlumotda faqat web_traffic shu yoʻnalishda. Ha/yoʻq belgisi having_IP_Address ni chiqarib tashlasak, qolgan yetti belgi teskari yoʻnalishda (korrelyatsiya manfiy). Tahlil sababni tasdiqlamaydi, faqat kuzatuvni yozadi (2-bob 2-4).
- Sahifadagi sayt koʻrinishlari va nomlar (Laboratoriya banki · Laboratoriya doʻkoni · lab-bank.example va h.k.) barchasi oʻylab topilgan.

## Mualliflik huquqi

Qahramon nomlari, sozlamalari va rasmlarning mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatib boʻlmaydi. Maʼlumot asl manbaning CC BY 4.0 shartlariga boʻysunadi.

---

<a id="en"></a>

# Catch the Fake Sites — Phishing Site Detection Lab (catch_phishing_lab)

> Using AI to detect phishing sites · commentary on a lab model competition (6 chapters + contents)

Using the UCI Website Phishing data (1,353 websites, 9 clues, 3 labels), we hold a **phishing site detection model contest**. Intern Sia (logistic regression), Intern Moa (decision tree), and assistant Haru (gradient boosting) compete. The Doctor (chief judge), AbaBot (scoring), and the Fruit Fly Researcher (verification) judge, and secret family members X1 to X3 raise question cards from the audience. We explain the nine clues one at a time, examine the data, catch the preliminary round's data leakage, judge in four rounds, and then let you enter your own sites.

- Site: https://adminmrobo.github.io/catch_phishing/index.en.html
- Repository: https://github.com/adminmrobo/catch_phishing
- Field: Artificial intelligence (supervised learning · classification · evaluation)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector at the top of the menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. Opening a translated address keeps you there.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Ch. | Files | Mid-chapter |
|---|---|---|
| Contents | `index.html` | Three-line summary · Cast of the competition · Competition guide · Contents · Data and repository |
| 1 Phishing sites and the tournament opens | `ch1_phishing.html` | Traces of phishing · trying a single rule · three kinds of answers · sealing the test set and stratification |
| 2 Nine clues | `ch2_clues.html` | Variable dictionary · what the page does · address and ID · reputation and age · the direction opposite the manual · showdown (one clue vs nine) |
| 3 Data checkup | `ch3_checkup.html` | Missing values and allowed values · IQR and Z (showdown: what if we delete the outliers?) · 46% identical rows and conflicting labels · Isolation Forest and LOF |
| 4 Contest models and preliminaries | `ch4_models.html` | SMOTE · Sia's logistic regression · Moa's decision tree · Haru's gradient boosting · catching qualifier leakage |
| 5 Finals · judging · awards | `ch5_final.html` | Accuracy · suspicious sites (macro F1) · 5-fold cross-validation · unseen clue combinations · awards ceremony · reference records |
| 6 Practice arena | `ch6_practice.html` | Site inspection desk · inspection line · re-running in Colab · taking it to the field |

## Competition results (reproduced by code)

| Contestants | Model | Accuracy | macro F1 | Cross-validation average | Unseen combinations |
|---|---|---|---|---|---|
| Assistant Haru (winner) | Gradient boosting | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Intern Moa | Decision tree | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Intern Sia | Logistic regression | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

Moa (0.7907) had the best suspicious-site F1, and Sia (std 0.0073) had the least cross-validation variation. The qualifier records from the original notebook order (SMOTE applied before the split) were voided for data leakage.

## Folder

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Data

The original exercises loaded a CSV from another repository, but from this series on, the same data is copied into this repository and read from here.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Source: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — License CC BY 4.0 (may be shared and adapted with attribution)
>
> Introductory paper: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## How numbers are labeled

- Values counted directly from the data file or re-run with code are marked "code reproduction" (scikit-learn 1.9.1 · imbalanced-learn 0.14.2); values printed in the lecture notebook are marked "lecture notebook value"; values and figures made for explanation are marked "illustrative".
- Due to version differences, some values differ from the notebook starting at the third decimal place. The comparison table is in 5-6. In the notebook, logistic regression 0.8007 and AdaBoost 0.8081 accuracies were swapped in the reproduction (0.8081 and 0.8007); the cause has not been identified.
- The data documentation describes clue value 1 as a "legitimate-side signal", but in this data only web_traffic runs that way, and without the yes/no clue having_IP_Address, seven clues run in the opposite direction (negative correlation). The commentary records the observation without asserting a cause (2-4).
- The site screens and names on the pages (Lab Bank · Lab Shop · lab-bank.example, etc.) are all invented.

## Copyright

Copyright in the character names, settings, and illustrations belongs to Ahn Sangsun and may not be used without permission. The data follows the original source's CC BY 4.0.

---

<a id="zh"></a>

# 抓住假网站 — 钓鱼网站检测研究室 (catch_phishing_lab)

> 用AI检测钓鱼网站 · 研究室模型大赛解说（第6章 + 目录）

用UCI Website Phishing数据（网站1,353个、线索9个、答案3类）开启**钓鱼网站检测模型大赛**。实习生西娅（逻辑回归）· 实习生茉雅（决策树）· 助手Haru（梯度提升）参赛，博士（评审长）· 算盘宝（计分）· 果蝇研究员（验证）担任评审，未公开的家人X1~X3在旁听席举提问卡。逐一讲解九个线索，检查数据，查出预选中的数据泄漏，然后经过四轮评审，最后亲手输入网站试试。

- 网站：https://adminmrobo.github.io/catch_phishing/index.zh.html
- 仓库：https://github.com/adminmrobo/catch_phishing
- 领域：人工智能（监督学习 · 分类 · 评估）

作者 · 安相善 (www.ahnboat.xyz) · M-Robo公司CEO

## 语言

本系列有韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框，或右下角🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是支持的语言，会切换到该语言版。通过译本地址进入则直接打开。
- 在地址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 小节 |
|---|---|---|
| 目录 | `index.html` | 三行摘要 · 比赛的家人 · 比赛说明 · 目录 · 数据与仓库 |
| 1 钓鱼网站与比赛开幕 | `ch1_phishing.html` | 钓鱼的痕迹 · 用一条规则试试 · 三种答案 · 封存试卷与分层 |
| 2 九个线索 | `ch2_clues.html` | 变量词典 · 页面在做什么 · 地址与身份证 · 信誉与年龄 · 与说明书相反的方向 · 对决（一个线索 vs 九个） |
| 3 数据体检 | `ch3_checkup.html` | 空值与允许值 · IQR与Z（对决：删掉异常值会怎样？）· 完全相同的行46%与答案冲突 · Isolation Forest·LOF |
| 4 参赛模型与预选 | `ch4_models.html` | SMOTE · 西娅的逻辑回归 · 茉雅的决策树 · Haru的梯度提升 · 查出预选泄漏 |
| 5 决赛 · 评审 · 颁奖 | `ch5_final.html` | 准确率 · 可疑网站（macro F1）· 5折交叉验证 · 没见过的线索组合 · 颁奖典礼 · 参考记录 |
| 6 实战练习场 | `ch6_practice.html` | 网站检查台 · 检查线 · 在Colab重新比一次 · 搬到实际工作中 |

## 比赛结果（代码复现）

| 参赛者 | 模型 | 准确率 | macro F1 | 交叉验证平均 | 没见过的组合 |
|---|---|---|---|---|---|
| 助手Haru（冠军） | 梯度提升 | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| 实习生茉雅 | 决策树 | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| 实习生西娅 | 逻辑回归 | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

可疑网站F1由茉雅（0.7907）最高，交叉验证波动由西娅（标准差0.0073）最小。按原笔记本顺序（先SMOTE再划分）的预选成绩因数据泄漏被判无效。

## 文件夹

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 数据

原来的实习用的是其他仓库的CSV，但从本系列起，把同样的数据放在这个仓库里并在此读取。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> 出处：Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — 许可 CC BY 4.0（注明出处即可共享与改编）
>
> 介绍论文：Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## 数字标注原则

- 直接从数据文件统计的值和重新运行代码得到的值标为"代码复现"（scikit-learn 1.9.1 · imbalanced-learn 0.14.2），讲课笔记本上显示的值标为"讲课笔记本值"，为说明而做的值与图标为"说明用"。
- 因版本差异，有些地方与笔记本值在小数点第三位起不同。对照表在5章5-6。笔记本中逻辑回归0.8007 · AdaBoost 0.8081的准确率，在复现中变成了0.8081 · 0.8007，互换了位置，原因未能确认。
- 数据说明书把线索值1写成"正常方向的信号"，但在这份数据中只有web_traffic是这个方向；如果去掉是/否线索having_IP_Address，其余七个线索是反方向（相关系数为负）。解说不断定原因，只记录观察结果（第2章2-4）。
- 页面中的网站界面与名称（研究室银行 · 研究室商店 · lab-bank.example 等）都是虚构的。

## 版权

角色名、设定与插图的版权归安相善所有，未经许可不得使用。数据遵循原出处的CC BY 4.0。

---

<a id="ja"></a>

# 偽サイトを捕まえろ — フィッシングサイト検知研究室（catch_phishing_lab）

> AIを活用したフィッシングサイト検知・研究室のモデル大会の解説（6章＋目次）

UCI Website Phishingデータ（サイト1,353件・手がかり9つ・正解3種）で**フィッシングサイト検知モデル大会**を開きます。インターンのシア（ロジスティック回帰）・インターンのモア（決定木）・助手のハル（勾配ブースティング）が出場し、博士（審査委員長）・アバボット（採点）・ショウジョウバエ研究員（検証）が審査し、非公開の家族X1〜X3が傍聴席で質問カードを掲げます。手がかり9つを一つずつ平易に解き、データを健診し、予選でデータリークを摘発したのち、4ラウンドで審査し、実際にサイトを入れてみます。

- サイト：https://adminmrobo.github.io/catch_phishing/index.ja.html
- リポジトリ：https://github.com/adminmrobo/catch_phishing
- 分野：人工知能（教師あり学習・分類・評価）

執筆・アン・サンソン（www.ahnboat.xyz）・（株）M-Robo代表

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合にその言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 中章 |
|---|---|---|
| 目次 | `index.html` | 3行要約・大会の家族・大会の案内・目次・データとリポジトリ |
| 1 フィッシングサイトと大会の開幕 | `ch1_phishing.html` | フィッシングの痕跡・ルール一つで見てみる・正解3種・試験問題の封印と層化 |
| 2 9つの手がかり | `ch2_clues.html` | 変数辞書・ページの役割・住所と身分証・評判と年齢・説明書と反対の向き・対決（手がかり一つ vs 九つ） |
| 3 データ健診 | `ch3_checkup.html` | 空欄・許容値・IQRとZ（対決：外れ値を消したら？）・同じ行46%と正解の衝突・Isolation Forest・LOF |
| 4 出場モデルと予選 | `ch4_models.html` | SMOTE・シアのロジスティック回帰・モアの決定木・ハルの勾配ブースティング・予選のリーク摘発 |
| 5 本選・審査・表彰 | `ch5_final.html` | 正解率・疑いサイト（macro F1）・5分割交差検証・初見の手がかりの組み合わせ・表彰式・参考記録 |
| 6 実戦の練習場 | `ch6_practice.html` | サイト検査窓口・検査ライン・Colabでもう一度・現場に移すと |

## 大会の結果（コード再現）

| 出場者 | Model | 正解率 | macro F1 | Unseen combinations | Winning round |
|---|---|---|---|---|---|
| 助手のハル（優勝） | Gradient boosting | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Intern Moa | Decision tree | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Intern Sia | Logistic regression | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

疑いサイトのF1はモア（0.7907）が、交差検証のぶれはシア（標準偏差0.0073）がもっとも良い結果でした。元のノートブックの順番（SMOTEを分割前に適用）の予選記録は、データリークのため無効処理しました。

## フォルダ

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## データ

元の実習は別のリポジトリのCSVを読み込んでいましたが、このシリーズからはこのリポジトリに同じデータを置いて、ここから読みます。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> 出典：Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — ライセンス CC BY 4.0（出典表示の条件で共有・改変可能）
>
> 紹介論文：Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## 数字の表示の原則

- データファイルから直接数えた値とコードを再実行した値は「コード再現」（scikit-learn 1.9.1・imbalanced-learn 0.14.2）、講義ノートブックに記されていた値は「講義ノートブックの値」、説明のために作った値と図は「説明用」と表示しました。
- バージョンの違いにより、ノートブックの値と小数第3位以下で異なる箇所があります。対照表は5章5-6にあります。ノートブックでロジスティック回帰0.8007・アダブースト0.8081だった正解率が、再現ではそれぞれ0.8081・0.8007と入れ替わって出ました。原因は確認できていません。
- データの説明書では手がかりの値1を「正常側のシグナル」と書いていますが、このデータではweb_trafficだけがその向きで、はい/いいえの手がかりであるhaving_IP_Addressを除くと、7つの手がかりは反対の向き（相関係数が負）です。解説は原因を断定せず、観察のみを記しました（2章2-4）。
- ページ内のサイト画面や名前（研究室銀行・研究室ショップ・lab-bank.example など）はすべて架空のものです。

## 著作権

キャラクターの名前・設定・絵の著作権はアン・サンソンにあり、許可なく使用できません。データは原出典のCC BY 4.0に従います。

---

<a id="uz"></a>

# Soxta saytni tuting — fishing saytni aniqlash laboratoriyasi (catch_phishing_lab)

> Sunʼiy intellekt yordamida fishing saytni aniqlash · laboratoriya model musobaqasi izohi (6 bob + mundarija)

UCI Website Phishing maʼlumoti (1 353 ta veb-sayt, 9 ta belgi, 3 xil javob) bilan **fishing sayti aniqlash modeli musobaqasi** oʻtkaziladi. Stajyor Sia (logistik regressiya) · stajyor Moa (qaror daraxti) · yordamchi Haru (gradient boosting) ishtirok etadi; Doktor (hakamlar boshligʻi) · AbaBot (baholash) · Meva pashshasi tadqiqotchisi (tekshiruv) hakamlik qiladi; oshkor etilmagan X1–X3 tomoshabinlar orasida savol kartalarini koʻtaradi. Toʻqqizta belgini sodda tushuntiramiz, maʼlumotni tekshiramiz, saralashdagi maʼlumot sizib chiqishini aniqlaymiz, toʻrt raundda baholaymiz va oʻzingiz sayt kiritib koʻrasiz.

- Sayt: https://adminmrobo.github.io/catch_phishing/index.uz.html
- Ombor: https://github.com/adminmrobo/catch_phishing
- Soha: sunʼiy intellekt (nazoratli oʻrganish · tasniflash · baholash)

Muallif: Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manzili orqali kirsangiz, shu holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| bob | Fayllar | Kichik boʻlim |
|---|---|---|
| Mundarija | `index.html` | 3 jumlada xulosa · musobaqa ishtirokchilari · musobaqa tavsifi · mundarija · maʼlumot va ombor |
| 1 Fishing saytlar va musobaqa boshlanishi | `ch1_phishing.html` | Fishing izlari · bitta qoida bilan tahmin qilish · uchta javob · imtihon varaqini qatlamlab yopish |
| 2 To'qqiz belgi | `ch2_clues.html` | Oʻzgaruvchilar lugʻati · sahifa nima qiladi · manzil va shaxsiy guvohnoma · obroʻ va yosh · tavsifga teskari yoʻnalish · bellashuv (bitta belgi va toʻqqiztasi) |
| 3 Ma'lumot salomatligi tekshiruvi | `ch3_checkup.html` | Boʻsh qiymatlar va ruxsat etilgan qiymatlar · IQR va Z (bellashuv: chetga chiqqanlarni oʻchirsak-chi?) · 46% bir xil qatorlar va javoblar ziddiyati · Isolation Forest, LOF |
| 4 Ishtirokchilar va saralash | `ch4_models.html` | SMOTE · Sianing logistik regressiyasi · Moaning qaror daraxti · Haruning gradient boostingi · saralashdagi sizib chiqishni aniqlash |
| 5 Yarim final · Hakamlik · Mukofot | `ch5_final.html` | Aniqlik · shubhali saytlar (macro F1) · 5 qatlamli kross-validatsiya · yangi belgilar birikmasi · mukofot marosimi · maʼlumotnoma natijalar |
| 6 Amaliy mashq | `ch6_practice.html` | Sayt tekshiruv oynasi · tekshiruv yoʻlagi · Colabda qayta topshirish · amaliyotga koʻchirsak |

## Musobaqa natijalari (kodni qayta ishga tushirish)

| Ishtirokchi | Model | aniqlik | macro F1 | Kross-validatsiya oʻrtachasi | Birinchi koʻrilgan birikma |
|---|---|---|---|---|---|
| Yordamchi Haru (gʻolib) | Gradiyent kuchaytirish | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Stajyor Moa | Qaror daraxti | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Stajyor Sia | Logistik regressiya | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

Shubhali sayt F1 boʻyicha Moa (0.7907), kross-validatsiya tebranishi boʻyicha Sia (standart og‘ish 0.0073) eng yaxshi chiqdi. Asl daftar tartibi (SMOTE ni boʻlishdan oldin qoʻllash) boʻyicha saralash natijasi maʼlumot sizib chiqishi sababli bekor qilindi.

## Papka

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Maʼlumot

Asl mashgʻulot boshqa ombordagi CSV ni oʻqigan edi, bu seriyada esa xuddi shu maʼlumot shu omborga koʻchirilib, shu yerdan oʻqiladi.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Manba: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — litsenziya CC BY 4.0 (manbani koʻrsatish sharti bilan ulashish va oʻzgartirish mumkin)
>
> Tanishtiruvchi maqola: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## Raqamlarni koʻrsatish tamoyili

- Maʼlumot faylidan toʻgʻridan-toʻgʻri sanalgan va kodni qayta ishga tushirgandan olingan qiymatlar "kodni qayta ishga tushirish" (scikit-learn 1.9.1 · imbalanced-learn 0.14.2), ma'ruza daftarida yozilgan qiymatlar "ma'ruza daftari qiymati", tushuntirish uchun yaratilgan qiymat va rasmlar "tushuntirish uchun" deb belgilangan.
- Versiya farqi tufayli ba'zi joylarda daftardagi qiymatlar o'nlik kasrning uchinchi raqamidan boshlab farq qiladi. Solishtirish jadvali 5-bob 5-6 da. Daftarda logistik regressiya 0.8007, AdaBoost 0.8081 edi, qayta hisobda ular o'rin almashgan holda 0.8081 va 0.8007 chiqdi; sababini aniqlay olmadik.
- Maʼlumot tavsifi belgi qiymati 1 ni "oddiy tomon signali" deb yozgan, ammo bu maʼlumotda faqat web_traffic shu yoʻnalishda. Ha/yoʻq belgisi having_IP_Address ni chiqarib tashlasak, qolgan yetti belgi teskari yoʻnalishda (korrelyatsiya manfiy). Tahlil sababni tasdiqlamaydi, faqat kuzatuvni yozadi (2-bob 2-4).
- Sahifadagi sayt koʻrinishlari va nomlar (Laboratoriya banki · Laboratoriya doʻkoni · lab-bank.example va h.k.) barchasi oʻylab topilgan.

## Mualliflik huquqi

Qahramon nomlari, sozlamalari va rasmlarning mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatib boʻlmaydi. Maʼlumot asl manbaning CC BY 4.0 shartlariga boʻysunadi.

---

<a id="ru"></a>

# Поймай поддельные сайты — Лаборатория обнаружения фишинговых сайтов (catch_phishing_lab)

> Обнаружение фишинговых сайтов с помощью ИИ · разбор модельного турнира лаборатории (6 глав + оглавление)

Состязание **моделей обнаружения фишинговых сайтов** на данных UCI Website Phishing (1 353 сайта, 9 признаков, 3 класса меток). Стажёрка Сия (логистическая регрессия), стажёр Моа (дерево решений), ассистент Хару (градиентный бустинг) — участники; Доктор (председатель жюри), АбаБот (подсчёт баллов) и Исследователь-дрозофила (проверка) — судьи; сотрудники X1–X3 (Секрет) задают вопросы из зала. Объясняем девять признаков по одному, проверяем данные, находим утечку данных в отборочном туре, проводим четыре раунда оценки и даём подать свой сайт.

- Сайт: https://adminmrobo.github.io/catch_phishing/index.ru.html
- Репозиторий: https://github.com/adminmrobo/catch_phishing
- Область: искусственный интеллект (обучение с учителем · классификация · оценка)

Автор · Ахн Сансун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Эту серию можно читать на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 языка или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоперевод: при первом входе на корейскую страницу, если язык браузера поддерживается, страница переходит на соответствующую языковую версию. Если открыт адрес перевода, он открывается сразу.
- Добавьте к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Оглавление

| глава | Файлы | Подглава |
|---|---|---|
| Оглавление | `index.html` | Краткое изложение в 3 строках · участники турнира · правила турнира · оглавление · данные и репозиторий |
| 1 Фишинговые сайты и открытие турнира | `ch1_phishing.html` | Следы фишинга · попытка одним правилом · три класса ответов · запечатывание и стратификация экзаменационной выборки |
| 2 Девять признаков | `ch2_clues.html` | Словарь переменных · что делает страница · адрес и удостоверение · репутация и возраст · направление, противоположное описанию · поединок (один признак против девяти) |
| 3 Медосмотр данных | `ch3_checkup.html` | Пропуски и допустимые значения · IQR и Z (поединок: что будет, если удалить выбросы?) · 46 % одинаковых строк и конфликт ответов · Isolation Forest и LOF |
| 4 Участники и отбор | `ch4_models.html` | SMOTE · логистическая регрессия Сии · дерево решений Моа · градиентный бустинг Хару · выявление утечки в отборе |
| 5 Финал · Жюри · Награды | `ch5_final.html` | Точность · подозрительные сайты (macro F1) · 5-кратная перекрёстная проверка · незнакомые сочетания признаков · церемония · справочные результаты |
| 6 Практикум | `ch6_practice.html` | Окно проверки сайтов · линия проверки · повтор в Colab · перенос на практику |

## Результаты турнира (воспроизведение кодом)

| Участник | Модель | Точность | macro F1 | Среднее кросс-валидации | Новые комбинации |
|---|---|---|---|---|---|
| Ассистент Хару (победитель) | Градиентный бустинг | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Стажёрка Моа | Дерево решений | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Стажёрка Сия | Метка | Метка (label, правильный ответ) | Правильный ответ, приписанный каждому сайту. В этих данных — столбец Result (1 легитимный · 0 подозрительный · −1 фишинговый). | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

По F1 подозрительных сайтов лучший результат у Моа (0,7907), по разбросу перекрёстной проверки лучший у Сии (стандартное отклонение 0,0073). Результаты отбора в исходном порядке блокнота (SMOTE применён до разделения) аннулированы из-за утечки данных.

## Папка

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## данные

В исходной практике CSV загружался из другого репозитория, а в этой серии те же данные лежат в этом репозитории и читаются отсюда.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Источник: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — лицензия CC BY 4.0 (распространять и изменять можно при указании источника)
>
> Статья-введение: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## Принцип отображения чисел

- Значения, подсчитанные непосредственно из файла данных и пересчитанные кодом, помечены «Воспроизведение кодом» (scikit-learn 1.9.1 · imbalanced-learn 0.14.2); значения, записанные в учебном блокноте, — «Значение блокнота»; значения и рисунки для пояснений — «Пояснение».
- Из-за разницы версий в некоторых местах значения отличаются от блокнота начиная с третьего знака после запятой. Таблица сравнения находится в 5-6 главы 5. В блокноте точность логистической регрессии 0,8007 и AdaBoost 0,8081 поменялись местами при воспроизведении (0,8081 и 0,8007); причину мы не установили.
- В описании данных значение признака 1 названо «сигналом законного сайта», но в этих данных это верно только для web_traffic; если убрать бинарный признак having_IP_Address, остальные семь признаков действуют в обратном направлении (отрицательная корреляция). Разбор не делает окончательных выводов о причине, а только фиксирует наблюдение (глава 2, 2-4).
- Изображения сайтов на страницах и их названия (например, Лаборатория-банк, Лаборатория-магазин, lab-bank.example) полностью вымышлены.

## Авторские права

Права на имена, сеттинг и иллюстрации персонажей принадлежат Ахн Сансуну, их нельзя использовать без разрешения. Данные распространяются по лицензии CC BY 4.0 исходного источника.

---

<a id="vi"></a>

# Bắt những trang giả — Phòng nghiên cứu phát hiện trang lừa đảo (catch_phishing_lab)

> Phát hiện trang web lừa đảo bằng AI · Giải thích cuộc thi mô hình của phòng nghiên cứu (6 chương + mục lục)

Với dữ liệu UCI Website Phishing (1.353 trang web, 9 đặc trưng, 3 nhãn), chúng tôi mở **cuộc thi mô hình phát hiện trang web lừa đảo**. Thực tập sinh Sia (hồi quy logistic), thực tập sinh Moa (cây quyết định) và trợ lý Haru (gradient boosting) tham gia; Tiến sĩ (chủ tọa), AbaBot (chấm điểm) và Nhà nghiên cứu Ruồi giấm (kiểm chứng) chấm; người nhà bí mật X1~X3 giơ thẻ câu hỏi từ khán đài. Chúng ta sẽ giải thích từng đặc trưng trong chín đặc trưng, khám dữ liệu, bắt rò rỉ trong vòng loại, chấm bốn vòng và cuối cùng tự đưa trang web vào thử.

- Trang: https://adminmrobo.github.io/catch_phishing/index.vi.html
- Kho mã: https://github.com/adminmrobo/catch_phishing
- Lĩnh vực: Trí tuệ nhân tạo (học có giám sát · phân loại · đánh giá)

Tác giả · Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn trong hộp 🌐 ngôn ngữ trên thanh menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Tệp | Mục nhỏ |
|---|---|---|
| Mục lục | `index.html` | Tóm tắt 3 dòng · Người nhà của cuộc thi · Hướng dẫn cuộc thi · Mục lục · Dữ liệu và kho mã |
| 1 Trang lừa đảo và khai mạc cuộc thi | `ch1_phishing.html` | Dấu vết lừa đảo · Thử bằng một quy tắc · Ba loại đáp án · Niêm phong và phân tầng đề thi |
| 2 Chín đặc trưng | `ch2_clues.html` | Từ điển biến số · Trang đó làm gì · Địa chỉ và giấy tờ · Uy tín và tuổi · Chiều ngược với mô tả · Đối đầu (một đặc trưng so với chín) |
| 3 Khám sức khỏe dữ liệu | `ch3_checkup.html` | Giá trị trống và kiểu giá trị · IQR và Z (đối đầu: xóa ngoại lai thì sao?) · 46% dòng trùng nhau và mâu thuẫn nhãn · Isolation Forest, LOF |
| 4 Mô hình thi đấu và vòng loại | `ch4_models.html` | SMOTE · Hồi quy logistic của Sia · Cây quyết định của Moa · Gradient boosting của Haru · Bắt rò rỉ vòng loại |
| 5 Chung kết · Chấm điểm · Trao giải | `ch5_final.html` | Độ chính xác · Trang nghi ngờ (macro F1) · Kiểm định chéo 5 lần · Tổ hợp đặc trưng chưa từng thấy · Lễ trao giải · Số liệu tham khảo |
| 6 Phòng luyện thực hành | `ch6_practice.html` | Quầy kiểm tra trang web · Dây chuyền kiểm tra · Chạy lại trên Colab · Áp dụng vào thực tế |

## Kết quả cuộc thi (tái tạo bằng mã)

| Thí sinh | Mô hình | Độ chính xác | macro F1 | Trung bình kiểm định chéo | Tổ hợp chưa từng thấy |
|---|---|---|---|---|---|
| Trợ lý Haru (vô địch) | Gradient boosting | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Thực tập sinh Moa | Cây quyết định | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Thực tập sinh Sia | Hồi quy logistic | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

F1 cho trang nghi ngờ tốt nhất là của Moa (0,7907), còn độ dao động kiểm định chéo nhỏ nhất là của Sia (độ lệch chuẩn 0,0073). Kết quả vòng loại theo thứ tự sổ tay gốc (áp dụng SMOTE trước khi chia dữ liệu) đã bị vô hiệu do rò rỉ dữ liệu.

## Thư mục

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Dữ liệu

Bài thực hành gốc đọc CSV từ kho mã khác, nhưng từ loạt bài này chúng tôi chép cùng dữ liệu vào kho này và đọc tại đây.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Nguồn: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — Giấy phép CC BY 4.0 (được chia sẻ và chỉnh sửa khi ghi rõ nguồn)
>
> Bài báo giới thiệu: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## Nguyên tắc ghi số liệu

- Các giá trị đếm trực tiếp từ tệp dữ liệu và giá trị chạy lại bằng mã được ghi là "Tái tạo bằng mã" (scikit-learn 1.9.1 · imbalanced-learn 0.14.2); giá trị in sẵn trong sổ tay giảng được ghi là "Sổ tay giảng"; giá trị và hình minh họa tạo để giải thích được ghi là "Minh họa".
- Do khác biệt phiên bản, có chỗ khác với sổ tay từ chữ số thập phân thứ ba trở đi. Bảng đối chiếu nằm ở 5-6 chương 5. Trong sổ tay, hồi quy logistic 0,8007 và AdaBoost 0,8081, nhưng khi chạy lại chúng đổi chỗ thành 0,8081 và 0,8007; chúng tôi chưa xác định được nguyên nhân.
- Mô tả dữ liệu ghi giá trị đặc trưng 1 là "tín hiệu phía hợp pháp", nhưng trong dữ liệu này chỉ web_traffic đi đúng chiều đó; bỏ đặc trưng có/không having_IP_Address thì bảy đặc trưng còn lại đi ngược chiều (tương quan âm). Bài giải thích chỉ ghi quan sát, không khẳng định nguyên nhân (2-4 chương 2).
- Hình ảnh và tên trang web trong trang (Ngân hàng phòng nghiên cứu · Cửa hàng phòng nghiên cứu · lab-bank.example, v.v.) đều là hư cấu.

## Bản quyền

Bản quyền tên nhân vật, thiết lập và hình vẽ thuộc về Ahn Sangsun và không được sử dụng khi chưa có phép. Dữ liệu tuân theo CC BY 4.0 của nguồn gốc.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Поймай поддельные сайты — Лаборатория обнаружения фишинговых сайтов (catch_phishing_lab)

> Обнаружение фишинговых сайтов с помощью ИИ · разбор модельного турнира лаборатории (6 глав + оглавление)

Состязание **моделей обнаружения фишинговых сайтов** на данных UCI Website Phishing (1 353 сайта, 9 признаков, 3 класса меток). Стажёрка Сия (логистическая регрессия), стажёр Моа (дерево решений), ассистент Хару (градиентный бустинг) — участники; Доктор (председатель жюри), АбаБот (подсчёт баллов) и Исследователь-дрозофила (проверка) — судьи; сотрудники X1–X3 (Секрет) задают вопросы из зала. Объясняем девять признаков по одному, проверяем данные, находим утечку данных в отборочном туре, проводим четыре раунда оценки и даём подать свой сайт.

- Сайт: https://adminmrobo.github.io/catch_phishing/index.ru.html
- Репозиторий: https://github.com/adminmrobo/catch_phishing
- Область: искусственный интеллект (обучение с учителем · классификация · оценка)

Автор · Ахн Сансун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Эту серию можно читать на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 языка или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоперевод: при первом входе на корейскую страницу, если язык браузера поддерживается, страница переходит на соответствующую языковую версию. Если открыт адрес перевода, он открывается сразу.
- Добавьте к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Оглавление

| глава | Файлы | Подглава |
|---|---|---|
| Оглавление | `index.html` | Краткое изложение в 3 строках · участники турнира · правила турнира · оглавление · данные и репозиторий |
| 1 Фишинговые сайты и открытие турнира | `ch1_phishing.html` | Следы фишинга · попытка одним правилом · три класса ответов · запечатывание и стратификация экзаменационной выборки |
| 2 Девять признаков | `ch2_clues.html` | Словарь переменных · что делает страница · адрес и удостоверение · репутация и возраст · направление, противоположное описанию · поединок (один признак против девяти) |
| 3 Медосмотр данных | `ch3_checkup.html` | Пропуски и допустимые значения · IQR и Z (поединок: что будет, если удалить выбросы?) · 46 % одинаковых строк и конфликт ответов · Isolation Forest и LOF |
| 4 Участники и отбор | `ch4_models.html` | SMOTE · логистическая регрессия Сии · дерево решений Моа · градиентный бустинг Хару · выявление утечки в отборе |
| 5 Финал · Жюри · Награды | `ch5_final.html` | Точность · подозрительные сайты (macro F1) · 5-кратная перекрёстная проверка · незнакомые сочетания признаков · церемония · справочные результаты |
| 6 Практикум | `ch6_practice.html` | Окно проверки сайтов · линия проверки · повтор в Colab · перенос на практику |

## Результаты турнира (воспроизведение кодом)

| Участник | Модель | Точность | macro F1 | Среднее кросс-валидации | Новые комбинации |
|---|---|---|---|---|---|
| Ассистент Хару (победитель) | Градиентный бустинг | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Стажёрка Моа | Дерево решений | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Стажёрка Сия | Метка | Метка (label, правильный ответ) | Правильный ответ, приписанный каждому сайту. В этих данных — столбец Result (1 легитимный · 0 подозрительный · −1 фишинговый). | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

По F1 подозрительных сайтов лучший результат у Моа (0,7907), по разбросу перекрёстной проверки лучший у Сии (стандартное отклонение 0,0073). Результаты отбора в исходном порядке блокнота (SMOTE применён до разделения) аннулированы из-за утечки данных.

## Папка

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## данные

В исходной практике CSV загружался из другого репозитория, а в этой серии те же данные лежат в этом репозитории и читаются отсюда.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Источник: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — лицензия CC BY 4.0 (распространять и изменять можно при указании источника)
>
> Статья-введение: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## Принцип отображения чисел

- Значения, подсчитанные непосредственно из файла данных и пересчитанные кодом, помечены «Воспроизведение кодом» (scikit-learn 1.9.1 · imbalanced-learn 0.14.2); значения, записанные в учебном блокноте, — «Значение блокнота»; значения и рисунки для пояснений — «Пояснение».
- Из-за разницы версий в некоторых местах значения отличаются от блокнота начиная с третьего знака после запятой. Таблица сравнения находится в 5-6 главы 5. В блокноте точность логистической регрессии 0,8007 и AdaBoost 0,8081 поменялись местами при воспроизведении (0,8081 и 0,8007); причину мы не установили.
- В описании данных значение признака 1 названо «сигналом законного сайта», но в этих данных это верно только для web_traffic; если убрать бинарный признак having_IP_Address, остальные семь признаков действуют в обратном направлении (отрицательная корреляция). Разбор не делает окончательных выводов о причине, а только фиксирует наблюдение (глава 2, 2-4).
- Изображения сайтов на страницах и их названия (например, Лаборатория-банк, Лаборатория-магазин, lab-bank.example) полностью вымышлены.

## Авторские права

Права на имена, сеттинг и иллюстрации персонажей принадлежат Ахн Сансуну, их нельзя использовать без разрешения. Данные распространяются по лицензии CC BY 4.0 исходного источника.

---

<a id="en"></a>

# Catch the Fake Sites — Phishing Site Detection Lab (catch_phishing_lab)

> Using AI to detect phishing sites · commentary on a lab model competition (6 chapters + contents)

Using the UCI Website Phishing data (1,353 websites, 9 clues, 3 labels), we hold a **phishing site detection model contest**. Intern Sia (logistic regression), Intern Moa (decision tree), and assistant Haru (gradient boosting) compete. The Doctor (chief judge), AbaBot (scoring), and the Fruit Fly Researcher (verification) judge, and secret family members X1 to X3 raise question cards from the audience. We explain the nine clues one at a time, examine the data, catch the preliminary round's data leakage, judge in four rounds, and then let you enter your own sites.

- Site: https://adminmrobo.github.io/catch_phishing/index.en.html
- Repository: https://github.com/adminmrobo/catch_phishing
- Field: Artificial intelligence (supervised learning · classification · evaluation)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector at the top of the menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. Opening a translated address keeps you there.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Ch. | Files | Mid-chapter |
|---|---|---|
| Contents | `index.html` | Three-line summary · Cast of the competition · Competition guide · Contents · Data and repository |
| 1 Phishing sites and the tournament opens | `ch1_phishing.html` | Traces of phishing · trying a single rule · three kinds of answers · sealing the test set and stratification |
| 2 Nine clues | `ch2_clues.html` | Variable dictionary · what the page does · address and ID · reputation and age · the direction opposite the manual · showdown (one clue vs nine) |
| 3 Data checkup | `ch3_checkup.html` | Missing values and allowed values · IQR and Z (showdown: what if we delete the outliers?) · 46% identical rows and conflicting labels · Isolation Forest and LOF |
| 4 Contest models and preliminaries | `ch4_models.html` | SMOTE · Sia's logistic regression · Moa's decision tree · Haru's gradient boosting · catching qualifier leakage |
| 5 Finals · judging · awards | `ch5_final.html` | Accuracy · suspicious sites (macro F1) · 5-fold cross-validation · unseen clue combinations · awards ceremony · reference records |
| 6 Practice arena | `ch6_practice.html` | Site inspection desk · inspection line · re-running in Colab · taking it to the field |

## Competition results (reproduced by code)

| Contestants | Model | Accuracy | macro F1 | Cross-validation average | Unseen combinations |
|---|---|---|---|---|---|
| Assistant Haru (winner) | Gradient boosting | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Intern Moa | Decision tree | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Intern Sia | Logistic regression | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

Moa (0.7907) had the best suspicious-site F1, and Sia (std 0.0073) had the least cross-validation variation. The qualifier records from the original notebook order (SMOTE applied before the split) were voided for data leakage.

## Folder

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Data

The original exercises loaded a CSV from another repository, but from this series on, the same data is copied into this repository and read from here.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Source: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — License CC BY 4.0 (may be shared and adapted with attribution)
>
> Introductory paper: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## How numbers are labeled

- Values counted directly from the data file or re-run with code are marked "code reproduction" (scikit-learn 1.9.1 · imbalanced-learn 0.14.2); values printed in the lecture notebook are marked "lecture notebook value"; values and figures made for explanation are marked "illustrative".
- Due to version differences, some values differ from the notebook starting at the third decimal place. The comparison table is in 5-6. In the notebook, logistic regression 0.8007 and AdaBoost 0.8081 accuracies were swapped in the reproduction (0.8081 and 0.8007); the cause has not been identified.
- The data documentation describes clue value 1 as a "legitimate-side signal", but in this data only web_traffic runs that way, and without the yes/no clue having_IP_Address, seven clues run in the opposite direction (negative correlation). The commentary records the observation without asserting a cause (2-4).
- The site screens and names on the pages (Lab Bank · Lab Shop · lab-bank.example, etc.) are all invented.

## Copyright

Copyright in the character names, settings, and illustrations belongs to Ahn Sangsun and may not be used without permission. The data follows the original source's CC BY 4.0.

---

<a id="zh"></a>

# 抓住假网站 — 钓鱼网站检测研究室 (catch_phishing_lab)

> 用AI检测钓鱼网站 · 研究室模型大赛解说（第6章 + 目录）

用UCI Website Phishing数据（网站1,353个、线索9个、答案3类）开启**钓鱼网站检测模型大赛**。实习生西娅（逻辑回归）· 实习生茉雅（决策树）· 助手Haru（梯度提升）参赛，博士（评审长）· 算盘宝（计分）· 果蝇研究员（验证）担任评审，未公开的家人X1~X3在旁听席举提问卡。逐一讲解九个线索，检查数据，查出预选中的数据泄漏，然后经过四轮评审，最后亲手输入网站试试。

- 网站：https://adminmrobo.github.io/catch_phishing/index.zh.html
- 仓库：https://github.com/adminmrobo/catch_phishing
- 领域：人工智能（监督学习 · 分类 · 评估）

作者 · 安相善 (www.ahnboat.xyz) · M-Robo公司CEO

## 语言

本系列有韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框，或右下角🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是支持的语言，会切换到该语言版。通过译本地址进入则直接打开。
- 在地址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 小节 |
|---|---|---|
| 目录 | `index.html` | 三行摘要 · 比赛的家人 · 比赛说明 · 目录 · 数据与仓库 |
| 1 钓鱼网站与比赛开幕 | `ch1_phishing.html` | 钓鱼的痕迹 · 用一条规则试试 · 三种答案 · 封存试卷与分层 |
| 2 九个线索 | `ch2_clues.html` | 变量词典 · 页面在做什么 · 地址与身份证 · 信誉与年龄 · 与说明书相反的方向 · 对决（一个线索 vs 九个） |
| 3 数据体检 | `ch3_checkup.html` | 空值与允许值 · IQR与Z（对决：删掉异常值会怎样？）· 完全相同的行46%与答案冲突 · Isolation Forest·LOF |
| 4 参赛模型与预选 | `ch4_models.html` | SMOTE · 西娅的逻辑回归 · 茉雅的决策树 · Haru的梯度提升 · 查出预选泄漏 |
| 5 决赛 · 评审 · 颁奖 | `ch5_final.html` | 准确率 · 可疑网站（macro F1）· 5折交叉验证 · 没见过的线索组合 · 颁奖典礼 · 参考记录 |
| 6 实战练习场 | `ch6_practice.html` | 网站检查台 · 检查线 · 在Colab重新比一次 · 搬到实际工作中 |

## 比赛结果（代码复现）

| 参赛者 | 模型 | 准确率 | macro F1 | 交叉验证平均 | 没见过的组合 |
|---|---|---|---|---|---|
| 助手Haru（冠军） | 梯度提升 | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| 实习生茉雅 | 决策树 | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| 实习生西娅 | 逻辑回归 | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

可疑网站F1由茉雅（0.7907）最高，交叉验证波动由西娅（标准差0.0073）最小。按原笔记本顺序（先SMOTE再划分）的预选成绩因数据泄漏被判无效。

## 文件夹

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 数据

原来的实习用的是其他仓库的CSV，但从本系列起，把同样的数据放在这个仓库里并在此读取。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> 出处：Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — 许可 CC BY 4.0（注明出处即可共享与改编）
>
> 介绍论文：Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## 数字标注原则

- 直接从数据文件统计的值和重新运行代码得到的值标为"代码复现"（scikit-learn 1.9.1 · imbalanced-learn 0.14.2），讲课笔记本上显示的值标为"讲课笔记本值"，为说明而做的值与图标为"说明用"。
- 因版本差异，有些地方与笔记本值在小数点第三位起不同。对照表在5章5-6。笔记本中逻辑回归0.8007 · AdaBoost 0.8081的准确率，在复现中变成了0.8081 · 0.8007，互换了位置，原因未能确认。
- 数据说明书把线索值1写成"正常方向的信号"，但在这份数据中只有web_traffic是这个方向；如果去掉是/否线索having_IP_Address，其余七个线索是反方向（相关系数为负）。解说不断定原因，只记录观察结果（第2章2-4）。
- 页面中的网站界面与名称（研究室银行 · 研究室商店 · lab-bank.example 等）都是虚构的。

## 版权

角色名、设定与插图的版权归安相善所有，未经许可不得使用。数据遵循原出处的CC BY 4.0。

---

<a id="ja"></a>

# 偽サイトを捕まえろ — フィッシングサイト検知研究室（catch_phishing_lab）

> AIを活用したフィッシングサイト検知・研究室のモデル大会の解説（6章＋目次）

UCI Website Phishingデータ（サイト1,353件・手がかり9つ・正解3種）で**フィッシングサイト検知モデル大会**を開きます。インターンのシア（ロジスティック回帰）・インターンのモア（決定木）・助手のハル（勾配ブースティング）が出場し、博士（審査委員長）・アバボット（採点）・ショウジョウバエ研究員（検証）が審査し、非公開の家族X1〜X3が傍聴席で質問カードを掲げます。手がかり9つを一つずつ平易に解き、データを健診し、予選でデータリークを摘発したのち、4ラウンドで審査し、実際にサイトを入れてみます。

- サイト：https://adminmrobo.github.io/catch_phishing/index.ja.html
- リポジトリ：https://github.com/adminmrobo/catch_phishing
- 分野：人工知能（教師あり学習・分類・評価）

執筆・アン・サンソン（www.ahnboat.xyz）・（株）M-Robo代表

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合にその言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 中章 |
|---|---|---|
| 目次 | `index.html` | 3行要約・大会の家族・大会の案内・目次・データとリポジトリ |
| 1 フィッシングサイトと大会の開幕 | `ch1_phishing.html` | フィッシングの痕跡・ルール一つで見てみる・正解3種・試験問題の封印と層化 |
| 2 9つの手がかり | `ch2_clues.html` | 変数辞書・ページの役割・住所と身分証・評判と年齢・説明書と反対の向き・対決（手がかり一つ vs 九つ） |
| 3 データ健診 | `ch3_checkup.html` | 空欄・許容値・IQRとZ（対決：外れ値を消したら？）・同じ行46%と正解の衝突・Isolation Forest・LOF |
| 4 出場モデルと予選 | `ch4_models.html` | SMOTE・シアのロジスティック回帰・モアの決定木・ハルの勾配ブースティング・予選のリーク摘発 |
| 5 本選・審査・表彰 | `ch5_final.html` | 正解率・疑いサイト（macro F1）・5分割交差検証・初見の手がかりの組み合わせ・表彰式・参考記録 |
| 6 実戦の練習場 | `ch6_practice.html` | サイト検査窓口・検査ライン・Colabでもう一度・現場に移すと |

## 大会の結果（コード再現）

| 出場者 | Model | 正解率 | macro F1 | Unseen combinations | Winning round |
|---|---|---|---|---|---|
| 助手のハル（優勝） | Gradient boosting | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Intern Moa | Decision tree | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Intern Sia | Logistic regression | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

疑いサイトのF1はモア（0.7907）が、交差検証のぶれはシア（標準偏差0.0073）がもっとも良い結果でした。元のノートブックの順番（SMOTEを分割前に適用）の予選記録は、データリークのため無効処理しました。

## フォルダ

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## データ

元の実習は別のリポジトリのCSVを読み込んでいましたが、このシリーズからはこのリポジトリに同じデータを置いて、ここから読みます。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> 出典：Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — ライセンス CC BY 4.0（出典表示の条件で共有・改変可能）
>
> 紹介論文：Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## 数字の表示の原則

- データファイルから直接数えた値とコードを再実行した値は「コード再現」（scikit-learn 1.9.1・imbalanced-learn 0.14.2）、講義ノートブックに記されていた値は「講義ノートブックの値」、説明のために作った値と図は「説明用」と表示しました。
- バージョンの違いにより、ノートブックの値と小数第3位以下で異なる箇所があります。対照表は5章5-6にあります。ノートブックでロジスティック回帰0.8007・アダブースト0.8081だった正解率が、再現ではそれぞれ0.8081・0.8007と入れ替わって出ました。原因は確認できていません。
- データの説明書では手がかりの値1を「正常側のシグナル」と書いていますが、このデータではweb_trafficだけがその向きで、はい/いいえの手がかりであるhaving_IP_Addressを除くと、7つの手がかりは反対の向き（相関係数が負）です。解説は原因を断定せず、観察のみを記しました（2章2-4）。
- ページ内のサイト画面や名前（研究室銀行・研究室ショップ・lab-bank.example など）はすべて架空のものです。

## 著作権

キャラクターの名前・設定・絵の著作権はアン・サンソンにあり、許可なく使用できません。データは原出典のCC BY 4.0に従います。

---

<a id="uz"></a>

# Soxta saytni tuting — fishing saytni aniqlash laboratoriyasi (catch_phishing_lab)

> Sunʼiy intellekt yordamida fishing saytni aniqlash · laboratoriya model musobaqasi izohi (6 bob + mundarija)

UCI Website Phishing maʼlumoti (1 353 ta veb-sayt, 9 ta belgi, 3 xil javob) bilan **fishing sayti aniqlash modeli musobaqasi** oʻtkaziladi. Stajyor Sia (logistik regressiya) · stajyor Moa (qaror daraxti) · yordamchi Haru (gradient boosting) ishtirok etadi; Doktor (hakamlar boshligʻi) · AbaBot (baholash) · Meva pashshasi tadqiqotchisi (tekshiruv) hakamlik qiladi; oshkor etilmagan X1–X3 tomoshabinlar orasida savol kartalarini koʻtaradi. Toʻqqizta belgini sodda tushuntiramiz, maʼlumotni tekshiramiz, saralashdagi maʼlumot sizib chiqishini aniqlaymiz, toʻrt raundda baholaymiz va oʻzingiz sayt kiritib koʻrasiz.

- Sayt: https://adminmrobo.github.io/catch_phishing/index.uz.html
- Ombor: https://github.com/adminmrobo/catch_phishing
- Soha: sunʼiy intellekt (nazoratli oʻrganish · tasniflash · baholash)

Muallif: Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manzili orqali kirsangiz, shu holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| bob | Fayllar | Kichik boʻlim |
|---|---|---|
| Mundarija | `index.html` | 3 jumlada xulosa · musobaqa ishtirokchilari · musobaqa tavsifi · mundarija · maʼlumot va ombor |
| 1 Fishing saytlar va musobaqa boshlanishi | `ch1_phishing.html` | Fishing izlari · bitta qoida bilan tahmin qilish · uchta javob · imtihon varaqini qatlamlab yopish |
| 2 To'qqiz belgi | `ch2_clues.html` | Oʻzgaruvchilar lugʻati · sahifa nima qiladi · manzil va shaxsiy guvohnoma · obroʻ va yosh · tavsifga teskari yoʻnalish · bellashuv (bitta belgi va toʻqqiztasi) |
| 3 Ma'lumot salomatligi tekshiruvi | `ch3_checkup.html` | Boʻsh qiymatlar va ruxsat etilgan qiymatlar · IQR va Z (bellashuv: chetga chiqqanlarni oʻchirsak-chi?) · 46% bir xil qatorlar va javoblar ziddiyati · Isolation Forest, LOF |
| 4 Ishtirokchilar va saralash | `ch4_models.html` | SMOTE · Sianing logistik regressiyasi · Moaning qaror daraxti · Haruning gradient boostingi · saralashdagi sizib chiqishni aniqlash |
| 5 Yarim final · Hakamlik · Mukofot | `ch5_final.html` | Aniqlik · shubhali saytlar (macro F1) · 5 qatlamli kross-validatsiya · yangi belgilar birikmasi · mukofot marosimi · maʼlumotnoma natijalar |
| 6 Amaliy mashq | `ch6_practice.html` | Sayt tekshiruv oynasi · tekshiruv yoʻlagi · Colabda qayta topshirish · amaliyotga koʻchirsak |

## Musobaqa natijalari (kodni qayta ishga tushirish)

| Ishtirokchi | Model | aniqlik | macro F1 | Kross-validatsiya oʻrtachasi | Birinchi koʻrilgan birikma |
|---|---|---|---|---|---|
| Yordamchi Haru (gʻolib) | Gradiyent kuchaytirish | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Stajyor Moa | Qaror daraxti | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Stajyor Sia | Logistik regressiya | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

Shubhali sayt F1 boʻyicha Moa (0.7907), kross-validatsiya tebranishi boʻyicha Sia (standart og‘ish 0.0073) eng yaxshi chiqdi. Asl daftar tartibi (SMOTE ni boʻlishdan oldin qoʻllash) boʻyicha saralash natijasi maʼlumot sizib chiqishi sababli bekor qilindi.

## Papka

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Maʼlumot

Asl mashgʻulot boshqa ombordagi CSV ni oʻqigan edi, bu seriyada esa xuddi shu maʼlumot shu omborga koʻchirilib, shu yerdan oʻqiladi.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Manba: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — litsenziya CC BY 4.0 (manbani koʻrsatish sharti bilan ulashish va oʻzgartirish mumkin)
>
> Tanishtiruvchi maqola: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## Raqamlarni koʻrsatish tamoyili

- Maʼlumot faylidan toʻgʻridan-toʻgʻri sanalgan va kodni qayta ishga tushirgandan olingan qiymatlar "kodni qayta ishga tushirish" (scikit-learn 1.9.1 · imbalanced-learn 0.14.2), ma'ruza daftarida yozilgan qiymatlar "ma'ruza daftari qiymati", tushuntirish uchun yaratilgan qiymat va rasmlar "tushuntirish uchun" deb belgilangan.
- Versiya farqi tufayli ba'zi joylarda daftardagi qiymatlar o'nlik kasrning uchinchi raqamidan boshlab farq qiladi. Solishtirish jadvali 5-bob 5-6 da. Daftarda logistik regressiya 0.8007, AdaBoost 0.8081 edi, qayta hisobda ular o'rin almashgan holda 0.8081 va 0.8007 chiqdi; sababini aniqlay olmadik.
- Maʼlumot tavsifi belgi qiymati 1 ni "oddiy tomon signali" deb yozgan, ammo bu maʼlumotda faqat web_traffic shu yoʻnalishda. Ha/yoʻq belgisi having_IP_Address ni chiqarib tashlasak, qolgan yetti belgi teskari yoʻnalishda (korrelyatsiya manfiy). Tahlil sababni tasdiqlamaydi, faqat kuzatuvni yozadi (2-bob 2-4).
- Sahifadagi sayt koʻrinishlari va nomlar (Laboratoriya banki · Laboratoriya doʻkoni · lab-bank.example va h.k.) barchasi oʻylab topilgan.

## Mualliflik huquqi

Qahramon nomlari, sozlamalari va rasmlarning mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatib boʻlmaydi. Maʼlumot asl manbaning CC BY 4.0 shartlariga boʻysunadi.

---

<a id="ru"></a>

# Поймай поддельные сайты — Лаборатория обнаружения фишинговых сайтов (catch_phishing_lab)

> Обнаружение фишинговых сайтов с помощью ИИ · разбор модельного турнира лаборатории (6 глав + оглавление)

Состязание **моделей обнаружения фишинговых сайтов** на данных UCI Website Phishing (1 353 сайта, 9 признаков, 3 класса меток). Стажёрка Сия (логистическая регрессия), стажёр Моа (дерево решений), ассистент Хару (градиентный бустинг) — участники; Доктор (председатель жюри), АбаБот (подсчёт баллов) и Исследователь-дрозофила (проверка) — судьи; сотрудники X1–X3 (Секрет) задают вопросы из зала. Объясняем девять признаков по одному, проверяем данные, находим утечку данных в отборочном туре, проводим четыре раунда оценки и даём подать свой сайт.

- Сайт: https://adminmrobo.github.io/catch_phishing/index.ru.html
- Репозиторий: https://github.com/adminmrobo/catch_phishing
- Область: искусственный интеллект (обучение с учителем · классификация · оценка)

Автор · Ахн Сансун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Эту серию можно читать на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 языка или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоперевод: при первом входе на корейскую страницу, если язык браузера поддерживается, страница переходит на соответствующую языковую версию. Если открыт адрес перевода, он открывается сразу.
- Добавьте к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Оглавление

| глава | Файлы | Подглава |
|---|---|---|
| Оглавление | `index.html` | Краткое изложение в 3 строках · участники турнира · правила турнира · оглавление · данные и репозиторий |
| 1 Фишинговые сайты и открытие турнира | `ch1_phishing.html` | Следы фишинга · попытка одним правилом · три класса ответов · запечатывание и стратификация экзаменационной выборки |
| 2 Девять признаков | `ch2_clues.html` | Словарь переменных · что делает страница · адрес и удостоверение · репутация и возраст · направление, противоположное описанию · поединок (один признак против девяти) |
| 3 Медосмотр данных | `ch3_checkup.html` | Пропуски и допустимые значения · IQR и Z (поединок: что будет, если удалить выбросы?) · 46 % одинаковых строк и конфликт ответов · Isolation Forest и LOF |
| 4 Участники и отбор | `ch4_models.html` | SMOTE · логистическая регрессия Сии · дерево решений Моа · градиентный бустинг Хару · выявление утечки в отборе |
| 5 Финал · Жюри · Награды | `ch5_final.html` | Точность · подозрительные сайты (macro F1) · 5-кратная перекрёстная проверка · незнакомые сочетания признаков · церемония · справочные результаты |
| 6 Практикум | `ch6_practice.html` | Окно проверки сайтов · линия проверки · повтор в Colab · перенос на практику |

## Результаты турнира (воспроизведение кодом)

| Участник | Модель | Точность | macro F1 | Среднее кросс-валидации | Новые комбинации |
|---|---|---|---|---|---|
| Ассистент Хару (победитель) | Градиентный бустинг | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Стажёрка Моа | Дерево решений | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Стажёрка Сия | Метка | Метка (label, правильный ответ) | Правильный ответ, приписанный каждому сайту. В этих данных — столбец Result (1 легитимный · 0 подозрительный · −1 фишинговый). | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

По F1 подозрительных сайтов лучший результат у Моа (0,7907), по разбросу перекрёстной проверки лучший у Сии (стандартное отклонение 0,0073). Результаты отбора в исходном порядке блокнота (SMOTE применён до разделения) аннулированы из-за утечки данных.

## Папка

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## данные

В исходной практике CSV загружался из другого репозитория, а в этой серии те же данные лежат в этом репозитории и читаются отсюда.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Источник: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — лицензия CC BY 4.0 (распространять и изменять можно при указании источника)
>
> Статья-введение: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## Принцип отображения чисел

- Значения, подсчитанные непосредственно из файла данных и пересчитанные кодом, помечены «Воспроизведение кодом» (scikit-learn 1.9.1 · imbalanced-learn 0.14.2); значения, записанные в учебном блокноте, — «Значение блокнота»; значения и рисунки для пояснений — «Пояснение».
- Из-за разницы версий в некоторых местах значения отличаются от блокнота начиная с третьего знака после запятой. Таблица сравнения находится в 5-6 главы 5. В блокноте точность логистической регрессии 0,8007 и AdaBoost 0,8081 поменялись местами при воспроизведении (0,8081 и 0,8007); причину мы не установили.
- В описании данных значение признака 1 названо «сигналом законного сайта», но в этих данных это верно только для web_traffic; если убрать бинарный признак having_IP_Address, остальные семь признаков действуют в обратном направлении (отрицательная корреляция). Разбор не делает окончательных выводов о причине, а только фиксирует наблюдение (глава 2, 2-4).
- Изображения сайтов на страницах и их названия (например, Лаборатория-банк, Лаборатория-магазин, lab-bank.example) полностью вымышлены.

## Авторские права

Права на имена, сеттинг и иллюстрации персонажей принадлежат Ахн Сансуну, их нельзя использовать без разрешения. Данные распространяются по лицензии CC BY 4.0 исходного источника.

---

<a id="vi"></a>

# Bắt những trang giả — Phòng nghiên cứu phát hiện trang lừa đảo (catch_phishing_lab)

> Phát hiện trang web lừa đảo bằng AI · Giải thích cuộc thi mô hình của phòng nghiên cứu (6 chương + mục lục)

Với dữ liệu UCI Website Phishing (1.353 trang web, 9 đặc trưng, 3 nhãn), chúng tôi mở **cuộc thi mô hình phát hiện trang web lừa đảo**. Thực tập sinh Sia (hồi quy logistic), thực tập sinh Moa (cây quyết định) và trợ lý Haru (gradient boosting) tham gia; Tiến sĩ (chủ tọa), AbaBot (chấm điểm) và Nhà nghiên cứu Ruồi giấm (kiểm chứng) chấm; người nhà bí mật X1~X3 giơ thẻ câu hỏi từ khán đài. Chúng ta sẽ giải thích từng đặc trưng trong chín đặc trưng, khám dữ liệu, bắt rò rỉ trong vòng loại, chấm bốn vòng và cuối cùng tự đưa trang web vào thử.

- Trang: https://adminmrobo.github.io/catch_phishing/index.vi.html
- Kho mã: https://github.com/adminmrobo/catch_phishing
- Lĩnh vực: Trí tuệ nhân tạo (học có giám sát · phân loại · đánh giá)

Tác giả · Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn trong hộp 🌐 ngôn ngữ trên thanh menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Tệp | Mục nhỏ |
|---|---|---|
| Mục lục | `index.html` | Tóm tắt 3 dòng · Người nhà của cuộc thi · Hướng dẫn cuộc thi · Mục lục · Dữ liệu và kho mã |
| 1 Trang lừa đảo và khai mạc cuộc thi | `ch1_phishing.html` | Dấu vết lừa đảo · Thử bằng một quy tắc · Ba loại đáp án · Niêm phong và phân tầng đề thi |
| 2 Chín đặc trưng | `ch2_clues.html` | Từ điển biến số · Trang đó làm gì · Địa chỉ và giấy tờ · Uy tín và tuổi · Chiều ngược với mô tả · Đối đầu (một đặc trưng so với chín) |
| 3 Khám sức khỏe dữ liệu | `ch3_checkup.html` | Giá trị trống và kiểu giá trị · IQR và Z (đối đầu: xóa ngoại lai thì sao?) · 46% dòng trùng nhau và mâu thuẫn nhãn · Isolation Forest, LOF |
| 4 Mô hình thi đấu và vòng loại | `ch4_models.html` | SMOTE · Hồi quy logistic của Sia · Cây quyết định của Moa · Gradient boosting của Haru · Bắt rò rỉ vòng loại |
| 5 Chung kết · Chấm điểm · Trao giải | `ch5_final.html` | Độ chính xác · Trang nghi ngờ (macro F1) · Kiểm định chéo 5 lần · Tổ hợp đặc trưng chưa từng thấy · Lễ trao giải · Số liệu tham khảo |
| 6 Phòng luyện thực hành | `ch6_practice.html` | Quầy kiểm tra trang web · Dây chuyền kiểm tra · Chạy lại trên Colab · Áp dụng vào thực tế |

## Kết quả cuộc thi (tái tạo bằng mã)

| Thí sinh | Mô hình | Độ chính xác | macro F1 | Trung bình kiểm định chéo | Tổ hợp chưa từng thấy |
|---|---|---|---|---|---|
| Trợ lý Haru (vô địch) | Gradient boosting | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Thực tập sinh Moa | Cây quyết định | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Thực tập sinh Sia | Hồi quy logistic | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

F1 cho trang nghi ngờ tốt nhất là của Moa (0,7907), còn độ dao động kiểm định chéo nhỏ nhất là của Sia (độ lệch chuẩn 0,0073). Kết quả vòng loại theo thứ tự sổ tay gốc (áp dụng SMOTE trước khi chia dữ liệu) đã bị vô hiệu do rò rỉ dữ liệu.

## Thư mục

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Dữ liệu

Bài thực hành gốc đọc CSV từ kho mã khác, nhưng từ loạt bài này chúng tôi chép cùng dữ liệu vào kho này và đọc tại đây.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Nguồn: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — Giấy phép CC BY 4.0 (được chia sẻ và chỉnh sửa khi ghi rõ nguồn)
>
> Bài báo giới thiệu: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## Nguyên tắc ghi số liệu

- Các giá trị đếm trực tiếp từ tệp dữ liệu và giá trị chạy lại bằng mã được ghi là "Tái tạo bằng mã" (scikit-learn 1.9.1 · imbalanced-learn 0.14.2); giá trị in sẵn trong sổ tay giảng được ghi là "Sổ tay giảng"; giá trị và hình minh họa tạo để giải thích được ghi là "Minh họa".
- Do khác biệt phiên bản, có chỗ khác với sổ tay từ chữ số thập phân thứ ba trở đi. Bảng đối chiếu nằm ở 5-6 chương 5. Trong sổ tay, hồi quy logistic 0,8007 và AdaBoost 0,8081, nhưng khi chạy lại chúng đổi chỗ thành 0,8081 và 0,8007; chúng tôi chưa xác định được nguyên nhân.
- Mô tả dữ liệu ghi giá trị đặc trưng 1 là "tín hiệu phía hợp pháp", nhưng trong dữ liệu này chỉ web_traffic đi đúng chiều đó; bỏ đặc trưng có/không having_IP_Address thì bảy đặc trưng còn lại đi ngược chiều (tương quan âm). Bài giải thích chỉ ghi quan sát, không khẳng định nguyên nhân (2-4 chương 2).
- Hình ảnh và tên trang web trong trang (Ngân hàng phòng nghiên cứu · Cửa hàng phòng nghiên cứu · lab-bank.example, v.v.) đều là hư cấu.

## Bản quyền

Bản quyền tên nhân vật, thiết lập và hình vẽ thuộc về Ahn Sangsun và không được sử dụng khi chưa có phép. Dữ liệu tuân theo CC BY 4.0 của nguồn gốc.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Bắt những trang giả — Phòng nghiên cứu phát hiện trang lừa đảo (catch_phishing_lab)

> Phát hiện trang web lừa đảo bằng AI · Giải thích cuộc thi mô hình của phòng nghiên cứu (6 chương + mục lục)

Với dữ liệu UCI Website Phishing (1.353 trang web, 9 đặc trưng, 3 nhãn), chúng tôi mở **cuộc thi mô hình phát hiện trang web lừa đảo**. Thực tập sinh Sia (hồi quy logistic), thực tập sinh Moa (cây quyết định) và trợ lý Haru (gradient boosting) tham gia; Tiến sĩ (chủ tọa), AbaBot (chấm điểm) và Nhà nghiên cứu Ruồi giấm (kiểm chứng) chấm; người nhà bí mật X1~X3 giơ thẻ câu hỏi từ khán đài. Chúng ta sẽ giải thích từng đặc trưng trong chín đặc trưng, khám dữ liệu, bắt rò rỉ trong vòng loại, chấm bốn vòng và cuối cùng tự đưa trang web vào thử.

- Trang: https://adminmrobo.github.io/catch_phishing/index.vi.html
- Kho mã: https://github.com/adminmrobo/catch_phishing
- Lĩnh vực: Trí tuệ nhân tạo (học có giám sát · phân loại · đánh giá)

Tác giả · Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn trong hộp 🌐 ngôn ngữ trên thanh menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Tệp | Mục nhỏ |
|---|---|---|
| Mục lục | `index.html` | Tóm tắt 3 dòng · Người nhà của cuộc thi · Hướng dẫn cuộc thi · Mục lục · Dữ liệu và kho mã |
| 1 Trang lừa đảo và khai mạc cuộc thi | `ch1_phishing.html` | Dấu vết lừa đảo · Thử bằng một quy tắc · Ba loại đáp án · Niêm phong và phân tầng đề thi |
| 2 Chín đặc trưng | `ch2_clues.html` | Từ điển biến số · Trang đó làm gì · Địa chỉ và giấy tờ · Uy tín và tuổi · Chiều ngược với mô tả · Đối đầu (một đặc trưng so với chín) |
| 3 Khám sức khỏe dữ liệu | `ch3_checkup.html` | Giá trị trống và kiểu giá trị · IQR và Z (đối đầu: xóa ngoại lai thì sao?) · 46% dòng trùng nhau và mâu thuẫn nhãn · Isolation Forest, LOF |
| 4 Mô hình thi đấu và vòng loại | `ch4_models.html` | SMOTE · Hồi quy logistic của Sia · Cây quyết định của Moa · Gradient boosting của Haru · Bắt rò rỉ vòng loại |
| 5 Chung kết · Chấm điểm · Trao giải | `ch5_final.html` | Độ chính xác · Trang nghi ngờ (macro F1) · Kiểm định chéo 5 lần · Tổ hợp đặc trưng chưa từng thấy · Lễ trao giải · Số liệu tham khảo |
| 6 Phòng luyện thực hành | `ch6_practice.html` | Quầy kiểm tra trang web · Dây chuyền kiểm tra · Chạy lại trên Colab · Áp dụng vào thực tế |

## Kết quả cuộc thi (tái tạo bằng mã)

| Thí sinh | Mô hình | Độ chính xác | macro F1 | Trung bình kiểm định chéo | Tổ hợp chưa từng thấy |
|---|---|---|---|---|---|
| Trợ lý Haru (vô địch) | Gradient boosting | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Thực tập sinh Moa | Cây quyết định | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Thực tập sinh Sia | Hồi quy logistic | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

F1 cho trang nghi ngờ tốt nhất là của Moa (0,7907), còn độ dao động kiểm định chéo nhỏ nhất là của Sia (độ lệch chuẩn 0,0073). Kết quả vòng loại theo thứ tự sổ tay gốc (áp dụng SMOTE trước khi chia dữ liệu) đã bị vô hiệu do rò rỉ dữ liệu.

## Thư mục

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Dữ liệu

Bài thực hành gốc đọc CSV từ kho mã khác, nhưng từ loạt bài này chúng tôi chép cùng dữ liệu vào kho này và đọc tại đây.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Nguồn: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — Giấy phép CC BY 4.0 (được chia sẻ và chỉnh sửa khi ghi rõ nguồn)
>
> Bài báo giới thiệu: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## Nguyên tắc ghi số liệu

- Các giá trị đếm trực tiếp từ tệp dữ liệu và giá trị chạy lại bằng mã được ghi là "Tái tạo bằng mã" (scikit-learn 1.9.1 · imbalanced-learn 0.14.2); giá trị in sẵn trong sổ tay giảng được ghi là "Sổ tay giảng"; giá trị và hình minh họa tạo để giải thích được ghi là "Minh họa".
- Do khác biệt phiên bản, có chỗ khác với sổ tay từ chữ số thập phân thứ ba trở đi. Bảng đối chiếu nằm ở 5-6 chương 5. Trong sổ tay, hồi quy logistic 0,8007 và AdaBoost 0,8081, nhưng khi chạy lại chúng đổi chỗ thành 0,8081 và 0,8007; chúng tôi chưa xác định được nguyên nhân.
- Mô tả dữ liệu ghi giá trị đặc trưng 1 là "tín hiệu phía hợp pháp", nhưng trong dữ liệu này chỉ web_traffic đi đúng chiều đó; bỏ đặc trưng có/không having_IP_Address thì bảy đặc trưng còn lại đi ngược chiều (tương quan âm). Bài giải thích chỉ ghi quan sát, không khẳng định nguyên nhân (2-4 chương 2).
- Hình ảnh và tên trang web trong trang (Ngân hàng phòng nghiên cứu · Cửa hàng phòng nghiên cứu · lab-bank.example, v.v.) đều là hư cấu.

## Bản quyền

Bản quyền tên nhân vật, thiết lập và hình vẽ thuộc về Ahn Sangsun và không được sử dụng khi chưa có phép. Dữ liệu tuân theo CC BY 4.0 của nguồn gốc.

---

<a id="en"></a>

# Catch the Fake Sites — Phishing Site Detection Lab (catch_phishing_lab)

> Using AI to detect phishing sites · commentary on a lab model competition (6 chapters + contents)

Using the UCI Website Phishing data (1,353 websites, 9 clues, 3 labels), we hold a **phishing site detection model contest**. Intern Sia (logistic regression), Intern Moa (decision tree), and assistant Haru (gradient boosting) compete. The Doctor (chief judge), AbaBot (scoring), and the Fruit Fly Researcher (verification) judge, and secret family members X1 to X3 raise question cards from the audience. We explain the nine clues one at a time, examine the data, catch the preliminary round's data leakage, judge in four rounds, and then let you enter your own sites.

- Site: https://adminmrobo.github.io/catch_phishing/index.en.html
- Repository: https://github.com/adminmrobo/catch_phishing
- Field: Artificial intelligence (supervised learning · classification · evaluation)

Written by Ahn Sangsun (www.ahnboat.xyz) · CEO, M-Robo Inc.

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector at the top of the menu, or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. Opening a translated address keeps you there.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files are named `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Ch. | Files | Mid-chapter |
|---|---|---|
| Contents | `index.html` | Three-line summary · Cast of the competition · Competition guide · Contents · Data and repository |
| 1 Phishing sites and the tournament opens | `ch1_phishing.html` | Traces of phishing · trying a single rule · three kinds of answers · sealing the test set and stratification |
| 2 Nine clues | `ch2_clues.html` | Variable dictionary · what the page does · address and ID · reputation and age · the direction opposite the manual · showdown (one clue vs nine) |
| 3 Data checkup | `ch3_checkup.html` | Missing values and allowed values · IQR and Z (showdown: what if we delete the outliers?) · 46% identical rows and conflicting labels · Isolation Forest and LOF |
| 4 Contest models and preliminaries | `ch4_models.html` | SMOTE · Sia's logistic regression · Moa's decision tree · Haru's gradient boosting · catching qualifier leakage |
| 5 Finals · judging · awards | `ch5_final.html` | Accuracy · suspicious sites (macro F1) · 5-fold cross-validation · unseen clue combinations · awards ceremony · reference records |
| 6 Practice arena | `ch6_practice.html` | Site inspection desk · inspection line · re-running in Colab · taking it to the field |

## Competition results (reproduced by code)

| Contestants | Model | Accuracy | macro F1 | Cross-validation average | Unseen combinations |
|---|---|---|---|---|---|
| Assistant Haru (winner) | Gradient boosting | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Intern Moa | Decision tree | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Intern Sia | Logistic regression | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

Moa (0.7907) had the best suspicious-site F1, and Sia (std 0.0073) had the least cross-validation variation. The qualifier records from the original notebook order (SMOTE applied before the split) were voided for data leakage.

## Folder

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Data

The original exercises loaded a CSV from another repository, but from this series on, the same data is copied into this repository and read from here.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Source: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — License CC BY 4.0 (may be shared and adapted with attribution)
>
> Introductory paper: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## How numbers are labeled

- Values counted directly from the data file or re-run with code are marked "code reproduction" (scikit-learn 1.9.1 · imbalanced-learn 0.14.2); values printed in the lecture notebook are marked "lecture notebook value"; values and figures made for explanation are marked "illustrative".
- Due to version differences, some values differ from the notebook starting at the third decimal place. The comparison table is in 5-6. In the notebook, logistic regression 0.8007 and AdaBoost 0.8081 accuracies were swapped in the reproduction (0.8081 and 0.8007); the cause has not been identified.
- The data documentation describes clue value 1 as a "legitimate-side signal", but in this data only web_traffic runs that way, and without the yes/no clue having_IP_Address, seven clues run in the opposite direction (negative correlation). The commentary records the observation without asserting a cause (2-4).
- The site screens and names on the pages (Lab Bank · Lab Shop · lab-bank.example, etc.) are all invented.

## Copyright

Copyright in the character names, settings, and illustrations belongs to Ahn Sangsun and may not be used without permission. The data follows the original source's CC BY 4.0.

---

<a id="zh"></a>

# 抓住假网站 — 钓鱼网站检测研究室 (catch_phishing_lab)

> 用AI检测钓鱼网站 · 研究室模型大赛解说（第6章 + 目录）

用UCI Website Phishing数据（网站1,353个、线索9个、答案3类）开启**钓鱼网站检测模型大赛**。实习生西娅（逻辑回归）· 实习生茉雅（决策树）· 助手Haru（梯度提升）参赛，博士（评审长）· 算盘宝（计分）· 果蝇研究员（验证）担任评审，未公开的家人X1~X3在旁听席举提问卡。逐一讲解九个线索，检查数据，查出预选中的数据泄漏，然后经过四轮评审，最后亲手输入网站试试。

- 网站：https://adminmrobo.github.io/catch_phishing/index.zh.html
- 仓库：https://github.com/adminmrobo/catch_phishing
- 领域：人工智能（监督学习 · 分类 · 评估）

作者 · 安相善 (www.ahnboat.xyz) · M-Robo公司CEO

## 语言

本系列有韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框，或右下角🌐横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是支持的语言，会切换到该语言版。通过译本地址进入则直接打开。
- 在地址末尾加上`?lang=en`等即可直接以该语言打开。
- 语言版文件名为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## 目录

| 章 | 文件 | 小节 |
|---|---|---|
| 目录 | `index.html` | 三行摘要 · 比赛的家人 · 比赛说明 · 目录 · 数据与仓库 |
| 1 钓鱼网站与比赛开幕 | `ch1_phishing.html` | 钓鱼的痕迹 · 用一条规则试试 · 三种答案 · 封存试卷与分层 |
| 2 九个线索 | `ch2_clues.html` | 变量词典 · 页面在做什么 · 地址与身份证 · 信誉与年龄 · 与说明书相反的方向 · 对决（一个线索 vs 九个） |
| 3 数据体检 | `ch3_checkup.html` | 空值与允许值 · IQR与Z（对决：删掉异常值会怎样？）· 完全相同的行46%与答案冲突 · Isolation Forest·LOF |
| 4 参赛模型与预选 | `ch4_models.html` | SMOTE · 西娅的逻辑回归 · 茉雅的决策树 · Haru的梯度提升 · 查出预选泄漏 |
| 5 决赛 · 评审 · 颁奖 | `ch5_final.html` | 准确率 · 可疑网站（macro F1）· 5折交叉验证 · 没见过的线索组合 · 颁奖典礼 · 参考记录 |
| 6 实战练习场 | `ch6_practice.html` | 网站检查台 · 检查线 · 在Colab重新比一次 · 搬到实际工作中 |

## 比赛结果（代码复现）

| 参赛者 | 模型 | 准确率 | macro F1 | 交叉验证平均 | 没见过的组合 |
|---|---|---|---|---|---|
| 助手Haru（冠军） | 梯度提升 | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| 实习生茉雅 | 决策树 | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| 实习生西娅 | 逻辑回归 | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

可疑网站F1由茉雅（0.7907）最高，交叉验证波动由西娅（标准差0.0073）最小。按原笔记本顺序（先SMOTE再划分）的预选成绩因数据泄漏被判无效。

## 文件夹

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## 数据

原来的实习用的是其他仓库的CSV，但从本系列起，把同样的数据放在这个仓库里并在此读取。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> 出处：Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — 许可 CC BY 4.0（注明出处即可共享与改编）
>
> 介绍论文：Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## 数字标注原则

- 直接从数据文件统计的值和重新运行代码得到的值标为"代码复现"（scikit-learn 1.9.1 · imbalanced-learn 0.14.2），讲课笔记本上显示的值标为"讲课笔记本值"，为说明而做的值与图标为"说明用"。
- 因版本差异，有些地方与笔记本值在小数点第三位起不同。对照表在5章5-6。笔记本中逻辑回归0.8007 · AdaBoost 0.8081的准确率，在复现中变成了0.8081 · 0.8007，互换了位置，原因未能确认。
- 数据说明书把线索值1写成"正常方向的信号"，但在这份数据中只有web_traffic是这个方向；如果去掉是/否线索having_IP_Address，其余七个线索是反方向（相关系数为负）。解说不断定原因，只记录观察结果（第2章2-4）。
- 页面中的网站界面与名称（研究室银行 · 研究室商店 · lab-bank.example 等）都是虚构的。

## 版权

角色名、设定与插图的版权归安相善所有，未经许可不得使用。数据遵循原出处的CC BY 4.0。

---

<a id="ja"></a>

# 偽サイトを捕まえろ — フィッシングサイト検知研究室（catch_phishing_lab）

> AIを活用したフィッシングサイト検知・研究室のモデル大会の解説（6章＋目次）

UCI Website Phishingデータ（サイト1,353件・手がかり9つ・正解3種）で**フィッシングサイト検知モデル大会**を開きます。インターンのシア（ロジスティック回帰）・インターンのモア（決定木）・助手のハル（勾配ブースティング）が出場し、博士（審査委員長）・アバボット（採点）・ショウジョウバエ研究員（検証）が審査し、非公開の家族X1〜X3が傍聴席で質問カードを掲げます。手がかり9つを一つずつ平易に解き、データを健診し、予選でデータリークを摘発したのち、4ラウンドで審査し、実際にサイトを入れてみます。

- サイト：https://adminmrobo.github.io/catch_phishing/index.ja.html
- リポジトリ：https://github.com/adminmrobo/catch_phishing
- 分野：人工知能（教師あり学習・分類・評価）

執筆・アン・サンソン（www.ahnboat.xyz）・（株）M-Robo代表

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合にその言語版へ移ります。翻訳版のアドレスから入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## 目次

| 章 | ファイル | 中章 |
|---|---|---|
| 目次 | `index.html` | 3行要約・大会の家族・大会の案内・目次・データとリポジトリ |
| 1 フィッシングサイトと大会の開幕 | `ch1_phishing.html` | フィッシングの痕跡・ルール一つで見てみる・正解3種・試験問題の封印と層化 |
| 2 9つの手がかり | `ch2_clues.html` | 変数辞書・ページの役割・住所と身分証・評判と年齢・説明書と反対の向き・対決（手がかり一つ vs 九つ） |
| 3 データ健診 | `ch3_checkup.html` | 空欄・許容値・IQRとZ（対決：外れ値を消したら？）・同じ行46%と正解の衝突・Isolation Forest・LOF |
| 4 出場モデルと予選 | `ch4_models.html` | SMOTE・シアのロジスティック回帰・モアの決定木・ハルの勾配ブースティング・予選のリーク摘発 |
| 5 本選・審査・表彰 | `ch5_final.html` | 正解率・疑いサイト（macro F1）・5分割交差検証・初見の手がかりの組み合わせ・表彰式・参考記録 |
| 6 実戦の練習場 | `ch6_practice.html` | サイト検査窓口・検査ライン・Colabでもう一度・現場に移すと |

## 大会の結果（コード再現）

| 出場者 | Model | 正解率 | macro F1 | Unseen combinations | Winning round |
|---|---|---|---|---|---|
| 助手のハル（優勝） | Gradient boosting | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Intern Moa | Decision tree | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Intern Sia | Logistic regression | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

疑いサイトのF1はモア（0.7907）が、交差検証のぶれはシア（標準偏差0.0073）がもっとも良い結果でした。元のノートブックの順番（SMOTEを分割前に適用）の予選記録は、データリークのため無効処理しました。

## フォルダ

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## データ

元の実習は別のリポジトリのCSVを読み込んでいましたが、このシリーズからはこのリポジトリに同じデータを置いて、ここから読みます。

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> 出典：Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — ライセンス CC BY 4.0（出典表示の条件で共有・改変可能）
>
> 紹介論文：Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## 数字の表示の原則

- データファイルから直接数えた値とコードを再実行した値は「コード再現」（scikit-learn 1.9.1・imbalanced-learn 0.14.2）、講義ノートブックに記されていた値は「講義ノートブックの値」、説明のために作った値と図は「説明用」と表示しました。
- バージョンの違いにより、ノートブックの値と小数第3位以下で異なる箇所があります。対照表は5章5-6にあります。ノートブックでロジスティック回帰0.8007・アダブースト0.8081だった正解率が、再現ではそれぞれ0.8081・0.8007と入れ替わって出ました。原因は確認できていません。
- データの説明書では手がかりの値1を「正常側のシグナル」と書いていますが、このデータではweb_trafficだけがその向きで、はい/いいえの手がかりであるhaving_IP_Addressを除くと、7つの手がかりは反対の向き（相関係数が負）です。解説は原因を断定せず、観察のみを記しました（2章2-4）。
- ページ内のサイト画面や名前（研究室銀行・研究室ショップ・lab-bank.example など）はすべて架空のものです。

## 著作権

キャラクターの名前・設定・絵の著作権はアン・サンソンにあり、許可なく使用できません。データは原出典のCC BY 4.0に従います。

---

<a id="uz"></a>

# Soxta saytni tuting — fishing saytni aniqlash laboratoriyasi (catch_phishing_lab)

> Sunʼiy intellekt yordamida fishing saytni aniqlash · laboratoriya model musobaqasi izohi (6 bob + mundarija)

UCI Website Phishing maʼlumoti (1 353 ta veb-sayt, 9 ta belgi, 3 xil javob) bilan **fishing sayti aniqlash modeli musobaqasi** oʻtkaziladi. Stajyor Sia (logistik regressiya) · stajyor Moa (qaror daraxti) · yordamchi Haru (gradient boosting) ishtirok etadi; Doktor (hakamlar boshligʻi) · AbaBot (baholash) · Meva pashshasi tadqiqotchisi (tekshiruv) hakamlik qiladi; oshkor etilmagan X1–X3 tomoshabinlar orasida savol kartalarini koʻtaradi. Toʻqqizta belgini sodda tushuntiramiz, maʼlumotni tekshiramiz, saralashdagi maʼlumot sizib chiqishini aniqlaymiz, toʻrt raundda baholaymiz va oʻzingiz sayt kiritib koʻrasiz.

- Sayt: https://adminmrobo.github.io/catch_phishing/index.uz.html
- Ombor: https://github.com/adminmrobo/catch_phishing
- Soha: sunʼiy intellekt (nazoratli oʻrganish · tasniflash · baholash)

Muallif: Ahn Sangsun (www.ahnboat.xyz) · M-Robo kompaniyasi rahbari

## Til

Bu seriya koreys asl nusxasi va 6 ta chet tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manzili orqali kirsangiz, shu holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Mundarija

| bob | Fayllar | Kichik boʻlim |
|---|---|---|
| Mundarija | `index.html` | 3 jumlada xulosa · musobaqa ishtirokchilari · musobaqa tavsifi · mundarija · maʼlumot va ombor |
| 1 Fishing saytlar va musobaqa boshlanishi | `ch1_phishing.html` | Fishing izlari · bitta qoida bilan tahmin qilish · uchta javob · imtihon varaqini qatlamlab yopish |
| 2 To'qqiz belgi | `ch2_clues.html` | Oʻzgaruvchilar lugʻati · sahifa nima qiladi · manzil va shaxsiy guvohnoma · obroʻ va yosh · tavsifga teskari yoʻnalish · bellashuv (bitta belgi va toʻqqiztasi) |
| 3 Ma'lumot salomatligi tekshiruvi | `ch3_checkup.html` | Boʻsh qiymatlar va ruxsat etilgan qiymatlar · IQR va Z (bellashuv: chetga chiqqanlarni oʻchirsak-chi?) · 46% bir xil qatorlar va javoblar ziddiyati · Isolation Forest, LOF |
| 4 Ishtirokchilar va saralash | `ch4_models.html` | SMOTE · Sianing logistik regressiyasi · Moaning qaror daraxti · Haruning gradient boostingi · saralashdagi sizib chiqishni aniqlash |
| 5 Yarim final · Hakamlik · Mukofot | `ch5_final.html` | Aniqlik · shubhali saytlar (macro F1) · 5 qatlamli kross-validatsiya · yangi belgilar birikmasi · mukofot marosimi · maʼlumotnoma natijalar |
| 6 Amaliy mashq | `ch6_practice.html` | Sayt tekshiruv oynasi · tekshiruv yoʻlagi · Colabda qayta topshirish · amaliyotga koʻchirsak |

## Musobaqa natijalari (kodni qayta ishga tushirish)

| Ishtirokchi | Model | aniqlik | macro F1 | Kross-validatsiya oʻrtachasi | Birinchi koʻrilgan birikma |
|---|---|---|---|---|---|
| Yordamchi Haru (gʻolib) | Gradiyent kuchaytirish | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Stajyor Moa | Qaror daraxti | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Stajyor Sia | Logistik regressiya | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

Shubhali sayt F1 boʻyicha Moa (0.7907), kross-validatsiya tebranishi boʻyicha Sia (standart og‘ish 0.0073) eng yaxshi chiqdi. Asl daftar tartibi (SMOTE ni boʻlishdan oldin qoʻllash) boʻyicha saralash natijasi maʼlumot sizib chiqishi sababli bekor qilindi.

## Papka

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Maʼlumot

Asl mashgʻulot boshqa ombordagi CSV ni oʻqigan edi, bu seriyada esa xuddi shu maʼlumot shu omborga koʻchirilib, shu yerdan oʻqiladi.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Manba: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — litsenziya CC BY 4.0 (manbani koʻrsatish sharti bilan ulashish va oʻzgartirish mumkin)
>
> Tanishtiruvchi maqola: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## Raqamlarni koʻrsatish tamoyili

- Maʼlumot faylidan toʻgʻridan-toʻgʻri sanalgan va kodni qayta ishga tushirgandan olingan qiymatlar "kodni qayta ishga tushirish" (scikit-learn 1.9.1 · imbalanced-learn 0.14.2), ma'ruza daftarida yozilgan qiymatlar "ma'ruza daftari qiymati", tushuntirish uchun yaratilgan qiymat va rasmlar "tushuntirish uchun" deb belgilangan.
- Versiya farqi tufayli ba'zi joylarda daftardagi qiymatlar o'nlik kasrning uchinchi raqamidan boshlab farq qiladi. Solishtirish jadvali 5-bob 5-6 da. Daftarda logistik regressiya 0.8007, AdaBoost 0.8081 edi, qayta hisobda ular o'rin almashgan holda 0.8081 va 0.8007 chiqdi; sababini aniqlay olmadik.
- Maʼlumot tavsifi belgi qiymati 1 ni "oddiy tomon signali" deb yozgan, ammo bu maʼlumotda faqat web_traffic shu yoʻnalishda. Ha/yoʻq belgisi having_IP_Address ni chiqarib tashlasak, qolgan yetti belgi teskari yoʻnalishda (korrelyatsiya manfiy). Tahlil sababni tasdiqlamaydi, faqat kuzatuvni yozadi (2-bob 2-4).
- Sahifadagi sayt koʻrinishlari va nomlar (Laboratoriya banki · Laboratoriya doʻkoni · lab-bank.example va h.k.) barchasi oʻylab topilgan.

## Mualliflik huquqi

Qahramon nomlari, sozlamalari va rasmlarning mualliflik huquqi Ahn Sangsunga tegishli va ruxsatsiz ishlatib boʻlmaydi. Maʼlumot asl manbaning CC BY 4.0 shartlariga boʻysunadi.

---

<a id="ru"></a>

# Поймай поддельные сайты — Лаборатория обнаружения фишинговых сайтов (catch_phishing_lab)

> Обнаружение фишинговых сайтов с помощью ИИ · разбор модельного турнира лаборатории (6 глав + оглавление)

Состязание **моделей обнаружения фишинговых сайтов** на данных UCI Website Phishing (1 353 сайта, 9 признаков, 3 класса меток). Стажёрка Сия (логистическая регрессия), стажёр Моа (дерево решений), ассистент Хару (градиентный бустинг) — участники; Доктор (председатель жюри), АбаБот (подсчёт баллов) и Исследователь-дрозофила (проверка) — судьи; сотрудники X1–X3 (Секрет) задают вопросы из зала. Объясняем девять признаков по одному, проверяем данные, находим утечку данных в отборочном туре, проводим четыре раунда оценки и даём подать свой сайт.

- Сайт: https://adminmrobo.github.io/catch_phishing/index.ru.html
- Репозиторий: https://github.com/adminmrobo/catch_phishing
- Область: искусственный интеллект (обучение с учителем · классификация · оценка)

Автор · Ахн Сансун (www.ahnboat.xyz) · генеральный директор M-Robo

## Язык

Эту серию можно читать на корейском оригинале и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 языка или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоперевод: при первом входе на корейскую страницу, если язык браузера поддерживается, страница переходит на соответствующую языковую версию. Если открыт адрес перевода, он открывается сразу.
- Добавьте к адресу `?lang=en` (или другой код), чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Оглавление

| глава | Файлы | Подглава |
|---|---|---|
| Оглавление | `index.html` | Краткое изложение в 3 строках · участники турнира · правила турнира · оглавление · данные и репозиторий |
| 1 Фишинговые сайты и открытие турнира | `ch1_phishing.html` | Следы фишинга · попытка одним правилом · три класса ответов · запечатывание и стратификация экзаменационной выборки |
| 2 Девять признаков | `ch2_clues.html` | Словарь переменных · что делает страница · адрес и удостоверение · репутация и возраст · направление, противоположное описанию · поединок (один признак против девяти) |
| 3 Медосмотр данных | `ch3_checkup.html` | Пропуски и допустимые значения · IQR и Z (поединок: что будет, если удалить выбросы?) · 46 % одинаковых строк и конфликт ответов · Isolation Forest и LOF |
| 4 Участники и отбор | `ch4_models.html` | SMOTE · логистическая регрессия Сии · дерево решений Моа · градиентный бустинг Хару · выявление утечки в отборе |
| 5 Финал · Жюри · Награды | `ch5_final.html` | Точность · подозрительные сайты (macro F1) · 5-кратная перекрёстная проверка · незнакомые сочетания признаков · церемония · справочные результаты |
| 6 Практикум | `ch6_practice.html` | Окно проверки сайтов · линия проверки · повтор в Colab · перенос на практику |

## Результаты турнира (воспроизведение кодом)

| Участник | Модель | Точность | macro F1 | Среднее кросс-валидации | Новые комбинации |
|---|---|---|---|---|---|
| Ассистент Хару (победитель) | Градиентный бустинг | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Стажёрка Моа | Дерево решений | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Стажёрка Сия | Метка | Метка (label, правильный ответ) | Правильный ответ, приписанный каждому сайту. В этих данных — столбец Result (1 легитимный · 0 подозрительный · −1 фишинговый). | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

По F1 подозрительных сайтов лучший результат у Моа (0,7907), по разбросу перекрёстной проверки лучший у Сии (стандартное отклонение 0,0073). Результаты отбора в исходном порядке блокнота (SMOTE применён до разделения) аннулированы из-за утечки данных.

## Папка

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## данные

В исходной практике CSV загружался из другого репозитория, а в этой серии те же данные лежат в этом репозитории и читаются отсюда.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Источник: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — лицензия CC BY 4.0 (распространять и изменять можно при указании источника)
>
> Статья-введение: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## Принцип отображения чисел

- Значения, подсчитанные непосредственно из файла данных и пересчитанные кодом, помечены «Воспроизведение кодом» (scikit-learn 1.9.1 · imbalanced-learn 0.14.2); значения, записанные в учебном блокноте, — «Значение блокнота»; значения и рисунки для пояснений — «Пояснение».
- Из-за разницы версий в некоторых местах значения отличаются от блокнота начиная с третьего знака после запятой. Таблица сравнения находится в 5-6 главы 5. В блокноте точность логистической регрессии 0,8007 и AdaBoost 0,8081 поменялись местами при воспроизведении (0,8081 и 0,8007); причину мы не установили.
- В описании данных значение признака 1 названо «сигналом законного сайта», но в этих данных это верно только для web_traffic; если убрать бинарный признак having_IP_Address, остальные семь признаков действуют в обратном направлении (отрицательная корреляция). Разбор не делает окончательных выводов о причине, а только фиксирует наблюдение (глава 2, 2-4).
- Изображения сайтов на страницах и их названия (например, Лаборатория-банк, Лаборатория-магазин, lab-bank.example) полностью вымышлены.

## Авторские права

Права на имена, сеттинг и иллюстрации персонажей принадлежат Ахн Сансуну, их нельзя использовать без разрешения. Данные распространяются по лицензии CC BY 4.0 исходного источника.

---

<a id="vi"></a>

# Bắt những trang giả — Phòng nghiên cứu phát hiện trang lừa đảo (catch_phishing_lab)

> Phát hiện trang web lừa đảo bằng AI · Giải thích cuộc thi mô hình của phòng nghiên cứu (6 chương + mục lục)

Với dữ liệu UCI Website Phishing (1.353 trang web, 9 đặc trưng, 3 nhãn), chúng tôi mở **cuộc thi mô hình phát hiện trang web lừa đảo**. Thực tập sinh Sia (hồi quy logistic), thực tập sinh Moa (cây quyết định) và trợ lý Haru (gradient boosting) tham gia; Tiến sĩ (chủ tọa), AbaBot (chấm điểm) và Nhà nghiên cứu Ruồi giấm (kiểm chứng) chấm; người nhà bí mật X1~X3 giơ thẻ câu hỏi từ khán đài. Chúng ta sẽ giải thích từng đặc trưng trong chín đặc trưng, khám dữ liệu, bắt rò rỉ trong vòng loại, chấm bốn vòng và cuối cùng tự đưa trang web vào thử.

- Trang: https://adminmrobo.github.io/catch_phishing/index.vi.html
- Kho mã: https://github.com/adminmrobo/catch_phishing
- Lĩnh vực: Trí tuệ nhân tạo (học có giám sát · phân loại · đánh giá)

Tác giả · Ahn Sangsun (www.ahnboat.xyz) · Giám đốc điều hành M-Robo

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch.

- Cách chọn: chọn trong hộp 🌐 ngôn ngữ trên thanh menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/catch_phishing/index.vi.html) |
<!-- /i18n:langtable -->

## Mục lục

| Chương | Tệp | Mục nhỏ |
|---|---|---|
| Mục lục | `index.html` | Tóm tắt 3 dòng · Người nhà của cuộc thi · Hướng dẫn cuộc thi · Mục lục · Dữ liệu và kho mã |
| 1 Trang lừa đảo và khai mạc cuộc thi | `ch1_phishing.html` | Dấu vết lừa đảo · Thử bằng một quy tắc · Ba loại đáp án · Niêm phong và phân tầng đề thi |
| 2 Chín đặc trưng | `ch2_clues.html` | Từ điển biến số · Trang đó làm gì · Địa chỉ và giấy tờ · Uy tín và tuổi · Chiều ngược với mô tả · Đối đầu (một đặc trưng so với chín) |
| 3 Khám sức khỏe dữ liệu | `ch3_checkup.html` | Giá trị trống và kiểu giá trị · IQR và Z (đối đầu: xóa ngoại lai thì sao?) · 46% dòng trùng nhau và mâu thuẫn nhãn · Isolation Forest, LOF |
| 4 Mô hình thi đấu và vòng loại | `ch4_models.html` | SMOTE · Hồi quy logistic của Sia · Cây quyết định của Moa · Gradient boosting của Haru · Bắt rò rỉ vòng loại |
| 5 Chung kết · Chấm điểm · Trao giải | `ch5_final.html` | Độ chính xác · Trang nghi ngờ (macro F1) · Kiểm định chéo 5 lần · Tổ hợp đặc trưng chưa từng thấy · Lễ trao giải · Số liệu tham khảo |
| 6 Phòng luyện thực hành | `ch6_practice.html` | Quầy kiểm tra trang web · Dây chuyền kiểm tra · Chạy lại trên Colab · Áp dụng vào thực tế |

## Kết quả cuộc thi (tái tạo bằng mã)

| Thí sinh | Mô hình | Độ chính xác | macro F1 | Trung bình kiểm định chéo | Tổ hợp chưa từng thấy |
|---|---|---|---|---|---|
| Trợ lý Haru (vô địch) | Gradient boosting | 0.9188 | 0.8817 | 0.9046 | 0.8367 |
| Thực tập sinh Moa | Cây quyết định | 0.8856 | 0.8586 | 0.8744 | 0.8061 |
| Thực tập sinh Sia | Hồi quy logistic | 0.8081 | 0.7179 | 0.7827 | 0.7347 |

F1 cho trang nghi ngờ tốt nhất là của Moa (0,7907), còn độ dao động kiểm định chéo nhỏ nhất là của Sia (độ lệch chuẩn 0,0073). Kết quả vòng loại theo thứ tự sổ tay gốc (áp dụng SMOTE trước khi chia dữ liệu) đã bị vô hiệu do rò rỉ dữ liệu.

## Thư mục

```
index.html, ch1~ch6 *.html   해설 페이지 (외부 라이브러리 없음, 글꼴만 외부)
data/website_phishing.csv    데이터 (UCI Website Phishing, 1,353행 × 10열, 값 그대로)
data/variable_dictionary.csv 변수 사전 (변수 · 의미 · 관찰된 값)
data/results.json            code/01_contest.py 결과 (모든 페이지 숫자의 원본)
code/                        재현 코드 · requirements · 설명
img/                         표지 cover_00~06 · 썸네일 thumb · 공유 미리보기 og (WebP), 원본 PNG는 img/src/
kg/{페이지}/                 지식 색인 원본 kg.json · refs.json · meta.json
docs/                        표지 지시문(Genspark용) · 이미지 제작 명세서 · 검수 보고서
review_log.json              검수 기록 (페르소나 점수)
cover_manifest.json          표지·온톨로지 현황 (ahnboat_lab_cover_status가 수집)
KG_new_ids.json              시리즈 등록부에 더할 새 개념 ID
```

## Dữ liệu

Bài thực hành gốc đọc CSV từ kho mã khác, nhưng từ loạt bài này chúng tôi chép cùng dữ liệu vào kho này và đọc tại đây.

```python
import pandas as pd
url = 'https://raw.githubusercontent.com/adminmrobo/catch_phishing/main/data/website_phishing.csv'
df = pd.read_csv(url)   # (1353, 10)
```

> Nguồn: Abdelhamid, N. (2014). Website Phishing [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5B301 — Giấy phép CC BY 4.0 (được chia sẻ và chỉnh sửa khi ghi rõ nguồn)
>
> Bài báo giới thiệu: Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). Phishing detection based Associative Classification data mining. *Expert Systems with Applications*, 41(13), 5948–5959. https://doi.org/10.1016/j.eswa.2014.03.019

## Nguyên tắc ghi số liệu

- Các giá trị đếm trực tiếp từ tệp dữ liệu và giá trị chạy lại bằng mã được ghi là "Tái tạo bằng mã" (scikit-learn 1.9.1 · imbalanced-learn 0.14.2); giá trị in sẵn trong sổ tay giảng được ghi là "Sổ tay giảng"; giá trị và hình minh họa tạo để giải thích được ghi là "Minh họa".
- Do khác biệt phiên bản, có chỗ khác với sổ tay từ chữ số thập phân thứ ba trở đi. Bảng đối chiếu nằm ở 5-6 chương 5. Trong sổ tay, hồi quy logistic 0,8007 và AdaBoost 0,8081, nhưng khi chạy lại chúng đổi chỗ thành 0,8081 và 0,8007; chúng tôi chưa xác định được nguyên nhân.
- Mô tả dữ liệu ghi giá trị đặc trưng 1 là "tín hiệu phía hợp pháp", nhưng trong dữ liệu này chỉ web_traffic đi đúng chiều đó; bỏ đặc trưng có/không having_IP_Address thì bảy đặc trưng còn lại đi ngược chiều (tương quan âm). Bài giải thích chỉ ghi quan sát, không khẳng định nguyên nhân (2-4 chương 2).
- Hình ảnh và tên trang web trong trang (Ngân hàng phòng nghiên cứu · Cửa hàng phòng nghiên cứu · lab-bank.example, v.v.) đều là hư cấu.

## Bản quyền

Bản quyền tên nhân vật, thiết lập và hình vẽ thuộc về Ahn Sangsun và không được sử dụng khi chưa có phép. Dữ liệu tuân theo CC BY 4.0 của nguồn gốc.
