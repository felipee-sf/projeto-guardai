# Projeto guardAI
#### Criação de skill para CiberSegurança com a base do DIO-Agent

O objetivo deste projeto foi criar uma skill para o DIO Agent que possa auxiliar usuários que estão estudando cibersegurança e iniciando nessa área da tecnologia.

## Ferramentas 

- VScode
- Python3
- AntiGravity
- DeepSeek
- DIO-Agent


## Arquivos criados/alterados
- `skills/vulnerability-analysis/SKILL.md`
- `skills/vulnerability-analysis/README.md`
- `agent/knowledge/security-basics.md`
- `agent/persona.md`
- `AGENTS.md`

## O que foi feito?  

Mantendo toda a base do DIO Agent, foi criado uma skill adicional chamada [vulnerability-analysis](./skilss/vulnerability-analysis/skill.md) que especializa o DIO Agent para atuar como um analista de segurança defensiva. Em vez de responder de forma genérica, o agente segue um processo estruturado para identificar vulnerabilidades, explicar a exploração, avaliar impacto, probabilidade e severidade, e orientar a correção segura. Para que assim ele possa orientar o usuários com dúvidas de segurança da informação e formar profissionais capazes de pensar como analistas de segurança e vulnerabilidades.

Junto ao `SKILL.md` também foi feito um `README.md` que diferentemente da `SKILL.md`, que serve como o roteiro para o Agent, explica de forma organizada e adaptada para humanos o que é a skill, o que faz e quando ela é ativada. [README.md](./skills/vulnerability-analysis/README.md)

## O que mudou?

Por meio de um teste utilizando o arquivo [app.py](./agent/app.py) que contém um exemplo de código vulnerável, pude evidenciar a diferença entre o Agent com e sem a skill de análise de vulnerabilidades.   
Ao usar um prompt que aponta ao arquivo contendo o código vulnerável, temos as seguintes respostas e reescrita do Agent sem o uso da skill adicionada: 
<img width="1000" height="957" alt="image" src="https://github.com/user-attachments/assets/d5bc7bde-eb64-4579-89ea-445efaa66d81" />
<img width="1043" height="980" alt="image" src="https://github.com/user-attachments/assets/9d50dd8a-0ba9-4c2e-bc20-6687df0ae18a" />
<img width="979" height="733" alt="image" src="https://github.com/user-attachments/assets/bb80d7d6-e165-4179-97cf-e5e9b82a219b" />

Já em uma nova conversa, com Agent fazendo uso da nova skill e passando o mesmo prompt indicando o mesmo arquivo, temos as seguintes repostas: 

<img width="1025" height="989" alt="image" src="https://github.com/user-attachments/assets/77d3074c-3ac8-4dd4-8cb8-492697270b77" />
<img width="1027" height="984" alt="image" src="https://github.com/user-attachments/assets/2a2fc1b9-d2ea-4f8f-839d-8584893dab5a" />
<img width="1038" height="984" alt="image" src="https://github.com/user-attachments/assets/8165e1a5-54ef-4eee-bfef-1d5d63aa57e7" />
<img width="1043" height="707" alt="image" src="https://github.com/user-attachments/assets/2d2def2b-ed11-49a9-b7ec-e8a26f897b49" />

Por mais que se pareçam, a diferença ainda é bem perceptível, com o uso da skill o Agent passa a classificar os riscos, explica de forma mais clara e oferece tanto fazer a alteração direta como também orienta em como validar a mitigação.  
Um segundo teste foi feito a partir do prompt *"Tenho um servidor Ubuntu de laboratório exposto na internet, o que devo fazer?"*, primeiro passado à uma IA Generativa e depois ao DIO-Agent com a nova skill.  
No primeiro caso, foi passado ao DeepSeek que retornou repostas diversas separadas em tópicos cheios de informações, sem entender o real contexto ou o ambiente: 

<img width="772" height="777" alt="image" src="https://github.com/user-attachments/assets/1d3c69c1-6db3-4ff2-b4ec-7a881fed208f" />

E no segundo, DIO-Agent que ao identificar uma dúvida sobre segurança da informação onde é aplicável a skill de análise de vulnerabilidades, antes de qualquer recomendação ou códigos, tenta entender o ambiente, o real contexto e todo o cenário da situação: 

<img width="996" height="844" alt="image" src="https://github.com/user-attachments/assets/71c88219-0375-4055-aeaa-aa3a4d8901aa" />

## Conclusão

Com isso, finalizo meu projeto, cuja ideia foi destacar a importância da criação de skills especializadas para agentes. Criar minha própria skill, mesmo acompanhando a expert Isadora Ferrão, foi de grande ajuda para o meu aprendizado e entendimento do funcionamento de Agents e IAs no geral. Durante o processo, percebi que não é necessário treinar um modelo para especializar um Agent, basta estruturar bem os arquivos de conhecimento, a persona e o roteiro da skill. Todo o estudo reforçou que especializar um agente vai além de escrever prompts. Esse desafio me mostrou na prática, como a segurança pode ser aplicada de forma defensiva e estruturada, com o Agent perguntando o contexto antes de agir e avaliando impacto, probabilidade e severidade. Foi uma ótima oportunidade para unir prática de AppSec, escrita técnica e uso de Agents de IA.






