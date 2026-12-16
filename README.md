# Vitória Flach Corrêa

**Qualidade de Software (QA) | Engenharia de Software | Automação de Processos**

Florianópolis – SC, Brasil

**Formação:** Tecnologia em Análise e Desenvolvimento de Sistemas – UNINTER · Grade curricular concluída em dezembro de 2026 · Colação de grau pendente

Concluí a grade curricular de Análise e Desenvolvimento de Sistemas e atuo na supervisão de operações acadêmicas e comerciais. Meu interesse por tecnologia parte de problemas reais: investigar por que um processo falhou, entender suas regras de negócio e construir soluções que possam ser testadas e acompanhadas.

Desenvolvo projetos com foco em qualidade de software, automação de fluxos, confiabilidade e organização de indicadores. Busco oportunidades de nível júnior em Qualidade de Software (QA) e Engenharia de Software.

## Projeto em destaque — Raízes do Nordeste

**[Raízes do Nordeste — QA de checkout multicanal](https://github.com/Vitriacorrea/raizes-do-nordeste-portfolio)**

Se um pagamento falhar e o cliente tentar novamente, como evitar uma cobrança duplicada ou uma segunda baixa de estoque?

Projeto de QA aplicado a um checkout simulado de uma rede fictícia de franquias, com cinco canais de atendimento: APP, TOTEM, BALCÃO, PICKUP e WEB. A versão de portfólio deriva do projeto acadêmico original e mantém os registros de validação já documentados.

**Avaliação da versão acadêmica original:** 98/100 no trabalho final de Projeto: Engenharia de Software, entregue em 15/12/2026 e aprovado em dezembro de 2026.

| Domínio | Escopo das validações |
| --- | --- |
| Checkout e estoque | Cinco canais, estoque por unidade, conflitos de disponibilidade e sazonalidade simulada |
| Pagamento | Aprovação, recusa, falha HTTP 504 simulada, recuperação e repetição idempotente |
| Fidelidade | Adesão opcional, compra sem fidelidade e resgate de pontos |
| Privacidade e LGPD | Consentimento independente e revogação de autorização para campanhas |
| Interface | Responsividade e acesso às ações de pagamento |
| Automação e rastreabilidade | Playwright, JavaScript, matriz de testes, logs e evidências |

### Resultados documentados

- **07/12/2026:** 13/13 verificações aprovadas no laboratório, com Playwright, Chromium e Python.
- **15/12/2026:** 13/13 verificações aprovadas na regressão local com Playwright, JavaScript e Edge, acompanhadas de documentação e capturas do protótipo.
- **Idempotência (CT-04):** duas falhas simuladas de pagamento, uma única confirmação e repetição com a mesma chave, sem nova cobrança simulada nem segunda baixa de estoque.

O projeto utiliza dados sintéticos, protótipo local e pagamento simulado. Os resultados se limitam aos cenários executados; não demonstram cobertura integral de código, integração com pagamentos reais, desempenho sob carga ou conformidade plena com a LGPD.

### Explore o projeto

> A versão profissional está em preparação, com acesso privado neste momento. A publicação da demonstração independente está pendente.

- [Repositório profissional](https://github.com/Vitriacorrea/raizes-do-nordeste-portfolio)
- [Matriz de testes e rastreabilidade](https://github.com/Vitriacorrea/raizes-do-nordeste-portfolio/blob/main/docs/cenarios.md)
- [Código de automação com Playwright](https://github.com/Vitriacorrea/raizes-do-nordeste-portfolio/blob/main/tests/checkout.cjs)
- [Resultado da execução de 07/12](https://github.com/Vitriacorrea/raizes-do-nordeste-portfolio/blob/main/evidencias/resultado-testes.json) · [Regressão de 15/12](https://github.com/Vitriacorrea/raizes-do-nordeste-portfolio/blob/main/evidencias/2026-12-15/regressao.json)
- [Log do cenário de idempotência CT-04](https://github.com/Vitriacorrea/raizes-do-nordeste-portfolio/blob/main/evidencias/2026-12-15/CT-04.json) · [Evidências e capturas](https://github.com/Vitriacorrea/raizes-do-nordeste-portfolio/tree/main/evidencias/2026-12-15)

## Outros projetos

### [UNILEADS](https://github.com/Vitriacorrea/UNILEADS) — Automação e gestão educacional

Solução para organização de filas de atendimento e indicadores de gestão educacional. Explora regras de negócio, validação de dados e rastreabilidade de informações. O material de portfólio utiliza dados sintéticos, sem disponibilizar o código institucional de produção.

**Tecnologias:** JavaScript · Google Apps Script · Google Sheets

[Estudo de caso e decisões técnicas](https://github.com/Vitriacorrea/UNILEADS/blob/main/docs/case-portfolio.md)

### [Cartinha do Dia](https://github.com/Vitriacorrea/cartinha-do-dia) — Desenvolvimento web

Aplicação de mensagens diárias com filtros por tema, favoritos persistidos no navegador e possibilidade de incorporação ao Notion. Explora desenvolvimento front-end, manipulação do DOM e armazenamento local.

**Tecnologias:** HTML · CSS · JavaScript

[Experimentar aplicação](https://vitriacorrea.github.io/cartinha-do-dia/)

### [Cofrinho POO](https://github.com/Vitriacorrea/CofrinhoPOO) — Programação orientada a objetos

Projeto acadêmico em Java para simulação de depósitos e retiradas em real, dólar e euro, com cálculo de saldo convertido em reais. Aplica orientação a objetos à modelagem de regras de negócio.

**Tecnologias:** Java · POO

## Competências e ferramentas

| Frente de atuação | Conhecimentos e ferramentas |
| --- | --- |
| Qualidade de Software | Playwright, testes funcionais e de regressão, privacidade/LGPD, rastreabilidade e análise de logs |
| Desenvolvimento | JavaScript, Python, Java, HTML e CSS |
| Versionamento | Git e GitHub |
| Processos e dados | Google Apps Script, Google Sheets, validação de dados e indicadores |

## Contato

Tenho interesse em contribuir com projetos que valorizem qualidade, confiabilidade e melhoria contínua. Estou aberta a oportunidades profissionais, colaboração e troca de experiências técnicas.

[Explore meus repositórios](https://github.com/Vitriacorrea?tab=repositories)
