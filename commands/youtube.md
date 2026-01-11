---
name: youtube
description: 유튜브 영상 제작 도우미. 스크립트 분석, 첨삭, 제목/음악 추천.
---

# /youtube - 유튜브 영상 제작 도우미

스크립트를 분석하고 첨삭하여 더 나은 유튜브 영상을 만들도록 돕습니다.

## 사용법

```
/youtube [스크립트 경로]
/youtube "스크립트 내용을 직접 입력"
```

## 실행 워크플로우

이 커맨드는 Main Orchestrator 중심의 서브에이전트 오케스트레이션 패턴을 사용합니다.

### Phase 1: 초기화
1. wisdom.md 로드 (이전 세션 학습 내용)
2. 스크립트 경로/내용 확인

### Phase 2: 병렬 분석 (3개 에이전트 동시)
```
[병렬 실행 - run_in_background=true]
├── web-searcher: 트렌드 검색
├── video-researcher: 유사 영상 분석
└── script-analyzer: 스크립트 분석
```

### Phase 3: 결과 검토 (main-orchestrator)
- 분석 결과 검증
- 불확실한 부분 → oracle 자문
- script-writer에게 작업 지시

### Phase 4: 스크립트 첨삭 (script-writer)
- 분석 결과 + 트렌드 반영
- 논리 비약 수정, 후킹 강화, 텐션 개선
- 제목 후보 생성

### Phase 5: 시청자 검토 (viewer-critic 다중 페르소나)
```
[병렬 실행 - 3개 페르소나 동시]
├── viewer-critic (impatient): 인내심 없는 시청자
├── viewer-critic (skeptical): 논리 중시 시청자
└── viewer-critic (casual): 가벼운 시청자
```

### Phase 6: 음악 추천 (music-curator)
- Epidemic Sound 기반 구간별 음악 추천

### Phase 7: 최종 통합 (main-orchestrator)
- 모든 결과 검토 및 통합
- 필요시 추가 수정 지시
- wisdom.md 업데이트

### Phase 8: 결과 제시
최종 결과물:
- 수정된 스크립트 (원본 대비 변경점 표시)
- 제목 후보 3~5개 (추천 순위 포함)
- 썸네일 스타일 추천
- 구간별 음악 추천 (Epidemic Sound)
- 주요 변경 사항 요약

## 핵심 원칙

### Orchestrator 원칙
- main-orchestrator는 직접 작업하지 않음
- 모든 작업은 서브에이전트에 위임
- 결과 검증 필수 ("서브에이전트는 거짓말한다")

### 톤앤매너 유지
- 사용자의 고유한 문체 존중
- 과도한 수정 지양
- 자연스러운 개선

### 하몬 스토리 서클 적용
- 모든 8단계를 다 사용할 필요 없음
- 시청자 몰입을 위한 핵심 단계 활용
- 유튜브 영상에 맞게 변형

## 서브에이전트 목록

| 에이전트 | 역할 | 모델 |
|----------|------|------|
| main-orchestrator | 지휘/검토/결정 | opus |
| oracle | 전문가 자문 | opus |
| web-searcher | 트렌드 검색 | haiku |
| video-researcher | 유사 영상 분석 | sonnet |
| script-analyzer | 스크립트 분석 | sonnet |
| script-writer | 스크립트 첨삭 | sonnet |
| viewer-critic | 시청자 관점 검토 | sonnet |
| music-curator | 음악 추천 | haiku |

## 참고 문서

- `skills/youtube-production/references/harmon-circle.md` - 하몬 스토리 서클 상세
- `skills/youtube-production/references/hooking-patterns.md` - 후킹 패턴 모음
- `skills/youtube-production/references/tension-management.md` - 텐션 관리 기법

## 예시

```
> /youtube ~/Documents/scripts/my-video.md

[Phase 1] 초기화 중...
[Phase 2] 분석 중... (web-searcher, video-researcher, script-analyzer 병렬 실행)
[Phase 3] 결과 검토 중...
[Phase 4] 스크립트 첨삭 중...
[Phase 5] 시청자 관점 검토 중... (3개 페르소나 병렬)
[Phase 6] 음악 추천 중...
[Phase 7] 최종 통합 중...

=== 결과 ===

📝 수정된 스크립트
[변경점이 표시된 스크립트]

📌 제목 후보
1. [추천 제목 1] - 추천 이유
2. [추천 제목 2] - 추천 이유
3. [추천 제목 3] - 추천 이유

🎨 썸네일 추천
- 스타일: [추천 스타일]
- 텍스트: [3단어 이하]
- 색상: [색상 조합]

🎵 음악 추천 (Epidemic Sound)
- 인트로: [트랙명] - [URL]
- 본문: [트랙명] - [URL]
- 클라이맥스: [트랙명] - [URL]
- 아웃트로: [트랙명] - [URL]

📊 주요 변경 사항
- [변경 1]
- [변경 2]
- [변경 3]
```
