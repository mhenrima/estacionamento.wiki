# Conclusão

O desenvolvimento do projeto Park Safely foi uma jornada prática de grande valor, que permitiu a aplicação e a consolidação de conceitos fundamentais de engenharia de software em um sistema funcional e completo. A seguir, detalhamos os principais aprendizados e desafios encontrados ao longo do ciclo de desenvolvimento.

### Lições Aprendidas

Em termos de práticas de engenharia de software, o projeto proporcionou os seguintes aprendizados:

* **O Valor de uma Arquitetura Bem Definida:** A decisão de adotar uma arquitetura em camadas no backend (Rotas → Use Cases → Acesso a Dados) se provou crucial. Essa separação de responsabilidades tornou o código mais limpo, organizado e, principalmente, mais fácil de estender. Adicionar novas funcionalidades complexas, como os relatórios e a gestão de mensalistas, foi um processo muito mais simples, pois a lógica de negócio (`UseCases`) estava isolada das preocupações com o framework web e o banco de dados.

* **A Importância da Gestão de Migrações de Banco de Dados:** A utilização de uma ferramenta como o Drizzle Kit para gerenciar o versionamento do banco de dados é indispensável. Aprendemos da forma prática a importância de planejar as alterações no schema, especialmente ao enfrentar o erro de adicionar uma coluna `NOT NULL` a uma tabela que já continha dados. Isso nos ensinou a diferença entre migrações em ambiente de desenvolvimento e as precauções necessárias em um ambiente com dados reais.

* **Comunicação Frontend-Backend é Cheia de Detalhes:** A configuração da comunicação entre as duas aplicações (Frontend e Backend) vai além de simplesmente chamar um endpoint. Lidar com as políticas de CORS, como o bloqueio de métodos `PATCH` pelo navegador, foi um aprendizado importante sobre como os padrões de segurança da web funcionam na prática.

* **O Ecossistema de Ferramentas é um Aliado Poderoso:** A configuração e o uso de ferramentas de análise estática (Linters como o ESLint) e de medição de código (`cloc`, `VSCodeCounter`) não são apenas requisitos acadêmicos, mas sim aliados poderosos no dia a dia. Eles ajudam a manter um padrão de qualidade, a identificar problemas de forma proativa e a entender a fundo a estrutura do código que estamos produzindo.

### Dificuldades Encontradas

O desenvolvimento não foi livre de desafios. As principais dificuldades que enfrentamos e superamos foram:

* **Configuração Inicial do Ambiente Monorepo:** Estabelecer a estrutura inicial do projeto em um monorepo, configurando os `path aliases` (`@/*`) do TypeScript para funcionarem corretamente tanto no backend (Bun) quanto no frontend (Vite), e garantir que o Drizzle ORM se conectasse perfeitamente ao contêiner Docker do PostgreSQL, foram os primeiros grandes obstáculos.

* **Complexidade de Queries para Relatórios:** A implementação da tela de relatórios diários exigiu a escrita de queries SQL de agregação (`GROUP BY`, `SUM`, `COUNT`) mais complexas do que as operações de CRUD básicas. Traduzir essa lógica para o Drizzle ORM utilizando a função `sql` foi um desafio técnico interessante.

* **Gerenciamento de Estado Assíncrono no Frontend:** Garantir que a interface do usuário sempre refletisse o estado mais atual do servidor foi um desafio constante. Um exemplo notável foi o erro `event.currentTarget` se tornando `null` após uma chamada de API `async`, o que nos ensinou a gerenciar referências de elementos em eventos assíncronos no React.

* **Troubleshooting de Ferramentas:** Encontrar a ferramenta de análise de código correta e configurá-la adequadamente (como a jornada pelas extensões de métricas até a configuração do ESLint) consumiu tempo, mas reforçou a importância de entender como o ecossistema de desenvolvimento funciona.