## Vídeo de apresentação

## Descrição Geral

## Pull Requests

| Link | Descrição |
|----|-----------|
| [PR](https://github.com/Vinicius-FPach/Calorize/pull/15) | Implementado CRUD e Perfil Biométrico |

---

## Dados de Acesso

### **Administrador**

EMAIL:
```bash
admin@example.com
```
SENHA:
```bash
123456
```
---

### Usuário Comum
EMAIL:
```bash
fulano@example.com
```
SENHA:
```bash
123456
```

## Dados dos Usuários
Para popular o banco de dados com os usuários de teste, execute os comandos abaixo.
Serão criados 1 usuário administrador e 10 usuários comuns.

```bash
./run db:reset
./run db:populate
```
## Testes

**PHPUnit** — Testes unitários e de integração da aplicação
```bash
./run test
```

**Codeception** — Testes de aceitação, simulando o usuário navegando no browser
```bash
./run test:browser
```

**PHPCS** — Verifica se o código segue os padrões de estilo definidos no projeto
```bash
./run phpcs
```

**PHPStan** — Análise estática do código para detecção de erros e inconsistências de tipos
```bash
./run phpstan
```

## Comandos
O projeto possui um arquivo `run` na raiz com diversos comandos úteis para facilitar o desenvolvimento.
