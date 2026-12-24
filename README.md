# Lista de Tarefas

Aplicativo de lista de tarefas desenvolvido em **Flutter** para anotar o que precisa ser feito e marcar o que já foi concluído, com os dados salvos no próprio aparelho.

Projeto desenvolvido durante os estudos de Flutter, colocando em prática widgets de lista, gestos e persistência local de dados.

## Funcionalidades

- **Adicionar tarefas** pelo campo "Nova Tarefa" e botão de inclusão
- **Marcar como concluída** com checkbox, com ícone de status ao lado de cada tarefa
- **Remover deslizando** a tarefa para o lado, com opção de **desfazer** a remoção
- **Ordenar puxando a lista para baixo** (pull-to-refresh), movendo as tarefas concluídas para o final
- **Persistência local**: as tarefas ficam salvas em arquivo JSON no aparelho e são recarregadas ao abrir o app

## Tecnologias

- [Flutter](https://flutter.dev) / Dart
- `path_provider` — acesso ao diretório do app para salvar os dados

## Como rodar

Pré-requisito: [Flutter SDK](https://docs.flutter.dev/get-started/install) instalado.

```bash
git clone https://github.com/obrunobsilva/todo-list.git
cd todo-list
flutter pub get
flutter run
```

## Autor

Desenvolvido por **Bruno Silva** — Flutter Developer | AI Engineer.

- Instagram: [@obrunobsilva](https://instagram.com/obrunobsilva)
- LinkedIn: [@obrunobsilva](https://www.linkedin.com/in/obrunobsilva)
