:warning: Você deve ter tanto o Docker quanto o Docker Compose instalados em sua máquina para seguir este artigo. Contudo, se preferir, pode usar instalações locais do Tomcat (v9.0) e Postgres.

Vá na pasta onde o repositório foi clonado e digite o comando

```
docker-compose up
```

Isto irá iniciar os dois servidores: o Tomcat e o Postgres. Use o programa de sua preferência para se conectar ao banco de dados, que estará rodando localmente (no localhost) na porta 5432. O usuário padrão é o `postgres` e a senha é a que foi definida no docker-compose.yaml: `password`.

O script para criar as tabelas estão disponíveis no arquivo `db/create.sql`.