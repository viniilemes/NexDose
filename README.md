# NexDose | Projeto acadêmico em equipe

Projeto ABP do 4º semestre de Desenvolvimento de Software Multiplataforma da FATEC Jacareí (primeiro semestre de 2026). Protótipo de organização e acompanhamento de medicamentos por aplicativo móvel e integração IoT.

> Este fork pessoal preserva a documentação inicial. A implementação do grupo está no [repositório original](https://github.com/hallwaytechgrupo/NexDose), especialmente na [branch integrada](https://github.com/hallwaytechgrupo/NexDose/tree/subir-incrementacoes-locais).

## Minha contribuição (Vinícius Lemes)

Atuei como desenvolvedor no projeto acadêmico em equipe. Contribuições registradas no histórico do grupo:

- [Base Docker e configuração de ambientes](https://github.com/hallwaytechgrupo/NexDose/commit/f50851f5ca).
- [Imagem multi-stage e verificações de saúde](https://github.com/hallwaytechgrupo/NexDose/commit/757ae708aa).
- [Lógica de agendamento e testes](https://github.com/hallwaytechgrupo/NexDose/commit/dcba1c725f).
- [Ajustes de agendamento, MQTT e consultas SQL](https://github.com/hallwaytechgrupo/NexDose/commit/4f2d77abba).

## Tecnologias e fluxo

Na branch integrada do grupo, o código utiliza Node.js/Express com TypeScript, PostgreSQL, MQTT/Mosquitto, React Native/Expo e firmware ESP32. O aplicativo se comunica com o backend, que acessa o banco e integra mensagens MQTT com o dispositivo.

Para instalação e execução, consulte a [documentação da branch original](https://github.com/hallwaytechgrupo/NexDose/tree/subir-incrementacoes-locais). Há configuração Docker Compose, rotas de saúde e scripts de testes nos manifests. A revisão deste portfólio verificou código e documentação, não executou o sistema nem os testes.

O NexDose é um protótipo acadêmico, não um produto clínico validado.

## Equipe e créditos

- Mario Cesar — Product Owner
- Marcos Oliveira — Scrum Master
- Vinícius Lemes — Desenvolvedor
- Christopher Costa — Desenvolvedor

Créditos conforme a [documentação original do grupo HallwayTech](https://github.com/hallwaytechgrupo/NexDose).
