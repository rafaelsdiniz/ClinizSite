# Cliniz Odontologia

Site de uma clínica odontológica fictícia em Belo Horizonte (MG), feito como projeto demonstrativo de site para clínicas, com agendamento online.

## Sobre

A Cliniz não existe: nome, endereço, equipe, depoimentos e horários disponíveis são fictícios, e o agendamento é demonstrativo (nenhuma consulta real é marcada). O objetivo é mostrar como fica o site de uma clínica com tratamentos detalhados, apresentação da equipe e um fluxo de agendamento completo. As fotos e vídeos são do Pexels (veja `CREDITOS.md`).

## Páginas e recursos

- **Início** (`/`): herói com vídeo (versão para computador e para celular), tratamentos em destaque, diferenciais, primeira consulta, equipe, depoimentos, perguntas frequentes, horários com indicador de "aberto agora" e localização.
- **Tratamentos** (`/tratamentos`) e uma página para cada um (`/tratamentos/[slug]`): implantes, lentes de contato dental, clareamento, ortodontia, alinhadores invisíveis, odontopediatria e prevenção e limpeza.
- **A clínica** (`/sobre`): história, estrutura e equipe.
- **Contato** (`/contato`): formulário que monta a mensagem e abre o WhatsApp.
- **Agendar** (`/agendar`): assistente em etapas (tipo de consulta, profissional, data e horário, dados do paciente), com horários fictícios, envio do resumo pelo WhatsApp e arquivo `.ics` para a agenda.
- **Meus agendamentos** (`/agendar/meus`): agendamentos salvos no navegador (localStorage).
- **Privacidade** (`/privacidade`) e aviso de cookies com preferências.
- Abertura animada, animações de entrada e parallax com Motion, botão flutuante de WhatsApp.
- SEO: metadados, imagem Open Graph, `sitemap.xml` e `robots.txt`; página 404 personalizada.

## Tecnologias

- Next.js 16 (App Router, Cache Components, Turbopack) e React 19
- TypeScript 5
- Tailwind CSS 4
- Motion 14
- lucide-react
- ESLint 9

## Como rodar

```bash
npm install
npm run dev      # http://localhost:3000
npm run build    # build de produção
npm start
npm run lint
```

Não há variáveis de ambiente.

## Estrutura

```
src/
  app/
    agendar/            assistente de agendamento e "meus agendamentos"
    tratamentos/        lista e página de cada tratamento
    contato/ sobre/ privacidade/
  components/
    agendamento/        assistente e lista de agendamentos
    sections.tsx        seções reutilizáveis (equipe, depoimentos, FAQ)
  lib/
    site.ts             dados da clínica, horários, WhatsApp
    tratamentos.ts      conteúdo dos tratamentos
    agenda.ts           tipos de consulta, horários e arquivo .ics
    conteudo.ts         equipe, diferenciais, perguntas
public/                 imagens (img), vídeos do herói e logos
CREDITOS.md             origem das fotos e vídeos
```

---

Desenvolvido por [Rafael Diniz](https://www.rafaeldiniz.dev).
