# Desafio AWS CloudFormation - DIO

## Sobre o projeto
Neste desafio, meu objetivo foi implementar minha **primeira Stack usando AWS CloudFormation**. A ideia era colocar em prática tudo que aprendi sobre **Infraestrutura como Código (IaC)**, criando recursos na AWS de forma automatizada e organizada.

Durante a atividade, trabalhei com **instâncias EC2**, configurei **servidores web**, ajustei **Security Groups** e testei a inicialização das instâncias usando **UserData**. Tudo isso me ajudou a entender melhor como provisionar infraestrutura de forma repetível e confiável.

---

## Objetivos de aprendizado
- Criar templates em **YAML/JSON** para automatizar a infraestrutura.
- Aplicar conceitos de CloudFormation na prática.
- Explorar boas práticas de **versionamento e reutilização** de templates.
- Compartilhar o conhecimento de forma clara usando **GitHub**.

---

## 1. Preparação
Antes de começar, configurei o **AWS CLI** e organizei meu repositório no GitHub para versionar os templates e o README. Também planejei a Stack que queria criar, definindo:
- Quantas instâncias EC2 seriam necessárias;
- Quais regras de Security Group precisavam existir;
- Quais servidores web deveriam ser configurados.

## 2. Criando o template CloudFormation
Criei o arquivo YAML contendo:
- Definição das instâncias EC2;
- Configuração de **Security Groups** (regras de entrada e saída);
- Provisionamento de volumes EBS;
- Script de inicialização (UserData) para instalar e configurar o servidor web automaticamente.

Depois, validei o template usando o console da AWS e o CLI para garantir que não haveria erros durante o deploy.

## 3. Deploy da Stack
- Criei a Stack pelo CloudFormation.
- Acompanhei a criação dos recursos pelo console e logs.
- Testei as instâncias EC2 para confirmar que o SSH estava funcionando e que o servidor web estava ativo.

## 4. Aprendizados
- CloudFormation facilita replicar ambientes e acelerar a criação de infraestrutura de forma segura.
- Como os recursos dependem uns dos outros dentro de um template.


