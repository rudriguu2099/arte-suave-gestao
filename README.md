<div align="center">
  <img src="frontend/src/assets/logo_project.png.jpg" alt="Logo Arte Suave" width="250" />
</div>
<br />

# Arte Suave Gestão

Aplicativo multiplataforma (mobile e web) desenvolvido para centralizar a gestão do projeto Arte Suave. A plataforma substitui o controle manual de turmas, atletas, frequência e finanças por um sistema único, com acesso controlado por perfil.

O principal produto entregue pelo software é o controle integrado de atletas e da frequência nos treinos, ligado à gestão financeira e às notificações do projeto.

---

## Funcionalidades

- Gerenciamento de contas e atletas: cadastro, edição, ativação e inativação
- Turmas e chamada de frequência, com histórico
- Financeiro: receitas, despesas e ajuda de custo
- Notificações e lembretes para administradores
- Login com JWT e senha inicial gerada pelo servidor

## Perfis de Utilizadores

O sistema atende a cinco perfis distintos de usuários:

**Superadmin** - Administrador com controle total, incluindo gestão de contas e perfis, redefinição de senhas e acesso ao financeiro.

**Administrador** - Gerencia turmas, atletas e frequência, sem acesso à gestão de contas e ao financeiro.

**Responsável** - Possui conta própria e consulta apenas os atletas vinculados a ele.

**Atleta maior de idade** - Possui conta própria e consulta seus próprios dados e frequência.

**Atleta menor de idade** - Cadastrado sem conta de acesso, vinculado a um responsável ativo.

## Tecnologias Utilizadas

### Front-end

- React Native
- Expo
- TypeScript
- React Navigation

### Back-end

- Node.js
- NestJS
- Prisma ORM
- PostgreSQL
- JWT (Passport)
- Swagger / OpenAPI

### Infraestrutura

- Docker e Docker Compose

---

## Como Executar

```bash
./inicializar.sh   # ou: docker compose up -d --build
```

As migrations do Prisma rodam automaticamente quando o backend sobe.

### Banco de dados (Prisma)

Mudou o banco? Edite `backend/prisma/schema.prisma` e gere a migration:

```bash
docker compose exec backend npx prisma migrate dev --name o_que_mudou
```

Commite a pasta `backend/prisma/migrations` junto. Quem puxar só precisa subir o compose de novo.

Acessar o banco direto:

```bash
docker compose exec db psql -U postgres -d arte_suave_gestao
```

**Primeira vez depois da troca do TypeORM pelo Prisma:** rode `docker compose down -v` uma vez antes de subir. Isso recria o banco de dev e o volume de `node_modules`, que ainda tem as dependências antigas.

---

## Equipe de Desenvolvimento

| Nome                      | Papel |
| ------------------------- | ----- |
| Julio Morais              |  QA     |
| Rodrigo Rodrigues         |    Desenvolvedor FullStack e Tech Lead   |
| Victor Queiroz            |   Desenvolvedor FullStack    |
| Marcos Emanuel Alves Dias |  Product Owner     |
| Davi Sousa Facundo        |   Desenvolvedor FullStack    |
| Anna Beatryz Arruda Ferreira        |   UI/UX    |

---

## Licença

Copyright (c) 2026 Arte Suave. Todos os direitos reservados.

Este software é de propriedade exclusiva do projeto Arte Suave e seus desenvolvedores. Nenhuma parte deste software, incluindo seu código-fonte, documentação e ativos visuais, pode ser copiada, modificada, distribuída, sublicenciada, vendida ou utilizada de qualquer forma sem autorização prévia e expressa por escrito dos detentores dos direitos autorais.

O uso não autorizado deste software constitui violação de direitos autorais e está sujeito às penalidades previstas na legislação brasileira vigente.
