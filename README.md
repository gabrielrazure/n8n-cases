# 📄 README — Agente de Atendimento WhatsApp com RAG (Clínica DEV)

## 📌 Visão Geral

Este workflow no **n8n** implementa um agente inteligente de atendimento via WhatsApp, com **RAG (Retrieval-Augmented Generation)** como componente central.

O sistema é responsável por:

* Atender pacientes automaticamente
* Entender mensagens (texto, áudio, imagem)
* Gerenciar contexto de conversa
* **Consultar base de conhecimento via RAG**
* Agendar, remarcar e cancelar consultas
* Integrar com Google Calendar
* Responder de forma humanizada usando IA

O fluxo utiliza **OpenAI + memória + RAG + automações** para simular uma atendente real chamada **Sofia**, garantindo respostas **precisas, atualizadas e confiáveis**.

---

## 🧠 Destaque: Arquitetura com RAG

O grande diferencial deste projeto é o uso de **RAG (Retrieval-Augmented Generation)**, que permite ao agente:

* Buscar informações em uma base externa antes de responder
* Evitar alucinações do modelo
* Garantir respostas alinhadas com a clínica
* Utilizar conteúdos como:

  * FAQs
  * Procedimentos
  * Regras internas
  * Informações médicas/operacionais

### 🔎 Como funciona o RAG no fluxo

1. Usuário envia mensagem
2. Sistema processa e normaliza
3. **RAG consulta base de conhecimento (vector store / banco)**
4. Recupera os documentos mais relevantes
5. Injeta contexto no prompt do agente
6. IA gera resposta fundamentada

📌 **Resultado:** respostas muito mais confiáveis e controladas

---

## ⚙️ Arquitetura do Fluxo

### 🔁 Entrada

* **Webhook (`/evolution`)**

  * Recebe mensagens do WhatsApp via Evolution API

---

## 🧠 Pipeline de Processamento

### 1. 📥 Captura e normalização

Extrai:

* telefone
* nome
* mensagem
* timestamp

**Nodes principais:**

* Webhook
* Set (phone_number, name)
* conversation

---

### 2. 🧾 Registro e identificação do usuário

* Busca usuário no banco (Supabase)
* Se não existir → cria registro

**Nodes:**

* Get a row
* Create a row

---

### 3. 🧠 Buffer de mensagens (anti-spam / anti-fragmentação)

* Armazena mensagens no Redis
* Aguarda alguns segundos
* Junta tudo em uma única mensagem

📌 Evita respostas quebradas

**Nodes:**

* Redis (push)
* Wait
* Redis (get)
* Redis (delete)

---

### 4. 🔎 RAG — Recuperação de Conhecimento

Antes de acionar o agente, o fluxo executa:

* Busca semântica em base vetorial
* Recuperação de contexto relevante
* Filtragem por similaridade

**Fontes possíveis:**

* Base de FAQs
* Documentação da clínica
* Procedimentos
* Políticas internas

📌 **Essa etapa garante que o agente responda com base em dados reais, não apenas no modelo.**

---

### 5. 💬 Gerenciamento de memória

* Histórico da conversa
* Contexto recente (janela de memória)

**Nodes:**

* Memory Manager
* Postgres Chat Memory

---

### 6. 🤖 Processamento com IA

* Modelo: GPT (OpenAI)
* Prompt enriquecido com:

  * Contexto do usuário
  * Memória
  * **Dados do RAG**

**Node:**

* AI Agent

---

## 🧠 Lógica do Agente (Sofia)

### 🪜 Etapas de atendimento

1. Saudação
2. Identificação do paciente
3. Entendimento da necessidade
4. **Consulta ao conhecimento (RAG quando necessário)**
5. Apresentação da solução
6. Agendamento

---

## 📅 Integração com Google Calendar

### Funcionalidades:

* ✅ Ver disponibilidade (`listar_eventos`)
* ✅ Criar evento (`criar_evento`)
* ✅ Reagendar
* ✅ Cancelar (`deletar_evento`)

---

### ⏰ Regras de horários

* Manhã: 08h–11h
* Tarde: 13h–17h
* 12h–13h: indisponível

---

### 📌 Regras críticas

* IA **NUNCA assume horários**
* Sempre consulta calendário antes
* Não agenda sem confirmação
* Não agenda sem nome do paciente

---

## 🔄 Fluxos suportados

### 📅 1. Agendamento

* Coleta dados
* Verifica disponibilidade
* Confirma
* Cria evento

---

### 🔁 2. Reagendamento

* Localiza evento
* Valida titularidade
* Sugere novos horários
* Atualiza evento

---

### ❌ 3. Cancelamento

* Busca evento
* Valida telefone
* Remove evento

---

### 🔍 4. Consulta de agendamento

* Busca no Google Calendar
* Confirma ou informa ausência

---

## 🔐 Validação de segurança

* Verificação de titularidade via telefone
* Proteção contra alteração indevida

---

## 🧹 Pós-processamento da resposta

### 🔧 Code Node

* Parse do JSON do agente
* Tratamento de erros
* Split de mensagens longas

---

## ✉️ Envio da resposta

* Envio via Evolution API (WhatsApp)

---

## 🧩 Outros recursos

### 🎧 Suporte a mídia

* Áudio
* Imagens
* Conversão para base64

---

### ⛔ Proteções implementadas

* Anti-loop
* Anti-resposta duplicada
* Anti-fragmentação
* Anti-contexto inválido

---

## 🚀 Tecnologias utilizadas

* n8n
* OpenAI (GPT)
* **RAG (Vector Database / Embeddings)**
* Redis
* Supabase
* PostgreSQL
* Google Calendar API
* Evolution API (WhatsApp)

---

## 🧠 Diferenciais do fluxo

* 🔎 **RAG integrado (principal diferencial)**
* Respostas baseadas em dados reais
* Redução de alucinação da IA
* Atendimento humanizado
* Memória contextual
* Controle rigoroso de agenda
* Arquitetura pronta para escala

---

## 📌 Observações importantes

* O agente **não usa histórico para agenda**, apenas o Google Calendar
* O **RAG é utilizado para conhecimento, não para agenda**
* Sempre responde em mensagem única e natural
* Otimizado para WhatsApp

---

## 📈 Possíveis melhorias

* Interface de gestão da base RAG
* Upload automático de documentos
* Feedback loop para melhorar embeddings
* Dashboard de agendamentos
* Integração com CRM
* Follow-up pós-consulta

---
