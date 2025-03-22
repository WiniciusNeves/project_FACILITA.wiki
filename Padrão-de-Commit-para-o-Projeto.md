## Convenção Utilizada

Usaremos a convenção Conventional Commits para manter um histórico organizado e facilitar automação de versões. A estrutura básica do commit será:


`tipo(escopo): mensagem`

`[Opcional] Corpo detalhado do commit`
`[Opcional] Referência a issues ou tarefas`

## Tipos de Commit

* **feat**: Adiciona uma nova funcionalidade ao projeto.
* **fix**: Corrige um bug.
* **chore**: Atualizações que não impactam o código de produção (ex.: configurações, scripts).
* **docs**: Alterações na documentação.
* **style**: Mudanças de formatação e espaçamento que não alteram a lógica.
* **refactor**: Refatoramento de código sem alteração de funcionalidade.
* **test**: Adiciona ou modifica testes.
* **perf**: Melhorias de desempenho.
* **ci**: Alterações em configuração de CI/CD.
* **build**: Mudanças que afetam o sistema de build ou dependências.
* **revert**: Reverte um commit anterior.

# Exemplo de Commits

Adicionando uma funcionalidade:

`feat(api): adiciona endpoint para criar usuários`

Corrigindo um bug:

`fix(auth): corrige erro de validação no login`

Atualizando documentação:

`docs(readme): adiciona instruções de instalação`

Melhorando o desempenho:

`perf(query): otimiza busca de usuários no banco de dados`

Associando commits a uma issue:

`feat(ui): implementa botão de exportação de dados
Closes #42`

## Práticas Recomendadas
* Sempre crie uma nova branch para qualquer nova funcionalidade ou correção antes de mesclar na branch principal.

* Escrever commits no imperativo (ex.: "adiciona" em vez de "adicionado").

* Manter a mensagem curta e descritiva.

* Usar escopos para especificar o módulo afetado.

* Dividir commits grandes em partes menores.

* Escrever tudo em **INGLES**

_Seguindo esse padrão, teremos um histórico mais limpo, organizado e compreensível. Caso precise de ajustes, podemos evoluir esse guia!_
