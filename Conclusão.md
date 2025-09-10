# Conclusão

O desenvolvimento do projeto Park Safely foi uma experiência prática muito valiosa, onde pude aplicar e ver funcionando os conceitos de engenharia de software que aprendi em aula. A seguir, compartilho os principais aprendizados e as dificuldades que encontrei durante o projeto.

### O que eu aprendi

Em termos de práticas de engenharia de software, estas foram minhas maiores lições:

* **Uma boa arquitetura realmente faz a diferença:** No começo, a arquitetura em camadas do backend parecia um pouco exagerada, mas quando comecei a adicionar funcionalidades novas, como a de relatórios, percebi o quanto ela me ajudou. A lógica de negócio estava toda em um lugar (nas `UseCases`), então eu não precisei mexer em várias partes do sistema para fazer uma alteração. Isso deixou o código muito mais fácil de entender e de trabalhar.

* **Migrations de banco de dados exigem atenção:** Usar o Drizzle Kit para controlar as versões do banco de dados foi fundamental. Aprendi da forma mais difícil, ao tentar adicionar uma coluna obrigatória em uma tabela que já tinha dados, que é preciso ter muito cuidado com as alterações no banco. Foi um aprendizado importante sobre como as migrações funcionam na prática.

* **A comunicação entre Frontend e Backend tem seus truques:** Fazer o "front" conversar com o "back" não é só chamar uma URL. Tive que aprender a configurar o CORS corretamente para permitir diferentes tipos de requisições (como `PATCH`), o que me ensinou bastante sobre como a segurança funciona na web.

* **Ferramentas de qualidade de código são úteis de verdade:** Configurar o ESLint e usar ferramentas como o `cloc` me mostrou na prática como manter um padrão de qualidade. No começo parecia só mais uma exigência do trabalho, mas depois percebi que elas realmente ajudam a encontrar problemas e a entender melhor a estrutura do código que eu mesmo escrevi.

### Dificuldades que encontrei

O caminho também teve alguns desafios. As principais dificuldades foram:

* **Configuração do Ambiente:** A parte inicial, de fazer todas as peças do projeto conversarem (Bun, Elysia, Vite, Drizzle, Docker), foi o momento mais demorado. Configurar os `path aliases` do TypeScript para funcionarem tanto no backend quanto no frontend, por exemplo, foi um desafio.

* **Escrever Queries Mais Complexas:** Sair do "CRUD" básico e criar as consultas para a tela de relatórios, com `GROUP BY` e `SUM`, exigiu que eu estudasse mais a fundo como o Drizzle ORM funciona para traduzir a lógica que eu queria para o SQL.

* **Lidar com o Assincronismo no Frontend:** Houve pequenos bugs no React que me deram um pouco de dor de cabeça, como quando um formulário "sumia" depois de uma chamada de API. Isso me forçou a aprender mais sobre como o React lida com eventos assíncronos e a gerenciar o estado da aplicação de forma mais cuidadosa.