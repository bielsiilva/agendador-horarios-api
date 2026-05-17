# 📅 CRUD: Agendador de Horários

## 📖 Sobre o projeto
Este projeto é uma API REST desenvolvida com **Java + Spring Boot** para gerenciamento de agendamentos.

O sistema permite:
- Criar agendamentos;
- Buscar agendamentos por dia;
- Alterar agendamentos;
- Deletar agendamentos.

Além disso, a aplicação possui uma regra de negócio para evitar conflitos de horários, impedindo que dois agendamentos sejam realizados no mesmo horário.

---

# 🚀 Tecnologias utilizadas

- Java
- Spring Boot
- Spring Web
- Spring Data JPA
- Hibernate
- MySQL
- Lombok
- Maven

---

# 📂 Estrutura do projeto

```bash
src
 ├── AgendadorHorariosApplication
 ├── controller
 │    └── AgendamentoController
 ├── services
 │    └── AgendamentoService
 ├── infrastructure
 │    ├── entity
 │    │     └── Agendamento
 │    └── repository
 │          └── AgendamentoRepository
```

---

# 🧠 Regra de negócio

O sistema verifica se já existe um agendamento para o mesmo serviço dentro do intervalo de 1 hora.

Caso exista conflito de horário, uma exceção é lançada:

```bash
Horário já está preenchido!
```

---

# 🏗️ Arquitetura utilizada

O projeto segue uma arquitetura em camadas:

- **Controller** → Responsável pelas rotas da API;
- **Service** → Contém as regras de negócio;
- **Repository** → Comunicação com o banco de dados;
- **Entity** → Representação da tabela no banco.

---

# 📚 Conceitos aplicados

Durante o desenvolvimento do projeto foram utilizados conceitos como:

- API REST;
- CRUD;
- Injeção de Dependência;
- Spring Data JPA;
- Mapeamento de entidades;
- Tratamento de regras de negócio;
- Programação orientada a objetos;
- Persistência de dados;
- Organização em camadas.

---

# 👨‍💻 Autor

Gabriel Silva de Almeida

- GitHub: https://github.com/bielsiilva
- LinkedIn: https://linkedin.com/in/gabriel-silva-de-almeida-a7a263196/

