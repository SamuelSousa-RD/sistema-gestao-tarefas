# TaskFlow - Gerenciador de Tarefas

Projeto desenvolvido com **Supabase** e **Lovable**.

---

## Banco de Dados

- Tabelas principais: `tarefas` e `categorias`.
- Relacionamento: cada tarefa pertence a uma categoria e a um usuário.
- View criada: `tarefas_com_categorias` para facilitar a listagem.
- Função: `contar_tarefas_concluidas(uid uuid)` para contar tarefas concluídas por usuário.

Modelo lógico do banco gerado:

<img width="624" height="362" alt="image" src="https://github.com/user-attachments/assets/0715f7c4-1ffe-4784-86a7-9e717d2f9937" />



---

## Telas da Aplicação

- Tela de Login (integrada com Supabase Auth).
- Tela de Tarefas.
- Tela de Catagorias.

*Prints das telas:*

- <img width="1914" height="899" alt="image" src="https://github.com/user-attachments/assets/10d40029-574e-4615-a12e-37beb29ed083" />

- <img width="1915" height="902" alt="image" src="https://github.com/user-attachments/assets/10589c29-b525-480f-bc27-a83e5ab1753a" />

- <img width="1915" height="902" alt="image" src="https://github.com/user-attachments/assets/ff73350c-9d70-4bb9-8b07-e1b8c08bab89" />
---

## Link do Site Publicado

Acesse o projeto aqui: https://preview--taskflow-supa-connect.lovable.app/login

---

## Tecnologias utilizadas

- Supabase (PostgreSQL, Auth, Functions)
- Lovable (Low-code Front-end)

---
