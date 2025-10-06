![Diagrama Draw.io](stepfunctions.png)

### **Explorando Workflows com AWS Step Functions**

##**Descrição**

Este repositório abrange a documentação referente ao desafio proposto no Bootcamp Santander Code Girls, tendo como ponto central a **Consolidação de Workflows Automatizados** por meio da utilização de **AWS Step Functions**.

O propósito é efetuar o registro de anotações, insights e conhecimentos adquiridos durante as aulas. Este material visa servir como recurso de apoio para estudos subsequentes e como referência para futuras implementações em ambientes reais.

Os Workflows automatizados têm como objetivo otimizar a produtividade e eficiência, eliminando gargalos, padronizando e executando tarefas.

O que é **WORKFLOWS COM AWS STEP FUNCTIONS?**

Workflows automatizados com AWS Step Functions são sequências de etapas (ou >“ fluxo de trabalho”) que orquestram diversos serviços da AWS para automatizar processos, criar microsserviços, construir pipelines de dados e machine learning. 
Permite definir, visualizar e gerencias o fluxo de trabalho através de um editor gráfico sem a necessidade de escrever muitos códigos, operando automaticamente com tratamentos de erros, novas tentativas, passagem de parâmetros e gerenciamento de estado.

**Como funciona**

-A.	*Definição visual de fluxos*: utiliza um editor visual denominado de Workflow Studio de arrastar e soltar os States para criar fluxos de trabalho, transformando esses fluxos em código Amazon States Language (ASL), que é um formato JSON estruturado.

-B.	*Orquestração de serviços*: O Step Functions organiza a interação entre diversos serviços da AWS (tais como: Lambda, Glue, S3, EC2) e aplicações distribuídas, garantindo que as etapas sejam executadas na ordem correta.

-C.	*Gerenciamento de estado e erros*: O serviço lida com a passagem de informações entre os estados, o registro de entradas e saídas, o tratamento de erros e as novas tentativas de execução.

-D.	*Tipos de fluxo*: Standard e Express
--1.	Standard: Utilizado para processo longos e auditáveis, com histórico de execução detalhado e duração de até um ano.
--2.	Express: Ideal para cargas de trabalho de alta taxa de eventos, como streaming de dados, com duração de até cinco minutos.

**Benefícios do Step Functions** 

*Integração Rápida* – Criar rapidamente uma interface simples com o Workflow Studio, um recurso de arrastar e soltar para expressar lógicas de negócios.

*Automação Simples* – Automatize fluxos de trabalho sem a necessidade de manutenção do código.

*Processar Dados sob Demanda* – Utilize código para processar dados em grande escala.

*Visualização da Arquitetura Orientada por Eventos* – Oferece um diagrama visual e interativo que exibe a ordem, o status e o caminho exato que os eventos percorreram em seu fluxo de trabalho. (1)

Referências: (1) https://aws.amazon.com/pt/step-functions/

**Aprenda como começar a usar o Step Functions**

Para começar a usar o AWS Step Functions e orquestrar seus primeiros Workflows sem servidor, acesse o link abaixo, e veja como é fantástico este serviço da AWS.

Link: https://docs.aws.amazon.com/step-functions/latest/dg/getting-started.html

Um workflow ou máquina de estados no Step Functions é uma sequência de Estados. Os estados são divididos em duas **principais categorias no Workflow Studio**:

-**Ações** (Actions): Representam unidades de trabalho que o workflow executa, como chamar outro serviço AWS (por exemplo, invocar uma função Lambda, colocar um item no DynamoDB, publicar uma mensagem no SNS, etc.). Estes são geralmente definidos como estados do tipo Task.

-**Fluxo** (Flow): Representam a lógica de controle da máquina de estados, definindo como o workflow avança de um estado para o outro. Exemplos incluem:

--Choice: Adiciona lógica if-then-else (tomada de decisão).

--Parallel: Permite que o workflow execute ramificações de estados em paralelo.

--Map: Adiciona um loop for-each (iterar sobre uma lista de dados).

--Wait: Pausa o workflow por um período de tempo específico.

--Pass: Passa a entrada para a saída, podendo injetar dados.

--Succeed/Fail: Encerram a execução do workflow com sucesso ou falha, respectivamente.

**Como Testar o Workflow**

 Vamos exemplificar com um "Processamento de Arquivo S3"
1.	Criar um Bucket de Entrada no AWS S3 para receber o novo arquivo.
2.	Implementar uma função AWS Lambda para manipular o arquivo recebido.
3.	Configurar o Step Functions com as etapas do fluxo.
4.	Criar um Bucket de Saída no S3 para armazenar o arquivo processado com sucesso.
5.	Configurar notificação via AWS SNS para alertar sobre o status final do processamento.

![Diagrama Draw.io](workflows_stepfunctions.drawio.png)

**Em Resumo**:
 S3 entrada   → Lambda Processa  → Step Functions orquestra →  S3 saída → SNS avisa o resultado

O Serviço ***AWS Step Functions*** veio, de fato, para automatizar e simplificar fluxos de trabalho complexos, visando agilizar a orquestração dos serviços e garantir que processo de múltiplas etapas sejam executados de forma resiliente e auditável.



