
# 🏋️ FitIA – Sistema Inteligente de Acompanhamento Físico com Django + IA

Sistema completo de acompanhamento físico, treinos e alimentação, personalizado com Inteligência Artificial. Desenvolvido com Django, Django REST Framework e LangChain.

---

## 📘 Sumário

- [Visão Geral](#visão-geral)
- [Funcionalidades](#funcionalidades)
- [Requisitos](#requisitos)
- [Arquitetura do Sistema](#arquitetura-do-sistema)
- [Modelos de Dados](#modelos-de-dados)
- [Apps Django](#apps-django)
- [Integração com IA](#integração-com-ia)
- [Fluxos de Uso](#fluxos-de-uso)
- [Tecnologias Utilizadas](#tecnologias-utilizadas)
- [Boas Práticas](#boas-práticas)
- [Roadmap de Desenvolvimento](#roadmap-de-desenvolvimento)
- [Deploy e Produção](#deploy-e-produção)

---

## 🎯 Visão Geral

O **FitIA** é um app web/mobile (PWA) que usa IA para gerar:

- Planos de treino personalizados com vídeos
- Sugestões alimentares baseadas em metas e restrições
- Gráficos de evolução física
- Notificações de hidratação, pesagem e treino
- Reavaliações constantes com IA conforme o progresso

---

## ✅ Funcionalidades

- Login por e-mail, Google ou celular
- Cadastro de dados físicos e metas
- Seleção de esportes e frequência semanal
- Geração de plano de treino com vídeos
- Sugestão alimentar com base em restrições
- Gráficos de evolução física
- Notificações automáticas e lembretes
- Reajuste inteligente via IA

---

## 📋 Requisitos

### Requisitos Funcionais

- RF01: Autenticação por e-mail, Google e celular
- RF02: Cadastro físico e de metas
- RF03: Registro da rotina de exercícios
- RF04: Geração de treinos via IA
- RF05: Sugestões alimentares personalizadas
- RF06: Integração com vídeos de exercícios
- RF07: Registro de medidas com gráficos
- RF08: Notificações automáticas
- RF09: Sugestões inteligentes baseadas no progresso

### Requisitos Não Funcionais

- RNF01: Interface responsiva (desktop e mobile)
- RNF02: Resposta da IA em até 5 segundos
- RNF03: Backend em Django
- RNF04: Suporte a PWA para Android
- RNF05: Dockerização para facilitar o deploy
- RNF06: Versionamento e CI com Git/GitHub Actions

---

## 🧱 Arquitetura do Sistema

- Frontend (HTMX ou React)
- API REST (Django REST Framework)
- Core Django (Apps)
- LangChain + LLM (GPT/Open Source)
- Vector DB (FAISS ou Weaviate)
- PostgreSQL + Redis


---

## 🧩 Modelos de Dados (principais)

- `Usuario`: login, nome, email, senha, auth Google/celular
- `PerfilFisico`: peso, altura, % gordura, medidas
- `MetaFisica`: peso alvo, % gordura alvo, prazo
- `AtividadeFisica`: tipo, frequência, tempo
- `PlanoTreino`: dias, exercícios, intensidade, vídeos
- `PlanoAlimentar`: restrições, plano sugerido
- `HistoricoMedidas`: data, peso, medidas
- `SugestaoIA`: plano gerado pela IA
- `Notificacao`: tipo, mensagem, horário

---

## ⚙️ Apps Django

**fitia**/
- accounts/ # Autenticação e perfis
- fisico/ # Dados físicos e metas
- treinos/ # Treinos gerados via IA
- dieta/ # Dietas e preferências alimentares
- progresso/ # Gráficos e histórico
- notificacoes/ # Alertas e lembretes
- api/ # API REST
- core/ # Utilitários e configurações
---


## 🧠 Integração com IA

- **LangChain**: criação de chain de prompts dinâmicos
- **LLM**: pode ser GPT-4 (OpenAI) ou local via Ollama
- **Base vetorial**: FAISS/Weaviate com exercícios, dietas, regras
- **Uso**: análise dos dados do usuário e geração de plano detalhado
- **Revisões automáticas** baseadas no progresso do usuário

---

## 🔁 Fluxos de Uso

### Cadastro Inicial

1. Autenticação
2. Preenchimento de dados físicos e metas
3. Escolha de esportes e frequência
4. Preferências alimentares
5. IA gera plano inicial

### Rotina Diária

1. Exibição de treino e vídeo
2. Registro de execução
3. Notificações e lembretes
4. IA sugere alterações conforme desempenho

### Evolução

1. Usuário atualiza medidas
2. Gráficos exibem evolução
3. IA oferece nova sugestão com base nos dados

---

## 🛠️ Tecnologias Utilizadas

| Camada | Tecnologias |
|--------|-------------|
| Backend | Django, DRF, Celery, Redis |
| IA | LangChain, OpenAI / Ollama, FAISS |
| Frontend | HTMX + Tailwind ou React |
| Mobile | PWA (posteriormente Flutter ou React Native) |
| Banco de Dados | PostgreSQL |
| Deploy | Docker, Gunicorn, Nginx, Certbot |
| Login | Google OAuth2, Firebase Auth, e-mail/senha |
| Gráficos | Chart.js ou Plotly |
| Vídeos | YouTube API |

---

## 🧼 Boas Práticas

- Organização em apps funcionais
- Versionamento com Git + branches por funcionalidade
- Testes automatizados com `pytest` e cobertura de API
- CI/CD com GitHub Actions
- Uso de `.env` com `python-decouple`
- Deploy via Docker Compose
- Documentação da API com Swagger ou ReDoc

---

## 📅 Roadmap de Desenvolvimento

| Semana | Entregas |
|--------|----------|
| 1 | Setup inicial, autenticação, README |
| 2 | Models: perfil, metas, medidas, atividades |
| 3 | Integração inicial com LangChain |
| 4 | Geração e exibição dos treinos |
| 5 | Plano alimentar e registro de progresso |
| 6 | Notificações com Celery e Redis |
| 7 | Gráficos com Chart.js + refino do frontend |
| 8 | Dockerização, deploy e PWA finalizado |

---

## 🚀 Deploy e Produção

- **Docker Compose**: PostgreSQL, Redis, Django, Nginx
- **Gunicorn**: como WSGI server
- **Nginx**: reverso + HTTPS (Let's Encrypt)
- **GitHub Actions**: CI/CD
- **Uptime Monitor**: UptimeRobot ou Healthchecks
- **Backup diário**: dump do banco + cronjob

---

## 🧪 Testes

- Testes unitários com `pytest`
- Testes de API com `rest_framework.test`
- Testes manuais de fluxo no frontend
- Cobertura mínima de 80%

---

## 📌 Licença

Este projeto é open-source e pode ser usado para fins de estudo, demonstração ou evolução profissional.  
**Criado por [Victor Hugo Medeiros](https://github.com/SEUUSUARIO)** com ❤️ e Django.

