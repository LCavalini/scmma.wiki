# Diagrama

![Modelagem - Casos de Uso](https://user-images.githubusercontent.com/51751535/184757516-3d412fda-9bb1-4483-be4b-15543dfa5ef5.png)

# Atores
* Cliente: pessoa responsável por um terminal de autoatendimento. Por exemplo: comerciantes e administradores de terminais de ônibus e estações de trem e metrô Em caso de defeito do equipamento, o cliente pode abrir chamados de suporte técnico.
* Técnico: funcionário que conserta terminais de autoatendimento. Existem técnicos de níveis diferentes, que atuam em problemas com graus de complexidade crescentes.
* Administrador: funcionário que gerencia o sistema, por meio da inclusão, atualização e remoção de clientes, usuário e terminais.

# Descrição dos Casos de Uso

Nome do Caso de Uso | UC01 - Abrir Chamados
:-- | :--
**Ator Principal**| Cliente
**Resumo** | O cliente abre um chamado em razão de uma falha de um terminal de autoatendimento.
**Pré-condições** | O cliente e o terminal devem ter sido cadastrados pelo Administrador.
**Pós-condições** |  
**Cenário Principal**
**Ações do Ator** | **Ações do Sistema**
1\. Selecionar a opção Abrir Chamado. |  
 | 2\.Mostrar a tela de cadastro para abertura de chamados.
3\. Selecionar o terminal defeituoso. |  
4\. Escolher ou escrever (se não se enquadrar nas categorias disponíveis) o tipo de defeito encontrado. |  
5\. Escrever detalhes do problema (opcional). |  
6\. Selecionar o nível de gravidade. |  
  | 7\. Validar os dados recebidos.
  | 8\. Registrar o chamado no banco de dados.
  | 9\. Alocar o chamado para o técnico mais próximo.

Nome do Caso de Uso | UC02 - Visualizar Terminais
:-- | :--
**Ator Principal** | Cliente
**Resumo** | O cliente visualiza as informações de seus terminais de autoatendimento.
**Pré-condições** | O terminal deve estar associado ao cliente.
**Pós-condições** |  
**Cenário Principal**
**Ações do Ator** | **Ações do Sistema**
1\. Selecionar a opção Visualizar Terminais.. |  
  | 2\. Mostrar a lista de terminais associados ao cliente.
3\. Escolher o terminal desejado. |  
  | 4\. Mostrar as informações do terminal, como número de série, endereço, data de instalação, histórico de chamados e a opção Abrir Chamado.


Nome do Caso de Uso | UC03 - Visualizar Chamados
:-- | :--
**Ator Principal** | Cliente e Técnico
**Resumo** | O cliente ou o técnico consultam a lista de chamados abertos ou encerrados.
**Pré-condições** | Os chamados devem ter sido abertos pelo cliente ou alocado em algum momento para o técnico.
**Pós-condições** |  
**Cenário Principal**
**Ações do Ator** | **Ações do Sistema**
1\. Filtrar os chamados por um ou mais dos seguintes critérios: tipo, estado, número de série do terminal, local de instalação do terminal, grau de severidade, data de abertura, nome do cliente e nome do técnico. |  
2\. Ordenar os chamados por um ou mais dos critérios enumerados em 1\. |  
  | 3\. Exibir a lista de chamados, conforme os critérios de filtragem e ordenação.
4\. Selecionar um chamado específico para ver os detalhes. |  
  | 5\. Mostrar todas as informações atuais do chamado.
  | 6\. Caso o usuário seja um técnico, apresentar as opções de transferir e encerrar o chamado.


Nome do Caso de Uso | UC04 - Alterar Chamados
:-- | :--
**Ator Principal** | Técnico
**Resumo** | O técnico altera as informações do chamado, para transferi-lo a outro técnico ou encerrá-lo.
**Pré-condições** | O chamado não pode estar encerrado e deve ter sido alocado ao técnico.
**Pós-condições** |  


Nome do Caso de Uso | UC04.1 - Transferir Chamados
:-- | :--
**Ator Principal** | Técnico
**Resumo** | O técnico transfere o chamado para outro técnico.
**Pré-condições** | O chamado não pode estar encerrado e deve ter sido alocado ao técnico.
**Pós-condições** |  
**Cenário Principal**
**Ações do Ator** | **Ações do Sistema**
1\. Selecionar o chamado e escolher a opção Transferir. |  
2\. Escolher se o técnico deve ser de mesmo nível ou nível superior. |  
3\. Escrever o motivo da transferência. |  
4\. Descrever as ações realizadas e o resultado. |  
  | 5\. Validar os dados recebidos.
  | 6\. Atualizar os dados do chamado no banco de dados.
  | 7\. Marcar o chamado como “transferido” na lista de chamados do técnico que fez a transferência.


Nome do Caso de Uso | UC04.2 - Encerrar Chamados
:-- | :--
**Ator Principal** | Técnico
**Resumo** | O técnico encerra o chamado.
**Pré-condições** | O chamado não pode estar encerrado e deve ter sido alocado ao técnico.
**Pós-condições** |  
**Cenário Principal**
**Ações do Ator** | **Ações do Sistema**
1\. Selecionar o chamado e escolher a opção Encerrar. |  
2\. Descrever as ações realizadas e o resultado. |  
  | 3\. Validar os dados recebidos.
  | 4\. Atualizar os dados do chamado no banco de dados.
  | 5\. Marcar o chamado como “encerrado” na lista de chamados do técnico.


Nome do Caso de Uso | UC05 - Gerenciar Técnicos
:-- | :--
**Ator Principal** | Administrador
**Resumo** | O administrador inclui, atualiza ou remove técnicos do banco de dados.


Nome do Caso de Uso | UC06 - Gerenciar Clientes
:-- | :--
**Ator Principal** | Administrador
**Resumo** | O administrador inclui, atualiza ou remove clientes do banco de dados.


Nome do Caso de Uso | UC07 - Gerenciar Terminais
-- | --
**Ator Principal** | Administrador
**Resumo** | O administrador inclui, atualiza ou remove terminais do banco de dados.