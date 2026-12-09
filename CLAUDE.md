# CLAUDE.md

Orientação para o Claude Code ao trabalhar neste repositório.

> Todo conteúdo em **português do Brasil**, exceto o que for explicitamente para o mercado de fora (currículo em inglês, posts no SAP Community, README de projetos públicos), que sai em **inglês**.

## O que é esta pasta

Currículo/portfólio pessoal estático, em duas línguas: `index.html` (pt-BR) e `en.html` (inglês, posicionado como *SAP Integration Developer*), com `css/` + `img/` + `favicon.svg`. Sem build, sem dependências. O botão PT/EN no menu (`.header-idioma`) leva de uma página à outra.

**As duas páginas são cópias paralelas:** toda mudança de conteúdo entra nas duas. O HTML carrega `css/style.min.css`, que **não** é gerado automaticamente a partir dos parciais (`header.css` etc.): ao mudar CSS, edite o parcial e o `.min` juntos.

## Objetivo de carreira (definido em 09/12/2026)

**Conseguir uma vaga remota para empresa de fora** (EUA/Europa, CLT estrangeira ou contractor/PJ) como **SAP Integration Developer**.

- **Caminho escolhido: A — Integração SAP moderna:** SAP Integration Suite (CPI), BTP, APIs do S/4HANA, CAP com Node.js. Node/TypeScript é a base, não o foco.
- **Diferencial a destacar sempre:** SAP + código de verdade + produto SaaS próprio em produção (Poupe Seu Dinheiro).
- **Inglês:** hoje *Intermediário* no currículo. Meta: B2+/C1, focado em entrevista e calls técnicas.

### Plano de 6 meses

| Mês | Técnico | Inglês |
|---|---|---|
| 1 | Conta em learning.sap.com e trial do BTP; revisar TypeScript | Teste EF SET (diagnóstico); conversação 1:1 2x/semana; 1 h/dia de input |
| 2–3 | Learning journeys de Integration Suite (iFlows, mapeamentos, adapters, segurança); CAP com Node.js; APIs sandbox do SAP Business Accelerator Hub | Anki com frases técnicas; shadowing |
| 4 | Certificação *SAP Certified Associate – Integration Developer* (conferir código atual); projeto-vitrine no GitHub (CAP + iFlow + S/4 sandbox) | README e blog no SAP Community em inglês |
| 5 | Currículo e LinkedIn em inglês | 5 histórias STAR; simulação de entrevista semanal |
| 6+ | Candidaturas: LinkedIn remoto, consultorias SAP que contratam LATAM, Turing/Toptal/Andela/Deel (~10/semana) | Seguir treinando entrevista |

Carga prevista: 8–10 h/semana de técnico + 1 h/dia de inglês.

### Histórias STAR para entrevista
1. Incidente N3 resolvido no SAP SD (EVO)
2. Estabilidade da plataforma SGI
3. Otimização de carga do BI: 2 h → 30 min (Deloitte)
4. SaaS construído sozinho, do código à infraestrutura
5. Integrações com múltiplos fornecedores (PHP/Node)

## Pendências neste repositório

- [x] Versão em inglês (`en.html`) com botão PT/EN — 09/12/2026
- [ ] Acrescentar CPI/BTP na headline do `en.html` só depois de estudar/certificar (hoje não constam, para não inflar o currículo)
- [ ] Atualizar o nível de inglês quando o EF SET confirmar o progresso
- [ ] Adicionar certificação SAP e projeto-vitrine na seção Projetos quando existirem
