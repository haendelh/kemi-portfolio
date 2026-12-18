# Kemi: portfólio

O Kemi é uma plataforma de acompanhamento terapêutico para profissionais autônomos e seus
pacientes, com app para Android e iOS e versão web. Ele junta, num só lugar, agenda, conversa,
diário compartilhado, relatórios terapêuticos e um botão de emergência com horário definido
pelo profissional.

É a primeira aplicação da OminTecnologia, empresa em fundação. O código-fonte é privado; este
repositório reúne as telas e as decisões técnicas do projeto. Todos os nomes, mensagens e
registros das imagens são fictícios.

> Situação em dezembro de 2026: perfil do profissional concluído (app e web), perfil do paciente
> em desenvolvimento.

## Telas do app

| Boas-vindas | Início | Agenda | Pacientes |
|:---:|:---:|:---:|:---:|
| <img src="imagens/celular/boas-vindas.png" width="200" alt="Tela de boas-vindas com os botões Entrar e Cadastrar-se"> | <img src="imagens/celular/inicio.png" width="200" alt="Início do profissional com atalhos para pacientes, secretários, agenda e conversas"> | <img src="imagens/celular/agenda.png" width="200" alt="Agenda do dia com consultas confirmadas e uma aguardando resposta"> | <img src="imagens/celular/pacientes.png" width="200" alt="Lista de pacientes vinculados"> |

| Mensagens | Conversa | Relatos do diário | Botão de emergência |
|:---:|:---:|:---:|:---:|
| <img src="imagens/celular/mensagens.png" width="200" alt="Lista de conversas com a última mensagem de cada paciente"> | <img src="imagens/celular/conversa.png" width="200" alt="Conversa em tempo real entre profissional e paciente"> | <img src="imagens/celular/relatos.png" width="200" alt="Pacientes com relatos novos do diário e o humor registrado"> | <img src="imagens/celular/emergencia.png" width="200" alt="Alerta de crise aguardando confirmação e janela de horário de cada paciente"> |

## Versão web

A versão web usa a mesma base de código Flutter, com navegação por abas e layout próprio para
telas a partir de 900 px.

| Início | Agenda |
|:---:|:---:|
| <img src="imagens/web/inicio.png" alt="Início na versão web"> | <img src="imagens/web/agenda.png" alt="Agenda na versão web"> |

| Pacientes | Mensagens |
|:---:|:---:|
| <img src="imagens/web/pacientes.png" alt="Lista de pacientes na versão web"> | <img src="imagens/web/mensagens.png" alt="Mensagens na versão web"> |

## Perfis e regras de acesso

| Perfil | O que faz no Kemi |
|---|---|
| Profissional | Convida pacientes, organiza a agenda, conversa, lê os relatos compartilhados e escreve relatórios terapêuticos. |
| Paciente | Pede consultas, conversa com o profissional, mantém o diário e escolhe o que compartilhar. |
| Secretário (técnico) | Acessa somente a agenda dos profissionais aos quais está vinculado. |
| Admin | Cadastra, suspende e remove profissionais. |

Algumas regras moldaram a arquitetura:

- O profissional vê apenas os registros do diário que o paciente escolheu compartilhar.
- Medicamentos pertencem ao paciente e não aparecem para mais ninguém.
- Relatórios terapêuticos são exclusivos do profissional responsável.
- O profissional define, por paciente, a janela de horário em que o botão de emergência pode ser
  acionado.
- Profissional suspenso continua vendo a própria agenda, sem poder alterá-la.

## Arquitetura

```mermaid
flowchart LR
    app["App Flutter<br/>Android · iOS · Web"] -->|REST / HTTPS| nginx["Nginx"]
    app <-->|WebSocket| nginx
    nginx --> api["API FastAPI"]
    api --> mysql[("MySQL 8")]
    api <--> redis[("Redis 7")]
    worker["Celery Worker<br/>e-mails e tarefas"] --> redis
    beat["Celery Beat<br/>tarefas agendadas"] --> redis
    worker --> mysql
```

- **Monólito modular:** API, worker e agendador compartilham a mesma base de código e rodam
  como processos separados, cada um no seu container.
- **Três ambientes** (desenvolvimento, homologação e produção) com Docker Compose; banco e Redis
  ficam numa rede interna, sem porta exposta fora do desenvolvimento.
- **Fluxo Git** com `develop` para homologação e `main` para produção; tudo entra por pull
  request, com integração contínua proporcional ao que mudou.
- **Decisões registradas em ADRs:** stack, containers, fluxo Git, modelo relacional, sessões e
  tokens, agenda e ciclo de vínculos.

## Destaques técnicos

**Autenticação e segurança**
- Convite por e-mail com link ou código de 6 dígitos, e ativação da conta pelo próprio app.
- Token de acesso de 15 minutos e renovação com rotação e detecção de reuso.
- Autorização sempre validada no servidor, com testes de `401`, `403` e `404` para cada perfil.
- Auditoria automática de logs nos testes de ponta a ponta: nenhum serviço pode registrar
  texto clínico, senha ou token.

**Agenda**
- Blocos de horários recorrentes, horários avulsos, exceções por data e remoção de horários
  livres de um dia.
- Proposta de novo horário com prazo de resposta, expirada automaticamente pelo Celery Beat.
- Horários guardados com fuso IANA, para profissional e paciente em fusos diferentes.

**Comunicação**
- Chat em tempo real com WebSocket e Redis Pub/Sub; o envio por REST é idempotente, então uma
  nova tentativa não duplica a mensagem.
- Janela de horário do chat e do botão de emergência configurável por paciente.
- Alerta de crise entregue ao vivo, com confirmação de ciência pelo profissional.

**Interface**
- Paleta revisada para contraste AA e rótulos de acessibilidade em todos os controles.
- Animações, cabeçalho retrátil com desfoque e retorno tátil, desligados quando o aparelho pede
  menos animação ou está em economia de energia.
- Telas desenhadas no Figma antes do código, com documentos de handoff do design para o código.

## Qualidade

| | |
|---|---|
| Testes do servidor (pytest) | cerca de 590 |
| Testes do app (widget e unidade) | cerca de 690 |
| Cenários de ponta a ponta (Cypress, na versão web) | 27, rodando na integração contínua |
| Pull requests integrados | 79 |

Os dados acima são de dezembro de 2026, três meses depois do início do projeto.

## Tecnologias

**App:** Flutter · Dart · go_router · provider<br>
**Servidor:** Python · FastAPI · SQLAlchemy · Alembic · MySQL · Redis · Celery · WebSocket<br>
**Testes:** pytest · testes de widget do Flutter · Cypress<br>
**Infraestrutura e ferramentas:** Docker Compose · Nginx · GitHub Actions · Figma

## Autor

Haendel Hernan: [GitHub](https://github.com/haendelh) ·
[LinkedIn](https://www.linkedin.com/in/haendel-hernan-65743a213/)
