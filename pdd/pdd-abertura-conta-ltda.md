# PDD — Análise Documental e Cadastro para Abertura de Conta PJ (Sociedade Limitada — LTDA)

## 1. Objetivo do Processo
Padronizar e automatizar parcialmente a triagem, conferência cadastral e validação documental de propostas de abertura de conta de **Pessoa Jurídica — Sociedade Limitada (LTDA)**, garantindo conformidade societária, verificação de poderes de representação e prevenção a fraudes antes da efetivação do cadastro no sistema.

---

## 2. Escopo Inicial e Volume
* **Escopo da Versão 1 (MVP):** Empresas constituídas sob o tipo jurídico **Sociedade Limitada (LTDA)**. *(Nota: Outros tipos jurídicos, como Sociedade Anônima — S.A., ficam fora do escopo inicial e previstos para evolução futura).*
* **Volume médio:** 7 a 10 propostas analisadas por dia útil (~35 a 50 propostas por semana).
* **Dono / Responsável pelo Processo:** Operação de Cadastro / Análise Documental PJ (Mesa de Formalização e Abertura de Contas).

---

## 3. Sistemas Envolvidos
1. **ServiceNow (Gestão de Fila e Chamados):** Recebimento das propostas distribuídas para a fila do analista, registro de status, abertura de pendências e comunicação formal com o solicitante.
2. **Portal da Receita Federal (Comprovante de Inscrição e Situação Cadastral):** Consulta do Cartão CNPJ e validação da situação cadastral ativa.
3. **Junta Comercial Estadual (Consulta Complementar):** Consulta sob demanda para confirmar autenticidade, número ou data de registro quando houver dúvida ou ausência no documento enviado.
4. **Sistema Interno de Abertura de Contas:** Inclusão dos dados validados da empresa, sócios, administradores e procuradores para criação da conta.

---

## 4. Documentos e Dados de Entrada
Cada proposta recebida na fila contém o dossiê digital da empresa com os seguintes documentos e campos conferidos:

| Documento | Quando é exigido | Campos e Pontos Conferidos |
| :--- | :--- | :--- |
| **Contrato Social registrado na Junta Comercial** | Obrigatório em todas as propostas | Razão social, CNPJ, endereço completo, data de lavratura, número e data do registro na Junta Comercial, identificação de ato constitutivo ou número da última alteração (e objeto da alteração), consolidação contratual, capital social, quantidade e percentual de cotas por sócio, lista completa de sócios e administradores (nome completo e CPF), poderes dos administradores, forma de assinatura (isolada ou em conjunto), regras de alçada/assinatura e conferência de quem assinou o instrumento. |
| **Cartão CNPJ (Receita Federal)** | Obrigatório em todas as propostas | Razão social, CNPJ, natureza jurídica (LTDA), endereço completo e situação cadastral (**Ativa**). |
| **Documentos de Identificação** | Obrigatório para representantes legais e/ou procuradores | Nome completo, CPF, órgão emissor, validade e legibilidade para cruzamento com o Contrato Social e procurações. |
| **Declaração de Faturamento / Faturamento** | Obrigatório para empresas com **90 dias ou mais** de constituição | Dados da empresa (razão social e CNPJ) e valores referentes aos últimos **3 anos** (ou período disponível). **Dispensado** se a empresa tiver menos de 3 meses (menos de 90 dias) de abertura. |
| **Ato de Nomeação de Administrador** | Condicional (quando o Contrato Social prevê designação em ato separado) | Dados da empresa, dados dos administradores eleitos (nome e CPF), data, registro na Junta Comercial e assinaturas compatíveis com os responsáveis vigentes na data do ato. |
| **Termo de Posse de Administrador** | Condicional (quando o administrador é designado em ato separado, conforme Art. 1.062 do Código Civil) | Dados da empresa conforme Contrato Social, dados dos administradores empossados, data do termo, registro e data na Junta Comercial e conferência de assinaturas (devem bater com os diretores/administradores vigentes na data da lavratura). |
| **Procuração (física ou eletrônica)** | Condicional (quando há representação por procurador) | Dados do outorgante e outorgado, poderes específicos concedidos, prazo de validade, registro/autenticação e assinatura conforme regra de representação do Contrato Social. |

---

## 5. Regras de Negócio e Validação
1. **Consolidação Contratual:** Se o documento apresentado for uma alteração contratual, ele deve estar consolidado. Caso não esteja consolidado, é obrigatório exigir o Contrato Social primitivo e todas as alterações anteriores necessárias para recompor o quadro societário e as cláusulas vigentes.
2. **Alçada e Forma de Assinatura:** Os signatários de termos de posse, procurações e propostas devem corresponder exatamente aos administradores/diretores com poderes vigentes na data da assinatura do documento, respeitando a regra de assinatura (isolada ou conjunta).
3. **Regra de Faturamento (90 dias):** Empresas constituídas há menos de 90 dias (menos de 3 meses) são isentas da apresentação de comprovante/declaração de faturamento. Acima desse prazo, exige-se faturamento (até os últimos 3 anos) com identificação correta da empresa.
4. **Consulta à Junta Comercial:** Não é obrigatória em 100% dos casos; é acionada apenas como validação complementar quando os dados de chancela/registro no documento gerarem dúvida ou estiverem incompletos.
5. **Situação Cadastral:** O CNPJ deve constar como **Ativo** na Receita Federal e os dados cadastrais (razão social, endereço, natureza jurídica) devem coincidir entre Cartão CNPJ e Contrato Social.

---

## 6. Tratamento de Exceções e Falhas (O que acontece hoje)
* **Exceção de Negócio (Documentação incompleta, divergente ou indício de fraude):**
  * O analista interrompe a aprovação e abre uma pendência no **ServiceNow** selecionando a categoria no campo de seleção (*selectbox* de tipo de pendência e tipo de documentação).
  * É redigida uma justificativa formal, clara e amigável detalhando exatamente o documento ou informação faltante/divergente e solicitando a regularização pelo cliente/solicitante.
  * A proposta permanece retida na fila de pendência até o reenvio da documentação corrigida.
* **Exceção Técnica (Indisponibilidade de consulta externa ou falha no sistema):**
  * O analista registra a ocorrência no chamado do ServiceNow, aguarda a normalização do portal/sistema e realiza nova tentativa antes de concluir ou pendenciar o caso.

---

## 7. Oportunidades de Automação (Visão RPA + Orquestração)
* **Candidato 1 (Automação de Triagem e Consulta):** Captura automática dos dados da proposta no ServiceNow, consulta automatizada do Cartão CNPJ na Receita Federal e cruzamento inicial de campos (CNPJ, razão social, endereço, situação ativa e regra de 90 dias para dispensa de faturamento).
* **Candidato 2 (Abertura Padronizada de Pendências):** Preenchimento automático do *selectbox* e montagem de texto padrão formal/amigável no ServiceNow sempre que uma regra objetiva falhar (ex.: ausência de consolidação, faturamento ausente para empresa > 90 dias, CNPJ inativo).
* **Fronteira Humana (Decisão Crítica):** Casos com suspeita de fraude, cláusulas atípicas de poderes de administração ou procurações complexas seguem para análise humana assistida com relatório prévio gerado pelo robô.
