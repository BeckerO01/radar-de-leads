# 📡 Radar de Leads

Ferramenta de prospecção que encontra empresas no **Google Maps**, descobre os contatos delas (**WhatsApp, e-mail, Instagram**) e destaca quem **não tem site** — os melhores clientes para quem vende criação de sites.

![Node.js](https://img.shields.io/badge/Node.js-22.13%2B-339933?style=flat&logo=nodedotjs&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat&logo=playwright&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude%20API-D97757?style=flat)

## ✨ Funcionalidades

- 🔎 **Busca no Google Maps** por ramo + cidade (rápida ~20, padrão 60, completa 120 ou cidade inteira até 400 resultados)
- 📞 **Coleta de contatos**: visita o site de cada empresa e extrai WhatsApp, e-mail e Instagram
- 🎯 **Pontuação de 0 a 100** que classifica leads em quente, morno ou frio
- 💬 **Mensagens de abordagem** prontas (ou geradas com IA) e envio direto pelo WhatsApp
- 📋 **Funil de vendas (Kanban)**, follow-ups agendados e exportação em **CSV**
- 🌐 **Site de demonstração com um clique**: gera e publica um site para o cliente em um subdomínio (Hostinger)
- 📈 **Sites em teste por 7 dias** com contagem de visitas e cliques no WhatsApp
- 💾 **Backup automático** diário (guarda 14 dias)

## 🎯 Como a pontuação funciona

| Critério | Pontos |
|---|---|
| Sem site | +35 |
| Só rede social / link na bio | +30 |
| WhatsApp (ou só telefone) | +20 (ou +10) |
| Rede social | +8 |
| E-mail | +5 |
| Avaliações no Maps | até +15 |
| Nota ≥ 4,5 | +5 |

**Quente** ≥ 60 · **Morno** ≥ 40

## 🚀 Como usar

1. Instale o [Node.js](https://nodejs.org) (versão LTS, 22.13 ou superior).
2. Baixe o projeto (**Code → Download ZIP**) ou clone o repositório.
3. Dê dois cliques em **Iniciar Radar.bat** (Windows) ou **Iniciar Radar.command** (Mac).

Na primeira vez ele instala tudo sozinho. Depois abre em **http://localhost:8090**.

Pelo terminal:

```bash
npm run setup   # só na primeira vez
npm start
```

## ⚙️ Configuração

- **IA (opcional):** informe sua chave da API da Anthropic em *Configurações* ou defina `ANTHROPIC_API_KEY`. Sem chave, o app usa um modelo de mensagem pronto.
- **Site de demonstração:** cole seu token da API da Hostinger em *Configurações* e confira o domínio.
- **Acesso por servidor:** defina `RADAR_SENHA` (mínimo 8 caracteres) para liberar acesso externo com login. Veja `deploy/`.
- **Ver o navegador trabalhando:** `RADAR_HEADFUL=1 npm start`

> 🔒 Nunca coloque tokens ou chaves dentro do repositório. Eles ficam no banco local, fora da pasta do projeto.

## 🗂️ Estrutura

```
src/
├── server.js      # servidor e API
├── scraper.js     # leitura do Google Maps e dos sites
├── scoring.js     # classificação e pontuação
├── ia.js          # mensagens com Claude
├── hostinger.js   # publicação de sites de demonstração
├── db.js          # banco SQLite
└── site/          # gerador dos sites de demonstração
public/            # interface web
deploy/            # scripts de instalação em servidor
```

## 💾 Dados e privacidade

Tudo fica em um banco SQLite local na sua pasta de usuário (`RadarDeLeads/radar.db`). Atualizar o programa não apaga nada, e por padrão o servidor só aceita conexões do próprio computador.

## ⚠️ Avisos

- A leitura do Google Maps depende do layout da página: se o Google mudar, a busca pode parar de achar alguns campos.
- Ler o Maps de forma automática pode ir contra os termos de uso do Google. Use com moderação e por sua conta e risco.
- Respeite a LGPD ao contatar empresas e pessoas.

## 👤 Autor

**Pedro Prendim** — [pedroprendim.com](https://pedroprendim.com) · [LinkedIn](https://linkedin.com/in/p3dr0b3ck3r) · [pedrobeckerprendim@gmail.com](mailto:pedrobeckerprendim@gmail.com)
