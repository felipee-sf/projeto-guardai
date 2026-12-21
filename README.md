# Projeto guardAI
#### Criação de skill para CiberSegurança com a base do DIO-Agent

O objetivo deste projeto foi criar uma skill para o DIO Agent que possa auxiliar usuários que estão estudando cibersegurança e iniciando nessa área da tecnologia.

## O que foi feito?  

Mantendo toda a base do DIO Agent, foi criado uma skill adicional chamada [vulnerability-analysis](./vulnerability-analysis/skill.md) que especializa o DIO Agent para atuar como um analista de segurança defensiva. Em vez de responder de forma genérica, o agente segue um processo estruturado para identificar vulnerabilidades, explicar a exploração, avaliar impacto, probabilidade e severidade, e orientar a correção segura.

Junto ao `SKILL.md` também foi feito um `README.md` que diferentemente da `SKILL.md`, que serve como o roteiro para o Agent, explica de forma organizada e adaptada para humanos o que é a skill, o que faz e quando ela é ativada. [README.md](./vulnerability-analysis/README.md)

## O que mudou?

Por meio de um teste utilizando o arquivo [app.py](./app.py) que contém um exemplo de código vulnerável
