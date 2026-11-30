# PULSE-PE — Apresentação Geral da Aplicação

## Equipe de Desenvolvimento

- **Aylton Oliveira Silva**
- **Bruno Cauã Dias Ramos**
- **Charles Kauã Santana Barbosa**
- **João Victor Moura Braga Peretti**
- **Luíza de Deus Araújo**
- **Matheus Oliveira Lima da Silva**
- **Pedro Jonatha Santos Martins da Silva**
- **Warlley dos Santos Tenório**

---

## 1. O que é o PULSE-PE?

O **PULSE-PE** é uma plataforma web responsiva de **controle de acesso por reconhecimento facial e bilheteria digital para estádios e arenas esportivas**, desenvolvida como **Projeto Integrador do 3º período da faculdade** para colocar em prática a proposta apresentada pela **turma de Administração** para conclusão de curso. O sistema foi concebido com inspiração na modernização da **Ilha do Retiro (Pernambuco)** e expandido para partidas oficiais de todo o Brasil.

O sistema integra **visão computacional real**, **emissão de ingressos digitais com QR Code** e um **painel administrativo de validação em catraca**, permitindo que clubes, federações e gestores de arenas ofereçam uma entrada mais rápida, segura e auditável para o torcedor.

---

## 2. Qual problema o PULSE-PE resolve?

A operação tradicional de acesso a estádios enfrenta desafios recorrentes:

- **Filas extensas nos portões** por validação lenta ou manual de bilhetes;
- **Cambismo e fraude de ingressos** (revenda irregular, clonagem de códigos ou uso de múltiplas contas pela mesma pessoa);
- **Falta de rastreabilidade e segurança** na identificação de quem realmente acessa a arena;
- **Baixa integração** entre o aplicativo do torcedor e a equipe administrativa responsável pela liberação na catraca.

O **PULSE-PE** resolve esses pontos vinculando cada conta a uma **impressão digital facial única e imutável**, gerando ingressos rastreáveis por usuário e conectando o torcedor em tempo real ao painel de aprovação da administração.

---

## 3. Links do Sistema e Repositório

- **Repositório GitHub:** https://github.com/Warlley149/PULSE-PE-PROJETO-INTEGRADOR-
- **Aplicação Web em Produção (Torcedor e ADM):** https://pulse-pe-projeto-integrador.vercel.app/
- **Painel Administrativo (Acesso Restrito):** https://pulse-pe-projeto-integrador.vercel.app/admin
- **API Back-end (Documentação Swagger):** https://pulse-pe-api.onrender.com/docs

---

## 4. Tudo o que a Aplicação Faz

### 4.1. Fluxo do Torcedor

1. **Cadastro Obrigatório em 2 Etapas (Dados + Biometria Facial Real)**
   - O torcedor informa Nome Completo, CPF, E-mail, Senha e Matrícula (opcional).
   - Antes de concluir a conta, o sistema abre a câmera real do dispositivo e envia o rosto para validação no motor Python (OpenCV).
   - O motor verifica automaticamente **6 critérios de autenticidade e qualidade**: rosto único frontal, iluminação adequada, nitidez, olhos visíveis (sem óculos escuros), boca/queixo descobertos (sem máscara) e testa descoberta (sem boné/chapéu).
   - O rosto é convertido em uma assinatura matemática (_embedding_) e comparado contra **toda a base de usuários (busca 1:N)**. Se aquele rosto já tiver cadastro, o sistema bloqueia a duplicidade garantindo a regra de **1 cadastro por pessoa**.
   - Aprovado, o sistema gera uma **Impressão Facial Única** (`BIO-XXXXXXXXXXXX`), salva a foto `.jpg` em armazenamento privado na nuvem e **trava a biometria contra alterações**.

2. **Login Seguro e Isolamento Total por Conta**
   - Cada usuário acessa sua conta com e-mail e senha (protegida por hash criptográfico SHA-256).
   - Foto biométrica, dados cadastrais, ingressos gerados e notificações são estritamente isolados por conta — nenhum torcedor visualiza dados ou bilhetes de outro usuário.

3. **Passe Facial Digital (Somente Visualização)**
   - Pelo botão **ACESSAR PASSE FACIAL DIGITAL**, o torcedor visualiza sua foto facial homologada, o código único `BIO-XXXXXXXXXXXX`, nota de qualidade, titular e CPF, sem possibilidade de alterar a biometria cadastrada.

