<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="Amanda Trinity. Engenharia de Software ⇄ Inteligência Artificial.">
</picture>

<br><br>

<a href="https://www.linkedin.com/in/amanda-trinity-6b377123b/"><img src="https://img.shields.io/badge/LinkedIn-7c3aed?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:amanda.trinitygomes@gmail.com"><img src="https://img.shields.io/badge/E--mail-a855f7?style=for-the-badge&logo=gmail&logoColor=white" alt="E-mail"></a>
<a href="https://github.com/AmandaTrinity"><img src="https://img.shields.io/badge/GitHub-5b21b6?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>

</div>

<br>

Estudo Ciência da Computação no Centro de Informática da UFPE e vim do técnico em
Desenvolvimento de Sistemas. O que mais gosto de fazer fica no encontro entre
Engenharia de Software e IA, **nos dois sentidos**: construir sistemas com LLMs que
dá para testar, proteger e revisar, e usar IA para entender melhor como o próprio
software é feito.

Meu jeito de trabalhar: **o modelo é um componente, não a arquitetura.** Antes de
escolher o LLM, decido onde ele entra, quem revisa o que ele produz e o que acontece
quando ele erra.

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/terminal-dark.svg">
  <img src="assets/terminal-light.svg" width="100%" alt="Terminal: quem sou, meu foco e no que estou trabalhando agora.">
</picture>

<br><br>

## Os dois sentidos

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/ponte-dark.svg">
  <img src="assets/ponte-light.svg" width="100%" alt="SE4AI: Engenharia de Software para IA. AI4SE: IA para Engenharia de Software.">
</picture>

<br><br>

## O que já construí

<p align="center">
<a href="#vlab"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-vlab-dark.svg"><img src="assets/card-vlab-light.svg" width="49%" alt="V-Lab: IA generativa no governo"></picture></a>
<a href="#nize"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-nize-dark.svg"><img src="assets/card-nize-light.svg" width="49%" alt="Nize: agente de IA"></picture></a>
<a href="#ic"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-ic-dark.svg"><img src="assets/card-ic-light.svg" width="49%" alt="Pesquisa: IA resolve bem um merge?"></picture></a>
<a href="#seal"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-seal-dark.svg"><img src="assets/card-seal-light.svg" width="49%" alt="SEAL: Liga de Engenharia de Software"></picture></a>
</p>

<a id="vlab"></a>
<details>
<summary><b>V-Lab UFPE</b>&nbsp; · &nbsp;IA generativa numa plataforma do Ministério dos Transportes</summary>
<br>

Uma plataforma de comunicação entre ministérios e cidadãos. Pensei as funcionalidades
de IA junto com o cliente e implementei de ponta a ponta.

- **LLMs rodando localmente, via Ollama.** Os dados do cidadão não saem da infraestrutura.
- **Recomendação pelo perfil.** O LLM sugere assuntos, tópicos e mensagens conforme os interesses de cada cidadão.
- **Linguagem adaptada, com humano no fluxo.** O modelo reescreve o texto dos ministérios para ficar mais claro, e uma pessoa revisa antes de enviar.
- **Busca que entende o que você quis dizer.** Semântica com embeddings no `pgvector` e tolerante a erro de digitação com `pg_trgm`.
- **Full-stack.** Angular e Spring Boot, APIs REST e permissões com Keycloak.

</details>

<a id="nize"></a>
<details>
<summary><b>Nize · NITECH Academy</b>&nbsp; · &nbsp;um agente de IA para os processos internos</summary>
<br>

- Participei da construção do **Nize**, agente de IA que apoia os processos internos da empresa.
- Atuei no produto inteiro: protótipos no **Figma**, interfaces em **React Native** e back-end em **NestJS** testado com **Jest**.
- Code review e sprints ágeis no dia a dia.

</details>

<a id="ic"></a>
<details>
<summary><b>Iniciação Científica</b>&nbsp; · &nbsp;quando um agente de IA resolve um conflito de merge, ele acerta?</summary>
<br>

Estudo empírico no CIn-UFPE, continuando um trabalho publicado no **SBES 2026**.

- **A pergunta.** Agentes de IA já resolvem conflitos de merge em Pull Requests. As resoluções deles estão funcionalmente corretas, comparadas às de humanos?
- **Como medir.** Um pipeline em Python roda testes de regressão e de mutação sobre cada resolução, com métricas definidas via **GQM**.
- **O porquê.** Modelos de Machine Learning e a análise dos pesos das variáveis mostram quais características do conflito estão associadas ao acerto.

</details>

<a id="seal"></a>
<details>
<summary><b>SEAL e monitoria</b>&nbsp; · &nbsp;comunidade e ensino no CIn</summary>
<br>

- **Vice-presidente da SEAL**, a Liga Acadêmica de Engenharia de Software: lidero a reestruturação de todos os eixos e criei uma frente de IA transversal que apoia os demais.
- **Monitora de Banco de Dados**: modelagem, normalização, SQL e PL/SQL.

</details>

<br>

## Arquitetura

O que eu levo de um projeto para o outro, quando um LLM entra no sistema:

