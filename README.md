# Rotine Master

Sistema de organização pessoal para gerenciar tarefas, projetos, áreas e tempo dedicado às atividades.

**Status:** planejamento e modelagem. As funcionalidades abaixo são propostas, não implementadas.

## Arquitetura planejada

- Frontend: Vue.js
- Backend: Laravel, com API REST
- Frontend e backend em repositórios separados

## Regras de negócio aprovadas

- Tarefas podem existir sem área.
- Uma tarefa só pode ser concluída quando todas as subtarefas estiverem concluídas.
- Ao iniciar outro cronômetro, solicitar a pausa do anterior.
- Tarefas possuem somente prazo de entrega como data de negócio.
- O progresso de um projeto é a média do progresso de suas tarefas.
- Excluir um projeto e suas tarefas exige confirmação.

## Roadmap

- [x] Definir arquitetura e fluxos principais
- [ ] Modelar o banco de dados
- [ ] Definir contratos da API
- [ ] Implementar backend e frontend
- [ ] Testar e publicar

## Autor

[João Pedro de Oliveira](https://github.com/jaojogadez)