4. **Jogos Reais Atualizados Automaticamente (Brasil e Pernambuco)**
   - A tela principal exibe partidas reais conectadas ao vivo à API da **ESPN Brasil** (Brasileirão Série A, Série B, CONMEBOL Libertadores e Sul-Americana), com escudos oficiais dos clubes, datas, horários e estádios reais, somadas às partidas oficiais de **Pernambuco / Ilha do Retiro (FPF-PE)**.
   - Inclui filtros por categoria (_Todos Brasil_, _Nacional / Série A-B_, _Pernambuco (PE)_ e _Ilha do Retiro_) e botão **Atualizar Jogos**.

5. **Emissão de Ingresso Digital, Setor/Portão e QR Code**
   - Ao escolher uma partida, o torcedor seleciona o setor desejado (com portão designado e endereço de acesso) e gera seu ingresso individual com código `PE-XXXXXX` e **QR Code escaneável**.
   - O status do ingresso acompanha em tempo real a decisão do administrador:
     - **Aguardando ADM:** bilhete emitido e pronto para conferência.
     - **Entrada Aprovada ✓:** libera o **Comprovante Oficial de Entrada Liberada**.
     - **Entrada Reprovada ✕:** bloqueia o acesso na catraca e exibe ao torcedor o motivo informado pela administração.

6. **Perfil, Carteirinha Digital, Dependentes e Central de Notificações**
   - Gestão de dados complementares (plano de sócio, categoria, telefone, RG/CNH, acessibilidade no estádio), cadastro de dependentes, visualização da **Carteirinha Digital do Sócio**, central de notificações com contador de avisos não lidos, suporte e informações de Privacidade & LGPD.

---

### 4.2. Fluxo do Administrador da Arena (`/admin`)

1. **Acesso Restrito sem Necessidade de Biometria**
   - O operador autorizado entra com credenciais administrativas e recebe uma sessão protegida por cookie `HttpOnly` assinado via HMAC-SHA256.
2. **Scanner de QR Code pela Câmera e Busca Manual**
   - Na catraca, o ADM pode abrir a câmera para ler o QR Code do ingresso do torcedor diretamente ou digitar/colar o código `PE-XXXXXX`.
3. **Lista Geral de Todos os Bilhetes (Todos os Usuários)**
   - Visualização unificada de todos os ingressos gerados na plataforma, com filtros por status (_Todos_, _Pendentes_, _Aprovados_, _Reprovados_), barra de busca (código, titular, CPF, e-mail, partida ou setor) e indicadores em tempo real de bilhetes e torcedores únicos.
4. **Decisão Administrativa em Tempo Real**
   - Com um clique, o ADM pode **Aprovar Entrada** (gerando o comprovante digital), **Reprovar Entrada** (inserindo justificativa visível ao torcedor) ou **Voltar para Pendente**.

---

## 5. Arquitetura e Armazenamento em Nuvem

O PULSE-PE opera 100% em nuvem com separação clara de camadas:

- **Front-end (Vercel):** Next.js 16 + React + TypeScript + Tailwind CSS (HTTPS automático para uso da câmera em celulares).
- **Back-end (Render):** API REST em Python com FastAPI, OpenCV, NumPy e compressão GZip.
- **Banco de Dados e Storage (Supabase):** PostgreSQL gerenciado na nuvem com 5 tabelas (`users`, `dependents`, `tickets`, `biometric_logs` e `notifications`) e bucket privado `faces` para armazenamento seguro das imagens biométricas em `.jpg`.

---

## 6. Diferenciais do Projeto

- **Biometria Facial Real (não simulada):** validação de imagem e extração de assinatura facial feitas de fato em Python com OpenCV, incluindo auditoria de todas as tentativas.
- **Dados Esportivos Reais ao Vivo:** partidas e escudos oficiais sincronizados diretamente com a ESPN Brasil + FPF-PE.
- **Segurança e Conformidade:** senhas com hash SHA-256, sessão ADM com cookie `HttpOnly`, fotos biométricas em storage privado e isolamento completo por usuário.
- **Qualidade Validada com Cypress (E2E):** fluxos críticos da interface testados de forma automatizada com Cypress.
- **Pronto para Uso Real em Celular e Computador:** publicado na nuvem com performance otimizada (conexão persistente com o banco, compressão de imagens e cache de partidas).
