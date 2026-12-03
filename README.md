# 🧭 EduSec — Proteção Digital nas Escolas Públicas do Ceará

> **Um retrato vivo da segurança digital nas escolas públicas, transformando a escuta da comunidade escolar em diagnóstico, ação e políticas públicas.**

![Categoria](https://img.shields.io/badge/Categoria-Prote%C3%A7%C3%A3o%20Integral-0B2545)
![Evento](https://img.shields.io/badge/Hackathon-TeenTech%202026%20%7C%20Instituto%20Teckids-16A34A)
![Status](https://img.shields.io/badge/Status-Finalista%20%7C%20Prot%C3%B3tipo%20Funcional-EAB308)
![LGPD](https://img.shields.io/badge/Privacidade-LGPD%20%7C%20Coleta%20An%C3%B4nima-1D4ED8)

---

## 📌 Sobre o Projeto

O **EduSec** (*Educação + Segurança*) é uma plataforma web desenvolvida pela equipe **Zerokai** para o **Hackathon TeenTech 2026** (Instituto Teckids), na categoria **Proteção Integral**.

A solução mede, certifica e exibe em um mapa interativo o nível de proteção digital e acolhimento institucional das escolas públicas de ensino médio do Ceará. O objetivo é oferecer um canal seguro e anônimo para que estudantes e professores relatem sua percepção sobre o ambiente digital, permitindo que escolas e gestores públicos tomem decisões baseadas em dados atualizados.

### 🔗 Links do Projeto

- **Protótipo Funcional:** [edusec-sepia.vercel.app](https://edusec-sepia.vercel.app/)
- **Protótipo Visual Inicial (Lovable):** [edu-sec.lovable.app](https://edu-sec.lovable.app)
- **Vídeo de Apresentação (Pitch):** [Assistir no YouTube](https://youtu.be/BSZNn59WbXM?is=nRSNuHR0c8pMXXXY)

---

## 🔄 Como o EduSec Funciona

O sistema opera como um ciclo contínuo de escuta, diagnóstico e melhoria:

1. **Feedback Anônimo:** Alunos e professores selecionam sua escola e respondem a um questionário rápido com **8 perguntas** divididas em dois eixos:
   - **Ambiente Digital (5 perguntas):** golpes online, assédio, privacidade e uso seguro da internet.
   - **Ambiente Social e Institucional (3 perguntas):** cyberbullying, acolhimento e capacidade de resposta da escola.
2. **Índice de Segurança (0 a 100):** As respostas alimentam o **Termômetro EduSec** em tempo real, gerando a nota geral da escola e a média por categoria.
3. **Diagnóstico e Plano de Ação:** Categorias abaixo de **60%** geram alertas automáticos acompanhados de sugestões práticas de melhoria para a gestão escolar.
4. **Certificação Renovável:** As escolas recebem selos de reconhecimento (**Bronze**, **Prata**, **Ouro** ou **Em progresso**), que precisam ser renovados periodicamente para refletir a realidade atual.
5. **Mapa e Painel do Gestor:** Os indicadores alimentam um mapa interativo do Ceará e um painel consolidado para acompanhamento estratégico da rede pública.

---

## ✨ Principais Funcionalidades

- **Feedback Anônimo em Tempo Real:** Coleta rápida sem identificação pessoal, atualizando instantaneamente os indicadores do protótipo.
- **Mapa Interativo do Ceará:** Visualização geográfica das escolas marcadas pela cor do selo, com busca por nome, cidade ou região e painel individual com gráficos (barras por categoria e pizza sobre exposição a riscos digitais).
- **Painel do Gestor Público:** Visão consolidada do estado contendo total de escolas monitoradas, índice médio estadual, alertas ativos, melhor índice, distribuição por selos, comparativo entre categorias, médias por região e ranking de escolas.
- **Perfis de Acesso:** Alternância entre **Visitante** (visualização), **Aluno** e **Professor** (visualização + envio de feedback) e **Gestor Público** (análise estratégica estadual).
- **Acessibilidade Integrada:** Menu dedicado com ajuste de tamanho de fonte (padrão, médio e grande), modo de alto contraste, espaçamento ampliado e redução de animações, com preferências salvas no navegador.

---

## 🛠️ Tecnologias Utilizadas

| Camada | Tecnologias |
| :--- | :--- |
| **Frontend** | React, Vite, Tailwind CSS, React Router, Lucide Icons |
| **Visualização de Dados** | Chart.js (gráficos de barras, pizza e rosca) |
| **Mapas e Geodados** | Leaflet + OpenStreetMap (malha municipal do IBGE tratada em Python) |
| **Banco de Dados** | Firebase (Cloud Firestore) |
| **Versionamento e Deploy** | GitHub e Vercel |
| **Prototipação e Apoio** | Lovable e Claude (Anthropic) |

---

## 🔒 Privacidade, Ética e LGPD

O EduSec foi projetado sob o princípio de **privacidade desde a concepção (*Privacy by Design*)**:

- **Zero coleta de dados pessoais:** O formulário não solicita nome, CPF, e-mail, matrícula ou turma.
- **Dados simulados no MVP:** Em respeito à LGPD e às regras do hackathon, as 5 escolas e os indicadores iniciais exibidos no protótipo são fictícios e sinalizados na interface.
- **Uso transparente de IA:** Ferramentas de Inteligência Artificial (Claude e Lovable) foram utilizadas como apoio na organização da documentação, prototipação visual e estruturação de código, sendo todo o conteúdo revisado, testado e validado pela equipe.

---

## 🚀 Próximos Passos (Roadmap)

- [ ] **Autenticação Institucional Anonimizada:** Integração com os portais oficiais **Aluno Online** e **Professor Online** (SEDUC-CE) apenas para validar o vínculo com a escola, sem vincular a identidade do usuário às respostas gravadas.
- [ ] **Cálculo Automático de Selos:** Atribuição dinâmica dos selos Bronze, Prata e Ouro com base no Índice de Segurança e na periodicidade das coletas.
- [ ] **Sigilo Estatístico:** Exibição do índice apenas após atingir um número mínimo de respostas por escola.
- [ ] **Acolhimento e Consentimento:** Tela de termo de consentimento antes do questionário e exibição de canais oficiais de ajuda ao final do envio.
- [ ] **Escalabilidade Nacional:** Adaptação modular para outras redes estaduais e municipais utilizando bases públicas do IBGE e do Censo Escolar (INEP).

---

## 👥 Equipe Zerokai

Projeto idealizado e desenvolvido por estudantes da rede pública estadual do Ceará:

- **Pedro Igor Batista de Sousa**
- **Estevam Martins de Araújo Rodrigues**
- **Kaique**
- **Vitin**

---

<p align="center">
  <strong>EduSec — Proteção digital que começa na escola.</strong>
</p>
