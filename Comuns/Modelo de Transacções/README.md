# Descrição

O modelo de dados a seguir para representar **definições de estruturas de dados multidimensionais / modelo de transações**
é o `DataStructureDefinition`, inspirado na recomendação [W3C RDF Data Cube Vocabulary](https://www.w3.org/TR/vocab-data-cube/) e complementado pela recomendação [W3C CSV on the Web (CSVW) — Metadata Vocabulary for Tabular Data](https://www.w3.org/TR/tabular-metadata/).
O modelo descreve as dimensões, as medidas e os atributos de um conjunto de dados, independentemente do domínio de aplicação e do formato de serialização. Pode ser reutilizado por vários indicadores de desempenho (`KeyPerformanceIndicator`), sem incluir os valores das observações.
Este modelo utiliza o formato NGSI-LD, sendo compatível com [ETSI GS CIM 009 V1.5.1, Context Information Management (CIM) - NGSI-LD API](https://www.etsi.org/deliver/etsi_gs/CIM/001_099/009/01.05.01_60/gs_cim009v010501p.pdf), da [ETSI](https://www.etsi.org/).
Nas anotações é possível encontrar um exemplo deste modelo, e de outros relacionados, ilustrando o seu uso no âmbito da [ENTI](https://digital.gov.pt/documentos/estrategia-nacional-de-territorios-inteligentes).

## Propriedades

Na tabela abaixo são apresentadas as propriedades presentes no modelo de dados.

| Propriedade | Tipo | Descrição | Nota |
|-------------|------|-----------|-------------------------|
| id | URI | Identificador único da entidade | Ver [Regra para geração de identificadores únicos](/FAQ.md). |
| type | String | Tipo de entidade | Valor constante igual a `DataStructureDefinition`|
| name | String | Designação da estrutura de dados. | |
| description | String | Descrição da finalidade e do âmbito da estrutura de dados. | |
| version | String | Versão da definição da estrutura de dados. | Deve ser alterada quando a definição é modificada. |
| dimensions | Array de objetos | Dimensões que permitem identificar, agrupar e filtrar as observações. | Deve conter pelo menos um elemento. |
| dimensions.name | String | Nome da dimensão. | Identificador único do componente na estrutura. |
| dimensions.description | String | Descrição da semântica da dimensão. | |
| dimensions.datatype | String | Tipo de dados dos valores da dimensão. | Tipos de dados definidos no CSVW, restringidos a valores atómicos e datas/tempo. Por exemplo, `string`, `integer` ou `date`. |
| dimensions.codeList | URI | Referência à lista de códigos ou vocabulário controlado associado à dimensão. | Opcional. |
| dimensions.hierarchy | Array de objetos | Níveis hierárquicos da dimensão, ordenados do mais agregado para o mais desagregado. | Opcional. Quando presente, deve conter pelo menos um nível. |
| dimensions.hierarchy.name | String | Nome do nível hierárquico. | Identifica o nível; numa representação tabular por níveis, corresponde ao nome da coluna. |
| dimensions.hierarchy.datatype | String | Tipo de dados dos valores do nível hierárquico. | Tipos de dados definidos no CSVW, restringidos a valores atómicos e datas/tempo. |
| dimensions.hierarchy.codeList | URI | Referência à lista de códigos do nível hierárquico. | Opcional. |
| measures | Array de objetos | Medidas associadas às observações. | Deve conter pelo menos um elemento. |
| measures.name | String | Nome da medida. | Identificador único do componente na estrutura. |
| measures.description | String | Descrição da semântica da medida. | |
| measures.datatype | String | Tipo de dados dos valores da medida. | Tipos de dados definidos no CSVW, restringidos a valores atómicos e datas/tempo. |
| measures.unitCode | String | Código da unidade de medida ou da moeda. | Opcional; obrigatório nas medidas monetárias. Ver notas. |
| measures.aggregationMethod | String | Método de agregação da medida entre observações. | Opcional. Enumerado: `sum`, `min`, `max`, `ratio`, `nonAdditive`. A omissão não autoriza a agregação. |
| measures.numerator | String | Nome da medida usada como numerador do rácio. | Opcional. Aplicável apenas quando `aggregationMethod` é `ratio`; deve ser indicado em conjunto com `measures.denominator`. |
| measures.denominator | String | Nome da medida usada como denominador do rácio. | Opcional. Aplicável apenas quando `aggregationMethod` é `ratio`; deve ser indicado em conjunto com `measures.numerator`. |
| observationAttributes | Array de objetos | Informação complementar associada às observações. | Opcional. Não constitui, por si só, uma dimensão ou medida. |
| observationAttributes.name | String | Nome do atributo. | Identificador único do componente na estrutura. |
| observationAttributes.description | String | Descrição da semântica do atributo. | |
| observationAttributes.datatype | String | Tipo de dados dos valores do atributo. | Tipos de dados definidos no CSVW, restringidos a valores atómicos e datas/tempo. |
| observationAttributes.required | Boolean | Indica se o atributo é obrigatório em cada observação. | Quando omitido, assume-se `false`. |

## Propriedades obrigatórias

As propriedades obrigatórias são:

- `id`
- `type`
- `name`
- `description`
- `version`
- `dimensions`
- `measures`

Em cada dimensão, medida e atributo de observação são obrigatórios `name`, `description` e `datatype`; em cada nível hierárquico, `name` e `datatype`. Nas medidas monetárias é também obrigatório `unitCode`.

## Notas

As propriedades da entidade são representadas em NGSI-LD normalizado, com `type` igual a `Property` e os respetivos valores em `value`. Os objetos internos das listas são valores estruturados, não atributos NGSI-LD independentes. 

Os nomes dos componentes devem ser únicos na estrutura. Numa representação tabular, correspondem aos nomes das colunas, exceto quando uma dimensão hierárquica é desdobrada em colunas por nível. A combinação dos valores das dimensões (incluindo os níveis aplicáveis) deve identificar univocamente cada observação. Os totais e os subtotais não podem ser agregados em conjunto com os valores que lhes deram origem.

A propriedade `unitCode`, quando aplicável, utiliza códigos [UN/CEFACT Common Codes](http://wiki.goodrelations-vocabulary.org/Documentation/UN/CEFACT_Common_Codes) (máximo de três caracteres). Nas medidas monetárias, utiliza o código alfabético da moeda definido na norma [ISO 4217](https://www.iso.org/iso-4217-currency-codes.html), por exemplo, `EUR`. Para medidas com método `ratio`, a agregação exige recalcular a partir das componentes do rácio, identificadas em `numerator` e `denominator` quando indicadas; para `nonAdditive`, não é permitida a agregação direta. O método `sum` só é aplicável a grupos disjuntos e sem dupla contagem. Os métodos de agregação são convenções do CNMD propostas neste perfil, não termos normativos do RDF Data Cube.

A definição não contém observações, períodos concretos de cálculo, frequências concretas ou endereços de ficheiros de dados. Quando associada a um KPI relativo a um único período, não é necessário repetir no conjunto de observações a informação presente em `calculationPeriod` e `calculationFrequency`. Uma estrutura destinada a um ficheiro com vários períodos pode, contudo, declarar colunas temporais como dimensões, sem fixar os seus valores.

A definição do modelo de dados no catálogo nacional de dados é um processo contínuo, podendo surgir alterações ao longo do tempo, que devem ser incorporadas nos sistemas em produção. Além disso, o modelo permite a inclusão de atributos e de metainformação específica para determinados verticais. No entanto, esses atributos podem ser ignorados quando há integração de dados provenientes de várias entidades, sendo apenas usados os atributos aqui descritos.
