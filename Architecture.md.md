# Architecture

## 📂 모노레포 구조
```
ttokbaro/
├─ web/        # Next.js 프론트엔드
├─ api/        # Spring Boot 백엔드
├─ packages/   # 공용 타입/유틸
├─ pnpm-workspace.yaml
└─ README.md
```

## ⚙️ 기술 스택
- **Frontend**: Next.js, TypeScript, Tailwind CSS, React Query
- **Backend**: Spring Boot (Java 21), JPA, PostgreSQL
- **Infra**: pnpm workspace, Vercel(예정), Render/AWS(예정)
- **Tools**: Warp, Codex CLI, VS Code
- **AI 활용**: ChatGPT(설계/문서화), Codex CLI(코드 자동화)