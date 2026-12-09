# 💈 Barbearia King's Cut

Sistema web para barbearia desenvolvido com HTML, CSS, JavaScript, PHP e MySQL/MariaDB, com cadastro e autenticação de usuários, área logada (`dashboard.php`) e agendamento de serviços.

---

## ✨ Funcionalidades

- **Cadastro de Clientes:** Formulário em `cadastro.php` processado por `recebe_cadastro.php`, com hash seguro de senhas (`password_hash` / Bcrypt) e e-mail único.
- **Autenticação e Sessão:** Login em `login.php` validado por `recebe_login.php`, controle de sessão e encerramento via `logout.php`.
- **Dashboard e Agendamento:** Área principal em `dashboard.php` para gerenciar e realizar agendamentos (*Cabelo*, *Barba* e *Cabelo e Barba*) com cálculo de valor.
- **Prevenção de Conflitos de Horário:** Restrição `UNIQUE KEY` (`data_agendada`, `horario`) no banco de dados impedindo dois agendamentos no mesmo dia e horário.

---

## 🛠️ Tecnologias Utilizadas

- **Front-end:** HTML5, CSS3, JavaScript
- **Back-end:** PHP (com conexão configurada em `conexao.php`)
- **Banco de Dados:** MySQL / MariaDB (`barbearia.sql`)

---

## 📁 Estrutura Principal do Projeto

```text
barbearia-kings-cut/
├── barbearia.sql       # Script SQL com estrutura e dados iniciais do banco
├── cadastro.php        # Tela de cadastro de usuário
├── conexao.php         # Conexão com o banco de dados
├── dashboard.php       # Painel / área principal do sistema
├── login.php           # Tela de login
├── logout.php          # Encerramento de sessão
├── recebe_cadastro.php # Processamento do cadastro no back-end
├── recebe_login.php    # Autenticação e criação de sessão
└── LICENSE             # Licença do repositório

🗄️ Estrutura do Banco de Dados
O arquivo barbearia.sql cria o banco barbearia com duas tabelas:

usuarios: id, nome, email, senha.

agendamentos: id, cliente, servico, data_agendada, horario, valor, id_usuario, com índice único em (data_agendada, horario).

🚀 Como Executar Localmente
Pré-requisitos
Ambiente local com PHP e MySQL/MariaDB (ex.: XAMPP, WAMP, Laragon ou servidor PHP local).

Passo a passo
Clone o repositório:

Bash
git clone [https://github.com/lukaz-alves/barbearia-kings-cut.git](https://github.com/lukaz-alves/barbearia-kings-cut.git)
Importe o banco de dados:

Crie o banco barbearia no MySQL/MariaDB (via phpMyAdmin ou linha de comando).

Importe o arquivo barbearia.sql para gerar as tabelas usuarios e agendamentos.

Configure a conexão (conexao.php):

Ajuste host, usuário, senha e nome do banco conforme a sua configuração local.

Inicie o servidor e abra no navegador:

Acesse a pasta do projeto pelo seu servidor local (ex.: http://localhost/barbearia-kings-cut/login.php ou dashboard.php).

📸 Preview
### Tela de Login
![Tela de Login](src/screenshots/tela%20de%20login.jpg)

### Tela de Cadastro
![Tela de Cadastro](src/screenshots/tela%20de%20cadastro.jpg)

### Dashboard e Agendamentos
![Dashboard](src/screenshots/dashboard.jpg)
![Agendamento](src/screenshots/tela%20de%20agendamento.jpg)

📄 Licença
Este projeto possui arquivo de licença (LICENSE) no repositório.

👨‍💻 Autor
Desenvolvido por Lucas Alves — @lukaz-alves