# Landing page interativa com GSAP

Projeto de estudo de desenvolvimento front-end e animações, com uma landing page temática de bebidas. O desenvolvimento contou com apoio de IA como ferramenta de aprendizado.

## Destaques

- Seções de apresentação, benefícios, sabores e depoimentos.
- Componentes de animação e revelação durante a rolagem.
- Organização da interface em componentes React.
- Hook dedicado à integração com GSAP ScrollTrigger.

## Stack

React 19 · TypeScript · GSAP 3 · Vite 7 · Tailwind CSS · pnpm

## Estrutura

- `client/src/pages/`: páginas.
- `client/src/components/`: seções e componentes de interface.
- `client/src/hooks/`: hooks reutilizáveis.
- `server/index.ts`: entrada do servidor.

## Como executar

Pré-requisitos: Node.js 22.12+ e pnpm 10.

```bash
git clone https://github.com/TheLastRenato/gsap-first-project.git
cd gsap-first-project
pnpm install
pnpm dev
```

Abra o endereço informado pelo Vite.

| Comando | Finalidade |
| --- | --- |
| `pnpm check` | Verificação de tipos |
| `pnpm build` | Build de produção |
| `pnpm preview` | Prévia do build |
| `pnpm format` | Formatação |

A execução e o build não foram testados nesta revisão documental.
