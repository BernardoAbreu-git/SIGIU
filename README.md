# SIGIU

Protótipo de um sistema para registrar ocorrências de incêndio em áreas urbanas. A sigla vem de Sistema Integrado de Gestão de Incêndios Urbanos.

A ideia é que qualquer pessoa consiga avisar sobre um incêndio pelo navegador, com ou sem identificação.

## Telas

- **Início:** apresenta o sistema e leva para o login.
- **Login:** pede usuário e CPF, mas também dá para continuar como anônimo.
- **Registro de ocorrência:** formulário com endereço ou coordenadas, tipo de incêndio, data e hora, foto e uma descrição opcional.

## O que ainda não funciona

O projeto é só o front-end, sem servidor nem banco de dados. Por isso:

- o login não confere os dados, só guarda o nome no navegador para mostrar na tela seguinte;
- o formulário mostra a mensagem de sucesso, mas a ocorrência não é salva em nenhum lugar;
- o monitoramento em tempo real e a gestão das equipes, citados na página inicial, fazem parte da ideia do sistema e não foram desenvolvidos.

## Tecnologias

HTML, CSS e JavaScript, sem bibliotecas.

## Como abrir

Não precisa instalar nada. Baixe o projeto e abra o arquivo `SIGIU/index.html` no navegador.

```bash
git clone https://github.com/BernardoAbreu-git/SIGIU.git
```
