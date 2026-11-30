# Visão inicial da arquitetura

## Princípios

1. **Separação por camadas:** interface, API, persistência e infraestrutura com responsabilidades claras.
2. **Instalação por OM:** cada instalação mantém configuração, banco, arquivos e backups próprios.
3. **Baixo acoplamento:** regras de negócio não dependem de caminhos específicos do Windows ou Linux.
4. **Operação local:** funções essenciais disponíveis na rede interna sem dependência de serviços externos.
5. **Segurança por padrão:** menor privilégio, validação de entradas, proteção de segredos, auditoria e backups testados.
6. **Evolução controlada:** migrações de banco versionadas e atualização com possibilidade de recuperação.

## Arquitetura de referência em avaliação

- Frontend web acessado pelo navegador.
- API/backend executado no servidor local.
- Banco de dados local por instalação.
- Diretórios separados para aplicação, configuração, dados, logs e backups.
- Serviço gerenciado pelo sistema operacional.
- Procedimentos documentados de instalação, atualização, diagnóstico e restauração.

## Decisões pendentes

- Banco principal e estratégia de compatibilidade.
- Organização definitiva do repositório.
- Autenticação e autorização.
- Armazenamento de anexos e fotografias.
- Estratégia de assinatura e validação de documentos.
- Sistemas operacionais oficialmente suportados.
- Requisitos mínimos de hardware e usuários simultâneos.

Essas decisões serão tomadas após inspeção do SISTOLDA existente e validação de requisitos. Não assumir compatibilidade automática entre SQLite e outro banco.
