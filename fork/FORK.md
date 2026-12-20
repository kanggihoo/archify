# 이 fork의 운영 지침

이 문서는 `tt-a1i/archify`를 fork해서 `custom` branch에서 고쳐 쓰는 방법을 적는다. 원본 레포의 문서가 아니고, 원본에 PR을 올리지 않는 것을 전제로 한다. 2026-11-18 작성, 2026-12-20 갱신. 기준 upstream commit `50e924bcf`(v3.4.0).

## 구조

- `origin`은 이 fork(`kanggihoo/archify`), `upstream`은 원본(`tt-a1i/archify`)이다.
- 작업은 `custom` branch에서 한다. `main`은 upstream을 따라가는 용도로만 둔다.
- `fork/`는 이 fork에만 있는 파일을 모은 폴더다. `prune.list`(지울 경로), `prune.mjs`(지우는 스크립트), `link-install.ps1`(junction 설치), `CHANGES.md`(변경 기록), 이 문서가 있다.
- 분석 기록은 `oss-analysis` 작업 공간의 `visualization/reports/archify/next.md` 5.7절에 있다.

## 우리가 바꾼 것

변경 항목, 쓰는 법, 바꾼 파일, 확인한 것, 한계는 [CHANGES.md](CHANGES.md)에 있다. 요약은 아래와 같다.

| ID | 변경 | 주요 파일 |
|---|---|---|
| C1 | `[라벨](page:파일.html)` 링크 | `archify/explainer/inline.mjs` |
| C2 | `@steps` detail의 `**라벨**` 행 렌더 | `archify/explainer/step-fields.mjs`(새 파일), `render.mjs`, `reader.css` |
| P1 | 안 쓰는 폴더 삭제 | `fork/prune.list` |

upstream이 C1, C2와 같은 부분을 고쳐 충돌하면 사람이 읽고 합쳐야 한다(아래 3번). 새 변경을 하면 `CHANGES.md`에 항목을 추가한다.

## 지운 것 (`fork/prune.list`)

`journal/`, `integrations/`, `community/`와, 이 폴더가 없으면 실패하는 `test/community-packages.test.mjs`, `scripts/check-community-packages.mjs`.

- 지운 이유: 이 fork의 용도(explainer 렌더 커스텀)에 쓰지 않는다.
- 일부러 남긴 것: `.agents/`와 `test/archify-tuning.test.mjs`(`test/skill-installation.test.mjs`와 `test/skill-metadata.test.mjs`가 `.agents/skills`를 읽는다), `.github/`(CI 정의를 읽는 테스트 6개가 의존한다), `docs/`(코드가 가장 많이 언급한다), `website/`, `LICENSE`, `LICENSE-MIT`, `NOTICE`, `THIRD_PARTY_NOTICES.md`(Apache-2.0 고지라 지우지 않는다).
- `website/test/`는 `community/`에 의존하므로 깨진다. 루트 `package.json`의 테스트 스크립트에는 `website`가 들어 있지 않아서 `npm test`에는 영향이 없다. website 테스트는 돌리지 않는다.

## upstream을 가져오는 방법

1. 변경 사항을 먼저 `commit`한다. working tree가 더러우면 merge를 시작하지 않는다.
2. 최신 main을 가져온다. 특정 릴리스에 맞출 때는 해당 태그만 가져와 병합한다. 예를 들어 v3.4.0은 `git fetch --no-tags upstream refs/tags/v3.4.0:refs/tags/v3.4.0` 후 `git merge v3.4.0`으로 반영한다.
   ```
   git fetch upstream
   git merge upstream/main
   ```
3. conflict가 나면 종류를 구분한다.

   | 상황 | 보이는 표시 | 처리 |
   |---|---|---|
   | 지운 경로를 upstream이 수정했다 | `deleted by us` / `CONFLICT (modify/delete)` | `node fork/prune.mjs`가 해당 경로를 지우고 해결한다 |
   | upstream이 지운 폴더 안에 새 파일을 추가했다 | 조용히 다시 생긴다 | 같은 `node fork/prune.mjs`로 다시 지운다 |
   | 우리가 고친 파일을 upstream도 고쳤다 | 파일 안에 `<<<<<<<` | 직접 합친다. 아래 4번을 본다 |
   | `pnpm-lock.yaml`, `archify/package-lock.json`, `archify/assets/template.html` 같은 생성 파일 | conflict | 원본 쪽을 받고 다시 생성한다(`pnpm install`, `pnpm --dir archify run generate:viewer`) |

