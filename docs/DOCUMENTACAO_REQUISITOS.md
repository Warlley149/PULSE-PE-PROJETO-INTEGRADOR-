# Documentação Técnica — Atendimento aos Requisitos Obrigatórios

**Projeto:** PULSE-PE — Plataforma de Acesso Biométrico Facial e Bilheteria Digital para Estádios _(Projeto Integrador — 3º Período, em parceria com a turma de Administração)_  
**Repositório GitHub:** https://github.com/Warlley149/PULSE-PE-PROJETO-INTEGRADOR-  
**Aplicação em Produção (Vercel):** https://pulse-pe-projeto-integrador.vercel.app/  
**API em Produção (Render / Swagger):** https://pulse-pe-api.onrender.com/docs

**Integrantes do Grupo:**  
Aylton Oliveira Silva • Bruno Cauã Dias Ramos • Charles Kauã Santana Barbosa • Luíza de Deus Araújo • Matheus Oliveira Lima da Silva • Pedro Jonatha Santos Martins da Silva • Warlley dos Santos Tenório • João Victor Moura Braga Peretti

---

## Quadro-Resumo de Conformidade

| Requisito                             |  Status  | Evidência Prática no Sistema                                                                                                                                                                               |
| :------------------------------------ | :------: | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **3.1. Desenvolvimento do MVP**       | Atendido | Aplicação funcional publicada em produção (Vercel + Render + Supabase), testável em computador e celular.                                                                                                  |
| **3.2. Funcionalidades Essenciais**   | Atendido | Cadastro com biometria facial real (OpenCV), bloqueio de rosto duplicado (1:N), jogos reais ao vivo (ESPN Brasil + FPF-PE), emissão de ingressos com QR Code e painel administrativo protegido (`/admin`). |
| **3.3. Tecnologias e Banco de Dados** | Atendido | Next.js 16, React, TypeScript, Tailwind CSS, Python FastAPI, OpenCV, PostgreSQL (Supabase) + Storage privado (`faces`) + fallback local SQLite.                                                            |
| **3.4. Interface e Usabilidade**      | Atendido | Layout responsivo (mobile e desktop), fluxo guiado de cadastro em 2 etapas, feedback visual imediato, leitura de QR Code por câmera e modal de visualização do Passe Facial Digital.                       |

---

## 3.1. Desenvolvimento do MVP

O **PULSE-PE** foi desenvolvido e entregue como um **MVP (Produto Mínimo Viável) totalmente funcional e publicado na nuvem**, permitindo que o professor e os avaliadores realizem testes práticos reais tanto no computador quanto no celular (com suporte a HTTPS e acesso nativo à câmera).

### Fluxo prático demonstrável no MVP:

1. **Acesso Inicial Protegido:** ao abrir o site, o visitante passa obrigatoriamente pela tela de **Login** (Torcedor ou Administrador) ou **Cadastro**.
2. **Cadastro Completo com Validação Facial Real:** o torcedor preenche seus dados (Nome, CPF, E-mail, Senha e Matrícula opcional) e, na Etapa 2 obrigatória, realiza a captura do rosto pela câmera do dispositivo, validada em tempo real pelo motor de visão computacional em Python (OpenCV).
3. **Escolha de Jogos Reais e Emissão de Ingresso:** autenticado, o torcedor visualiza partidas reais atualizadas automaticamente, escolhe o setor/portão desejado e gera seu ingresso digital com código único (`PE-XXXXXX`) e **QR Code escaneável**.
4. **Validação na Catraca pelo Administrador (`/admin`):** o operador autorizado acessa o painel restrito, lê o QR Code pela câmera (ou seleciona o bilhete na lista geral de todos os usuários), **aprova** ou **reprova** a entrada com justificativa, e o torcedor recebe o status atualizado em tempo real com **Comprovante de Entrada Liberada** ou **Bloqueio na Catraca**.

---

## 3.2. Implementação das Funcionalidades Essenciais

Todas as funcionalidades implementadas respondem diretamente à proposta de modernização, segurança e controle de acesso em estádios (com foco na gestão administrativa, combate ao cambismo e agilidade na entrada):

### A. Gestão de Usuários e Biometria Facial Única (Antifraude)

