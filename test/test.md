# 📄 Guia de execução penal resumida — UC-GUIA-02

> [← Catálogo de fluxos](CATALOGO_FLUXOS.md#documentos-e-guias) | [Visão geral](../README.md) | [Recursos REST](../arquitetura/ARQUITETURA_AS_IS.md#recursos-rest)

A modalidade **resumida** de **INV-11** gera um PDF de execução penal a partir da tela `/guia-execucao-penal-resumida`. O cliente chama `GET /relatorio/execucaoresumida` e salva o blob como `GuiaExecucaoPenalResumida-PEC{numero}.pdf`. No servidor, `RelatorioController.execucaoResumida` reutiliza o bloco comum de parâmetros (`relatorioComun`), acrescenta apenas a lista de condenações e um `JREmptyDataSource`, e compila o modelo Jasper `relatorioResumido.jrxml`.

Cobertura: **parcialmente mapeada**. Layout visual do PDF e equivalência com instância institucional **não** foram comparados. A página da guia completa permanece em elaboração; as diferenças abaixo vêm do código do mesmo controlador.

## 📜 História e condições de uso

| Item | Detalhamento |
| --- | --- |
| Ator | Usuário com PEC e número de pena no contexto `PecService`. |
| Objetivo | Obter o PDF da guia resumida no navegador. |
| Gatilho | Abertura de `/guia-execucao-penal-resumida` (`GuiaExecusaoPenalResumidaComponent.ngOnInit`). |
| Pré-condições | `numeroPEC` e `numeroPena` preenchidos; senão, modal e **sem** HTTP. |
| Entradas HTTP | `codigoSentenciado`, `numeroPenaTotal` (`@NotNull`). |
| Sucesso | PDF (`application/pdf`) com `Content-Disposition: attachment; filename=GuiaExecucaoPenalResumida.pdf`; cliente salva `GuiaExecucaoPenalResumida-PEC{pec}.pdf`. |
| Chamada | `GET …/relatorio/execucaoresumida?codigoSentenciado=…&numeroPenaTotal=…` |

## 🗺️ Entrada e navegação

Rota Angular `/guia-execucao-penal-resumida` (breadcrumb **Guia de Execução Penal Resumida**), item de menu homônimo. O diretório do componente no frontend usa a grafia `guia-execusao-penal-resumida` (sem “c” em “execução”).

1. Habilita a barra de pesquisa de PEC.
2. Lê o contexto compartilhado.
3. Sem identificadores: modal `"Por favor acesse a tela Consultar Pec para requisitar suas informações."`
4. Com identificadores: `RelatorioService.getGuiaExecucaoPenalResumida` dispara o `GET` e o salvamento do blob.
5. A tela mostra texto de espera via `loaderService.isLoading` e, quando não há loading, `"Arquivo PDF disponibilizado."` Há um botão oculto que chama de novo o mesmo serviço (`hello()`).

<a id="navegacao-guia-resumida"></a>

### 🗺️ Fluxo de navegação

```mermaid
flowchart TD
    MENU["Menu: Guia de Execução Penal Resumida"]
    ROTA["Rota /guia-execucao-penal-resumida"]
    CTX{"PEC e número da pena no contexto?"}
    AVISO["Modal: acessar Consultar Pec"]
    HTTP["GET /relatorio/execucaoresumida"]
    PDF["PDF salvo no navegador"]
    MENU --> ROTA
    ROTA --> CTX
    CTX -->|"Não"| AVISO
    CTX -->|"Sim"| HTTP
    HTTP --> PDF
```

## 🧭 Da requisição ao PDF

```mermaid
sequenceDiagram
    participant Tela as Tela guia resumida
    participant HTTP as RelatorioService Angular
    participant REST as RelatorioController
    participant EJB as RelatorioServiceImpl e demais serviços
    participant JAS as JasperReports
    Tela->>HTTP: numeroPEC e numeroPena
    HTTP->>REST: GET /relatorio/execucaoresumida
    REST->>EJB: listaCondenacoes e relatorioComun
    REST->>REST: adicionarRelatorioResumido
    REST->>EJB: gerarPdf relatorioResumido
    EJB->>JAS: compile e fill /reports/relatorioResumido.jrxml
    JAS-->>EJB: bytes PDF
    EJB-->>REST: byte array
    REST-->>HTTP: application/pdf
    HTTP-->>Tela: saveAs GuiaExecucaoPenalResumida-PEC.pdf
```

## 🔌 Contrato e camadas

| Camada | Elemento |
| --- | --- |
| Rota / menu | `/guia-execucao-penal-resumida` · `GuiaExecusaoPenalResumidaComponent` |
| Cliente HTTP | `RelatorioService.getGuiaExecucaoPenalResumida` (`responseType: blob`) |
| REST | `@Path("/relatorio")` · `@Path("/execucaoresumida")` · `GET` · PDF |
| Controller | `RelatorioController.execucaoResumida` |
| Geração | `RelatorioServiceImpl.gerarPdf("relatorioResumido", parametros)` → `/reports/relatorioResumido.jrxml` |
| Nome no enum | `ParametroGuiaExecucao.RELATORIO_RESUMIDO` = `"relatorioResumido"` (confirmado no catálogo original de recursos) |

## 🗄️ Composição no controlador

Ordem em `execucaoResumida`:

1. `listaCondenacoes` — mesma orquestração de condenações usada na completa (serviço de condenações ASC + CNJ quando processo/comarca ≠ -1).
2. `relatorioComun` — bloco compartilhado com a guia completa (ver abaixo).
3. `adicionarRelatorioResumido` — define `REPORT_DATA_SOURCE` como `JREmptyDataSource` e `SUB_CONDENACOES` com a lista.
4. `gerarPdf` com modelo `relatorioResumido`.

### Conteúdo de `relatorioComun` (compartilhado)

Preenche, entre outros: tipo/descrição de pena, dados CNJ e cabeçalho, provisório, demais frações, pena total, dados pessoais e endereços, dados da pena, controle de pena, previsão de benefício (usa `existeHistoricoPena` sobre `HISTORICO_CALCULO_PENA`), PRD, demonstrativo de cálculo, eventual cálculo não homologado, RJI e `SUB_DADOS_SENTENCIADO` / `SUB_CONSULTA_DEMONSTRATIVO_CALCULO`.

### Modelo Jasper

Arquivo presente: `wsvecconsultas-web/.../reports/relatorioResumido.jrxml`. Sub-relatórios referenciados no modelo incluem `dadosDoPEC.jasper`, `demostrativoDeCalculo.jasper` e `condenacoes.jasper` (via `SUBREPORT_DIR` = `/reports/`). Existe também `relatorioResumidoPai.jrxml` no pacote; o enum/caminho usado em `gerarPdf` aponta para **`relatorioResumido`**, não para `relatorioResumidoPai`.

## 📜 Diferenças comprovadas em relação à guia completa

| Aspecto | Guia resumida (`execucaoResumida`) | Guia completa (`execucaoCompleta`) |
| --- | --- | --- |
| Endpoint | `/relatorio/execucaoresumida` | `/relatorio/execucaocompleta` |
| Modelo Jasper | `relatorioResumido.jrxml` | `relatorioPai.jrxml` |
| Nome do PDF (header) | `GuiaExecucaoPenalResumida.pdf` | `GuiaExecucaoPenalCompleta.pdf` |
| Nome no cliente | `GuiaExecucaoPenalResumida-PEC{pec}.pdf` | `GuiaExecucaoPenalCompleta-PEC{pec}.pdf` |
| Bloco `relatorioComun` | Sim | Sim |
| Lista de condenações + CNJ | Sim (`adicionarRelatorioResumido`) | Sim (`adicionarRelatorioCompleto`) |
| Lista de movimentos | **Não** montada neste método | Sim (`consultaMovimentos` / DTO de movimento) |
| Lista de históricos `HISTORICO_PENA` | **Não** (`listaHistoricosPena` não chamada) | Sim |
| Pedidos e decisões | **Não** | Sim |
| `REPORT_DATA_SOURCE` | `JREmptyDataSource` | `JRBeanCollectionDataSource` dos movimentos |
| Histórico de cálculo / flag | Via `relatorioComun` (`existeHistoricoPena` em `HISTORICO_CALCULO_PENA`) | Idem no comum, além da lista de `HISTORICO_PENA` na completa |

Não se afirma equivalência visual/numérica do PDF gerado com o ambiente institucional.

## ⚠️ Erros e limites

| Situação | Comportamento |
| --- | --- |
| PEC/pena ausentes | Modal; sem chamada HTTP. |
| Falha HTTP / Jasper | `subscribe` do cliente sem callback `error` próprio; depende do interceptor. |
| Sub-relatórios `.jasper` | Compilação/fill depende dos artefatos em `/reports/` no classpath; detalhe fino do layout PENDENTE. |
| Botão oculto `hello()` | Permite redisparar o download sem sair da rota. |

## 📆 Cenários de verificação sugeridos

| Cenário | Condição | Esperado |
| --- | --- | --- |
| GUIA-R-01 | Abrir rota sem PEC/pena | Modal; sem `GET execucaoresumida`. |
| GUIA-R-02 | PEC/pena válidos | `GET` com os dois query params; PDF salvo com prefixo `GuiaExecucaoPenalResumida-PEC`. |
| GUIA-R-03 | Comparar payload com completa | Resumida sem coleções de movimento, histórico de pena e pedidos no `adicionarRelatorio*`; modelo `relatorioResumido`. |
| GUIA-R-04 | Conferir recurso Jasper | Classpath contém `reports/relatorioResumido.jrxml` alinhado ao enum. |

## 🔗 Referências de implementação

| Camada | Arquivos |
| --- | --- |
| Rota e menu | `app-routing.module.ts`, `header/header.component.html` |
| Tela | `guia-execusao-penal-resumida.component.ts`, `.html` |
| Serviço HTTP | `services/relatorio.service.ts` (`getGuiaExecucaoPenalResumida`) |
| Contrato / controller | `IRelatorioController.java`, `RelatorioController.java` (`execucaoResumida`, `relatorioComun`, `adicionarRelatorioResumido`) |
| Serviço / enum | `RelatorioServiceImpl.gerarPdf`, `ParametroGuiaExecucao.java` |
| Modelo | `reports/relatorioResumido.jrxml` (e correlatos referenciados no JRXML) |

Relação no inventário: [Catálogo — documentos e guias](CATALOGO_FLUXOS.md#documentos-e-guias) · [Histórico da pena / flag nas guias](FLUXO_HISTORICO_PENA_API.md)

> [← Catálogo de fluxos](CATALOGO_FLUXOS.md#documentos-e-guias) | [Visão geral](../README.md) | [Arquitetura →](../arquitetura/ARQUITETURA_AS_IS.md)
