[00:49, 08/12/2026] Tauane Ribeiro: Test Evidence

This folder contains illustrative evidence related to the Quick Transfer testing project.

The materials demonstrate test scenarios involving ICCID transfer validation, connectivity checks, and traffic continuity between a mobile phone and a smartwatch.

Note: All data used in demonstration materials is fictitious. No confidential company information is included.
[02:02, 08/12/2026] Tauane Ribeiro: PLANO DE TESTE — REGRESSÃO SAP HANA

Projeto 02 | Migração e atualização de ambiente SAP

⸻

1. Visão geral do projeto

Projeto de testes de regressão realizado no contexto de alteração do ambiente SAP E8Q para SAP HANA.

A estratégia consiste na reexecução de cenários funcionais existentes, com o objetivo de garantir que funcionalidades, regras de negócio, parametrizações, integrações e processos continuem operando corretamente no novo ambiente.

A validação contempla fluxos de cotação, incremento de linhas, processamento de ordens, inspeção, aprovação, compra, doação e devolução de aparelhos.

2. Objetivo

Garantir a integridade e a continuidade dos processos de negócio após a migração para SAP HANA, identificando possíveis regressões, divergências de comportamento e falhas de integração entre os sistemas envolvidos.

3. Escopo dos testes

* Testes funcionais.
* Testes de regressão.
* Testes ponta a ponta (E2E).
* Validação de regras de negócio.
* Validação de parametrizações.
* Validação de dados cadastrais.
* Testes de integração entre sistemas.
* Validação de fluxos de aprovação e recusa.
* Processamento e finalização de ordens.
* Validação de compra, doação e devolução de aparelhos.

4. Sistemas envolvidos

* CPC
* SAP / SAP HANA
* Mobile
* CRM

5. Pré-requisitos para execução

Antes do início dos testes, devem ser validadas as seguintes condições:

1. RBAs do ambiente equalizadas conforme produção: CPC, SAP e Mobile.
2. Usuário configurado com canal CORP - GE e perfil CPC_GEGOVBKO_ANA, sem perfil administrativo.
3. Parametrização da centralização de estoque preenchida.
4. Parametrizações anteriores preenchidas: flag mercado e definição de CD por canal CPC x canal SAP.
5. Clientes migrados no CPC, segmento Grandes Contas.
6. Relacionamento entre CRM Account e Customers:
    * CRM Account com endereço principal AM e Customers AM e SP.
    * CRM Account com endereço principal PA e Customer PA.
7. Hierarquia criada no CPC.
8. Evidência do estoque ZT438 antes da geração da cotação.

Critério: todos os pré-requisitos devem ser verificados e evidenciados antes do início da execução.

6. Cenário principal — Cotação única com incremento de linhas

Objetivo

Validar a criação de uma cotação única contemplando três ordens de aparelhos e SIM Cards, considerando diferentes clientes, localidades e condições de pagamento.

Massa de teste

Ordem	CRM Account	Customer	DDD	Condição
01	AM	AM	92	Comodato
02	AM	SP	11	Comodato
03	PA	PA	91	Comodato

Passos de execução

1. Validar e evidenciar os oito pré-requisitos.
2. Consultar e registrar o estoque ZT438.
3. Iniciar a criação de uma cotação única.
4. Adicionar a solicitação referente ao Customer AM, DDD 92.
5. Adicionar a solicitação referente ao Customer SP, DDD 11.
6. Adicionar a solicitação referente ao Customer PA, DDD 91.
7. Validar as três ordens de aparelhos e SIM Cards.
8. Realizar a recusa na etapa de Inspeção.
9. Validar o comportamento do sistema após a recusa.
10. Realizar a aprovação na Inspeção.
11. Avançar com o processamento da cotação.
12. Acompanhar o processamento das ordens.
13. Validar a finalização das três ordens.

Resultados esperados

* Cotação criada corretamente.
* Três solicitações vinculadas à mesma cotação.
* Regras de negócio respeitadas.
* Recusa e aprovação registradas corretamente.
* Processamento concluído sem divergências.
* Todas as ordens finalizadas com sucesso.

7. Matriz de cenários de regressão

Abaixo estão os cenários previstos para reexecução e validação no ambiente SAP HANA.

