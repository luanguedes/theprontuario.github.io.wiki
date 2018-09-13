**Documentação de Arquitetura**

**1. Introdução**

**1.1. Finalidade**

Este documento fornece uma visão arquitetural abrangente do sistema “The Prontuário”, usando diversas visões de arquitetura para representar diferentes aspectos do sistema. Ele pretende capturar e transmitir as decisões arquiteturas significativas que foram tomadas em relação ao sistema.

**1.2. Escopo**

Este documento se trata da implementação e uso da arquitetura do “The Prontuário”, com explicação das funcionalidades, visão lógica do sistema e do banco de dados do mesmo com o detalhamento da arquitetura, no desenvolvimento.

**1.3. Referências**

https://github.com/vitornere/partiuformar/wiki/Documento-de-Arquitetura-de-Software

**1.4. Visão Geral**

Introdução
Restrições da Arquitetura e Metas
Visão Lógica
Visão de Dados
Desempenho

**2. Restrições da Arquitetura e Metas**

O sistema deverá ser desenvolvido para web com HTML com auxílio de PHP e JavaScript se necessário, para o banco de dados será utilizado MySQL.
A princípio sua primeira versão irá ser executada apenas com o auxílio da ferramenta Apache.

**3. Visão Lógica**

O usuário interage com o sistema através da interface, ao realizar qualquer operação ele irá interagir com as funções e com o banco de dados, logo após retorna os dados processados à interface.

**3.1. Visão Geral**

* A interface é a front-end do sistema, é a comunicação entre o usuário e o sistema, deve ser de fácil entendimento ao usuário.
* Logo em seguida vem a parte que realiza as operações, com auxílio das linguagens de programação acima descritas, deve processar e encaminhar os dados conforme as solicitações do operador, encaminha e redireciona os dados para o banco de dados.
* O banco de dados armazena os dados e os disponibiliza quando necessário, deve estar normalizado para o melhor acesso aos dados.

**4. Visão de Dados**

DER do banco de dados do “The Prontuário” produzido na ferramenta MySql Workbench:

**5. Desempenho**

O “The Prontuário” deve ser leve por ter seu acesso na web, ele irá ser executado em servidores próprios ou em servidores de terceiros, como se trata de um sistema voltado exclusivamente à saúde, tanto básica como especializada, é indispensável a integridade do acesso ao sistema com o mínimo de espera ao acesso dos dados e ao próprio sistema.


