# PesquisaIA

Assistente de pesquisa automatizada sem API, com interface moderna (React + Vite + Tailwind), empacotado para **Windows (.exe)** com Electron e **Android (.apk)** com Capacitor.

## Como rodar localmente

```bash
npm install
npm run dev
```

Para testar no Electron:

```bash
npm run build
npm run desktop:dev
```

## Como gerar `.exe` e `.apk` pelo GitHub

1. Suba esta pasta para um repositório no GitHub na branch `main`.
2. Abra a aba **Actions**.
3. Baixe os arquivos gerados em **Artifacts**:
   - `PesquisaIA-Windows-EXE` (`.exe`)
   - `PesquisaIA-Android-APK` (`.apk`)
