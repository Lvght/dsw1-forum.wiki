# Justificativa

Sério mesmo, lidar com problema de versão é um inferno. Pode ser que um tenha uma certa versão do JDK, e outro tenha uma completamente diferente. Aí uma dependência no `pom.xml` só é compatível com uma versão x ou superior, ocasionando a famigerada situação de "mas na minha máquina funciona". Claro, podemos sincronizar as versões manualmente, mas isso é muito trampo. E se é muito difícil, deve estar errado.

# Instalando o que precisa

Você deve instalar os seguintes programas:

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)

Esse não é obrigatório, mas recomendo fortemente:
- [IntellijIDEA Ultimate](https://www.jetbrains.com/pt-br/idea/download/)

Se não quiser usar o Intellij, o VSCode também serve.

## Se você estiver no Windows
~~Meu amigo, você escolheu o caminho da dor e do sofrimento~~ No caso do Windows, há uma etapa necessária antes de instalar o Docker, que é habilitar o WSL2 (Windows Subsystem for Linux 2). **Recentemente**, isso se tornou bastante simples, então certifique-se de que seu Windows esteja atualizado (build 19041 ou superior). Basta seguir [este tutorial da Microsoft](https://docs.microsoft.com/pt-br/windows/wsl/install).

**Caso seu Windows esteja desatualizado**, recomendo atualizar o quanto antes. E o tutorial acima não serve, você precisa seguir o [guia antigo de como habilitar o WSL2](https://docs.microsoft.com/pt-br/windows/wsl/install-manual).

Existe sempre a chance da virtualização estar desabilitada na sua máquina, o que te forçará a editar essa configuração na BIOS. Não deve ser difícil, mas é uma dor de cabeça adicional.


# Rodando o projeto

**Primeiramente, clone o projeto em sua máquina**. Com tudo instalado e funcionando, é muito fácil rodar o projeto localmente. Você pode optar por fazer tudo usando uma interface gráfica ou pelo terminal.

## Pelo terminal
Vá na pasta onde você clonou o repositório. Basta executar o seguinte comando:

```
docker-compose up
```

Se der erro, você provavelmente rodou o comando na pasta errada. Verifique se você está na pasta que contém o arquivo docker-compose.yaml.

Se você estiver no Windows, **talvez** o comando não seja exatamente `docker-compose`. Acho que pode ser apenas `compose`. Tenta aí até dar certo ou olhe no site onde você instalou o compose.

Se nada deu errado, meus parabéns, o projeto está rodando. Tente acessar [este site aqui](http://localhost:8080/debatr/).