# Smart Skin · meu ritual 🌸

App de skincare com checklist da manhã e da noite, calendário, guia do microagulhamento e diário da pele.
Funciona offline e pode ser instalado na tela inicial do celular.

## Publicar no GitHub Pages (uma vez só)

1. Crie um repositório novo no GitHub, por exemplo `smart-skin`.
2. Envie **todos os arquivos desta pasta** para a raiz do repositório (botão *Add file → Upload files* resolve).
3. No repositório: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**.
4. Em 1 ou 2 minutos o app fica no ar em `https://SEU-USUARIO.github.io/smart-skin/`.
5. Mande esse link para ela abrir no celular e instalar:
   - **iPhone:** Safari → Compartilhar → *Adicionar à Tela de Início*.
   - **Android:** Chrome → menu ⋮ → *Instalar app*.

## Como atualizar depois

1. Edite os arquivos no GitHub (ou suba a versão nova).
2. No `sw.js`, aumente a versão: `smart-skin-2.0.0` → `smart-skin-2.0.1`.
3. Pronto. Na próxima vez que ela abrir o app com internet, ele baixa a versão nova sozinho.
   **Os dados dela não se perdem**: checklist, diário, foto e ajustes ficam guardados no celular dela, não no GitHub.

## O que fica onde

| Onde | O quê |
|---|---|
| GitHub (público) | O app (telas e regras da rotina) e o `retrato.jpg`. Quem tiver o link vê o retrato. |
| Celular dela | Nome, foto, checklist, diário, datas das sessões. |

> Para usar o GitHub Pages de graça, o repositório precisa ser **público**. Por isso, **não coloque fotos reais dela no repositório**.
> A foto de verdade ela adiciona pelo próprio app (aba **Eu → Foto**), e ela fica salva só no aparelho dela.

## Rotina automática

- Na aba **Eu**, ela escolhe o **dia fixo da sessão semanal** e pode adicionar sessões avulsas.
- O app calcula sozinho o modo de cada dia: 🗓️ preparação, 🌸 dia da sessão, 🩹 48–72h, 🌿 recuperação, 🛡️ proteção da barreira ou 💖 rotina completa.
- Retinol e glicólico só aparecem quando não há sessão nos 7 dias antes ou depois **e** ela desliga "Proteger a barreira", ou seja, depois da liberação da profissional.

## Lembretes

Na aba **Eu → Lembretes**, o app gera um arquivo de calendário com dois alarmes diários (manhã e noite) nos horários que ela escolheu.
Os alarmes ficam no calendário do celular e tocam mesmo com o app fechado.
(Apps web não conseguem agendar notificações sozinhos sem um servidor, por isso foi usado o calendário.)

## Backup

**Eu → Salvar backup** baixa um arquivo `.json` com tudo, inclusive a foto. Use **Restaurar backup** em outro aparelho.

## Arquivos

- `index.html`: o app inteiro
- `sw.js`: modo offline e atualização automática
- `manifest.webmanifest` + `icons/`: instalação como app
- `retrato.jpg`: retrato que aparece na tela inicial do app (se apagar, o app volta a mostrar o avatar ilustrado `avatar.svg`)
- `cartoes/`: imagens da rotina para salvar na galeria

---
Prazos e orientações são referências conservadoras e não substituem a avaliação da profissional.