ID	Cenário de teste	Tipo
CT001	Operação com cliente de São Paulo (SP)	Funcional / Regressão
CT002	Operação com cliente do Rio de Janeiro (RJ)	Funcional / Regressão
CT003	Fluxo de compra de aparelhos	Funcional
CT004	Fluxo de doação de aparelhos	Regra de negócio
CT005	Cliente segmento Grandes Contas	Regressão
CT006	Cliente segmento Pequenas Empresas	Regressão
CT007	Cliente segmento Governo	Regressão
CT008	Fluxo de devolução de aparelho	Funcional / Regressão
CT009	Cotação única com incremento de linhas	Ponta a ponta
CT010	Recusa na etapa de Inspeção	Fluxo de aprovação
CT011	Aprovação na etapa de Inspeção	Fluxo de aprovação
CT012	Finalização de ordens de aparelhos e SIM Cards	Integração / Ponta a ponta

8. Estratégia de execução

Os testes devem ser executados considerando os cenários funcionais previamente existentes no ambiente anterior.

A execução no novo ambiente SAP HANA deve contemplar:

1. Preparação e validação das massas de teste.
2. Conferência dos pré-requisitos.
3. Reexecução dos cenários funcionais.
4. Validação dos resultados apresentados pelo sistema.
5. Comparação dos comportamentos entre os ambientes, quando aplicável.
6. Registro de divergências e inconsistências.
7. Abertura de defeitos quando identificadas falhas.
8. Reteste após correção.
9. Validação de regressão.
10. Consolidação dos resultados.

9. Critérios de aprovação

Um cenário será considerado aprovado quando:

* O sistema apresentar o comportamento esperado.
* As regras de negócio forem respeitadas.
* Os dados processados estiverem consistentes.
* As integrações envolvidas ocorrerem corretamente.
* Não forem identificadas divergências que comprometam o fluxo.
* O resultado estiver devidamente evidenciado.

10. Registro de execução

Modelo de acompanhamento dos testes:

ID	Cenário	Resultado obtido	Status
CT001	Operação SP	A preencher	Pendente
CT002	Operação RJ	A preencher	Pendente
CT003	Compra	A preencher	Pendente
CT004	Doação	A preencher	Pendente
CT005	Grandes Contas	A preencher	Pendente
CT006	Pequenas Empresas	A preencher	Pendente
CT007	Governo	A preencher	Pendente
CT008	Devolução de aparelho	A preencher	Pendente
CT009	Cotação única	A preencher	Pendente
CT010	Recusa na Inspeção	A preencher	Pendente
CT011	Aprovação na Inspeção	A preencher	Pendente
CT012	Finalização das ordens	A preencher	Pendente

Legenda:

* Aprovado: comportamento conforme esperado.
* Reprovado: comportamento divergente do esperado.
* Bloqueado: impedimento para execução.
* Pendente: cenário ainda não executado.

11. Evidências de teste

As evidências devem demonstrar a execução dos cenários e os resultados obtidos.

Exemplos de evidências:

* Validação de pré-requisitos.
* Consulta de estoque ZT438.
* Criação e processamento de cotação.
* Fluxos de recusa e aprovação.
* Processamento das ordens.
* Validação de devolução de aparelho.
* Registro de inconsistências e retestes.

As evidências publicadas neste portfólio devem ser demonstrativas e anonimizadas, sem exposição de informações confidenciais, dados de clientes ou informações internas da empresa.

12. Competências aplicadas

* Análise de requisitos e regras de negócio.
* Planejamento e elaboração de cenários de teste.
* Execução de testes funcionais e regressivos.
* Testes ponta a ponta.
* Validação de integrações entre sistemas.
* Análise de pré-condições e massas de teste.
* Identificação e documentação de defeitos.
* Retestes e validação de correções.
* Organização de evidências.
* Análise de resultados.

13. Considerações finais

A estratégia de regressão tem como finalidade reduzir riscos relacionados à migração de ambiente, assegurando a continuidade dos processos existentes e a consistência dos resultados no SAP HANA.

A documentação demonstra a aplicação de práticas de QA voltadas à qualidade, rastreabilidade e validação de processos críticos de negócio.

⸻

Portfólio profissional de QA — Projeto demonstrativo baseado em experiência prática, com informações sensíveis e identificadores internos tratados de forma controlada.
