# Automação com N8N + Inteligência Artificial

<p align="left">
  <img src="https://img.shields.io/badge/Status-Em%20Evolu%C3%A7%C3%A3o-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/N8N-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white" />
  <img src="https://img.shields.io/badge/FFmpeg-007808?style=for-the-badge&logo=ffmpeg&logoColor=white" />
  <img src="https://img.shields.io/badge/APIs%20REST-005571?style=for-the-badge&logo=fastapi&logoColor=white" />
</p>

## Sobre o Projeto

Coleta de fluxos de automação criados com **N8N** integrando diversas APIs de Inteligência Artificial. O objetivo é automatizar tarefas repetitivas de criação de conteúdo, geração de vídeos e processamento de dados, reduzindo trabalho manual e aumentando produtividade.

---

## Fluxos Desenvolvidos

### Fluxo 1 - Geração Automática de Vídeos

```
Disparo (Agendador N8N)
  │
  ├──► Groq API → Geração do roteiro/script
  ├──► ElevenLabs API → Narrador com voz sintética
  ├──► Suno AI → Geração de trilha sonora
  ├──► FFmpeg → Montagem e renderização do vídeo final
  └──► Upload automático para plataformas
```

### Fluxo 2 - Automação de Conteúdo

```
Webhook / Trigger
  │
  ├──► OpenAI / Groq → Geração de texto
  ├──► Formatação e revisão automática
  └──► Publicação agendada em plataformas
```

### Fluxo 3 - Notificações e Alertas Inteligentes

```
Monitoramento de eventos
  │
  ├──► Processamento com IA
  ├──► Filtragem e classificação
  └──► Notificação via WhatsApp / Email
```

---

## Tecnologias e APIs Utilizadas

| Tecnologia / API | Finalidade |
|---|---|
| N8N | Motor de automação e orquestração de fluxos |
| Groq API | Geração de texto rápida com LLMs |
| ElevenLabs | Conversão de texto para voz (TTS) |
| Suno AI | Geração de música com IA |
| FFmpeg | Montagem, corte e renderização de vídeos |
| OpenAI API | Modelos GPT para geração de conteúdo |
| Webhook / REST APIs | Integração entre sistemas |

---

## Como Usar

1. Instale o N8N localmente ou use a versão cloud
2. Importe os arquivos `.json` dos fluxos disponibilizados neste repositório
3. Configure as credenciais das APIs necessárias no N8N
4. Ative os fluxos e ajuste conforme sua necessidade

> **Obs:** As chaves de API não estão incluídas. Configure as suas próprias credenciais no N8N.

---

## Estrutura do Repositório

```
automacao-n8n-ia/
├── fluxos/
│   ├── geracao-videos.json        # Fluxo de geração de vídeos
│   ├── automacao-conteudo.json     # Fluxo de conteúdo
│   └── notificacoes-ia.json        # Fluxo de notificações
├── docs/
│   └── prints/                     # Capturas dos fluxos
└── README.md
```

---

## Status do Projeto

- [x] Fluxo de geração de vídeos com IA
- [x] Integração ElevenLabs + Groq
- [x] Processamento de áudio com FFmpeg
- [ ] Documentação dos fluxos com prints
- [ ] Fluxo de automação de redes sociais

---

## Autor

**Jonathan Reis**  
Desenvolvedor Web & Automação | Rio de Janeiro, RJ  
[LinkedIn](https://www.linkedin.com/in/jonathan-reis-a906771a1) · [GitHub](https://github.com/JonathanDev2000)
