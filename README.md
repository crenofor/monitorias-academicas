# Sistema de Monitorias Acadêmicas

Aplicação web desenvolvida para conectar estudantes que precisam de apoio nas disciplinas com monitores disponíveis, centralizando horários, solicitações e notificações em tempo real entre abas.

## 1. Descrição do Projeto

O **Sistema de Monitorias Acadêmicas** é uma aplicação web desenvolvida para facilitar o encontro entre alunos que precisam de auxílio em determinadas disciplinas e monitores disponíveis.

A aplicação busca centralizar informações sobre disciplinas, monitores, horários e solicitações de atendimento, tornando o processo de busca por monitorias mais simples e organizado.

## 2. Funcionalidades Principais

- **Busca por monitores e disciplinas:** Visualização organizada das disciplinas disponíveis e dos respectivos monitores.
- **Consulta de horários disponíveis:** Verificação rápida dos turnos e horários de atendimento.
- **Solicitações de monitoria:** Envio de pedidos de atendimento e acompanhamento do status das solicitações.
- **Comunicação reativa e acessibilidade:** Área dinâmica de avisos (`aria-live`), foco visível e transmissão de eventos entre abas sem precisar recarregar a página.

## 3. Objetivos

- Facilitar a busca por monitores e disciplinas.
- Permitir a consulta de horários disponíveis.
- Permitir solicitações de monitoria.
- Acompanhar o status das solicitações.
- Demonstrar comunicação reativa entre clientes.
- Aplicar princípios básicos de acessibilidade web.

## 4. Público-alvo

- Alunos.
- Monitores.
- Professores.
- Coordenadores.

## 5. Eixo Tecnológico

**Eixo 1 — Tempo Real**

A prova de conceito utiliza a API `BroadcastChannel` (junto ao `localStorage`) para demonstrar a comunicação reativa entre abas da aplicação, permitindo a transmissão de eventos sem recarregamento da página.

## 6. Tecnologias

- HTML5
- CSS3
- JavaScript
- BroadcastChannel API
- localStorage
- Node.js e npm (ambiente de desenvolvimento)
- Vercel (deploy)

## 7. Integrantes da Equipe

1. Rafael Lopes
2. Inacio Pereira
3. Luiz Guilherme
4. David Undray
5. Leandro Sousa

## 8. Pré-requisitos

- Node.js instalado (versão LTS recomendada).
- npm.
- Git.

## 9. Instalação e Execução

1. Clone o repositório:
   ```bash
   git clone [https://github.com/crenofor/monitorias-academicas.git](https://github.com/crenofor/monitorias-academicas.git)
