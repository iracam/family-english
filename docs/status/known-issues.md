# Limitações e pendências

Atualizado em 2026-11-28.

| Item | Estado real | Próxima ação |
|---|---|---|
| Aprovação | Constituição, SPEC-001, plano, contratos e ADRs propostos | Obter aprovação do pacote antes de código, conforme gate da spec |
| JDK | Java 27 ativo; Java 25 requerido, não configurado | Provisionar/selecionar JDK 25 sem alterar JDK global, fixar distribuição/patch |
| Downloads | Shell sem resolução DNS para raw.githubusercontent.com na tentativa realizada | Restabelecer acesso permitido antes de baixar ferramentas/dependências |
| Spec Kit | CLI ausente; somente constituição no projeto; comandos/converge não executados | Configurar versão fixa sem sobrescrever artefatos existentes |
| Gradle/dependências | Sem wrapper, sem build; matriz apenas documental | Resolver e compilar com JDK 25, validar patches, checksums e SDK |
| Docker | Socket inacessível no sandbox; nenhum container/teste de banco executado | Executar em ambiente autorizado com acesso Docker; não ampliar permissões do host automaticamente |
| Android | AVD listado, mas ADB não conseguiu abrir listener | Validar comunicação/instrumentação em ambiente com acesso ao dispositivo |
| Contrato | JSON proposto; sem validador OpenAPI/JSON Schema instalado | T004 deve validar formalmente schemas, fixtures e consumidores; inspeção de sintaxe não substitui isso |
| CI | Nenhum workflow criado ou execução remota observada | Implementar depois de aprovação e registrar evidência real |

Revisão documental de conformidade: escopo limitado à SPEC-001, Java 25 confirmado, stack preservada, gates e ausência de implementação explicitados; requisitos vinculados a tarefas e verificações propostas.

Revisão documental de qualidade, em etapa separada: sem módulos vazios, credenciais reais, instalações ou mudanças do ambiente; exemplos declarados como futuros; matriz de compatibilidade e testes pendentes sem alegação de conclusão. Revisão independente de código ainda não se aplica, pois não há código de produto.