- **Cadastro Biométrico Obrigatório e Imutável:** todo torcedor realiza o cadastro facial uma única vez (`face_locked = true`). Após validado, a biometria fica travada contra alterações — impedindo a troca de titularidade fraudulenta.
- **6 Verificações Reais de Visão Computacional (OpenCV):**
  1. Detecção de rosto único e frontal;
  2. Verificação de iluminação adequada e equilíbrio de sombras;
  3. Verificação de nitidez da imagem (variância Laplaciana);
  4. Detecção de olhos visíveis (bloqueio de óculos escuros/reflexos);
  5. Detecção da região inferior do rosto descoberta (bloqueio de máscaras/obstruções);
  6. Detecção da região frontal descoberta (bloqueio de bonés/chapéus).
- **Impressão Digital Facial Única (`BIO-XXXXXXXXXXXX`) e Bloqueio 1:N:** o back-end extrai um vetor matemático (_embedding_ HOG + DCT) do rosto e compara com **todos os usuários já cadastrados no banco**. Se a mesma pessoa tentar criar uma segunda conta com outro e-mail ou CPF, o sistema identifica a duplicidade e bloqueia o cadastro.
- **Isolamento Estrito de Contas:** cada usuário enxerga exclusivamente a sua foto facial, os seus ingressos e as suas notificações.
- **Passe Facial Digital (Somente Visualização):** botão dedicado para o torcedor consultar sua foto homologada, nota de qualidade e código único `BIO-XXXXXXXXXXXX`, sem permissão de edição.

### B. Catálogo de Jogos Reais e Bilheteria Digital

- **Integração em Tempo Real com API Esportiva Confiável:** o sistema consome ao vivo a API oficial da **ESPN Brasil** (Brasileirão Série A, Série B, CONMEBOL Libertadores e Sul-Americana), exibindo datas, horários, estádios e escudos oficiais reais dos clubes, além da base oficial de partidas de **Pernambuco / Ilha do Retiro (FPF-PE)**.
- **Filtros por Região e Atualização Manual/Automática:** filtros para _Todos Brasil_, _Nacional / Série A-B_, _Pernambuco (PE)_ e _Ilha do Retiro_, com cache otimizado de 5 minutos e botão de atualização sob demanda.
- **Emissão de Ingressos com QR Code Padrão Oficial:** geração de código alfanumérico (`PE-XXXXXX`) e QR Code real compatível com qualquer leitor óptico ou câmera de celular, associado a setor, subsetor e portão designado.

### C. Portal Administrativo Restrito (`/admin`)

- **Autenticação Segura por Cookie `HttpOnly` (HMAC-SHA256):** o Administrador (`admin@pulsepe.gov.br`) tem acesso direto sem necessidade de cadastro biométrico, protegido por sessão assinada no servidor.
- **Lista Unificada de Todos os Usuários:** exibe em tempo real todos os ingressos gerados por qualquer usuário da plataforma, com contadores (Total, Pendentes, Aprovados, Reprovados e Torcedores Únicos) e busca por código, titular, CPF, e-mail, partida ou setor.
- **Scanner de QR Code na Câmera + Busca Manual:** permite ler o QR Code diretamente pela câmera do dispositivo do operador na catraca.
- **Aprovação, Reprovação com Motivo e Comprovante Digital:** o ADM pode aprovar a entrada (liberando o **Comprovante de Entrada Liberada**), reprovar informando o motivo (bloqueando imediatamente o passe do torcedor) ou retornar o bilhete para pendente.

---

## 3.3. Tecnologias e Banco de Dados

As tecnologias foram selecionadas pela confiabilidade, desempenho, escalabilidade em nuvem e aderência ao mercado atual:

### Arquitetura Geral do Sistema

```mermaid
flowchart LR
    U["Torcedor / ADM (Web & Mobile HTTPS)"] --> FE["Front-end Next.js 16 (Vercel)"]
    FE -->|API REST JSON + GZip| BE["Back-end Python FastAPI + OpenCV (Render)"]
    FE -->|Jogos ao Vivo| ESPN["ESPN Brasil API + FPF-PE"]
    BE -->|Conexão Persistente PostgreSQL| DB[("Supabase PostgreSQL")]
    BE -->|Upload Assíncrono .jpg| ST[("Supabase Storage: bucket faces")]
```

### Stack Tecnológica

