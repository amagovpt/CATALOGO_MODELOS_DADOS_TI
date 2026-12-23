# Descrição

Os modelos de dados para representar **Indicadores de desempenho** é o `KeyPerformanceIndicator` do [FIWARE Smart Data Models](https://github.com/smart-data-models/dataModel.KeyPerformanceIndicator/tree/master/KeyPerformanceIndicator).
Este modelo utiliza o formato NGSI-LD, sendo compatível com [ETSI GS CIM 009 V1.5.1, Context Information Management (CIM) - NGSI-LD API](https://www.etsi.org/deliver/etsi_gs/CIM/001_099/009/01.05.01_60/gs_cim009v010501p.pdf), da [ETSI](https://www.etsi.org/).
Nas anotações é possível encontrar um exemplo deste modelo, e de outros relacionados, ilustrando o seu uso no âmbito da [ENTI](https://www.ama.gov.pt/web/agencia-para-a-modernizacao-administrativa/estrategia-nacional-de-territorios-inteligentes).

## Propriedades

Na tabela abaixo são apresentadas as propriedades presentes no modelo de dados.

| Propriedade | Tipo | Descrição | Nota |
|-------------|------|-----------|-------------------------|
| id | URI | Identificador único da entidade | Ver [Regra para geração de identificadores únicos](/FAQ.md). |
| type | String | Tipo de entidade | Valor constante igual a `KeyPerformanceIndicator`|
| address | Object | Morada associada ao local | Inclui município, região, rua, número e código postal, entre outros. Modelo: [https://schema.org/address](https://schema.org/address). A localidade tem de ser coincidente com o município. As regiões correspondem às NUTS 2 conforme nomenclatura do INE |
| address.addressCountry| String | O país | Por exemplo, Portugal. Modelo: [https://schema.org/addressCountry](https://schema.org/addressCountry) |
| address.addressLocality| String | A localidade tem de ser coincidente com o município |  Modelo: [https://schema.org/addressLocality](https://schema.org/addressLocality) |
| address.addressRegion | String | A região em que se situa a localidade, e que fica no país | Este campo é obrigatório quando o campo 'address' é obrigatório. As regiões correspondem às NUTS 2 conforme nomenclatura do INE. Valores possíveis: 'Norte', 'Centro', 'Oeste e Vale do Tejo', 'Grande Lisboa', 'Península de Setúbal', 'Alentejo', 'Algarve', 'Região Autónoma dos Açores', 'Região Autónoma da Madeira' |
| address.addressSubRegion | String | Uma sub região onde se situa a localidade | Este campo é obrigatório quando o campo 'address' é obrigatório. As sub-regiões correspondem às NUTS 3 conforme nomenclatura do INE. Valores possíveis: 'Alto Minho', 'Cávado', 'Ave', 'Área Metropolitana do Porto', 'Alto Tâmega e Barroso', 'Tâmega e Sousa', 'Douro', 'Terras de Trás-os-Montes', 'Região de Aveiro', 'Região de Coimbra', 'Região de Leiria', 'Viseu Dão Lafões', 'Beira Baixa', 'Beiras e Serra da Estrela', 'Oeste', 'Médio Tejo', 'Lezíria do Tejo', 'Grande Lisboa', 'Península de Setúbal', 'Alentejo Litoral', 'Baixo Alentejo', 'Alto Alentejo', 'Alentejo Central', 'Algarve', 'Região Autónoma dos Açores', 'Região Autónoma da Madeira' |
| address.district | String | Um distrito é um tipo de divisão administrativa | Este campo é obrigatório quando o campo 'address' é obrigatório. Valores possíveis: 'Açores', 'Aveiro', 'Beja', 'Braga', 'Bragança', 'Castelo Branco', 'Coimbra', 'Évora', 'Faro', 'Guarda', 'Madeira', 'Leiria', 'Lisboa', 'Portalegre', 'Porto', 'Santarém', 'Setúbal', 'Viana do Castelo', 'Vila Real', 'Viseu' |
| address.postalCode | String | Código postal | Modelo: [https://schema.org/postalCode](https://schema.org/postalCode) |
| address.streetAddress | String | Endereço da rua | Modelo: [https://schema.org/streetAddress](https://schema.org/streetAddress)  |
| address.streetNr | String | Número de polícia | Modelo: [https://schema.org/Text](https://schema.org/Text) |
| aggregatedData | Array de objetos | Entidades e atributos agregados pelo indicador. | A lista tem pelo menos um elemento. Cada objeto pode indicar o tipo de entidade em `entityType` (String) e os nomes dos atributos em `attrs` (lista com pelo menos uma cadeia de caracteres). |
| alternateName | String | Designação alternativa do indicador. | |
| area | String | Informação geográfica complementar.  | Designação comum, normalmente diferente das divisões administrativas. |
| areaServed | String | Área geográfica onde é prestado o serviço ou disponibilizado o produto. | Modelo [Schema.org Text](https://schema.org/Text). |
| businessTarget | String | Objetivo de negócio associado ao indicador. |  |
| calculatedBy | String | Organização responsável pelo cálculo do indicador. | |
| calculationFormula | String | Fórmula utilizada para calcular o indicador. | Se possível, indicar o formalismo usado para representar a fórmula|
| calculationFrequency | String | Periodicidade do cálculo do indicador. | Enumerado:<br>- `hourly`<br>- `daily`<br>- `weekly`<br>- `monthly`<br>- `yearly`<br>- `quarterly`<br>- `bimonthly`<br>- `biweekly`. |
| calculationMethod | String | Método utilizado para calcular o indicador. | Enumerado:<br>- `manual`<br>- `automatic` <br>- `semiautomatic`. |
| calculationPeriod | Object | Período a que se refere o cálculo do indicador. | `from` indica a data de início e `to` indica a data de fim. Ambos usam o formato `date` e não podem ser omitidos. |
| category | Array | Categorias do indicador. | A lista tem pelo menos um elemento. Enumerado: <br>-`actionable`<br>- `directional`<br>- `financial`<br>- `input`<br>- `lagging`<br>- `leading`<br>- `output`<br>- `practical`<br>- `process`<br>- `qualitative` <br>- `quantitative`. |
| currentStanding | String | Avaliação atual do desempenho com base no valor de `kpiValue`. | Enumerado: <br>-`veryGood`<br>- `good`<br>- `fair`<br>- `bad` <br>- `veryBad`. |
| dataProvider | String | Identificador do fornecedor dos dados harmonizados da entidade. | |
| dateCreated | DateTime | Data e hora de criação da entidade. | Geralmente atribuída pela plataforma de armazenamento. |
| dateExpires | DateTime | Data e hora a partir da qual o indicador deixa de ser necessário ou relevante. | |
| dateModified | DateTime | Data e hora da última alteração da entidade. | Geralmente atribuída pela plataforma de armazenamento. |
| dateNextCalculation | Date | Data prevista para a disponibilização de um novo cálculo do indicador. | |
| description | String | Descrição do indicador. | |
| effectiveSince | DateTime | Data e hora em que a organização criou o indicador. | Pode diferir de `dateCreated`. |
| kpiValue | String, Number, Boolean, Object ou Array | Valor do indicador. | O tipo do valor depende do indicador|
| location | GeoJSON | Localização geográfica associada ao indicador. | Geometrias permitidas: `Point`, `LineString`, `Polygon`, `MultiPoint`, `MultiLineString` e `MultiPolygon`. |
| name | String | Nome do indicador. | |
| organization | String | Organização avaliada pelo indicador. | Modelo:  [organization](https://schema.org/organization). |
| owner | Array | Identificadores únicos dos proprietários. | Cada elemento é um identificador único, de acordo com as regras definidas no CNMD. |
| process | String | Processo avaliado pelo indicador. | Deve ser definido pelo menos um dos campos `process` e `product`. |
| product | String | Produto avaliado pelo indicador. | Deve ser definido pelo menos um dos campos `process` e `product`. |
| provider | String | Fornecedor do produto ou prestador do serviço avaliado pelo indicador, quando aplicável. | Modelo [Schema.org provider](https://schema.org/provider). |
| seeAlso | URI ou Array de URI | Referências para recursos adicionais sobre o indicador. | Pode ser indicado um único URI ou uma lista com pelo menos um URI. |
| source | String | Origem dos dados da entidade. | Recomenda-se o nome de domínio totalmente qualificado do fornecedor ou o URL do objeto de origem. |
| refDataStructureDefinition | String | Descrição da estrutura de dados presente em `kpiValue`. | Referência URN a uma entidade do tipo `DataStructureDefinition`.  Modelo: [https://schema.org/Text](https://schema.org/Text). Quando o valor presente em `kpiValue` não é atómico, i.e. um objeto, tem de ser disponibilizada a descrição dos sues atributos, seguido a estrutura indicada no modelo [DataStructureDefinition](/Comuns/Modelo%20de%20Transac%C3%A7%C3%B5es/README.md). |
| updatedAt | DateTime | Data e hora da última atualização dos dados do indicador. | Pode diferir da data da última atualização do valor do indicador. |

## Propriedades obrigatórias

Os atributos obrigatórios são:

- `id`
- `type`
- `name`
- `description`
- `dataProvider`
- `kpiValue`
- `calculationFormula`
- `calculationFrequency`
- `calculationMethod`
- `calculationPeriod`
- `address`

O atributo `refDataStructureDefinition` é obrigatório se `kpiValue` não for atómico, ou array de valores atómicos.

## Notas

Para alguns dos campos é requerida metainformação. A compatibilidade com a especificação acima é garantida, mas possibilita uma melhor interpretação dos valores incluídos nos campos. Neste modelo, para a propriedade `location` é necessário adicionar como metainformação o campo `coordinateSystem`, tendo este valor um código [EPSG](https://epsg.org/crs_4258/ETRS89.html), por exemplo `"coordinateSystem": "EPSG:4258"`. Nos atributos (incluindo metainformação) que não sejam percentagens ou valores a variar entre 0 e 1, existe o campo `unitCode` que indica a unidade de medida do valor. Este campo é expresso usando o padrão [UN/CEFACT Common Codes](http://wiki.goodrelations-vocabulary.org/Documentation/UN/CEFACT_Common_Codes) (max. 3 carácteres).

A definição do modelo de dados no catálogo nacional de dados é um processo contínuo, podendo surgir alterações ao longo do tempo, que devem de ser incorporadas nos sistemas em produção. Além disso, o modelo permite a inclusão de atributos e de metainformação específica para determinados verticais. No entanto, esses atributos podem ser ignorados quando há integração de dados provenientes de várias entidades, sendo apenas usados os atributos aqui descritos.