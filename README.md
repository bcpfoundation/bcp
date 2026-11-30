## что такое BCP
**BCP (Brick Context Protocol)** - Это текстовый протокол, в первую очередь разработанный создателями Pocket Up и Newcatroid, который предназначен для создания проектов, которые были бы независимы от конструктора.
Данный протокол является открытым и может имплементирован кем угодно в своём приложении. 

## что он из себя представляет?
Протокол представляет из себя zip-архив, расширением которого является *.bcp*. Он состоит из json для конфигурации и dsl языка для описания блоков, а также удобной интеграции с *git* и ручного редактирования.

Полное описание протокола находится в [docs/structure.md](docs/structure.md), спецификация манифеста `project.json` — в [docs/project-json.md](docs/project-json.md) и [docs/project.schema.json](docs/project.schema.json), грамматика DSL — в [docs/dsl.md](docs/dsl.md) и [docs/dsl.ebnf](docs/dsl.ebnf), каталоги блоков и формул — в [docs/catalog.md](docs/catalog.md), а проверки совместимости и развитие стандарта описаны в [docs/conformance.md](docs/conformance.md) и [docs/development.md](docs/development.md).

