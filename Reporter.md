### Descrição

O recurso de reporter é um gerador para relatórios baseado nas tabelas de pesquisa das telas de search do sistema. Ele busca montar o relatório da mesma forma como está a pesquisa, incluindo logo, título, filtros utilizados e um rodapé. Ele é gerado inteiramente via javascript/typescript utilizando de duas bibliotecas auxiliares para a geração: a jspdf e a jspdf-autotable.

### Preparação - FilterSearch

O FilterSearch é uma classe utilizada para tratar a impressão dos filtros utilizados no relatório, dando informação ao usuário de como esse relatório foi feito. Ele é utilizado para inicializar o FormGroup no componente principal da tela search e então passado para o botão de imprimir. O desenvolvedor irá declarar um array de FilterSearch e irá indicar os seguintes valores:

* field: O id do campo
* header: O nome do campo que será escrito no relatório
* labelFunction (Opcional): Uma função que irá fazer algum tratamento no valor do campo antes de exibi-lo ao usuário
* fieldObject (Opcional): Quando o campo advir de uma chave estrangeira que foi buscada por um AutoComplete deve-se declarar o fieldObject com o nome do field que irá conter o objeto completo

**Exemplo:**

`listFilterSearch: FilterSearch[] = [];`

    createFormGroup(register) {

        this.listFilterSearch = [

            { field: "idAit", header: "AIT" },

            {

                field: "dtInicialMovimento",

                header: "Data inicial do movimento",

                labelFunction: this._dataLabelFunction,

            },

            {

                field: "cdFase",

                header: "Fase",

                fieldObject: "fase",

                labelFunction: this._faseLabelFunction,

            },

        ];
    }

O labelFunction receberá uma função recebendo o valor do parametro e devolvendo ele tratado para exibição:

    private _tipoDocumentoLabelFunction(tpDocumento: number) {
        return TipoDocumentoLabels.get(tpDocumento);
    }

Por fim o FilterSearch irá criar os controls a partir da lista gerada e pode-se passar também o objeto register que irá já dar valores iniciais para algum dos filtros, com o seguinte comando:

`let controls = FilterSearch.getFormControls(this.listFilterSearch, register);`

Esses controls podem ser alimentados antes de ir fazer o FormGroup, como o seguinte:

    controls.fase = [(register && register.fase) || null];
    controls.nmTipoDocumento = [(register && register.nmTipoDocumento) || null];
    this.formGroup = this._formBuilder.group(controls);


### Criação do botão de imprimir

O botão de imprimir deve ser criado passando alguns parametros iniciais, dentre eles:

* formGroup - Para ter os valores atuais dos filtros utilizados pelo usuário
* listFilterSearch - Para ter o controle de quais filtros são disponíveis e os possíveis tratamentos para os mesmos na hora da exibição
* columns - Para ter as colunas da tabela que serão exibidas

**Exemplo:**

    <btn-imprimir 
        [disabled]="table.dataSource.data.length == 0"
        [formGroup]="formGroup" 
        [listFilterSearch]="listFilterSearch"
        [columns]="table.columns">
    </btn-imprimir>

Internamente ele deverá fazer uma nova busca com os mesmos parametros utilizados na busca inicial, porém sem a paginação para que possa trazer todos os registros no relatório, e então será feita a criação do Reporter com o auxílio de um ReporterBuilder, como abaixo:

    let reporter:Reporter = new ReporterBuilder()
        .title('Protocolos')//Representa o título do relatório
        .formGroupFilters(this.formGroup)//Os valores dos filtros que foram utilizados na pesquisa
        .listFilterSearch(this.listFilterSearch)//Os ids dos filtros e a forma de exibição
        .columns(this.columns)//As colunas que serão exibidas no relatório
        .registers(items)//Os registros que representam o resultado da pesquisa feita
        .footer(`Total de protocolos: ${items.length}`)//O footer do relatório
        .landscape()//Indica se o relatório é exibido na forma de paisagem
    .build();

    reporter.buildReport();//Exibe o relatório