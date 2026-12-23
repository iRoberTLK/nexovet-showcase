# 🐾 NexoVet — Arquitetura e Engenharia de Sistema (Showcase)

> **Nota:** Este é um repositório de portfólio (Showcase). O código-fonte do **NexoVet** é mantido em repositório privado para proteção de propriedade intelectual e das regras de negócio. O produto está no ar em **[nexovet.app.br](https://nexovet.app.br)**.

## 📌 Visão geral

O **NexoVet** é um sistema veterinário 100% online com IA, feito para veterinários volantes/domiciliares e clínicas. A proposta é simples: **"Chega de digitar. Fale a consulta."**

- **IA Scribe por voz:** o veterinário fala a consulta e o prontuário se estrutura sozinho.
- **Secretária:** comandos de texto e voz ("Ei, Nexo") para organizar agenda e financeiro, sempre com revisão antes de confirmar.
- **Receita com QR Code:** documento verificável publicamente, com anulação rastreável em conformidade com o CFMV.
- **Pix taxa zero:** cobrança direta para a conta do veterinário, sem intermediário retendo taxa.
- **PWA offline-first:** salva tudo até sem internet e sincroniza quando a conexão volta; o áudio gravado offline é transcrito com IA em 1 clique ao reconectar.
- **Ferramentas gratuitas:** Bulário veterinário e calculadoras clínicas.
- **Importação por print:** cadastro de tutor/pet a partir de print de conversa de WhatsApp, estruturado por IA.

## 🏗️ Arquitetura

- **Front-end / Full-stack:** Next.js + TypeScript, PWA instalável, interface responsiva desktop e mobile.
- **Banco e autenticação:** Supabase (PostgreSQL com Row Level Security por organização, Auth e Storage).
- **IA:** modelos generativos para transcrição/estruturação de prontuário, comandos da Secretária e importação assistida, com cotas por plano e revisão humana antes de gravar.
- **Pagamentos:** Pix e assinaturas SaaS com planos por perfil (volante, clínica, pet shop e operação 360°).
- **Infra e entrega:** Vercel, CI no GitHub Actions (testes, lint e build a cada PR), merge somente com CI verde e deploy de produção controlado.
- **Conformidade:** LGPD, regras do CFMV para documentos clínicos e assinatura digital ICP-Brasil.

## ⚙️ Desafios técnicos & soluções

### 1. Prontuário por voz sem perder o controle clínico
O áudio vira texto, a IA estrutura anamnese, exame e conduta, e o veterinário revisa antes de salvar. Nada entra no prontuário sem confirmação humana.

### 2. Offline de verdade no atendimento domiciliar
Atendimento em domicílio nem sempre tem sinal. O PWA persiste os dados localmente e sincroniza depois, sem travar o fluxo da consulta.

### 3. Multi-tenant com permissões finas
Clínicas com equipe, pet shop e creche/hotel no mesmo sistema exigem isolamento por organização (RLS) e permissões por papel, inclusive no link público da carteirinha do pet, que só expõe o que o responsável pode ver.

### 4. Documento clínico verificável
Receita com QR Code leva a uma página pública de verificação com impressão/PDF, e anulação invalida o documento de forma rastreável.

## 👥 Para quem é

- **Veterinário volante/domiciliar:** prontuário por voz no celular, agenda, financeiro e Pix direto na conta.
- **Clínica e equipe:** prontuário compartilhado, internação, estoque, exames e permissões por papel.
- **Pet shop, creche e hotel:** agenda de serviços e operação integrada à clínica no plano 360°.

Teste gratuito de 14 dias em [nexovet.app.br](https://nexovet.app.br), sem cartão.

## 💻 Stack tecnológico

Next.js · TypeScript · React · Tailwind CSS · Supabase (PostgreSQL, RLS, Auth, Storage) · Vercel · GitHub Actions · Vitest · Playwright · IA generativa · Pix/Asaas

---

Criado por **Roberval Molina** — Senior Full Stack Software Engineer.
🌐 [nexovet.app.br](https://nexovet.app.br) · 📸 [@nexovet.app](https://instagram.com/nexovet.app) · 💼 [LinkedIn](https://www.linkedin.com/in/roberval-molina-862a4a135/)
