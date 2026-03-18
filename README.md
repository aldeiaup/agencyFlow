# AgencyFlow 🚀

Plataforma de produtividade para agências de marketing digital.

## Stack

- **Frontend:** HTML5 + CSS3 + JavaScript Vanilla
- **Fontes:** Syne (títulos) + DM Sans (corpo) via Google Fonts
- **Ícones:** SVG inline
- **Sem dependências externas** — pronto para rodar em qualquer ambiente

## Estrutura do Projeto

```
agencyflow/
├── index.html          ← Ponto de entrada (login)
├── dashboard.html      ← App principal (sidebar + Kanban + módulos)
├── src/
│   ├── styles/
│   │   ├── variables.css    ← Tokens de design (cores, tipografia)
│   │   ├── global.css       ← Reset + estilos base
│   │   ├── sidebar.css      ← Sidebar e navegação
│   │   ├── kanban.css       ← Quadro Kanban e cards
│   │   ├── panel.css        ← Painel lateral de tarefas
│   │   ├── dashboard.css    ← Dashboard e métricas
│   │   └── components.css   ← Botões, modais, badges, forms
│   ├── data/
│   │   └── seed.js          ← Dados iniciais (tarefas, membros, etc.)
│   ├── utils/
│   │   └── helpers.js       ← Funções utilitárias
│   └── components/
│       ├── auth.js          ← Login, cadastro, logout
│       ├── kanban.js        ← Kanban + drag and drop + filtros
│       ├── taskPanel.js     ← Painel de detalhes da tarefa
│       ├── calendar.js      ← Visualização de calendário
│       ├── reports.js       ← Relatórios e gráficos
│       ├── team.js          ← Equipe, squads, membros
│       ├── projects.js      ← Projetos e clientes
│       └── modules.js       ← Sprint, OKR, Fluxo, Checklist, etc.
└── public/
    └── favicon.svg

```

## Como Rodar

```bash
# Opção 1 — Abrir direto no navegador
open index.html

# Opção 2 — Servidor local (recomendado)
npx serve .
# ou
python3 -m http.server 3000
```

## Credenciais de Demo

| E-mail | Senha | Perfil |
|--------|-------|--------|
| juliane@agencyflow.com.br | 123456 | Administrador |
| mauricio@agencyflow.com.br | 123456 | Gerente |
| ana@agencyflow.com.br | 123456 | Membro |

## Módulos Implementados

- [x] Autenticação (login, cadastro 3 etapas, recuperar senha)
- [x] Dashboard com métricas
- [x] Kanban (drag & drop, filtros, lista)
- [x] Painel de tarefas completo
- [x] Calendário mensal
- [x] Relatórios e gráficos
- [x] Projetos e Clientes
- [x] Equipe e Squads
- [x] Sprint e OKR
- [x] Time Tracking
- [x] Checklist
- [x] Fluxo (automações)
- [x] Histórico de atividades
- [x] Notificações

## Próximas Etapas Sugeridas (Antigravity)

1. Integrar backend (Node.js + MongoDB ou Supabase)
2. Autenticação real com JWT
3. Upload de arquivos
4. Notificações em tempo real (WebSocket)
5. Exportação de relatórios (PDF/CSV)
6. App mobile (React Native)

## Design System

- **Fundo principal:** `#0D0D0F`
- **Cards:** `#1A1A1F`
- **Azul primário:** `#3B82F6`
- **Verde sucesso:** `#22C55E`
- **Vermelho perigo:** `#EF4444`
- **Laranja alerta:** `#F97316`
