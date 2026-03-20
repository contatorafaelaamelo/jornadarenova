# Lumina – Plataforma de Acompanhamento

Sistema web completo para gestão de protocolos de acompanhamento personalizado, com painel administrativo e área da cliente.

---

## 🚀 Como rodar

```bash
npm install
npm run dev
```

Acesse: **http://localhost:5173**

---

## 🔑 Credenciais padrão

| Área | Credencial |
|------|-----------|
| **Admin** | E-mail: `admin@lumina.com` / Senha: `admin123` |
| **Cliente** | Código: `ANA123` |

---

## 📁 Estrutura do projeto

```
lumina/
├── index.html
├── package.json
├── vite.config.js
└── src/
    ├── App.jsx                        # Roteamento principal
    ├── main.jsx                       # Entry point
    ├── data/
    │   ├── db.js                      # loadDB, saveDB, helpers de dados
    │   └── icons.jsx                  # Biblioteca de ícones SVG
    ├── styles/
    │   ├── global.css                 # CSS global e animações
    │   └── theme.js                   # Tokens de cor (T.pu, T.be, etc.)
    ├── components/
    │   ├── ui/index.jsx               # Componentes reutilizáveis (Btn, Card, Modal…)
    │   ├── admin/AdminPanel.jsx       # Painel admin e todas as telas admin
    │   └── client/ClientPlatform.jsx  # Plataforma cliente e todas as telas
    └── pages/
        ├── LoginAdmin.jsx             # Tela de login admin
        └── LoginCliente.jsx           # Tela de login cliente
```

---

## 🎛️ Funcionalidades

### Painel Admin
- **Dashboard** – visão geral com métricas
- **Clientes** – cadastro, códigos de acesso, compartilhamento via WhatsApp
- **Perfil da cliente** – bioimpedância, plano, agenda, consultas, reflexões
- **Protocolos** – criação e edição de programas com sessões
- **Liberar Sessões** – controle de progresso por cliente ou em massa
- **Editor** – personalização de conteúdo por cliente e sessão
- **Mensagens** – envio de avisos e comunicados
- **Aparência** – cor, fontes e textos da plataforma
- **Configurações** – perfil admin, padrões e backup
- **Admins** – cadastro de colaboradores com permissões granulares

### Área da Cliente
- **Início** – boas-vindas, check-in diário, progresso
- **Sessões** – conteúdo organizado em 3 blocos (Entenda / Execute / Ajuste)
- **Evolução** – heatmap de adesão, gráficos, bioimpedância
- **Agenda** – calendário com compromissos da especialista e pessoais
- **Consultas** – histórico de atendimentos
- **Mensagens** – avisos da especialista com badge de não lidas

---

## 🗄️ Armazenamento

Todos os dados ficam no `localStorage` do navegador sob a chave `lumina_v4`. Nenhum backend é necessário.

Para **exportar backup**: Painel Admin → Configurações → Exportar backup.

---

## 🛠️ Stack

- **React 18** + **Vite 5**
- CSS puro (sem Tailwind, sem styled-components)
- localStorage como banco de dados
- Fontes: Cormorant Garamond + Jost (Google Fonts)
