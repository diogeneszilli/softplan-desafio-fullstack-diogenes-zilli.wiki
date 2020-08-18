## Requisitos

* docker
* docker-compose

## Como executar o projeto

Clone o projeto para a sua máquina local com o seguinte comando git:

```sh
$ git clone git@github.com:diogeneszilli/softplan-desafio-fullstack-diogenes-zilli.git
```

Vá até a raiz do projeto:

```sh
$ cd softplan-desafio-fullstack-diogenes-zilli
```

Execute o comando do docker-compose para buildar e rodar o projeto com docker:

```sh
$ docker-compose up
```

## Como logar

O projeto estará disponível na URL `http://localhost:3000`. Existem três usuários pré-cadastrados para que seja possível acessar o sistema que redirecionara automaticamente para a página de login na URL `http://localhost:3000/login`

Usuário ADMINISTRADOR
* Login: admin
* Password: admin

Usuário TRIADOR
* Login: triador
* Password: triador

Usuário FINALIZADOR
* Login: finalizador
* Password: finalizador