# SkillUp TDD

Projeto de software desenvolvido com foco na aplicação prática de **Test-Driven Development (TDD)**, testes unitários e testes de integração.

A aplicação utiliza **Node.js, Express, Sequelize, Vitest e Supertest**, com uma arquitetura modular e uma suíte de testes automatizados para validar regras de negócio e o comportamento da API.

> Projeto desenvolvido durante a disciplina de Testes de Software do curso de Engenharia de Software.

---

## 🎯 Sobre o projeto

O **SkillUp TDD** é um projeto desenvolvido para aplicar conceitos de qualidade de software e desenvolvimento guiado por testes.

A aplicação possui funcionalidades de gerenciamento de usuários e lições, organizadas em diferentes camadas:

- Model
- Service
- Controller
- Routes

Durante a evolução do projeto, a funcionalidade **Lesson (Lição)** foi desenvolvida utilizando a metodologia TDD, aplicando o ciclo **Red → Green → Refactor** durante a implementação das regras de negócio.

O projeto aborda conceitos como:

- Test-Driven Development (TDD)
- Testes unitários
- Testes de integração
- Mocks e isolamento de dependências
- Assertions
- Validação de regras de negócio
- Testes de endpoints HTTP
- Arquitetura modular
- Tratamento de cenários de sucesso e erro

---

## 🛠️ Tecnologias utilizadas

| Tecnologia | Utilização |
|---|---|
| JavaScript | Linguagem principal |
| Node.js | Ambiente de execução |
| Express | Construção da API |
| Sequelize | ORM e acesso ao banco de dados |
| MySQL / mysql2 | Persistência dos dados |
| Vitest | Testes unitários |
| Supertest | Testes de integração HTTP |
| bcryptjs | Hash de senhas |
| dotenv | Gerenciamento de variáveis de ambiente |
| express-session | Gerenciamento de sessões |
| connect-flash | Mensagens temporárias |
| multer | Upload de arquivos |
| morgan | Logs de requisições |

---

## 🏗️ Arquitetura

O projeto utiliza uma estrutura modular, separando responsabilidades entre as camadas de modelo, serviço, controller e rotas.

```text
skill-up-tdd/
├── src/
│   ├── app.js
│   ├── server.js
│   │
│   ├── config/
│   │   └── database.js
│   │
│   └── modules/
│       │
│       ├── health/
│       │   ├── health.service.js
│       │   └── __tests__/
│       │       └── health.service.test.js
│       │
│       ├── user/
│       │   ├── user.model.js
│       │   ├── user.service.js
│       │   ├── user.controller.js
│       │   ├── user.routes.js
│       │   └── __tests__/
│       │       ├── user.service.test.js
│       │       └── user.controller.test.js
│       │
│       └── lesson/
│           ├── lesson.model.js
│           ├── lesson.service.js
│           ├── lesson.controller.js
│           ├── lesson.routes.js
│           └── __tests__/
│               ├── lesson.service.test.js
│               └── lesson.controller.test.js
│
├── test/
│   └── setup.js
│
├── vitest.config.js
└── package.json
```

Essa separação facilita a manutenção da aplicação e permite testar as regras de negócio de maneira isolada.

---

## 📚 Funcionalidade Lesson

A funcionalidade **Lesson** permite realizar o gerenciamento de lições dentro da aplicação.

Cada lição possui informações como:

| Campo | Descrição |
|---|---|
| `id` | Identificador da lição |
| `title` | Título |
| `description` | Descrição |
| `completed` | Status de conclusão |
| `createdAt` | Data de criação |
| `updatedAt` | Data da última atualização |

### Operações disponíveis

- Criar uma lição
- Listar lições
- Buscar uma lição por ID
- Atualizar uma lição
- Excluir uma lição
- Marcar uma lição como concluída

### Endpoints

| Método | Endpoint | Descrição |
|---|---|---|
| `POST` | `/lessons` | Criar uma lição |
| `GET` | `/lessons` | Listar lições |
| `GET` | `/lessons/:id` | Buscar uma lição |
| `PUT` | `/lessons/:id` | Atualizar uma lição |
| `DELETE` | `/lessons/:id` | Excluir uma lição |
| `PATCH` | `/lessons/:id/complete` | Marcar como concluída |

---

## 📋 Regras de negócio

A implementação considera diferentes regras e cenários de erro, incluindo:

- O título da lição é obrigatório.
- A descrição da lição é obrigatória.
- Novas lições são criadas com `completed = false`.
- Uma lição inexistente não pode ser consultada.
- Uma lição inexistente não pode ser atualizada.
- Uma lição inexistente não pode ser excluída.
- Uma lição inexistente não pode ser marcada como concluída.

Essas regras são validadas através da suíte de testes automatizados.

---

# 🧪 Test-Driven Development

O desenvolvimento da funcionalidade Lesson utilizou **Test-Driven Development (TDD)**.

O processo segue um ciclo composto por três etapas:

### 🔴 Red

Primeiro é criado um teste que representa o comportamento esperado da aplicação.

Como a funcionalidade ainda não foi implementada, inicialmente o teste deve falhar.

### 🟢 Green

Em seguida, é implementado o código mínimo necessário para fazer o teste passar.

### 🔵 Refactor

Com o teste aprovado, o código pode ser reorganizado e melhorado mantendo o comportamento esperado.

O ciclo então é repetido para as próximas regras e funcionalidades.

---

## 🔴 Red — criando o teste

Um dos cenários implementados verifica que uma lição não pode ser criada sem título.

