# 🛰️ Plataforma de Gerenciamento, Correlação e Disseminação de Incidentes Críticos

\<p align="center">
&#x20; \<strong>Trabalho de Graduação – Análise e Desenvolvimento de Sistemas\</strong>\<br>
&#x20; FATEC Campinas · 2º semestre de 2026
\</p>

---

## 📌 Sobre o projeto

A **Plataforma de Gerenciamento, Correlação e Disseminação de Incidentes Críticos** é um projeto acadêmico que propõe o desenvolvimento de um sistema capaz de centralizar informações provenientes de diferentes fontes de dados, integrar ocorrências, correlacionar eventos relacionados e disseminar alertas contextualizados aos usuários.

A proposta busca reduzir a fragmentação das informações sobre incidentes críticos, oferecendo uma plataforma para consulta e acompanhamento de ocorrências relevantes, considerando critérios como localização, categoria e preferências dos usuários.

O projeto está sendo desenvolvido como Trabalho de Graduação do curso de Análise e Desenvolvimento de Sistemas da FATEC Campinas.

## 🎯 Objetivo

Desenvolver um sistema funcional para:

- Integrar informações provenientes de diferentes fontes e APIs.
- Normalizar dados de formatos heterogêneos.
- Identificar e tratar ocorrências duplicadas.
- Correlacionar incidentes relacionados.
- Aplicar regras de classificação e avaliação de risco.
- Disponibilizar informações por meio de uma interface web.
- Enviar notificações contextualizadas por push e e-mail.

## 🌎 Escopo inicial

O recorte inicial prevê o acompanhamento de três categorias de incidentes:

| Categoria                | Exemplos de ocorrências                        |
| ------------------------ | ---------------------------------------------- |
| 🌧️ Chuvas e tempestades | Eventos climáticos severos e alagamentos       |
| 🚗 Acidentes rodoviários | Acidentes e ocorrências em vias                |
| ⚡ Quedas de energia      | Interrupções e falhas no fornecimento elétrico |

O sistema deverá permitir a integração dessas informações e sua disponibilização aos usuários de acordo com critérios de relevância.

O escopo poderá ser expandido conforme a viabilidade técnica e os resultados obtidos durante o desenvolvimento.

## ⚙️ Arquitetura proposta

A arquitetura prevê a integração de diferentes componentes responsáveis pela ingestão, processamento, armazenamento, correlação e disseminação de informações.

```mermaid
flowchart LR
    F["Fontes de dados / APIs"] --> I["Ingestão e normalização"]
    I --> K["Mensageria"]
    K --> C["Correlação e regras"]
    C --> W["Workflow"]
    W --> N["Notificações"]
    N --> U["Usuário"]

    I --> B[("Banco de dados")]
    C <--> B

    UI["Interface Web"] <--> A["API"]
    A <--> B
```

### Componentes previstos

- **Fontes de dados:** APIs externas, serviços e simuladores de eventos.
- **Ingestão e normalização:** coleta e padronização das informações recebidas.
- **Mensageria:** comunicação assíncrona entre componentes.
- **Correlação:** identificação de eventos relacionados e tratamento de duplicidades.
- **Workflow:** gerenciamento do fluxo de processamento dos incidentes.
- **Banco de dados:** persistência e consulta das ocorrências.
- **API e interface web:** disponibilização das funcionalidades aos usuários.
- **Notificações:** disseminação de alertas por diferentes canais.

### Tecnologias em avaliação

| Tecnologia   | Aplicação prevista                      |
| ------------ | --------------------------------------- |
| Apache Kafka | Mensageria e comunicação entre serviços |
| Camunda      | Orquestração de workflows               |
| Kubernetes   | Orquestração de contêineres             |

As tecnologias, frameworks, provedores e versões definitivas ainda estão sujeitos à validação técnica e acadêmica.

## 🧩 Funcionalidades planejadas

- [ ] Integração com fontes externas de incidentes.
- [ ] Normalização e padronização dos dados.
- [ ] Armazenamento e consulta de ocorrências.
- [ ] Deduplicação de incidentes.
- [ ] Correlação de eventos relacionados.
- [ ] Classificação e avaliação de risco.
- [ ] Interface web para visualização dos incidentes.
- [ ] Gerenciamento de preferências dos usuários.
- [ ] Notificações por push.
- [ ] Notificações por e-mail.

## 🧪 Validação e testes

A validação do sistema deverá considerar critérios funcionais e experimentais, incluindo:

- Funcionamento da integração entre fontes de dados.
- Consistência e normalização das informações.
- Eficiência na identificação de duplicidades.
- Precisão das regras de correlação.
- Confiabilidade do processamento dos incidentes.
- Funcionamento da disseminação de notificações.

Os critérios de aceite, métricas e cenários experimentais serão definidos durante o refinamento dos requisitos.

## 👥 Equipe de desenvolvimento

| Integrante                       | Responsabilidade               |
| -------------------------------- | ------------------------------ |
| **Alefe Gomes Damasceno**        | Backend e arquitetura          |
| **Ana Caroline Scassa Chaparin** | Frontend e integração com APIs |
| **Luiz Henrique Clemente**       | Backend e banco de dados       |

**Orientador:** Prof. Me. Thiago Salhab Alves.

## 📚 Contexto acadêmico

- **Instituição:** Faculdade de Tecnologia de Campinas – FATEC Campinas.
- **Curso:** Análise e Desenvolvimento de Sistemas (ADS).
- **Modalidade:** Trabalho de Graduação em grupo.
- **Etapa atual:** TG-I – 2º semestre de 2026.

## 🚧 Status do projeto

O projeto encontra-se na etapa de proposta e planejamento do TG-I.

Atualmente, estão sendo revisados o escopo, os requisitos, a arquitetura proposta e a viabilidade das tecnologias. A implementação do sistema funcional está prevista como objetivo principal da continuidade do trabalho, no TG-II.

> Este repositório será utilizado para centralizar o código-fonte, a documentação técnica, os registros de desenvolvimento e as evidências de testes do projeto.

---

\<p align="center">   \<strong>FATEC Campinas · Análise e Desenvolvimento de Sistemas\</strong>\<br>   Trabalho de Graduação · 2026 \</p>