4. `node fork/prune.mjs` 실행 후에도 `git status`에 conflict가 남아 있다면 그것은 진짜 코드 conflict다. `inline.mjs`, `render.mjs`, `reader.css`, `explainer-authoring.md`가 대상이다. 합칠 때 지킬 것은 아래 두 가지다.
   - `inline.mjs`의 `referenceFor`에 있는 `page:` 분기와 `renderInline`의 `page` 렌더 분기를 남긴다.
   - `render.mjs`의 `stepDetail` 호출과 `step-fields.mjs` import를 남긴다.
5. 끝나면 확인한다.
   ```
   node fork/prune.mjs --check        # 지운 경로가 다시 추적되는지 (exit 0이어야 한다)
   pnpm install --frozen-lockfile --ignore-scripts
   npm --prefix archify ci --ignore-scripts
   pnpm run test:generated
   node --test test/explainer-*.test.mjs
   node --test test/skill-installation.test.mjs test/skill-metadata.test.mjs
   pnpm run test:core
   git checkout -- pnpm-lock.yaml     # pnpm이 로컬에서 덧붙인 줄을 되돌린다
   ```

   마지막 `git checkout`은 `pnpm-lock.yaml`을 staged 상태(merge 결과)로 되돌린다.
6. 통과하면 `commit`한다.

## 설치 (AI가 이 fork를 쓰게 하는 방법)

AI는 `~/.agents/skills/archify`(`~/.claude/skills/archify`는 그 링크)를 읽고 그 안의 CLI로 렌더한다. 이 위치를 아래 둘 중 하나로 채운다. 설치와 교체는 사용자가 요청할 때만 한다(루트 `AGENTS.md`).

**방법 1. GitHub의 `custom` branch에서 `npx skills`로 설치**

```
npx skills add https://github.com/kanggihoo/archify/tree/custom/archify -g
```

- push한 commit의 snapshot이 설치된다. 고친 내용이 AI에 닿으려면 `git push origin custom` 후 `npx skills update archify`가 필요하다.
- 고치다 만 상태가 AI에 새지 않는다.
- 설치 전에 `npx -y skills add <같은 URL> --list --full-depth`로 skill이 정확히 하나(`archify`)인지 확인한다(루트 `AGENTS.md` 규칙).
- `npx skills update`가 `custom` branch를 따라가는지는 확인하지 않았다.
- 이미 `~/.agents/skills/archify`가 junction이면 먼저 `pwsh fork/link-install.ps1 uninstall`로 연결을 지운다.

**방법 2. junction으로 이 checkout을 직접 연결**

```
pwsh fork/link-install.ps1 status
pwsh fork/link-install.ps1 install      # 실제 폴더가 있으면 -Force가 필요하다
pwsh fork/link-install.ps1 uninstall
```

- 복사본이 없어서 이 checkout을 고치는 즉시 AI에 반영된다. 대신 working tree가 그대로 노출된다. 평소에는 `custom`을 checkout한 채로 두고, 실험은 `git worktree`로 다른 폴더에서 한다.
- `archify/`와 `archify-pr/` 두 폴더를 연결한다. `~/.agents/skills/<이름>`이 이 checkout을 가리키고, `~/.claude/skills/<이름>`이 없으면 그 위치를 가리키는 링크도 만든다. `fork/`, `viewer/`, `scripts/`, `test/`는 AI에게 보이지 않는다.
- `npx skills update archify`는 돌리지 않는다. junction을 덮어쓰거나 거부하는지 확인하지 않았다.
- junction은 `rm -rf`로 지우지 않는다. 연결 대상 파일이 지워질 수 있다. `link-install.ps1 uninstall`을 쓴다.
- 이 checkout의 경로를 옮기면 연결이 끊어진다.

