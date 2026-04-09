# Corporate Starter

Next.js 15 + TypeScript + Tailwind v4 + shadcn/ui 기반 기업 홈페이지 스타터.

## Stack
- Next.js 15 (App Router, SSG/ISR)
- TypeScript, Tailwind CSS v4, shadcn/ui
- next-intl (다국어), next-themes (다크모드)
- React Hook Form + Zod (폼)
- Resend (문의 메일)
- Sanity CMS (공지/채용)

## Getting Started
```bash
pnpm install
pnpm dev
```

## Structure
```
src/
  app/[locale]/   # 다국어 라우팅
  components/     # ui, sections
  lib/            # utils, sanity, mailer
  messages/       # ko.json, en.json
  emails/         # React Email 템플릿
```
