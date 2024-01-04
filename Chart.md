### Descrição

O recurso de Chart é um gerador de gráficos. Ele pode ser usado tanto em um dashboard quanto em uma tela de relatórios. Ele vai buscar os resultados filtrados ou não de uma determinada busca e a partir de um atributo específico fará os gráficos. Mais comumente serão usados os gráficos de Barras e Pizza, e além de mostrar os gráficos também é possível imprimí-los. Para fazer a seleção dos gráficos e do atributo que será analisado na pesquisa será montado um modal nas telas a partir de um botão de geração de gráficos.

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

### Criação do botão de gráficos

O botão de gráficos deve ser criado passando alguns parametros iniciais, dentre eles:

* formGroup - Para ter os valores atuais dos filtros utilizados pelo usuário
* listFilterSearch - Para ter o controle de quais filtros são disponíveis e os possíveis tratamentos para os mesmos na hora da exibição

O botão irá chamar o modal para a exibição dos gráficos, ele deverá passar um objeto que contenha tanto os valores do formGroup da tela principal quanto o listFilterSearch, um exemplo seria:

![image](https://github.com/tivic-team/sol-tools-ts/assets/28939424/322749e1-ef68-4098-86d1-e3b204ea7e00)

### Criação do modal de gráficos

O modal de gráficos será uma tela criada para fazer a seleção do tipo de gráfico que o usuário desejará fazer sobre os dados que estiver analisando. Esse modal deverá ter um título, os campos do tipo de gráfico que deseja gerar (Barra ou Pizza), o campo que será analisado e os botão de geração de gráfico, impressão e fechamento da tela.

![image](https://github.com/tivic-team/sol-tools-ts/assets/28939424/e0c2b8a2-80bb-43f7-a090-80a130d1606e)

Esse é apenas um exemplo de layout, não precisando necessariamente seguir o mesmo estilo. Já o html deve possuir a div principal com o id "printable" e uma div para a imagem do gráfico com o id "grafico-printable" com o canvas com id "grafico", como mostrado abaixo:

![image](https://github.com/tivic-team/sol-tools-ts/assets/28939424/2c25e130-df90-46bf-ac90-700f6d9b8783)

No ngOnInit do componente principal do modal deve ser feita a inicialização da variável "campos" que irá criar os tipos de campos que poderão ser analisados no gráfico, ele será um array de objetos que poderá ter as seguintes propriedades:

* dataField: Representa o id do campo, deve ser o mesmo utilizado no dataset
* headerText: Nome do campo, que aparecerá para o usuário selecionar
* list (Opcional): Caso o id do campo seja apenas uma chave estrangeira deve-se fazer a busca da lista para que ele possa buscar o nome dos possíveis valores para colocar no gráfico
* labelField (Opcional, usado junto com list): Atributo do retorno de list que será usado para saber qual o nome de cada registro de list
* type (Opcional, podendo ser 'date' ou 'hour'): Essa opção é usada para quando o campo analisado for uma data. Podendo ser 'date' para quando se deseja que o usuário veja as ocorrências mensais daqueles registro de acordo ao campo passado em dataField, ou 'hour' onde se poderá ver as ocorrências dentro das horas do dia de 00h até 23h.
* labels (Opcional): Aqui pode ser passado um enum que representa o conjunto de valores possíveis para o campo, como para tipos e situações

Exemplo de atribuição da variável "campos":

![image](https://github.com/tivic-team/sol-tools-ts/assets/28939424/cd54aea7-e30b-4de6-a4c1-20b78341bfd8)

Para preencher os filtros utilizados na pesquisa inicial é passado, também no ngOnInit, o objeto passado para o modal, que contem os valores do formGroup da tela inicial e o listFilterSearch, para o ManagerModalChart, que possui o método "generateFieldFilters":

![image](https://github.com/tivic-team/sol-tools-ts/assets/28939424/51a8e1de-e179-4d91-aea0-8243c6727bac)

Sendo a variável "this.modal" um representante da injeção de MODAL_DATA, passada no construtor da classe:

![image](https://github.com/tivic-team/sol-tools-ts/assets/28939424/9dbe67cd-9d9e-483b-a0aa-1c3c87ff8a56)

### Botão para gerar o gráfico

Dentro do modal haverá o botão para gerar os gráficos, ele deverá fazer uma nova pesquisa igual a original mas excluindo a paginação, e construir o chart (que deverá ser da classe Chart do biblioteca chart.js) através da classe ChartBuilder, que poderá chamar os seguintes métodos:

* tipo: Representado através do enum TipoGraficoLabels e selecionado através de um dropdown construido com esse enum, seus valores são de 1 para BARRAS e 2 para PIZZA;
* formGroupFilters: O formGroup do modal, que terá os valores selecionados na seleção do tipo de gráfico e do campo analisado
* registers: Será o conjunto de registros da pesquisa que será analisada;
* canvasId (Opcional): Caso não se queira, por algum motivo, dar o id "grafico" para o canvas onde será exibido o gráfico, poderá se especificar outro id com esse método;
* chartOptions (Opcional): Caso o chartOptions seja utilizado, será desnecessário passar o formGroupFilters e o registers, pois toda a construção será feita através dele. Essa opção deve ser usada quando o gráfico desejado foge ao padrão que está sendo apresentado, podendo o mesmo ser construido de formas diferentes com o estudo da biblioteca "char.js";
* build: Último método a ser chamado que é usado para desenhar o gráfico;

![image](https://github.com/tivic-team/sol-tools-ts/assets/28939424/6128c339-8c36-4c14-b89c-6f62a5dc74bf)

O chart.destroy() é utilizado para que o gráfico não mantenha cache dos gráficos gerados

### Botão para imprimir o gráfico

Para a ação de botão de imprimir deve-se passar o título, o cabeçalho (normalmente o headerText do valor selecionado no campo analisado, o a variável de modal que contém o formGroup e o listFilterSearch, para o ManagerModalCharts no método generatePrintFilters, fazendo com que a div grafico-printable seja populada com as informações de cabeçalho e filtros usados, e depois deve-se passar tudo para o printJs, uma biblioteca feita para imprimir uma tag HTML:

![image](https://github.com/tivic-team/sol-tools-ts/assets/28939424/96808cec-9573-402d-a937-1ca003e3a5cf)

 

