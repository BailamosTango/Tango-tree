# 땅고 테크트리 | Bailamos Tango

게임 테크트리처럼 노드를 눌러 땅고의 역사·인물·동작·대회 이야기를 따라가는 정적 홈페이지입니다.
외부 CDN 없이 순수 HTML/CSS/JS 단일 파일(`index.html`)로 동작합니다.

## 구성 — 5개 라인, 73개 노드

- 🎵 음악사 (33): 기원 → Guardia Vieja/Nueva → 피르뽀 → 가르델 → 아다 팔꼰·띠따 메레쇼 → 황금기 빅 포 → 디 사를리·뿌글리에세 → 가수들 → 비아지 → 두발 → 피아졸라 → 전자탱고 → UNESCO
- 🕺 댄서·밀롱게로 (12): El Cachafaz → Petróleo → Pepito Avellaneda부터 Chicho Frúmboli까지
- 💃 피구라 (11): caminata → ocho → giro → sacada → boleo → gancho → volcada/colgada 등
- 🌍 현대 발전 (9): 쇠퇴 → 1983 파리 부활 → Forever Tango → 누에보 → 한국 땅고 → 밀롱가 코드 → 온라인 시대
- 🏆 대회·문디알 (8): Mundial de Tango 2003 → 피스타/에세나리오 → 심사 기준 → 아시아 예선 등

각 노드에는 설명, 출처 링크, 연결된 다음 노드 버튼이 들어 있습니다. 인물 노드는 한 편의 이야기처럼 읽히도록 길게(2,500~4,000자) 쓰고, 사실·전설·논쟁이 갈리는 대목은 본문에 `[확인]`·`[전설]`·`[논쟁]`으로 표시합니다.
라인을 넘나드는 연결(예: 비아지 ↔ 우고 두발, Petróleo ↔ giro/boleo, 살롱/무대 ↔ 피스타/에세나리오)도 버튼으로 이동할 수 있습니다.

원본 지식 노트: `~/workspace/tango-knowledge/` (music-history, dancers-milongueros, figures, modern-development, competitions-mundial)

## 로컬 실행

파일을 브라우저로 바로 열거나, 간단한 서버로 띄웁니다.

```bash
cd tango-tree
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000
```

## GitHub Pages 배포

1. GitHub에 새 저장소를 만듭니다 (예: `tango-tree`).
2. 이 폴더의 `index.html`과 `README.md`를 저장소에 푸시합니다.

```bash
git init
git add index.html README.md
git commit -m "땅고 테크트리"
git branch -M main
git remote add origin https://github.com/<계정>/tango-tree.git
git push -u origin main
```

3. 저장소 Settings → Pages → Source를 `Deploy from a branch`, Branch를 `main` / `(root)`로 설정합니다.
4. 잠시 뒤 `https://<계정>.github.io/tango-tree/` 에서 열립니다.

기존 홈페이지 저장소(allgreektomee/bailamos)에 넣고 싶다면, 그 저장소에 `tango-tree/index.html`로 복사해 푸시하면 Vercel 배포와 함께 `btstango.com/tango-tree` 경로로 서비스할 수 있습니다(라우팅 설정에 따라 다를 수 있으니 배포 후 확인).

## 노드 추가/수정

`index.html` 안의 `const NODES=[...]` 배열에 객체를 추가하면 됩니다.

```js
{id:"kebab-id", track:"music|dancers|figures|modern|competitions",
 title:"한글 (Español)", era:"연도/시대", desc:"핵심 설명",
 sources:[{label:"출처 이름", url:"https://..."}], links:["연결-노드-id"]}
```