| Princípio | Na prática |
|:--|:--|
| **O modelo é um componente** | O LLM fica atrás de um serviço com contrato claro. Trocar de modelo não muda o resto do sistema. |
| **Humano no circuito** | O que a IA gera para outras pessoas lerem passa por revisão antes de sair. |
| **Dado sensível fica perto** | Modelo local (Ollama) quando o dado é do cidadão. |
| **Busca em camadas** | Semântica (`pgvector`) para o sentido, fuzzy (`pg_trgm`) para o erro de digitação, no mesmo PostgreSQL. |
| **Segurança na borda** | Autenticação e permissões centralizadas (Keycloak), não espalhadas pelo código. |
| **Corretude se mede** | "Parece certo" não basta: testes de regressão, mutação e métricas definidas antes. |

<details>
<summary><b>Mapa</b>&nbsp; · &nbsp;a plataforma do V-Lab, em blocos</summary>
<br>

```mermaid
flowchart LR
  cid(["Cidadão"]) --> web
  min(["Ministério"]) --> web
  subgraph front["Front-end"]
    web["Angular"]
  end
  web -->|REST| api
  kc["Keycloak<br/>autenticação e permissões"] -.-> api
  subgraph back["Back-end · Spring Boot"]
    api["APIs REST"] --> ia["Módulo de IA<br/>recomendação · reescrita"]
  end
  ia --> ol["Ollama<br/>LLM local"]
  ia --> rev{{"Revisão humana"}}
  rev --> api
  api --> pg[("PostgreSQL<br/>pgvector · pg_trgm")]
```

</details>

<details>
<summary><b>Pipeline</b>&nbsp; · &nbsp;como a pesquisa mede a corretude</summary>
<br>

```mermaid
flowchart LR
  prs["PRs com conflitos<br/>de merge"] --> ia["Resolução<br/>por agente de IA"]
  prs --> hu["Resolução<br/>humana"]
  ia --> t["Testes de regressão<br/>e de mutação"]
  hu --> t
  t --> gqm["Métricas<br/>GQM"]
  gqm --> ml["Modelos de ML"]
  ml --> w["Pesos das variáveis<br/>o que leva ao acerto"]
```

</details>

<br>

## Ferramentas

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=py,java,ts,js,cpp,postgres,docker,git,github&theme=dark">
    <img src="https://skillicons.dev/icons?i=py,java,ts,js,cpp,postgres,docker,git,github&theme=light" alt="Python, Java, TypeScript, JavaScript, C++, PostgreSQL, Docker, Git, GitHub">
  </picture>
  <br>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=fastapi,spring,nestjs,angular,vue,react,jest,figma&theme=dark">
    <img src="https://skillicons.dev/icons?i=fastapi,spring,nestjs,angular,vue,react,jest,figma&theme=light" alt="FastAPI, Spring Boot, NestJS, Angular, Vue, React Native, Jest, Figma">
  </picture>
  <br><br>
  <img src="https://img.shields.io/badge/LLMs-7c3aed?style=flat-square" alt="LLMs">
  <img src="https://img.shields.io/badge/Ollama-7c3aed?style=flat-square&logo=ollama&logoColor=white" alt="Ollama">
  <img src="https://img.shields.io/badge/Agentes_de_IA-7c3aed?style=flat-square" alt="Agentes de IA">
  <img src="https://img.shields.io/badge/Prompt_Engineering-7c3aed?style=flat-square" alt="Prompt Engineering">
  <img src="https://img.shields.io/badge/Embeddings-a855f7?style=flat-square" alt="Embeddings">
  <img src="https://img.shields.io/badge/pgvector-a855f7?style=flat-square&logo=postgresql&logoColor=white" alt="pgvector">
  <img src="https://img.shields.io/badge/Machine_Learning-a855f7?style=flat-square" alt="Machine Learning">
  <img src="https://img.shields.io/badge/Keycloak-5b21b6?style=flat-square&logo=keycloak&logoColor=white" alt="Keycloak">
  <img src="https://img.shields.io/badge/OpenAPI-5b21b6?style=flat-square&logo=swagger&logoColor=white" alt="OpenAPI">
</p>

## Conquistas

| | |
|:--|:--|
| 🥈 **Hackawoman 2026** | 2º lugar com o Projeto Aurora, usando IA |
| 💜 **ICPCIn 2026** | Melhor Time Feminino |
| ⌨️ **Maratonas 2026** | Maratona Feminina de Programação e Maratona Nordestina |
| 🥈 **ETE-TECH** | 2º lugar, desafio web de 20h |
| 📐 **Matemática** | Menção Honrosa na OBMEP (17ª e 18ª) · Prata na Olimpíada Mandacaru (2023) |

## Atividade

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AmandaTrinity/AmandaTrinity/output/snake-dark.svg">
  <img src="https://raw.githubusercontent.com/AmandaTrinity/AmandaTrinity/output/snake.svg" width="100%" alt="Contribuições do último ano">
</picture>

<br><br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/rodape-dark.svg">
  <img src="assets/rodape-light.svg" width="100%" alt="primeiro a arquitetura, depois o modelo.">
</picture>
