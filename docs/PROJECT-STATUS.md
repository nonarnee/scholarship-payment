# 프로젝트 현황

> 이 문서는 **실제로 실행한 결과**만 기록한다. 추정·희망 사항은 쓰지 않는다. 변경할 때마다 갱신한다(`WORKFLOW.md` §5).
> 마지막 갱신: 2026-11-05 / `main` = PR #23(Phase 4) 머지 기준. `feat/release-rc1`(Phase 5-A)은 미커밋 상태이며 이 표의 해당 행이 그 상태를 설명한다.

## 1. 한눈에 보기
| 항목 | 상태 |
|---|---|
| 단계 | **구현 3단계(Validator → 방식 B Writer → 출력 재검증 → 안전 저장 → 명령줄)** 구현됨, 합성 데이터로만 검증. 실제 파일 실행·Windows Excel 검증 전 |
| 모델·정규화(`PaymentRow`/`PaymentBatch`, 시간·식별자·계좌·금액 정규화) | **구현됨**(단위 테스트 184개) |
| DaechungAdapter(합성 입력, 재단 다운로드 원본 형태) | **구현됨**(테스트 38개) |
| 정책 JSON 주입(`--policy`) · 로컬 정책 초안 도구 | **구현됨**(합성 데이터 기준, 신규 테스트 73개) |
| 은행코드 표 · Validator · 방식 B TemplateWriter · 출력 재검증 · 안전 저장 · 변환 오케스트레이션 · 명령줄 | **구현됨**(합성 템플릿 기준, 신규 테스트 148개) |
| 공용 실행 계층(`app/controller.py`) · Tkinter 화면(`gui/app.py`) | 실행 계층은 **구현·테스트됨**. 화면은 코드만 작성, **이 개발 Mac의 Python에 tkinter(`_tkinter`)가 없어 한 번도 실행하지 못함**(문법·import만 확인). Windows에서 실행 확인 필요 |
| 암호 걸린 재단 원본 열기(`adapters/source.py`, 비밀번호는 메모리 복호화만) | **구현됨**(합성 암호 파일 12개 테스트). 실제 재단 암호 파일·화면 입력창은 **미검증** |
| **MulticulturalAdapter**(다문화·탈북학생 멘토링) | **구현됨**(합성 입력 테스트 39개, 마스킹된 실제 샘플로 로컬 파싱 확인: 45명·합계 일치). 실제 이월·기관 변경 행은 미확인(M26). 화면·명령줄에서 사업 선택 가능 |
| **AI멘토링**(대청교와 같은 양식, `ai` 사업) · 이월 2행 합산(대청교·AI 공통) | **구현됨**(합성 입력 테스트 + 마스킹 실제 샘플 로컬 파싱: 합계 아래 마스킹 잔여 행을 지운 사본에서 4명·합계 일치. 정책 상수는 사용자 입력 전). 화면·명령줄에서 사업 선택 가능, Windows 미검증 |
| 정책 파일 만들기(`config/policy_builder.py`, 화면 버튼·`make-policy` 명령) · 은행코드 누락 은행명 안내 | **구현됨**(합성 테스트 24개). 화면 대화상자는 미실행. 은행코드 표 보완은 **사용자가 템플릿의 `은행코드` 시트를 직접 채우는 방식으로 확정(2026-11-03)** |
| 기본 정책·템플릿 자동 채움(`config/default_paths.py`) | **구현됨**: 화면이 exe 폴더 또는 `%APPDATA%\ScholarshipPayment`의 `policy_daechung.json`·`template_daechung.xlsx`를 찾아 칸을 미리 채움(내용은 변환 때 검증). 실제 정책 파일은 저장소에 두지 않음 |
| EXE / GitHub Actions | 설정 작성됨(`.github/workflows/build-windows.yml`, `packaging/`): Windows 러너에서 안전 검사·테스트·합성 종단 스모크·Tk 확인·PyInstaller 빌드. **러너 실행 결과는 PR의 Actions 기록으로 확인**하며, 만든 exe를 실제로 실행해 본 적은 없음 |
| 배포·SmartScreen | exe 에 코드 서명 없음(예산 미사용 결정). 빌드를 폴더 방식(onedir)+버전 리소스+SHA256SUMS 로 변경(2026-11-04), 절차는 `docs/DISTRIBUTION.md`. **Windows 에서 경고가 실제로 줄었는지는 미검증** |
| 신규 화면(PySide6) 기반 — Phase 1 | `feat/ui-foundation` 브랜치(커밋 6f655ea, 푸시됨·main 미병합): `src/scholarship_payment/ui/`(토큰·공통 위젯·네비게이션·메인 창 뼈대·갤러리), 선택 의존성 `[gui]`, 기존 Tkinter 화면·엔진 **무변경**. Mac offscreen 테스트 46개·캡처와 Windows 러너 CI(실행 41770914331: UI 테스트 46 passed, onedir 빌드, exe offscreen smoke 종료 0, 폴더 91.7 MB, smoke 0.29 s)로 확인. **Windows 실행·DPI·Defender 미검증.** 상세·라이선스: `docs/UI-FRAMEWORK.md` |
| 신규 화면(PySide6) — Phase 2 (Step 1 · 고급 설정) | `feat/ui-step1-settings` 브랜치: `config/user_settings.py`, `ui/`의 상태·검증기·Step 1 화면·고급 설정 대화상자·정책 만들기. 기존 Tkinter·엔진·정책 **무변경**. 자동 테스트 775 passed(기존 631 + 신규 144)와 Mac offscreen 캡처로만 확인. **Windows 실행·DPI·Defender, Phase 2 코드의 Windows CI 실행 미검증.** 미리보기·변환·결과 화면은 미구현. 상세: `docs/UI-FRAMEWORK.md` §6 |
| 신규 화면(PySide6) — Phase 3 (`prepare()`/`finish()` 분리 + Step 2 읽기 전용 미리보기) | `feat/ui-step2-preview` 브랜치: 변환 쪽은 `app/convert.py`(기존 계약 유지, SHA-256 변경 감지)와 `app/controller.py`(신규 `changed` 단계 안내 한 분기)만 변경, `app/workflow.py`, `ui/preview.py`, `ui/step2.py`, `ui/issue_text.py`. Adapter·Validator·Writer·정책·Tk·CLI **무변경**. 골든 동등성 4종과 자동 테스트 920 passed(합성 데이터), macOS offscreen 캡처로만 확인. **Windows 실행·DPI·CI, 실제 원본·정책으로의 미리보기 미검증.** 지급명단 생성 버튼·결과 화면은 Phase 4. 상세: `docs/UI-FRAMEWORK.md` §7 |
| 신규 화면(PySide6) — Phase 4 (지급명단 생성 + Step 3 결과 화면) | **main 병합됨(PR #23)**: `app/workflow.py`(`run_finish`), `ui/generation.py`, `ui/step3.py`, 이동 잠금·창 닫기 차단, 전용 생성 워커. 변환 엔진(Adapter·Validator·Writer·`safe_save`·`convert.py`)·정책·Tk·CLI **무변경**. 합성 데이터 자동 테스트·Windows CI 통과, UI 생성 결과가 골든과 동일, 패키징된 개발용 exe 의 합성 E2E 통과. 기능 구현과 자동 검증까지만이며 최종 완료가 아니다. **Windows 실행·DPI·CI, 실제 재단 원본·정책·학교 PC 저장 동작, 강제 종료 시 임시 파일 정리 미검증(보장하지 않음).** 상세: `docs/UI-FRAMEWORK.md` §8. 패키징된 exe 의 합성 E2E 스모크(`--synthetic-e2e-smoke`)로 생성 경로를 CI 에서 확인(범위·한계는 §9) |
| 배포 후보 준비 — Phase 5-A (`0.3.0-rc.1`) | `feat/release-rc1` 브랜치(미커밋·검토 대기): 정식 PySide6 진입점(`packaging/run_gui_qt.py`, 개발 옵션 거부), 정보 화면, 빌드 스크립트·산출물 점검·엔진 동일성 비교·고지문 생성, 설치 안내·LICENSES, 버전 고정, 워크플로 개편(Qt 기본 + legacy 병행 + 개발용 E2E). 변환 엔진·정책·Tk·CLI **무변경**. 합성 데이터 자동 테스트와 macOS 로컬 PyInstaller 예비 빌드로만 확인했고 **Windows CI 실행 전**. 정식 배포·Phase 5-B(학교 PC UAT)는 **미수행**. 상세: `docs/RELEASE-RC1.md`, `docs/LICENSE-REVIEW.md`, `docs/UAT-CHECKLIST.md` |
| 정책 파일 수정(`feat/policy-edit`, 구현만·미커밋) | 고급 설정 대화상자의 `정책 파일 수정...`(Step 1에서만, 생성 중에는 불가). 기존 JSON 을 열어 5개 값(다문화·탈북학생 멘토링은 시급(도시)·시급(농어촌) 두 칸 포함)만 고친다. 저장은 같은 검증 → SHA-256 충돌 확인 → 임시 파일 → 백업(임시 파일에 쓰고 원본과 같은지 확인한 뒤에만 `.bak*` 이름으로 공개, 기존 백업 무덮어쓰기·무삭제, 백업이 완전하지 않으면 원본을 교체하지 않음) → `os.replace`. 저장은 파일에 즉시 반영되며 이후 고급 설정에서 취소해도 되돌아가지 않는다고 화면에 안내한다. 여러 사업이 같은 정책 파일을 쓰면 수정 후 모두 다시 검사한다. 도시·농어촌 외 시급 키가 있으면 수정 차단. 수정 후 정책 검사를 다시 하고 미리보기를 재사용하지 않는다. 정책 만들기 화면도 시급 두 칸으로 바꿨고 CLI·Tk 의 `rates_text` 경로는 유지. JSON 스키마·Adapter·Validator·Writer·safe_save·convert **무변경**. 합성 데이터 자동 테스트와 macOS offscreen 캡처로만 확인, **Windows 실행·CI·실제 원본의 괄호 값 일치(OPEN M32) 미검증** |
| 재단 원본 시트 자동 탐색(`feat/source-sheet-detection`, 구현만·미커밋) | 대청교·AI·다문화 Adapter 의 고정 시트명 검사(`SHEET_MISSING`)를 없애고 `adapters/sheets.py` 로 대체: 필수 머리글의 값·위치와 병합 구조가 모두 일치하는 시트가 정확히 1개일 때만 사용, 없으면 차단(후보가 하나뿐이면 기존 `LAYOUT_*` 위치 오류, 여럿이면 `SHEET_NO_MATCH`), 2개 이상이면 `SHEET_AMBIGUOUS` 로 차단. 숨김 시트도 후보이고 차트 시트는 후보가 아니다. 열 위치·정책 계산·Validator·Writer·safe_save·출력 템플릿 계약 **무변경**. 합성 데이터 자동 테스트(골든 출력 동등 포함)와 macOS offscreen 으로만 확인, **Windows 실행·CI, 실제 재단 원본(시트명이 다른 실제 파일 포함) 미검증** |
| 시트별 파일 저장(`feat/split-output`, 구현만·미커밋) | 지급내역 확인 화면에서 '시트별 3개 파일'을 선택하면 저장 폴더 안 새 하위 폴더에 명단·WINS·WRIS 파일을 각각 만든다(기본은 통합, 은행코드 시트 제외). `io/safe_save.save_set` 이 임시 폴더에 3개를 쓰고 파일별·교차 재검증(`verify_split_set`)을 통과해야만 폴더째 공개하며 실패하면 아무 것도 남기지 않는다. 통합 모드와 Adapter·Validator·정책 계산은 **무변경**. 합성 데이터 자동 테스트와 macOS offscreen 으로만 확인, **Windows 실행·CI, 업로드 시스템의 단일 시트 파일 수용 여부, Tk·CLI(미적용) 미검증** |
| 공개 안전 체계 | 구현됨 (검사기, pre-commit 훅, `.gitignore`, 합성 데이터 생성기) |
| 불변조건 자동 테스트 | DI·FP 대부분이 합성 데이터에서 자동 테스트됨(§4). **실제 템플릿·실자료·Windows Excel·업로드 시스템은 미검증** |
| Windows Excel 실검증 | **미수행** |
| 개발 환경 | Python 3.13.3(목표 3.12 미설치), openpyxl 3.1.5, pytest 9.2.0 |

## 2. 구성요소별 구현 상태
| 구성요소 | 위치 | 상태 | 검증 |
|---|---|---|---|
| 설계 문서 | `docs/` | 작성됨 | 샘플 실측으로 갱신. 일부 미확정(§5) |
| 공개 안전 검사기 | `tools/safety/check_public_safety.py` | 구현됨 | pytest 9개 통과 |
| 패키지 골격 | `pyproject.toml`, `src/scholarship_payment/` | 구현됨 | 테스트가 `src`를 import해 실행 |
| 오류 객체 | `src/scholarship_payment/errors.py` | 구현됨 | 단위 테스트(값 비노출 포함) |
| 정규화 | `src/scholarship_payment/core/normalize.py` | 구현됨 | 단위 테스트, 변이 검사 |
| DaechungAdapter | `src/scholarship_payment/adapters/` | 구현됨 | 단위 테스트 38개, 변이 검사 16/16 |
| 원본 충실도 점검 | `tools/synthetic/check_fidelity.py` | 구현됨(**로컬 전용**, 실자료 필요) | 합성 입력과 실제 원본의 구조 서명이 일치(남은 차이는 자리표시 값의 형태뿐) |
| 공통 모델 | `src/scholarship_payment/models/payment.py` | 구현됨 | 단위 테스트, 변이 검사 |
| pre-commit 훅 | `tools/safety/hooks/pre-commit` | 설치됨(로컬 `core.hooksPath`) | 위반 파일 커밋 차단을 수동 시험 |
| 로컬 금지어 생성기 | `tools/safety/build_denylist.py` | 구현됨 | 자동 테스트 없음(🔶 수동 실행) |
| 합성 엑셀 생성기 | `tools/synthetic/make_synthetic.py` | 구현됨 | 생성물이 안전 검사 통과 |
| 합성 템플릿·fixture | `templates/`, `tests/fixtures/synthetic/` | 생성됨 | 안전 검사 통과 |
| 템플릿 분석·A/B 실험 | `tools/experiments/` | **탐색 스크립트**(회귀 테스트 아님) | 아래 §3 |
| 은행코드 표 | `core/bank_codes.py` | 구현됨 | 단위 테스트 17개 |
| Validator | `validation/validator.py` | 구현됨(업무 규칙은 임시, §7) | 단위 테스트 43개 |
| 출력 정책(합성 기본값) | `config/policy.py` | 구현됨(실제 값은 외부 주입 설계만) | Writer 테스트에서 사용 |
| 방식 B TemplateWriter | `writers/template_writer.py` | 구현됨 | 단위 테스트(N=1/2/32/45/70/120/1000, 서식·값 비교) |
| 출력 재검증 | `writers/output_check.py` | 구현됨 | 단위 테스트 23개 |
| 안전 저장(무덮어쓰기) | `io/safe_save.py` | 구현됨 | 단위 테스트 8개 |
| 변환 오케스트레이션·명령줄 | `app/convert.py`, `__main__.py` | 구현됨 | 종단 테스트(성공·단계별 실패·CLI) |

## 3. 실제 검증 결과 (2026-11-03 실행, 단위 테스트 수는 2026-11-04 재실행)
| 검증 | 명령 | 결과 |
|---|---|---|
| 단위 테스트 | `.venv/bin/python -m pytest -q tests` | **561 passed** (2026-11-04 재실행; 이전 452 + 정책 빌더·기본 경로·다문화 Adapter 등) |
| 변이 검사(스크래치 복사본에서 일부러 망가뜨림) | 모델·정규화 11 + Adapter 16 + 신규 모듈 30가지 결함 주입 | 전부 탐지(신규 30건 중 2건은 첫 시도에서 생존: 하나는 변이 작성 오류, 하나는 셀 타입 검사 테스트 부재 → 테스트 추가 후 탐지) |
| 공개 안전 검사(작업트리) | `check_public_safety.py --worktree` | 통과 (65개 파일, 로컬 금지어 적용) |
| **로컬 스모크(실제 원본 + 실제 템플릿, 2026-11-03)** | 합성 정책 + 템플릿에서 읽은 제외 시트·WRIS 머리글을 임시 주입해 실행(출력은 즉시 삭제, 값 미출력) | ① 기본(합성) 정책으로는 `TEMPLATE_LAYOUT`(예상된 차단: 실제 이력 시트 이름·WRIS 머리글이 합성과 다름) ② 임시 주입 정책으로는 **변환 성공·출력 재검증 통과, Adapter 경고 0** ③ 실제 템플릿 대비 스타일 불일치 0셀(명단·WINS·WRIS), 병합·열 너비 동일, 수식 0. 실제 템플릿의 조건부 서식은 시트당 다수 조각이었고 출력에서는 시트당 1규칙으로 합쳐짐(M11) |
| 변이 검사(정책 코드) | 정책 로더·CLI 결함 13가지 주입 | 전부 탐지(1건은 첫 시도에서 생존: 잘못된 정책 파일이 합성 정책으로 폴백하는 결함 → 테스트 추가 후 탐지) |
| 로컬: 실제 템플릿으로 정책 초안 생성 | `tools/policy/derive_policy.py <템플릿> private/policy.local.json` | 성공(머리글·제외 시트 읽음, 상수 5개는 자리표시자로 남음, 파일은 git 무시 확인) |
| 종단 시연(합성 입력 45명) | `python -m scholarship_payment convert --program daechung --input … --out-dir …` | 종료 코드 0, 출력 폴더에 xlsx 1개, 출력 재검증 통과 |
| A/B 실험, 합성 템플릿 | `tools/experiments/exp.py templates/synthetic_payment_template.xlsx …` | 아래 표 |

데이터 행 스타일 불일치 셀 수(분모는 비교 셀 수):

| N | 방식 A 명단 | 방식 A WINS | 방식 A WRIS | 방식 B (명단/WINS/WRIS) |
|---|---|---|---|---|
| 1 | 0/17 | 0/9 | 0/10 | 0 / 0 / 0 |
| 32 | 0/544 | 0/288 | 0/320 | 0 / 0 / 0 |
| 45 | 0/765 | 0/405 | 0/450 | 0 / 0 / 0 |
| 70 | 425/1190 | 225/630 | 250/700 | 0 / 0 / 0 |
| 120 | 1275/2040 | 675/1080 | 750/1200 | 0 / 0 / 0 |

방식 B는 모든 N에서 합계 행 스타일 일치, 합계 행 아래 잔여 서식 행 0, 명단↔WINS↔WRIS 교차 일치 통과. 이 결과는 합성 템플릿에서 얻었고, **실제 양식에서의 동일성은 Windows Excel로 확인되지 않았다.**
(실제 마스킹 샘플로 한 이전 실험은 구조 지표만 `TEMPLATE-ANALYSIS.md` §9에 기록했고 결론은 같다. 합성 템플릿과 수치가 조금 다르다: 방식 A, N=70 명단 불일치 425셀(합성) vs 456셀(실제 샘플).)

## 3-1. 사용자 실파일 확인 (2026-12-07, 브랜치 `claude/quirky-maxwell-07vveb`의 Actions 빌드 `47c4f12`)
사용자가 Windows 에서 다문화 실제 원본으로 확인했고 아래 셋 모두 통과라고 답했다. 확인 방법은 사용자 직접 실행이며 이 저장소에는 실제 값을 두지 않는다.
- 괄호 없는 `사전연수` 행의 시급 승계(OPEN-QUESTIONS M33): 통과
- 이름 정렬 표시(`성명▲`)가 붙은 머리글 허용(M34): 통과
- 생성 결과(명단·WINS·WRIS)의 시급·금액·시간 일치: 통과
**미확인**: 대청교·AI 원본에서의 확인, 사전연수 행이 첫 행인 경우를 확인했는지(사용자 답변에 세부 없음), 학교 PC·SmartScreen, 사용자가 쓴 Windows Excel 외 환경. M33 의 '첫 행이면 아래 행에서 승계' 해석은 사용자 재확인 대기.

## 4. 불변조건·합격 기준 충족 현황
`VALIDATION-AND-TESTS.md`의 기준 번호 기준.
| 구분 | 자동 테스트 | 탐색 스크립트로만 측정 | 미구현 | 수동(Windows Excel 등) |
|---|---|---|---|---|
| DI-01~15 (데이터 정합성) | DI-01~12·13·14·15 (합성 데이터, 출력 재로드 교차 포함). DI-13은 오류·repr·CLI 출력, 로그/진단 파일은 만들지 않음 | - | - | 실제 파일·업로드 시스템 |
| FP-01~12 (서식 보존) | 합성 템플릿 기준 N=1~1000 (FP-11 패키지 파트 diff는 제외) | FP-11, FP-14(실험 스크립트) | - | - |
| FP-13 (Excel 열기·재계산·인쇄) | - | - | - | **미검증** |
→ 합성 템플릿에 대한 DI/FP 회귀 보호는 갖췄다. **실제 양식은 합성 템플릿과 구조가 같다는 보장이 없고**(스타일 시그니처 비교는 합성 기준), Windows Excel(FP-13)·업로드(H1/H2)는 미검증이다.

## 5. 자동으로 검증할 수 없는 항목 (수동·외부 확인 필요)
| 항목 | 이유 | 영향 |
|---|---|---|
| Excel 열기 시 복구 경고, 수식 재계산, 인쇄 미리보기 | 개발 환경에 Excel/LibreOffice 없음 | 서식 보존 최종 확정 불가 |
| WINS·WRIS 값 기록본의 전산 업로드 수용 | 외부 업로드 시스템 | 출력 형식 확정 불가 (OPEN H1/H2) |
| 다른 월·다른 사업에서 양식 동일성 | 샘플 1개월분, 대청교뿐 | Adapter 일반화 불가 (OPEN H4) |
| 이름·기관명 같은 자연어 값의 공개 안전성 | 검사기는 로컬 금지어에 의존 | 커밋 전 육안 검토 필요 |
| Windows 10/11 실행·EXE·학교 PC 보안정책 | 미착수 | 배포 가능성 미확인 |

## 6. 열린 결정 (사용자 판단 필요, 상세는 `OPEN-QUESTIONS.md`)
H1 WINS/WRIS 값 vs 수식 · H2 출력 학번 셀 타입 · H3 사업별 상수 · H4 다문화·AI멘토링 샘플 · H5 중복 학번·0원·취소 처리 · H6 합성 템플릿 공개 수준 · 그 외 M·L 항목.

## 7. 발견된 위험
- 로컬 `core.hooksPath` 설정과 `.safety/denylist.local.txt`는 **이 PC에만** 있다. 다른 PC에서는 훅 설치와 금지어 재생성이 필요하다. 훅은 `--no-verify`로 우회된다.
- 목표 Python 3.12가 아닌 3.13.3으로 개발 중이다(PyInstaller 호환은 빌드 단계에서 확인).
- **Adapter는 합성 입력으로만 검증했다.** 실제 다운로드 원본과의 구조 일치는 충실도 점검 도구로 확인했지만, 실제 파일에 Adapter를 실행한 결과는 확인하지 않았다(로컬 수동 스모크는 사용자 요청 시).
- 원본의 헤더 문구·병합이 한 칸이라도 바뀌면 Adapter는 전부 차단한다(공백 차이만 허용). 재단이 양식을 바꾸면 사용할 수 없다(OPEN M16).
- `tools/experiments/exp.py`는 템플릿의 시트명·행 번호(5, 50)에 의존한다.
- **3단계 규칙(M18·M19·M20은 2026-11-03 확정, M17·M21 확인 필요)**: 중복 학번 BLOCK · 금액 ≤ 0 BLOCK · 명단 `N/O` 은행코드 값 기록 · 기준일 = 작성일(확정)  · 출력 파일명/접미 · 은행코드 셀 타입 유지.
- **실제 템플릿**: 자동 테스트는 합성 템플릿으로만 한다. 로컬 스모크에서 실제 템플릿은 정책(제외 시트 이름, WRIS 머리글)을 맞추면 통과했다(위 표). 정책이 다르면 `TEMPLATE_LAYOUT`으로 차단되며 의도된 동작이다. 실제 머리글·상수는 외부 설정으로 주입해야 하지만 **주입 파일 형식은 아직 없다**(`OutputPolicy` 객체까지만).
- 출력 xlsx는 openpyxl이 쓴다: `printerSettings`·`calcChain`·수식 캐시 소실(FP-11 허용 손실). 조건부 서식은 템플릿에 있는 시트에서만 단일 범위 규칙으로 재작성하며 없는 시트에는 만들지 않는다.
- **임시 규칙(사용자 확인 필요)**: ① 계좌번호가 숫자 셀이면 BLOCK(선행 0·하이픈 검증 불가) ② 시간 표기는 `N시간`/`N시간M분`(M 0~59, 공백·소수 불허)만 허용 ③ 금액 문자열은 숫자만 허용(쉼표·부호 불허). 실제 데이터에서 이 표기가 아닌 값이 나오면 차단된다 — `OPEN-QUESTIONS.md` M12~M14.

- **정책 파일 수정의 한계**: 마지막 SHA-256 확인과 `os.replace` 사이의 극히 짧은 경합은 완전히 막지 못한다(파일 잠금을 쓰지 않는다). 강제 종료 시 `.policy-edit-*.tmp`·`.policy-backup-*.tmp` 가 남을 수 있고 자동 정리하지 않는다. 교체 단계에서 실패하면 그 직전에 만든 완전한 백업이 남는다(백업은 자동 삭제하지 않는다). 학교 PC의 권한·파일 잠금 환경(Excel·백신이 파일을 잡고 있는 경우 등)에서의 동작은 미검증이다.

## 8. 문서 정합성 메모 (2026-11-02 점검)
- `FIRST-PROMPT.md`의 "이번 요청은 설계만"은 **시작 시점의 범위**다. 현재 범위는 `CLAUDE.md` §6(구현은 명시 승인 후)이 정한다.
- `REQUIREMENTS.md` §4의 "마스킹 지급명단을 기준 템플릿으로 사용"은 공개 저장소 정책과 충돌한다 → `PUBLIC-SAFETY.md` §5에 따라 **공개 저장소에는 합성 템플릿만 두고 실제 템플릿은 비공개 주입**으로 해석한다(요구사항 문장은 변경하지 않고 주석으로 연결).
- 이전 `VALIDATION-AND-TESTS.md`의 "마스킹 예시를 검토 후 저장소에 포함" 문구는 삭제했다(커밋 금지로 통일).

## 9. 다음 단계 후보 (사용자 승인 필요)
0. **Phase 5-A 마무리**: 미커밋 변경의 커밋·푸시 → `build-windows.yml` Windows CI 실행(워크플로 개편은 Windows에서 한 번도 실행되지 않음) → PR 생성(병합은 사용자). 이후 Phase 5-B 학교 PC UAT(`docs/UAT-CHECKLIST.md`)는 사용자가 직접 수행. 2026-11-05 로컬 전체 테스트와 공개 안전 검사(작업트리)는 통과했다. Windows CI 는 처음 두 번 실패(테스트의 설치 가정, PyInstaller 버전 파일 경로)해 수정했고, 세 번째 실행(42019808998)에서 두 잡 모두 성공했다. 이는 합성 데이터 기준 CI 통과일 뿐 학교 PC·Windows Excel·UAT 는 미수행이다.
1. **사용자 작업**: `private/policy.local.json`의 자리표시자 5개(제목, 근로구분명, 구분코드 2종, 적요)를 채운 뒤 실제 파일로 `--policy` 변환을 실행한다(오류 코드·건수만 확인 가능). 이 값들은 추정하지 않는다(H3).
2. 블로커 해소: Windows Excel에서 출력 열기(FP-13), 업로드 호환성(H1/H2), 정책 결정(H3·H5, M17~M21).
3. 비공개 설정(실제 머리글·상수) 주입 형식 설계, 이후 Tkinter GUI·PyInstaller·Actions(각각 승인 필요).
4. 이번 변경의 커밋·PR은 사용자 요청 시 진행.
