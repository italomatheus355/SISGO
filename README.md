# SISGO — Sistema de Gestão Operacional

O **SISGO** é uma plataforma web destinada ao apoio à gestão operacional e administrativa de Organizações Militares.

Este repositório inicia uma base de desenvolvimento independente do antigo SISTOLDA. A aplicação será evoluída de forma incremental, com foco em simplicidade operacional, segurança, baixo consumo de recursos, rastreabilidade e facilidade de implantação em ambientes locais.

## Objetivos

- Centralizar controles operacionais e administrativos.
- Permitir configuração institucional independente por Organização Militar.
- Manter dados e backups isolados por instalação.
- Oferecer interface responsiva para a rede interna.
- Facilitar instalação, atualização, diagnóstico e recuperação.

## Módulos planejados

### Operacionais
- Controle de chaves.
- Controle de viaturas.
- Controle de materiais.
- Controle de visitantes.

### Administrativos
- Gestão de pessoal e efetivo.
- Programação e acompanhamento de férias e afastamentos.
- Emissão de documentos e identidade funcional, conforme modelos e fluxos autorizados pela OM.
- Relatórios e consultas administrativas.

### Administração da instalação
- Cadastro e identidade institucional da OM.
- Usuários, perfis e permissões.
- Auditoria de operações.
- Backup, restauração e diagnóstico.

Os módulos acima são planejamento, não funcionalidades já implementadas.

## Arquitetura pretendida

A solução deverá separar interface, API, persistência e configuração da instalação. A arquitetura e o banco definitivos serão estabelecidos após auditoria do código legado e validação de requisitos. A primeira implantação de referência será avaliada no ambiente Windows já conhecido; Ubuntu Server poderá ser homologado separadamente. O desenvolvimento não ficará acoplado a um único sistema operacional.

## Estrutura planejada

```text
sisgo/
├── frontend/
├── backend/
├── database/
│   ├── migrations/
│   └── seeds/
├── docs/
├── installer/
├── backup/
└── tests/
```

## Segurança e dados

- Não versionar bancos reais, cadastros, fotografias, documentos, assinaturas, carimbos ou arquivos de configuração com segredos.
- Usar dados fictícios em desenvolvimento e testes.
- Restringir acesso por função e registrar operações relevantes.
- Definir política de backup, retenção e restauração antes de implantação.
- Submeter a solução à avaliação e autorização institucional aplicável antes de uso ou distribuição na Marinha.

## Relação com o SISTOLDA

O repositório `sistolda` será preservado como referência histórica e operacional. O SISGO terá ciclo de desenvolvimento, código, configuração e banco próprios. A transferência de código será seletiva, após inspeção, e nunca incluirá automaticamente dados reais, segredos ou arquivos de produção.

## Status

**Etapa atual:** estruturação inicial do repositório e definição da arquitetura.

Consulte `docs/roadmap.md` e `docs/architecture/overview.md`.
