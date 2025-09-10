# Análise e Projeto do Software

## Projeto Arquitetural

A arquitetura do ParkSafely foi projetada para ser modular e escalável, seguindo o padrão **Monorepo** para organização do código de dois monólitos (backend e frontend) e uma **Arquitetura em Camadas** (inspirada na Clean Architecture) para o backend.

-   **Monorepo:** O projeto é contido em um único repositório Git, com duas pastas principais: `parking-lot-api` (backend) e `web` (frontend). Isso simplifica o gerenciamento de dependências e a consistência do desenvolvimento.
-   **Backend (API):** A API, desenvolvida com Elysia.js,é um monólito e segue uma estrutura em camadas para separar as responsabilidades:
    -   **Rotas (Interface Adapters):** Responsáveis por receber as requisições HTTP, validar os dados usando DTOs e chamar os Use Cases.
    -   **Use Cases (Regras de Aplicação):** Orquestram a lógica de negócio principal. Não conhecem detalhes de HTTP ou do banco de dados.
    -   **Schemas (Entidades/Regras de Negócio):** Definem a estrutura dos dados e as relações do banco usando o Drizzle ORM.
-   **Frontend (UI):** A interface, desenvolvida com React e Vite, é um monólito e adota uma **Arquitetura Baseada em Componentes**, dividindo a UI em:
    -   **Pages:** Componentes que representam telas inteiras.
    -   **Components:** Componentes reutilizáveis (formulários, listas, etc.).
    -   **Hooks:** Para gerenciamento de estado e lógica da UI.

##Diagrama de Arquitetura
<img width="1024" height="300" alt="image" src="https://github.com/user-attachments/assets/9d383b5d-f765-4cc6-a431-ba7a194f3b88" />


## Projeto de Componentes

O sistema é dividido nos seguintes módulos principais:

-   **Backend:**
    -   `Auth`: Gerencia autenticação e sessões.
    -   `Vehicles`: CRUD de veículos.
    -   `ParkingRecords`: Lógica de entrada, saída e cálculo de preço.
    -   `ParkingSpots`: Lógica de configuração e monitoramento de vagas.
    -   `MonthlyParkers`: CRUD de mensalistas.
    -   `Reports`: Agregação de dados para relatórios.
-   **Frontend:**
    -   `DashboardLayout`: Estrutura principal da aplicação pós-login.
    -   `RegistroPage`: Orquestra os componentes de entrada e a lista de veículos estacionados.
    -   `MonitoramentoPage`: Exibe o grid visual das vagas.
    -   `RelatorioPage`: Exibe a tabela de dados diários.

Diagrama de classes
<img width="1204" height="1324" alt="image" src="https://github.com/user-attachments/assets/b972226e-28d0-421b-82d8-02427ccf393c" />

## Propriedades e Princípios de Projeto

Buscamos aplicar princípios SOLID para manter o código limpo e manutenível.

-   **Princípio da Responsabilidade Única (SRP):** Cada `UseCase` no backend tem uma única responsabilidade. Por exemplo, a `ParkingRecordUseCase` cuida exclusivamente da lógica de registros de estacionamento, enquanto a `ParkingSpotUseCase` cuida da lógica das vagas.

    
-   **Baixo Acoplamento e Alta Coesão:** As camadas do backend são desacopladas. As Rotas dependem das Use Cases, mas as Use Cases não sabem nada sobre as Rotas. Isso permite que a lógica de negócio seja testada ou reutilizada independentemente da interface (HTTP, neste caso).

## Métricas do Código-Fonte

-   **Tamanho:** Extensão Vs Code Counter
    -   Backend (`parking-lot-api`): 1.703 linhas de código (SLOC)
    -   Frontend (`web`): 5.407 linhas de código (SLOC)
    -   **Total:** 7.116 linhas de código (SLOC)

-   **Coesão:**  Plugin SonarLin

Os resultados indicaram um alto nível de coesão na maioria dos módulos, especialmente na camada de UseCases do backend. A ferramenta validou que classes como ParkingRecordUseCase e ReportsUseCase possuem responsabilidades únicas e bem definidas, agrupando métodos que operam sobre o mesmo domínio de negócio, o que é um indicador de um design de software robusto e de fácil manutenção.

-   **Acoplamento:** Plugin Dependency Cruiser

As métricas CBO revelaram um baixo acoplamento entre as principais camadas da aplicação. A análise confirmou que o fluxo de dependências é estritamente unidirecional (Rotas → Use Cases → Acesso a Dados), o que isola a lógica de negócio de detalhes de implementação do framework web e do acesso ao banco de dados, facilitando a evolução e os testes do sistema.

-   **Complexidade:** Plugin ESLint

A análise de todo o código-fonte indicou que o projeto se mantém dentro dos limites recomendados de manutenibilidade. A complexidade ciclomática média das funções de negócio é baixa (aproximadamente 4). A função de maior complexidade identificada foi a getDailySummary na ReportsUseCase, com um índice de 6, valor considerado saudável e justificado pela sua responsabilidade de agregar dados de múltiplas fontes.
