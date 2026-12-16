# UNILEADS — Case de engenharia de software

## Problema e solução
Controles educacionais dispersos dificultam priorização, rastreabilidade e reconciliação de indicadores. A proposta integra fontes, validações, CRMs, tarefas, indicadores e históricos.

## Do problema ao critério de aceite

| Necessidade da operação | Regra | Como conferir em homologação |
| --- | --- | --- |
| Priorizar pendências por matrícula | Uma pessoa pode ter vínculos com situações distintas. | Usar duas matrículas sintéticas da mesma pessoa. Um alerta de um vínculo deve preservar a situação do outro. |
| Interpretar o indicador comercial | Uma captura ausente e uma captura válida com zero aceites têm significados diferentes. | Comparar dois períodos, um sem captura e outro com captura válida sem aceites elegíveis. Só o segundo representa zero confirmado. |
| Corrigir uma importação sem perder trabalho manual | O lote deve permitir reversão e preservar as colunas mantidas pela equipe. | Registrar o estado inicial, aplicar dois lotes sintéticos e reverter em ordem inversa. Comparar os vínculos e os campos manuais com a amostra inicial. |

Os critérios acima orientam a leitura das [regras de negócio](regras-de-negocio.md), do [modelo de dados](estrutura-de-dados.md) e dos [registros de homologação](testes-e-homologacao.md).

## Arquitetura
Google Sheets, Google Apps Script e JavaScript. Evolução incremental com funções puras, adaptadores de compatibilidade, laboratório isolado de leitura e validações explícitas. Node.js e Python apoiam QA e recuperação de artefatos.

## Decisões técnicas
- Identidade de registro não equivale à identidade de pessoa: preservar observações distintas.
- Fonte indisponível não equivale a zero.
- Divergência de contrato exige revisão e aprovação, não substituição automática.
- Separação entre produção, ambiente sintético e material público.
- Validação de integridade e restauração em destino isolado.

## Evidências locais
| Etapa | Evidência documentada |
| --- | --- |
| S11 | 170 verificações de regressão e 15 grupos diferenciais |
| S12 | 20 verificações de integração com mocks |
| S13 | 25 cenários de diagnóstico de contratos |
| S14 | 11 cenários de atribuição por canal; 20 casos nativos planejados |
| S15 | 18 testes de recuperação; quatro pacotes restaurados byte a byte |
| S16 | 11 verificações da demo em Chromium |

As suítes possuem escopos e sobreposições diferentes; não equivalem a cobertura integral. Não há métricas de impacto operacional validadas.

## Demonstração
[Abra a fila de acompanhamento no navegador](https://vitriacorrea.github.io/unileads/). Para explorar offline, baixe o [HTML independente](../examples/demo-s16.html). Sem autenticação, dados reais, acesso a planilhas ou escrita. O código público exemplifica princípios de engenharia, não contém a lógica institucional.

## Conciliação e homologação sintética

A etapa H08-B2 evoluiu o laboratório com prévias comerciais, de pós-venda, pós-graduação, recuperação, evasões, retenção e convênios. A conciliação usa o vínculo quando uma pessoa tem mais de uma matrícula. Uma oferta segue no funil até existir uma matrícula elegível com aceite. O fluxo de recuperação distingue a autorização registrada na captura e a reabertura observada em fonte oficial.

O trabalho integrou levantamento de requisitos, modelagem de identidade, análise de dados e regras de negócio, testes de regressão e design da navegação por área. Foram executados 25 cenários novos e 53 verificações de regressão em dados sintéticos. A cópia de homologação no Google Sheets passou por verificação de fórmulas, recálculo, gráfico e validação de dados. O menu e as prévias passaram por validação no Apps Script.

## Gravação controlada no laboratório

As etapas H08-C e H08-D validaram, no Apps Script da planilha sintética, a importação de alertas de retenção em vários lotes, a reversão em ordem inversa e a gravação controlada nos módulos de Recuperação e Comercial. As rotinas conferem os vínculos nas fontes antes de escrever e preservam colunas manuais. A etapa Comercial testou o aceite elegível, as exclusões, a matrícula sem aceite e o lead sem RU. Os testes nativos confirmaram a restauração da amostra após cada operação.

As etapas seguintes conectaram os painéis Geral, Comercial e Equipe a um histórico de aceites com seletor único. A conciliação distingue uma captura ausente de um mês válido com zero aceites. Os testes de Pós-venda e Pós-graduação ampliaram o executor controlado para registrar evidências de pendências e aceite em colunas de auditoria, com reversão verificada nos dois módulos.

## Planejamento e operação

A cópia de homologação reúne acompanhamento acadêmico, SLA, agenda, quadro semanal de tarefas e planejamento comercial. Os cenários testados incluem um feriado fictício, mudança de semana, projeção com captura ausente e despesas fictícias separadas por situação na data de referência. O quadro semanal funciona no Sheets. A sincronização com um quadro externo segue pendente.

## Status

A regressão H09 combinou testes locais, leitura de resultados no Sheets e execução de rotinas no Apps Script. Os resultados estão na [documentação de homologação](testes-e-homologacao.md). A versão 1.0 permanece bloqueada até a validação da migração e sua autorização.

## Competências
Análise de requisitos, modelagem, JavaScript, automação, QA, Git, documentação, confiabilidade e gestão de produto. O projeto foi desenvolvido com apoio de IA; a contribuição pessoal deve ser descrita com precisão em entrevistas.
