# TES 구구단 🧮

TES 학원 원생들을 위한 **구구단 암기 및 연산 훈련 앱**입니다.

## 기능 (Features)
- **플래시카드 모드**: 타이머 압박 없이 백색 배경에서 구구단 식을 보며 답을 입력하고 외우는 모드.
- **게임 모드 (산성비)**: 하늘에서 내려오는 구구단 문제를 시간 내에 맞추는 게임 모드.
- **관리자 페이지**: 선생님이 학생들의 테스트 결과를 실시간으로 확인하고 취약 유형을 분석하는 대시보드.
- **Supabase 연동**: 학생들의 결과(정답/오답, 콤보, 점수)를 클라우드 데이터베이스에 실시간으로 기록.

## 기술 스택 (Tech Stack)
- **프론트엔드**: React, TypeScript, Vite, TailwindCSS
- **데이터베이스/백엔드**: Supabase (PostgreSQL)
- **상태 관리**: Zustand

## 로컬 실행 방법 (Run Locally)
```bash
# 의존성 설치
npm install

# 개발 서버 실행
npm run dev
```

## 개발 기여

**[maji-tenshi](https://github.com/maji-tenshi)**

단별 문제와 플래시카드를 만들고, 학생의 응시 결과를 반별로 확인하는 선생님 화면을 개발했습니다.

[구구단 문제](src/data/gugudanData.ts) · [반별 성적](src/components/screens/admin/MathAdminPage.tsx)
