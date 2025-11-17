# Neovim 키맵 정리

## 기본 설정
- **Leader 키**: `Space`

---

## 일반 키맵

| 키 | 모드 | 기능 |
|---|---|---|
| `jk` | Insert | Insert 모드 종료 |
| `<leader>nh` | Normal | 검색 하이라이트 제거 |
| `<leader>+` | Normal | 숫자 증가 |
| `<leader>-` | Normal | 숫자 감소 |

---

## 윈도우 관리

| 키 | 기능 |
|---|---|
| `<leader>sv` | 세로 분할 |
| `<leader>sh` | 가로 분할 |
| `<leader>se` | 분할 창 크기 균등하게 |
| `<leader>sx` | 현재 분할 창 닫기 |
| `<leader>sm` | 분할 창 최대화/최소화 토글 |

---

## 탭 관리

| 키 | 기능 |
|---|---|
| `<leader>to` | 새 탭 열기 |
| `<leader>tx` | 현재 탭 닫기 |
| `<leader>tn` | 다음 탭으로 이동 |
| `<leader>tp` | 이전 탭으로 이동 |
| `<leader>tf` | 현재 버퍼를 새 탭에서 열기 |

---

## 파일 탐색기 (NvimTree)

| 키 | 기능 |
|---|---|
| `<leader>ee` | 파일 탐색기 토글 |
| `<leader>ef` | 현재 파일에서 탐색기 토글 |
| `<leader>ec` | 파일 탐색기 접기 |
| `<leader>er` | 파일 탐색기 새로고침 |

---

## Fuzzy Finder (Telescope)

| 키 | 기능 |
|---|---|
| `<leader>ff` | 파일 찾기 |
| `<leader>fr` | 최근 파일 찾기 |
| `<leader>fs` | 문자열 검색 (live grep) |
| `<leader>fc` | 커서 아래 문자열 검색 |
| `<leader>ft` | TODO 주석 찾기 |

### Telescope 내부 키맵 (Insert 모드)
| 키 | 기능 |
|---|---|
| `<C-k>` | 이전 결과로 이동 |
| `<C-j>` | 다음 결과로 이동 |
| `<C-q>` | Quickfix 리스트로 전송 |

---

## LSP 기능

| 키 | 모드 | 기능 |
|---|---|---|
| `gR` | Normal | LSP 참조 표시 |
| `gD` | Normal | 선언으로 이동 |
| `gd` | Normal | 정의 표시 |
| `gi` | Normal | 구현 표시 |
| `gt` | Normal | 타입 정의 표시 |
| `<leader>ca` | Normal/Visual | 코드 액션 |
| `<leader>rn` | Normal | 스마트 이름 변경 |
| `<leader>D` | Normal | 버퍼 진단 표시 |
| `<leader>d` | Normal | 라인 진단 표시 |
| `[d` | Normal | 이전 진단으로 이동 |
| `]d` | Normal | 다음 진단으로 이동 |
| `K` | Normal | 커서 아래 문서 표시 |
| `<leader>rs` | Normal | LSP 재시작 |

---

## Trouble (진단 리스트)

| 키 | 기능 |
|---|---|
| `<leader>xw` | Workspace 진단 토글 |
| `<leader>xd` | Document 진단 토글 |
| `<leader>xq` | Quickfix 리스트 토글 |
| `<leader>xl` | Location 리스트 토글 |
| `<leader>xt` | TODO 리스트 토글 |

---

## TODO 주석 네비게이션

| 키 | 기능 |
|---|---|
| `]t` | 다음 TODO 주석으로 이동 |
| `[t` | 이전 TODO 주석으로 이동 |

---

## Substitute (치환)

| 키 | 모드 | 기능 |
|---|---|---|
| `s` | Normal | 모션으로 치환 |
| `ss` | Normal | 라인 치환 |
| `S` | Normal | 라인 끝까지 치환 |
| `s` | Visual | 비주얼 선택 영역 치환 |
