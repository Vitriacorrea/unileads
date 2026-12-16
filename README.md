# UNILEADS

Sistema integrado de gestão educacional e inteligência operacional, desenvolvido com JavaScript, Google Apps Script e Google Sheets.

**Estágio:** demonstração pública S16 e homologação em ambiente sintético. A liberação da versão 1.0 depende de ensaio de migração, validação das permissões e autorização.

## Problema
Processos comerciais, acadêmicos e administrativos distribuídos entre relatórios, controles e históricos dificultavam a priorização de atividades, a rastreabilidade e a análise gerencial.

## Solução
Centralização das fontes, validação de dados, CRMs especializados, filas de trabalho, indicadores, tarefas, agendas, SLA e manuais operacionais.

| Domínio | Escopo documentado |
|---|---|
| Comercial | Leads, matrículas, metas, pré-análise e pós-venda |
| Acadêmico | Obrigações, avaliações, extensão e agenda |
| Retenção | Recuperação, fidelização, evasões e alertas |
| Administração | Tarefas, SLA, produtividade e convênios |
| Governança | Auditorias, importações, backups e históricos |

## Arquitetura
```mermaid
flowchart LR
 A[Relatórios oficiais] --> B[Bases RAW]
 B --> C[Auditoria]
 C --> D[CRMs e filas]
 C --> E[Indicadores]
 D --> F[Tarefas e agenda]
 E --> G[Dashboards]
 D --> H[Históricos]
```

## Demonstração e estudo de caso
- [Estudo de caso e evidências](docs/case-portfolio.md)
- [Abrir a demonstração no navegador](https://vitriacorrea.github.io/unileads/) · [HTML para uso offline](examples/demo-s16.html)

Experimente buscar `DEMO-01` para comparar registros e pessoas. Depois selecione **Agenda** para observar uma fonte indisponível. A página lê apenas uma amostra fixa. As importações e reversões descritas no estudo de caso foram verificadas em homologação e não fazem parte desta demonstração.

## Documentação
- [Arquitetura](docs/arquitetura.md)
- [Funcionalidades](docs/funcionalidades.md)
- [Regras de negócio](docs/regras-de-negocio.md)
- [Estrutura de dados](docs/estrutura-de-dados.md)
- [Manual operacional](docs/manual-operacional.md)
- [Instalação](docs/instalacao.md)
- [Automações](docs/automacoes.md)
- [Testes e homologação](docs/testes-e-homologacao.md)
- [Identidade visual](docs/identidade-visual.md)
- [Privacidade](PRIVACY.md)
- [Evolução](CHANGELOG.md)
- [Roadmap](ROADMAP.md)
- [Exemplo sintético](examples/atendimentos.csv)

## Processo de engenharia

O desenvolvimento combina levantamento de requisitos, regras de negócio, análise de dependências, planejamento por sprints, testes locais e homologação em ambiente separado. As entregas públicas são sintetizadas e não contêm código de produção, dados de estudantes ou acesso aos sistemas internos.

## Evolução do projeto
As 16 sprints de desenvolvimento e consolidação do case possuem entregáveis documentados. S11 é a candidata interna; S12 integra os protótipos de leitura em laboratório; S13 mapeia divergências; S14 prepara homologação; S15 valida recuperação local de artefatos; S16 disponibiliza o case e a demonstração independente com 11 verificações executadas no Chromium.

A conciliação foi exercitada em dados sintéticos. H08-C e H08-D registram importação e reversão de lotes no Apps Script. A regressão H09 reúne verificações locais e conferência na planilha de homologação. Consulte os [resultados por etapa](docs/testes-e-homologacao.md) e as [decisões sobre identidade e captura ausente](docs/case-portfolio.md).

O estudo de caso foi desenvolvido com apoio de IA. A demonstração utiliza dados fictícios e funciona sem acesso ao ambiente institucional. O projeto é independente e a medição de impacto operacional segue pendente.