**방법 2의 mac 버전. symlink**

`link-install.ps1`은 Windows 전용이다. mac에서는 symlink로 같은 연결을 만든다. 2026-11-18부터 mac에서 이 방식으로 쓰고 있다(checkout 경로 `~/Desktop/archify`).

```
ls -la ~/.agents/skills/archify                                    # status: 링크면 -> 대상이 보인다
mv ~/.agents/skills/archify ~/.agents/archify-skill-backup-YYYYMMDD  # 실제 폴더가 있으면 먼저 skills 밖으로 옮긴다
ln -s ~/Desktop/archify/archify ~/.agents/skills/archify            # install
rm ~/.agents/skills/archify                                         # uninstall
```

- uninstall할 때 경로 끝에 `/`를 붙이거나 `rm -r`를 쓰지 않는다. 링크가 아니라 대상 폴더 안의 파일이 지워질 수 있다.
- 백업은 `~/.agents/skills/` 밖에 둔다. 안에 두면 skill로 다시 인식될 수 있다.
- 확인: `node ~/.claude/skills/archify/bin/archify.mjs --help`가 실행되고, `~/.claude/skills/archify/explainer/step-fields.mjs`가 보이면 fork가 연결된 것이다.
- `archify-pr`도 같은 방식으로 연결한다: `ln -s ~/Desktop/archify/archify-pr ~/.agents/skills/archify-pr`, `ln -s ../../.agents/skills/archify-pr ~/.claude/skills/archify-pr`.
- 나머지 주의(working tree 노출, `npx skills update` 금지, 경로를 옮기면 끊김)는 위 방법 2와 같다.

두 방법 모두 적용한 뒤에는 새 세션에서 `page:` 링크가 `validate`를 통과하는지 확인한다.

## 되돌리기

- 지운 폴더를 다시 보고 싶으면: `git checkout upstream/main -- journal`처럼 한 폴더씩 가져온다. 그 폴더를 계속 두려면 `fork/prune.list`에서 줄도 지운다.
- 지운 폴더를 쓰던 테스트까지 되살리려면 위 `prune.list`의 "Tests and scripts" 줄에서 해당 파일도 같이 가져온다.

## 환경 메모

- Windows PC는 Git Bash를 쓴다. `git sparse-checkout`처럼 `/폴더/` 모양의 인자를 줄 때는 `MSYS_NO_PATHCONV=1`을 앞에 붙인다. 안 붙이면 `C:/Program Files/Git/폴더/`로 바뀐다.
- upstream은 루트를 pnpm으로 관리한다(`packageManager: pnpm@12.21.0`). 루트는 `pnpm install --frozen-lockfile --ignore-scripts`, `archify/`는 `npm --prefix archify ci --ignore-scripts --no-audit --no-fund`로 설치한다. `archify/`의 `simple-icons`가 없으면 `test:generated`의 `check:brand-marks`가 실패한다.
- `pnpm run test:full`은 오래 걸린다(3.2.0 기준 25분 넘게 끝나지 않았다). 평소에는 위 5번의 것만 돌린다.
- `test/explainer-*.test.mjs` 중 symlink를 만드는 3개는 Windows에서 symlink 권한이 없으면 `EPERM`으로 실패한다.
- `test/browser-gate.test.mjs`는 3.2.0 upstream 상태에서도 2개가 실패했다(baseline, 3.3.2에서는 다시 확인하지 않았다). 우리 변경이 원인이 아니다.
- 설치된 skill(`~/.claude/skills/archify`)이 위 연결 방법으로 이 fork를 가리키지 않으면 fork와 별개다. 그때는 이 fork의 CLI(`archify/bin/archify.mjs`)로 렌더해야 `page:` 링크와 `@steps` 라벨 행이 동작한다. mac은 symlink로 연결돼 있다. 설치본을 바꾸는 것은 사용자가 명시적으로 요청할 때만 한다(루트 `AGENTS.md` 규칙).
