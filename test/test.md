# 🏠 Visão geral do Portal PEC

> [← Apresentação do repositório](../README.md)

O Portal PEC permite consultar processos de execução criminal do Tribunal de Justiça do Estado do Rio Grande do Sul (TJRS). A pesquisa leva à ficha do sentenciado e às informações da execução, como condenações, audiências, movimentações e documentos. O sistema também gera guias de execução penal em PDF.

## 🗺️ Da pesquisa às informações do processo

A consulta começa pela identificação do PEC ou do sentenciado. Na tela inicial, a busca pelo número atual ou antigo do PEC fica sempre disponível; as abas de pesquisa por nome do apenado (com ano de nascimento opcional) e por número da OAB do advogado aparecem conforme o estado de autenticação no navegador. A API REST de sentenciados aceita ainda parâmetros adicionais — como nome da mãe, número SUSEPE e RG com UF — que não possuem campos próprios no formulário web.

Depois de selecionar um resultado, o usuário pode consultar a ficha cadastral e o resumo da pena. A tela reúne identificação, filiação, naturalidade, estabelecimento prisional, juizado atual, pena total e dias remidos e detraídos.

As demais consultas acompanham o mesmo contexto de execução: condenações e delitos, audiências, movimentações, pedidos e decisões, notas de expediente e documentos. A consulta de dados de segundo grau abre uma página externa ao portal.

## 📚 Consultas por assunto

| Assunto | O que pode ser consultado |
| --- | --- |
| Acesso e pesquisa | Entrada e saída do usuário, pesquisa de PEC e seleção do sentenciado. |
| Dados pessoais e pena | Ficha cadastral e resumo da pena total selecionada. |
| Acompanhamento da execução | Condenações, delitos, audiências, movimentações, pedidos, decisões e notas de expediente. |
| Documentos e guias | Documentos por comarca e guias de execução penal completa e resumida em PDF. |
| Segundo grau | Acesso à consulta externa de dados de segundo grau. |

O [catálogo de fluxos](funcional/CATALOGO_FLUXOS.md) relaciona essas consultas aos recursos da aplicação. Também distingue os recursos de API sem tela própria, como incidentes e frações da pena, e os contratos de eDocs, sem ligação com telas ou implementação servidora localizada.

## 🔗 Alcance e dependências

Os módulos identificados concentram operações de leitura, visualização e download, sem telas ou serviços de cadastro e alteração processual no código analisado.

O sistema depende de serviços e rotinas que vão além da interface web. As consultas usam dados e funções Oracle; as guias dependem de modelos de relatório; a autenticação exige confirmação da implementação servidora e das permissões efetivas. A exibição de uma opção de pesquisa no navegador, por si só, não estabelece autorização para consultar dados no servidor.

O detalhamento dos pontos que dependem de verificação complementar no ambiente do TJRS está na [arquitetura](arquitetura/ARQUITETURA_AS_IS.md#dependencias-a-confirmar).

## 🧭 Continue a consulta

### Orientação e uso

| Para entender… | Consulte |
| --- | --- |
| Como uma consulta começa e qual resultado oferece | [Catálogo de fluxos funcionais](funcional/CATALOGO_FLUXOS.md) |
| Como interface, serviços e dados se conectam | [Arquitetura AS-IS](arquitetura/ARQUITETURA_AS_IS.md) |
| Quais controles de acesso aparecem na aplicação | [Segurança e acesso](arquitetura/ARQUITETURA_AS_IS.md#seguranca-e-acesso) · [Segurança, permissões e dados pessoais AS-IS](arquitetura/SEGURANCA_PERMISSOES_AS_IS.md) |
| Como navegar e operar as telas descritas no código | [Manual funcional preliminar](manual/MANUAL_FUNCIONAL_PRELIMINAR.md) |
| Quais recursos REST existem, que parâmetros recebem e quem os chama | [Catálogo de endpoints e contratos REST](tecnico/CATALOGO_ENDPOINTS_REST.md) |
| Quais etapas dependem de componentes institucionais ou de verificação em execução | [Alcance e dependências dos fluxos](funcional/CATALOGO_FLUXOS.md#cobertura-dos-fluxos) |

### Acesso e ficha

| Para entender… | Consulte |
| --- | --- |
| Como funcionam os critérios, filtros e resultados da pesquisa de PEC | [Consulta de PEC por número, nome e OAB](funcional/FLUXO_CONSULTA_PEC.md) |
| O que a ficha do sentenciado apresenta e de onde vem cada campo | [Dados pessoais do sentenciado](funcional/FLUXO_DADOS_PESSOAIS.md) |
| Login, sessão e logout no cliente | [Acesso, sessão e logout](funcional/FLUXO_ACESSO_SESSAO.md) |
| Resumo da pena e cálculos exibidos | [Resumo da pena](funcional/FLUXO_RESUMO_PENA.md) |

### Acompanhamento da execução

| Para entender… | Consulte |
| --- | --- |
| Lista de condenações do PEC | [Lista de condenações](funcional/FLUXO_CONDENACOES_LISTA.md) |
| Detalhe de uma condenação (seleção por id) | [Detalhe de condenação](funcional/FLUXO_CONDENACAO_DETALHE.md) |
| Audiências em aberto (sem resultado registrado) | [Consulta de audiências](funcional/FLUXO_AUDIENCIAS.md) |
| Movimentações e navegação entre páginas | [Consulta de movimentações](funcional/FLUXO_MOVIMENTACOES.md) |
| Pedidos de benefícios, decisões e solicitante | [Pedidos e decisões](funcional/FLUXO_PEDIDOS_DECISOES.md) |
| Notas de expediente / publicações | [Notas de expediente](funcional/FLUXO_NOTAS_EXPEDIENTE.md) |

### Documentos e guias

| Para entender… | Consulte |
| --- | --- |
| Listagem de documentos por comarca | [Listagem de documentos por comarca](funcional/FLUXO_DOCUMENTOS_LISTAGEM.md) |
| Download do arquivo binário do documento | [Download de documento por comarca](funcional/FLUXO_DOCUMENTOS_DOWNLOAD.md) |
| Guia de execução penal completa | [Guia de execução penal completa](funcional/FLUXO_GUIA_COMPLETA.md) |
| Guia de execução penal resumida (PDF) | [Guia resumida](funcional/FLUXO_GUIA_RESUMIDA.md) |

### APIs e integrações

| Para entender… | Consulte |
| --- | --- |
| Recursos REST de incidentes e movimentos (sem tela web) | [API de incidentes e movimentos](funcional/FLUXO_INCIDENTES_API.md) |
| Histórico da pena (API e uso nas guias) | [API de histórico da pena](funcional/FLUXO_HISTORICO_PENA_API.md) |
| Frações da pena pela API e limites da chamada Oracle | [Consulta de frações da pena](funcional/FLUXO_FRACOES_PENA.md) |
| Dados do 2º grau (link externo, sem REST local) | [Dados do 2º grau](funcional/FLUXO_DADOS_SEGUNDO_GRAU.md) |
| Capacidade declarada de download eDocs e limites | [Integração eDocs](integracoes/EDOCS.md) |

As especificações de fluxo, a arquitetura AS-IS, a consolidação de segurança, o catálogo de endpoints, os contratos de eDocs e o manual funcional preliminar estão relacionados nos links acima. Os catálogos de [regras de negócio](funcional/CATALOGO_REGRAS_NEGOCIO.md), de [dependências Oracle](tecnico/DEPENDENCIAS_ORACLE.md) e de [rastreabilidade técnica](tecnico/MATRIZ_RASTREABILIDADE.md) seguem em elaboração.