```javascript
it('deve falhar ao criar lição sem título', async () => {
  await expect(
    lessonService.createLesson({
      title: '',
      description: 'Descrição'
    })
  ).rejects.toThrow('Título é obrigatório.');
});
```

Antes da implementação da validação, esse teste falha.

---

## 🟢 Green — implementando a regra

Para atender ao comportamento definido pelo teste, foi adicionada a validação:

```javascript
if (!data.title || data.title.trim() === '') {
  throw new Error('Título é obrigatório.');
}
```

Após a implementação, o teste passa.

---

## 🔵 Refactor — melhorando o código

Durante a refatoração, verificações repetidas relacionadas à existência de uma lição foram centralizadas em uma função auxiliar:

```javascript
async function assertLessonExists(id) {
  const lesson = await LessonModel.findByPk(id);

  if (!lesson) {
    throw new Error('Lição não encontrada.');
  }

  return lesson;
}
```

Dessa forma, a duplicação é reduzida sem alterar o comportamento já validado pelos testes.

---

# ✅ Testes automatizados

A funcionalidade Lesson possui:

**11 testes unitários**  
**10 testes de integração**

Os testes cobrem as principais regras de negócio e comportamentos HTTP da funcionalidade.

---

## Testes unitários

Os testes unitários são utilizados principalmente para validar a camada **Service**, isolando dependências externas através de mocks.

Entre os cenários testados estão:

- Criação de uma lição válida
- Validação de título obrigatório
- Validação de descrição obrigatória
- Busca de lições
- Busca por ID
- Atualização
- Exclusão
- Alteração do status de conclusão
- Tratamento de lições inexistentes

### Exemplo — criação de lição

```javascript
expect(result).toEqual(mockCreated);
expect(LessonModel.create).toHaveBeenCalledOnce();
```

O teste verifica tanto o resultado retornado pelo serviço quanto a chamada realizada ao Model.

### Exemplo — validação de descrição

```javascript
expect(...).rejects.toThrow('Descrição é obrigatória.');
expect(LessonModel.create).not.toHaveBeenCalled();
```

Além de validar o erro esperado, o teste garante que nenhuma operação de persistência seja executada quando os dados são inválidos.

### Exemplo — conclusão de uma lição

```javascript
expect(mockLesson.update)
  .toHaveBeenCalledWith({ completed: true });

expect(result).toBe(mockLesson);
```

O teste garante que o status da lição seja corretamente atualizado.

---

## 🔗 Testes de integração

Os testes de integração utilizam **Supertest** para validar o comportamento HTTP da aplicação.

Eles verificam a interação entre rotas, controllers e services, incluindo códigos de status e respostas retornadas pela API.

Entre os cenários estão:

- Criação de lições
- Listagem
- Consulta por ID
- Atualização
- Exclusão
- Conclusão de uma lição
- Requisições com dados inválidos
- Recursos inexistentes

### Exemplo — criação

```javascript
expect(res.status).toBe(201);
expect(res.body.title).toBe('TDD');
```

O teste verifica se uma requisição válida retorna **HTTP 201** e os dados esperados.

### Exemplo — recurso inexistente

```javascript
expect(res.status).toBe(404);
expect(res.body.error).toBe('Lição não encontrada.');
```

Nesse cenário, a API deve responder com **HTTP 404** quando o recurso solicitado não existe.

---

## 📊 Resultados

Com a implementação da funcionalidade Lesson e sua suíte de testes, o projeto passou a contar com:

- API organizada em módulos
- Separação entre Model, Service, Controller e Routes
- 11 testes unitários para a funcionalidade Lesson
- 10 testes de integração para a funcionalidade Lesson
- Validação automatizada das principais regras de negócio
- Testes de cenários positivos e negativos
- Mocks para isolamento de dependências
- Testes de endpoints HTTP
- Aplicação prática do ciclo Red-Green-Refactor

---

# 🚀 Como executar

### Pré-requisitos

Para executar o projeto é necessário ter instalado:

- Node.js
- npm
- MySQL/MariaDB

### 1. Clone o repositório

```bash
git clone https://github.com/matheustonolli/skill-up-tdd.git
```

Entre na pasta:

```bash
cd skill-up-tdd
```

### 2. Instale as dependências

```bash
npm install
```

### 3. Configure o ambiente

Configure as variáveis necessárias para conexão com o banco de dados utilizando um arquivo `.env`.

> Credenciais e informações sensíveis não devem ser adicionadas ao repositório.

### 4. Execute a aplicação

```bash
npm start
```

ou, em ambiente de desenvolvimento:

```bash
npm run dev
```

### 5. Execute os testes

```bash
npm test
```

---

## 💡 O que aprendi com este projeto

O desenvolvimento do SkillUp TDD permitiu aplicar na prática conceitos que vão além da implementação de funcionalidades.

Entre os principais aprendizados estão:

- Escrever testes antes da implementação;
- Pensar em requisitos como comportamentos verificáveis;
- Criar testes para cenários positivos e negativos;
- Isolar dependências utilizando mocks;
- Testar regras de negócio separadamente;
- Validar endpoints através de testes de integração;
- Refatorar código com maior segurança;
- Organizar uma aplicação em módulos com responsabilidades bem definidas.

O projeto também reforçou como uma suíte de testes automatizados pode auxiliar na evolução de um software, permitindo realizar alterações com maior confiança e identificar regressões mais rapidamente.

---

## 👨‍💻 Autor

**Matheus Tonolli Cordeiro**

Estudante de Engenharia de Software e Técnico em Informática.

[LinkedIn](https://www.linkedin.com/in/matheus-tonollicordeiro/) • [GitHub](https://github.com/matheustonolli)
