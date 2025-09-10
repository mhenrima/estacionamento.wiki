# Requisitos do Projeto

## Histórias de Usuário

A seguir, a lista das principais histórias de usuário desenvolvidas para o sistema ParkSafely.

| História de Usuário                                                                          | Entregue? | Validada na Review? |
| -------------------------------------------------------------------------------------------- | :-------: | :-----------------: |
| **Autenticação:** Como usuário, quero me autenticar no sistema para acessar suas funcionalidades.  |    Sim    |         Sim         |
| **Cadastro de Veículos:** Como operador, quero cadastrar veículos para identificá-los no sistema. |    Sim    |         Sim         |
| **Registro de Entrada:** Como operador, quero registrar a entrada de um veículo.               |    Sim    |         Sim         |
| **Registro de Saída e cálculo do valor a pagar:** Como operador, quero registrar a saída de um veículo e calcular o valor. |    Sim    |         Sim         |
| **Cadastro de Mensalistas:** Como operador, quero cadastrar clientes mensalistas.              |    Sim    |         Sim         |
| **Configuração de Vagas:** Como admin, quero configurar o número de vagas do estacionamento.   |    Sim    |         Sim         |
| **Monitoramento de Vagas:** Como operador, quero ver um painel com o status de todas as vagas.  |    Sim    |         Sim         |
| **Relatório Diário:** Como admin, quero ver um relatório de movimentação e faturamento por dia. |    Sim    |         Sim         |


## Requisitos Não-Funcionais

-   **Usabilidade:** A interface deve ser simples e intuitiva, minimizando a necessidade de treinamento para novos operadores.
-   **Desempenho:** As operações de registro de entrada/saída e consulta de vagas devem ter um tempo de resposta inferior a 2 segundos.
-   **Segurança:** O acesso às áreas administrativas (Relatórios, Configuração) deve ser restrito a usuários com o perfil "admin".
-   **Confiabilidade:** O sistema deve manter a consistência dos dados, garantindo que uma vaga ocupada não possa ser alocada para outro veículo.