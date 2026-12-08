<div align="center">

# SISGO
### Sistema de Gerenciamento Operacional

**Plataforma web para centralização de rotinas administrativas e operacionais.**

[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite&logoColor=white)](https://www.sqlite.org/)

</div>

---

## Visão geral

O **SISGO** é um sistema web desenvolvido para reunir, em uma única aplicação, diferentes rotinas de controle e acompanhamento organizacional. A solução busca substituir registros dispersos e processos manuais por fluxos digitais, oferecendo consulta centralizada, histórico de movimentações e apoio à tomada de decisão.

O projeto nasceu da identificação de necessidades práticas de gestão e foi estruturado em módulos independentes, com interface administrativa, autenticação, persistência de dados e recursos de relatórios.

## Módulos e funcionalidades

| Módulo | Recursos principais |
|---|---|
| **Chaves** | Cadastro, retirada, devolução e acompanhamento de situação |
| **Viaturas** | Registro e consulta de movimentações |
| **Visitantes** | Cadastro e acompanhamento de entradas e saídas |
| **Materiais** | Organização e controle de materiais |
| **Pessoas e usuários** | Cadastro, autenticação e administração de acessos |
| **Dashboard** | Indicadores e visão consolidada dos registros |
| **Relatórios e backups** | Geração de relatórios e suporte a cópias de segurança |
| **Auditoria** | Registro de ações para rastreabilidade |

Algumas funcionalidades, como captura biométrica, dependem de equipamento compatível e da configuração do ambiente de implantação.

## Tecnologias

**Interface**
- React 18
- TypeScript
- Vite
- Tailwind CSS
- Radix UI
- TanStack Query
- Recharts

**Servidor e persistência**
- Node.js
- Express
- SQLite com better-sqlite3
- JSON Web Token (JWT)
- bcryptjs

**Qualidade e desenvolvimento**
- Git e GitHub
- ESLint
- Vitest

## Visão simplificada da arquitetura

```text
Interface Web
React + TypeScript + Vite
          |
          v
       API HTTP
     Node.js + Express
          |
          v
    Regras de negócio
          |
          v
       SQLite
```

A organização em camadas separa a apresentação, as regras de negócio e a persistência, facilitando manutenção e evolução dos módulos.

## Demonstrações

As capturas de tela públicas serão incluídas após revisão e sanitização. Imagens de ambientes reais podem conter nomes de setores, datas, identificadores de equipamentos, informações de movimentação ou outros dados operacionais; por isso, somente versões demonstrativas com dados fictícios serão publicadas.

## Responsabilidades no projeto

Desenvolvido por **Italo Matheus**, com participação na concepção da solução, levantamento de necessidades, estruturação dos módulos, desenvolvimento de funcionalidades, integração entre interface e servidor e evolução da documentação.

## Competências demonstradas

- Desenvolvimento de aplicações web com React e TypeScript.
- Integração entre front-end e back-end.
- Construção e consumo de APIs HTTP.
- Persistência e consulta de dados com SQLite.
- Autenticação e controle de acesso.
- Organização de regras de negócio e fluxos operacionais.
- Versionamento e manutenção com Git.

## Status

**Sistema funcional, em processo de atualização de identidade visual, documentação e preparação de uma demonstração pública.**

## Segurança e privacidade

Este repositório público deve conter exclusivamente código e materiais preparados para divulgação. Não publique:
- Arquivos `.env`, tokens, senhas ou credenciais.
- Bancos de dados reais, backups ou registros de usuários.
- Dados pessoais, biométricos ou operacionais.
- Endereços IP, nomes internos de servidores ou configurações restritas.
- Capturas de tela sem revisão prévia.

Para demonstrações, utilize dados fictícios e ambientes isolados.

---

<div align="center">

**SISGO · Sistema de Gerenciamento Operacional**  
Desenvolvido por **Italo Matheus**

[GitHub](https://github.com/italomatheus355)

</div>
