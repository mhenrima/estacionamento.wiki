# Análise e Projeto do Software

## Projeto Arquitetural

A arquitetura do ParkWise foi projetada para ser modular e escalável, seguindo o padrão **Monorepo** para organização do código de dois monólitos (backend e frontend) e uma **Arquitetura em Camadas** (inspirada na Clean Architecture) para o backend.

-   **Monorepo:** O projeto é contido em um único repositório Git, com duas pastas principais: `parking-lot-api` (backend) e `web` (frontend). Isso simplifica o gerenciamento de dependências e a consistência do desenvolvimento.
-   **Backend (API):** A API, desenvolvida com Elysia.js,é um monólito e segue uma estrutura em camadas para separar as responsabilidades:
    -   **Rotas (Interface Adapters):** Responsáveis por receber as requisições HTTP, validar os dados usando DTOs e chamar os Use Cases.
    -   **Use Cases (Regras de Aplicação):** Orquestram a lógica de negócio principal. Não conhecem detalhes de HTTP ou do banco de dados.
    -   **Schemas (Entidades/Regras de Negócio):** Definem a estrutura dos dados e as relações do banco usando o Drizzle ORM.
-   **Frontend (UI):** A interface, desenvolvida com React e Vite, é um monólito e adota uma **Arquitetura Baseada em Componentes**, dividindo a UI em:
    -   **Pages:** Componentes que representam telas inteiras.
    -   **Components:** Componentes reutilizáveis (formulários, listas, etc.).
    -   **Hooks:** Para gerenciamento de estado e lógica da UI.

[Inserir Diagrama de Arquitetura aqui. Ferramentas como diagrams.net podem ajudar]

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

## Propriedades e Princípios de Projeto

Buscamos aplicar princípios SOLID para manter o código limpo e manutenível.

-   **Princípio da Responsabilidade Única (SRP):** Cada `UseCase` no backend tem uma única responsabilidade. Por exemplo, a `ParkingRecordUseCase` cuida exclusivamente da lógica de registros de estacionamento, enquanto a `ParkingSpotUseCase` cuida da lógica das vagas.

    ```typescript
    // Exemplo: ParkingRecordUseCase foca apenas em registros
    export class ParkingRecordUseCase {
        async createEntry(plate: string) { /*...*/ }
        async createExit(plate: string) { /*...*/ }
        // ...
    }
    ```

-   **Baixo Acoplamento e Alta Coesão:** As camadas do backend são desacopladas. As Rotas dependem das Use Cases, mas as Use Cases não sabem nada sobre as Rotas. Isso permite que a lógica de negócio seja testada ou reutilizada independentemente da interface (HTTP, neste caso).

## Métricas do Código-Fonte

Para o cálculo de métricas, podem ser utilizadas extensões do VS Code como o **SonarLint** para análise em tempo real de complexidade e "code smells", ou ferramentas de linha de comando como o `ts-complexity` para análise de complexidade ciclomática.

-   **Tamanho:** [Número de linhas de código (SLOC)]
-   **Coesão:** [Análise de coesão, ex: LCOM]
-   **Acoplamento:** [Análise de acoplamento, ex: CBO]
-   **Complexidade:** [Análise de complexidade ciclomática média]

------- 
Diagrama 

---
title: Arquitetura em Camadas do Backend
---
graph LR
    direction LR

    subgraph "Mundo Externo"
        Request(Requisição HTTP)
    end

    subgraph "Backend API (Monólito)"
        subgraph " Camada de Rotas (Interface Adapters)"
            style Rotas fill:#e6fff2,stroke:#00cc66
            Roteadores["
                <b>Rotas (Elysia.js)</b>
                <br>
                - Auth Routes
                <br>
                - Vehicle Routes
                <br>
                - Parking Routes
                <br>
                - ...
                <br><br>
                <i>Responsável por HTTP e validação (DTOs)</i>
            "]
        end

        subgraph " Camada de Use Cases (Regras de Aplicação)"
            style UseCases fill:#cce6ff,stroke:#007bff
            CasosDeUso["
                <b>Use Cases</b>
                <br>
                - AuthUseCase
                <br>
                - VehicleUseCase
                <br>
                - ParkingRecordUseCase
                <br>
                - ...
                <br><br>
                <i>Contém a lógica de negócio pura</i>
            "]
        end

        subgraph " Camada de Acesso a Dados (Entidades)"
            style AcessoDados fill:#fff2e6,stroke:#ff8c1a
            ORM["
                <b>Schemas (Drizzle ORM)</b>
                <br>
                - User Schema
                <br>
                - Vehicle Schema
                <br>
                - ...
                <br><br>
                <i>Define a estrutura e interage com o DB</i>
            "]
        end
    end
    
    Database[(<img src="https://www.svgrepo.com/show/303266/postgresql-logo.svg" width="30" /><br/>PostgreSQL)]

    Request --> Roteadores
    Roteadores -- "Chama (DEPENDE DE) -->" CasosDeUso
    CasosDeUso -- "Usa (DEPENDE DE) -->" ORM
    ORM -- "Executa queries em -->" Database