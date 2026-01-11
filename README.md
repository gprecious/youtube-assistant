# YouTube Assistant

유튜브 영상 제작 도우미 Claude Code 플러그인.

## 개요

스크립트를 분석하고 첨삭하여 더 나은 유튜브 영상을 만들도록 돕는 플러그인입니다.
Main Orchestrator 중심의 서브에이전트 오케스트레이션 패턴을 사용합니다.

## 기능

- **스크립트 분석**: 톤앤매너, 구조, 문제점 파악
- **트렌드 분석**: 유튜브 트렌드 및 키워드 검색
- **유사 영상 분석**: 참고할 내용 및 차별화 포인트
- **스크립트 첨삭**: 논리 비약 수정, 후킹 강화, 텐션 관리
- **시청자 관점 검토**: 다중 페르소나 기반 이탈 포인트 분석
- **제목/썸네일 추천**: 트렌드 기반 추천
- **음악 추천**: Epidemic Sound 기반 구간별 배경음악

## 설치

```bash
# gprecious-marketplace에서 설치
claude /install youtube-assistant@gprecious-marketplace
```

## 사용법

```bash
# 스크립트 파일 경로로 실행
/youtube ~/Documents/scripts/my-video.md

# 스크립트 내용 직접 입력
/youtube "스크립트 내용..."
```

## 아키텍처

```
┌─────────────────────────┐
│   Main Orchestrator     │
│  (지휘/검토/적용결정)    │
└───────────┬─────────────┘
            │
┌───────────┼───────────┐
│           │           │
▼           ▼           ▼
web-searcher  video-researcher  script-analyzer
(트렌드 검색)  (유사 영상 분석)   (스크립트 분석)
            │
            ▼
      script-writer
    (스크립트 첨삭)
            │
            ▼
      viewer-critic × 3
  (다중 페르소나 시청자 검토)
            │
            ▼
      music-curator
    (Epidemic Sound 추천)
            │
            ▼
         oracle
    (복잡한 결정 자문)
```

## 에이전트 목록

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

## 핵심 원칙

### 1. Orchestrator 패턴
- main-orchestrator는 직접 작업하지 않음
- 모든 작업은 서브에이전트에 위임
- 결과 검증 필수 ("서브에이전트는 거짓말한다")

### 2. 병렬 실행
- web-searcher, video-researcher, script-analyzer 동시 실행
- viewer-critic 3개 페르소나 동시 실행

### 3. 하몬 스토리 서클
- 8단계 스토리 구조 적용
- 유튜브 영상에 맞게 축약/변형

### 4. Wisdom 파일
- 세션 간 학습 내용 저장
- 사용자 톤앤매너 프로파일 유지

## 폴더 구조

```
youtube-assistant/
├── .claude-plugin/
│   └── plugin.json
├── agents/
│   ├── main-orchestrator.md
│   ├── oracle.md
│   ├── web-searcher.md
│   ├── video-researcher.md
│   ├── script-analyzer.md
│   ├── script-writer.md
│   ├── viewer-critic.md
│   └── music-curator.md
├── commands/
│   └── youtube.md
├── skills/
│   └── youtube-production/
│       └── references/
│           ├── harmon-circle.md
│           ├── hooking-patterns.md
│           └── tension-management.md
├── wisdom/
│   └── wisdom.md
└── README.md
```

## 참고 문서

- `skills/youtube-production/references/harmon-circle.md` - 하몬 스토리 서클 8단계
- `skills/youtube-production/references/hooking-patterns.md` - 후킹 패턴 모음
- `skills/youtube-production/references/tension-management.md` - 텐션 관리 기법

## 라이센스

MIT License

## 작성자

gprecious (gprecious@users.noreply.github.com)
