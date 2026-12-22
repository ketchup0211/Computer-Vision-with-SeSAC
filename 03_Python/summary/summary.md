# Python 프로그래밍 및 데이터 처리 기초

> 작성: 이참 ([@ketchup0211](https://github.com/ketchup0211))
> SeSAC 의료데이터 기반 AI·Computer Vision 개발자 양성과정 · Python 파트 (2026.12.22 ~ 2027.01.06)

---

## Day 01. Python과 첫 만남

> 작성일: 2026년 12월 22일

### 1. 오늘 배운 내용

- Python의 특징: 인터프리터 언어, 라이브러리 생태계, AI 개발에 Python을 쓰는 이유
- 의료 분야에서의 Python 활용 사례
- 개발 환경: IDE 비교, Google Colab과 런타임, `.py`와 `.ipynb`
- `print`(sep·end), 이스케이프 문자, 주석과 들여쓰기, PEP 8
- 에러 메시지 읽기: `SyntaxError`, `NameError`, `IndentationError`
- 변수: 할당과 재할당, 이름 규칙과 표기법, 여러 변수 할당과 swap

![의료 AI를 만드는 흐름](./images/medical_ai_flow.png)

### 2. 핵심 개념

| 개념 | 뜻 |
| --- | --- |
| 인터프리터 언어 | 코드를 한 줄씩 읽고 바로 실행한다. 고치며 실험하기 좋다 (Python, JavaScript) |
| 컴파일러 언어 | 코드 전체를 기계어로 번역한 뒤 실행한다. 빠르지만 고치면 다시 번역해야 한다 (C, C++) |
| 라이브러리 | 다른 사람이 미리 만들어 둔 코드 모음 (NumPy, Pandas, OpenCV, PyTorch 등) |
| 런타임 | 코드가 실제로 돌아가는 실행 환경. Colab에서는 구글 서버의 가상 컴퓨터를 빌려 쓴다 |
| REPL | Read-Eval-Print Loop. 읽고, 실행하고, 출력하고, 반복한다. 노트북 셀이 동작하는 방식 |
| 변수 | 값에 붙이는 이름표. `=`는 '같다'가 아니라 오른쪽 값을 왼쪽 이름에 넣는다는 뜻 |
| PEP 8 | Python 공식 스타일 가이드. 들여쓰기 4칸, 연산자 양옆 공백, 이름 표기법 등 |

![인터프리터 언어와 컴파일러 언어](./images/interpreter_compiler.png)

![변수는 값에 붙이는 이름표](./images/variable_name_tag.png)

| 대상 | 표기법 | 예 |
| --- | --- | --- |
| 변수, 함수 | snake_case | `heart_rate` |
| 상수 | UPPER_SNAKE_CASE | `MAX_DAILY_DOSES` |
| 클래스 | PascalCase | `PatientRecord` |

### 3. 실습 내용

**수업 실습** · [Python_Day1_실습.ipynb](../practice/Python_Day1_실습.ipynb)

| 실습 | 내용 |
| --- | --- |
| 1-1 따라 쳐 보기 | 복사 없이 직접 타이핑하며 `print`, `sep`, `end`, 사칙연산, 이스케이프 문자 실행 |
| 1-2 에러 고치기 | 에러 6개를 메시지부터 읽고 수정 (닫는 따옴표, `Print`·`pirnt` 오타, 전각 따옴표 `“ ”`, 불필요한 들여쓰기, 빠진 쉼표) |
| 1-3 ~ 1-4 변수 만들기·바꾸기 | 환자 이름·나이·체온 저장, `age = age + 1` 재할당 |
| 1-5 변수로 계산하기 | 하루 물 섭취량, BMI, 평균 걸음 수 |
| 1-6 올바른 변수 이름 고르기 | `2nd_day`, `body-weight`, `for`는 쓸 수 없는 이름 |
| 1-7 여러 변수 다루기 | 한 줄 할당, swap, 상자 부피 계산 |
| 종합 실습 | 환자 접수 카드 출력, 본인부담률로 진료비 나누기 |
| 의료 영상 맛보기 | 0과 255로 만든 7×7 숫자 표를 `plt.imshow`로 그려 하트 모양 확인 |

**과제** · [Python_Day1_과제.ipynb](../assignment/Python_Day1_과제.ipynb)

의료 상황을 배경으로 `print`와 변수를 연습하는 12문제를 풀었습니다.

| 과제 | 쓴 문법 |
| --- | --- |
| 1-1 ~ 1-3 복약 안내·복용 종료일·예방접종 안내문 출력 | `print`, `sep="-"`, `\n`, `\t` |
| 1-4 주석 달기 | `#` |
| 1-5 ~ 1-6 에러 고치기 | `SyntaxError`(닫는 따옴표), `NameError`(변수 이름 오타) |
| 1-7 ~ 1-8 혈압 기록, 혈당 다시 기록 | 변수 저장, 재할당 `x = x - 15` |
| 1-9 변수 이름 짓기 | snake_case, UPPER_SNAKE_CASE |
| 1-10 ~ 1-12 여러 변수 다루기 | 다중 할당, `a = b = 0`, swap `a, b = b, a` |

### 4. 새롭게 알게 된 점

- Python은 느린 편이지만, 무거운 계산은 NumPy나 PyTorch 내부의 C/C++·CUDA 코드가 맡고
  Python은 계산 순서를 지휘하기 때문에 AI 개발에 쓸 수 있습니다.
- Colab에서 처음 실행한 셀만 느린 것은 구글 서버에서 런타임을 새로 빌려 오기 때문입니다.
  연결이 끊겨 런타임이 반납되면 변수와 올린 파일이 사라지므로, 셀을 위에서부터 다시 실행해야 합니다.

![Colab 런타임](./images/colab_runtime.png)

- `print`에는 기본값 `sep=" "`, `end="\n"`이 들어 있어서 값 사이에 공백이, 끝에 줄바꿈이 자동으로 붙습니다.
- 에러 메시지는 맨 아래 줄부터 읽습니다. 마지막 줄에 에러 종류와 이유가 있습니다.
- 이미지도 숫자 표입니다. 512×512 컬러 사진은 512 × 512 × 3개의 숫자이고,
  OpenCV로 읽으면 오늘 배운 여러 변수 할당으로 `h, w, c = img.shape`처럼 크기를 한 번에 받습니다.

### 5. 어려웠던 점

- VS Code에서 Colab 런타임을 연결하려고 로그인하던 중 오류가 났고, 몇 번 다시 시도해 연결했습니다.
- 이어서 실행 중인 것이 너무 많다는 안내가 떴는데, 직전에 웹에서 시험 삼아 켜 둔 런타임이 남아 있었습니다.
  이를 종료한 뒤 정상적으로 진행했고, 노트북(세션) 하나가 런타임 하나를 차지하니
  쓰지 않는 세션은 닫아야 한다는 것을 알게 됐습니다.

### 6. 추가로 공부할 내용

- 의료 영상 전용 라이브러리: `pydicom`(DICOM 파일 읽기), MONAI(PyTorch 기반 의료 영상 딥러닝)
- `.py` 파일 안에서 `# %%`로 셀을 나눠 노트북처럼 실행하는 방법 (VS Code Interactive Window)

### 7. 직접 정리한 내용 (Notion)

- [Python Day 1 · Python과 첫 만남](https://app.notion.com/p/43e090237aeb81d482a7f40cb3cb487a)

---

## 참고 자료

- 새싹(SeSAC) 12월 22일 「Python Day 1 · Python과 첫 만남」 강의
- [PEP 8 – Style Guide for Python Code](https://peps.python.org/pep-0008/)
- 수업에서 추천받은 연습 사이트: [위키독스 001 ~ 010](https://wikidocs.net/7014), [프로그래머스 코딩테스트 입문](https://school.programmers.co.kr/learn/challenges/beginner?order=acceptance_desc)