| Camada                   | Tecnologias Utilizadas                                                                                               | Justificativa Técnica                                                                                                                                   |
| :----------------------- | :------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Front-end**            | **Next.js 16** (App Router), **React**, **TypeScript**, **Tailwind CSS**, `qrcode`                                   | Alta performance, tipagem estática segura, renderização moderna e responsividade completa em desktop e mobile.                                          |
| **Back-end**             | **Python 3.11**, **FastAPI**, **Uvicorn**, **OpenCV (`opencv-python-headless`)**, **NumPy**, **Pydantic**, **HTTPX** | Ecossistema consolidado para visão computacional, validação rigorosa de dados, compressão GZip e alta velocidade de resposta.                           |
| **Banco de Dados**       | **PostgreSQL (Supabase Cloud)** com driver `psycopg 3` _(+ fallback SQLite local `pulse_pe.db`)_                     | Banco relacional robusto na nuvem com integridade referencial, restrições `UNIQUE` (CPF, e-mail e impressão facial) e conexão persistente reutilizável. |
| **Storage de Imagens**   | **Supabase Storage** (bucket privado `faces`)                                                                        | Armazenamento físico em nuvem dos arquivos `.jpg` das faces cadastradas com acesso restrito via `service_role` (conformidade LGPD).                     |
| **Hospedagem / Deploy**  | **Vercel** (Front-end) + **Render** (Back-end Python) + **Supabase** (Dados e Storage)                               | Separação de responsabilidades em nuvem, HTTPS automático para câmera mobile e persistência real de dados.                                              |
| **Testes Automatizados** | **Cypress (E2E)**                                                                                                    | Validação automatizada ponta a ponta dos principais fluxos da interface e navegação do usuário.                                                         |

### Estrutura do Banco de Dados (5 Tabelas no PostgreSQL / Supabase)

1. **`users`**: dados cadastrais do torcedor, senha protegida por hash SHA-256 com salt, `face_fingerprint_id` único, vetor biométrico (`face_embedding_json`), nota de qualidade, trava `face_locked` e caminho da foto no Storage.
2. **`dependents`**: dependentes e convidados vinculados à conta do titular.
3. **`tickets`**: registro centralizado de todos os ingressos gerados por todos os usuários, incluindo status de validação administrativa, motivo de reprovação, data e responsável pela revisão.
4. **`biometric_logs`**: trilha de auditoria de todas as tentativas de cadastro e verificação facial (aprovadas ou recusadas, com métricas e motivos).
5. **`notifications`**: histórico de avisos e comunicados por usuário.

---

## 3.4. Interface e Usabilidade

A interface do **PULSE-PE** foi projetada com foco em clareza visual, baixa fricção operacional e responsividade total:

- **Design Responsivo (Mobile-First e Desktop Full-Screen):** adaptação fluida entre telas de smartphone (uso típico do torcedor na fila do estádio) e telas largas (uso do operador administrativo na gestão de bilhetes).
- **Hierarquia Visual e Navegação Simplificada:**
  - Cabeçalho fixo com identidade visual própria (**Pulse-pe** + favicon personalizado), sino de notificações com contador de não lidas e menu suspenso do perfil com foto biométrica real.
  - Fluxo de cadastro guiado em 2 etapas claras (_Dados Cadastrais → Captura Facial_) com instruções objetivas na tela (local iluminado, sem óculos, sem boné).
- **Feedback Imediato ao Usuário:**
  - Indicador ao vivo de qualidade de iluminação durante a captura pela câmera;
  - Checklist detalhado de aprovação/reprovação facial exibindo exatamente qual critério precisa ser ajustado;
  - Selos coloridos de status (_BIOMETRIA VERIFICADA_, _AGUARDANDO ADM_, _ENTRADA APROVADA ✓_, _ENTRADA REPROVADA ✕_), notificações _toast_ e atualização otimista instantânea no Painel ADM.
- **Desempenho e Fluidez:**
  - Redimensionamento automático da foto capturada (`640px`, JPEG otimizado) para envio rápido mesmo em redes móveis 4G;
  - Cache de jogos oficiais (`/api/jogos`), compressão GZip na API Python e _warm-up_ silencioso do servidor em segundo plano.
- **Privacidade e LGPD:** seção dedicada de Privacidade & LGPD, fotos armazenadas em bucket privado no Supabase e biometria protegida contra alterações indevidas.
