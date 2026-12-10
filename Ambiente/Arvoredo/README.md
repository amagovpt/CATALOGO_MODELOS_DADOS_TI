# Descrição

O modelo de dados a seguir para representar **Arvoredo**
é o `Tree`, inspirado no [FIWARE Smart Data Models](https://github.com/smart-data-models).
O modelo utiliza o formato NGSI-LD, sendo compatível com [ETSI GS CIM 009 V1.5.1, Context Information Management (CIM) - NGSI-LD API](https://www.etsi.org/deliver/etsi_gs/CIM/001_099/009/01.05.01_60/gs_cim009v010501p.pdf), da [ETSI](https://www.etsi.org/).
Nas anotações é possível encontrar um exemplo deste modelo, e de outros relacionados, ilustrando o seu uso no âmbito da [ENTI](https://www.ama.gov.pt/web/agencia-para-a-modernizacao-administrativa/estrategia-nacional-de-territorios-inteligentes).
O preenchimento do modelo de dados deve ter em conta a legislação em vigor, nomeadamente a [Lei n.º 53/2012, de 5 de setembro](https://diariodarepublica.pt/dr/detalhe/lei/53-2012-174836) (regime jurídico da classificação de arvoredo de interesse público), a [Lei n.º 59/2021, de 18 de agosto](https://diariodarepublica.pt/dr/detalhe/lei/59-2021-169780050) (regime jurídico de gestão do arvoredo urbano) e a [Portaria n.º 124/2014, de 24 de junho](https://diariodarepublica.pt/dr/detalhe/portaria/124-2014-25676940) (critérios e procedimentos de classificação e desclassificação de arvoredo de interesse público).

| Propriedade | Tipo | Descrição | Nota |
|-------------|------|-----------|-------------------------|
| id | URI | Identificador único da entidade | Ver [Regra para geração de identificadores únicos](/FAQ.md).  |
| type | String | Tipo de entidade | Valor constante igual a `Tree` |
| address | Object | Morada associada à localização do exemplar arbóreo | Inclui município, região, rua, número e código postal, entre outros. Modelo: [https://schema.org/address](https://schema.org/address). A localidade tem de ser coincidente com o município. As regiões correspondem às NUTS 2 conforme nomenclatura do INE |
| address.addressCountry| String | Indica o país | Por exemplo, Portugal. Modelo: [https://schema.org/addressCountry](https://schema.org/addressCountry) |
| address.addressLocality| String | A localidade tem de ser coincidente com o município | Este campo é obrigatório quando o atributo `address` é obrigatório. Modelo: [https://schema.org/addressLocality](https://schema.org/addressLocality) |
| address.addressRegion | String | A região em que se situa a localidade, e que fica no país | Este campo é obrigatório quando o atributo `address` é obrigatório. As regiões correspondem às NUTS 2 conforme nomenclatura do INE. Valores possíveis: 'Norte', 'Centro', 'Oeste e Vale do Tejo', 'Grande Lisboa', 'Península de Setúbal', 'Alentejo', 'Algarve', 'Região Autónoma dos Açores', 'Região Autónoma da Madeira'|
| address.district | String | Um distrito é um tipo de divisão administrativa | Este campo é obrigatório quando o atributo `address` é obrigatório. Valores possíveis: 'Açores', 'Aveiro', 'Beja', 'Braga', 'Bragança', 'Castelo Branco', 'Coimbra', 'Évora', 'Faro', 'Guarda', 'Madeira', 'Leiria', 'Lisboa', 'Portalegre', 'Porto', 'Santarém', 'Setúbal', 'Viana do Castelo', 'Vila Real', 'Viseu' |
| address.postalCode | String | Código postal | Modelo: [https://schema.org/postalCode](https://schema.org/postalCode) |
| address.streetAddress | String | Endereço da rua | Modelo: [https://schema.org/streetAddress](https://schema.org/streetAddress)|
| address.streetNr | String | Número de polícia | Modelo: [https://schema.org/Text](https://schema.org/Text)|
| name | String | Designação atribuída ao exemplar arbóreo | Modelo: [https://schema.org/name](https://schema.org/name) |
| description | String | Descrição geral do exemplar arbóreo, incluindo características particulares, entre outras | Modelo: [https://schema.org/description](https://schema.org/description) |
| location | GeoJSON | Localização geográfica | Representada através de uma geometria, normalmente do tipo `Point`, em coordenadas WGS84 (EPSG:4326).  |
| commonName | String | Nome comum da espécie arbórea |  |
| alternateName | String | Designação alternativa  | |
| scientificName | String | Nome científico do exemplar arbóreo |  |
| species | String | Designação científica da espécie arbórea | Nomenclatura binomial, incluindo o género e o epíteto específico |
| genus | String | Género botânico a que pertence o exemplar arbóreo | |
| family | String | Família botânica a que pertence o exemplar arbóreo | |
| height | Number | Altura total do exemplar arbóreo, medida desde o nível do solo até ao ponto mais elevado da copa | Normalmente expressa em metros (`unitCode`: MTR) |
| trunkDiameter | Number | Diâmetro do tronco à altura do peito (DAP), normalmente medido a 1,30 m acima do nível do solo | Normalmente expresso em centímetros (`unitCode`: CMT) |
| trunkCircumference | Number | Perímetro do tronco à altura do peito (PAP), normalmente medido a 1,30 m acima do nível do solo | Normalmente expresso em metros (`unitCode`: MTR) |
| trunkBaseCircumference | Number | Perímetro do tronco medido junto à sua base (PB) | Normalmente expresso em metros (`unitCode`: MTR) |
| crownDiameter | Number | Diâmetro médio da projeção horizontal da copa (DMC) | Normalmente expresso em metros (`unitCode`: MTR) |
| crownShape | String | Forma predominante da copa do exemplar arbóreo | Enumerado:<br>- `columnar`,<br>- `conical`,<br>- `spherical`,<br>- `oval` ,<br>- `pyramidal`,<br>- `umbrella` ,<br>-`weeping`,<br>- `spreading`,<br>- `irregular`,<br>- `other` (outra) |
| datePlanted | Date | Data de plantação do exemplar arbóreo | Representada de acordo com a norma ISO 8601.  |
| healthStatus | String | Estado fitossanitário do exemplar arbóreo, considerando a sua vitalidade e a existência de pragas, doenças ou outros fatores de debilitação fisiológica | Enumerado:<br>- `healthy`,<br>- `weakened`,<br>- `diseased`,<br>- `dead`,<br>- `unknown`. A avaliação fitossanitária deve ter em consideração o capítulo 5 do [Guia de Boas Práticas para a Gestão do Arvoredo Urbano do ICNF](https://www.icnf.pt/api/file/doc/3144f15a3faec1cc), bem como a legislação em vigor. |
| riskLevel | String | Nível de risco associado à rutura ou queda total ou parcial do exemplar arbóreo, considerando a probabilidade de ocorrência e as potenciais consequências para pessoas, animais e bens | Enumerado: `low`,<br>- `moderate`,<br>- `high`,<br>- `veryHigh`,<br>- `unknown`. Classificação alinhada com os níveis de risco identificados no capítulo 6 do [Guia de Boas Práticas para a Gestão do Arvoredo Urbano do ICNF](https://www.icnf.pt/api/file/doc/3144f15a3faec1cc) |
| conservationStatus | String | Estado geral de conservação do exemplar arbóreo, considerando a sua integridade física, estrutural e fisiológica, bem como os danos existentes | Enumerado: <br>-`good`,<br>- `fair`,<br>-`poor`,<br>- `critical`,<br>- `unknown`. |
| protected | Boolean | Indica se o exemplar arbóreo está abrangido por um regime específico de proteção legal ou regulamentar, independentemente da existência de uma classificação individual ou de conjunto | A ausência de classificação não implica ausência de proteção. |
| classificationStatus | String | Estatuto de classificação do exemplar arbóreo ou do conjunto arbóreo em que se insere | Enumerado: <br>- `publicInterest`, <br>- `municipalInterest`, <br>- `notClassified`, <br>- `pendingClassification`, <br>- `declassified`, <br>- `unknown`.  |
| classificationCategory | String | Categoria de classificação do arvoredo, distinguindo a classificação individual da classificação de um conjunto arbóreo | Valores possíveis: `isolatedSpecimen` (exemplar isolado), `treeGroup` (conjunto arbóreo), conforme o artigo 4.º da Portaria n.º 124/2014 para arvoredo de interesse público. Para interesse municipal, considerar o regulamento municipal aplicável. Obrigatório quando `classificationStatus` é `publicInterest` ou `municipalInterest`. |
| protectionIdentifier | String | Identificador do exemplar ou conjunto arbóreo no registo oficial de arvoredo classificado | Por exemplo, o identificador atribuído pelo Instituto da Conservação da Natureza e das Florestas (ICNF). Quando a classificação incide sobre um conjunto, o identificador refere-se ao conjunto. |
| protectionRadius | Number | Raio da zona de proteção estabelecida para o exemplar arbóreo | Expresso em metros (`unitCode`: MTR) |
| protectionReason | String | Razões que fundamentam a classificação do exemplar arbóreo ou do conjunto arbóreo em que se insere | Obrigatório quando `classificationStatus` é `publicInterest` ou `municipalInterest`, nos termos da alínea f) do n.º 3 do artigo 11.º da Lei n.º 59/2021. |
| dateProtected | Date | Data de classificação inicial do exemplar arbóreo ou de atribuição do estatuto de proteção | Representada de acordo com a norma ISO 8601 |
| dateProtectionRevised | Date | Data da última revisão do estatuto de classificação ou das condições de proteção do exemplar arbóreo | Representada de acordo com a norma ISO 8601 |
| legalReference | Array | Referências aos instrumentos legais ou regulamentares que estabelecem a classificação ou proteção do exemplar arbóreo | Pode incluir diplomas legais, despachos, avisos ou regulamentos municipais |
| dateLastInspection | Date | Data da última inspeção técnica realizada ao exemplar arbóreo | Representada de acordo com a norma ISO 8601 |
| assessmentMethod | String | Metodologia utilizada na avaliação técnica do exemplar arbóreo, nomeadamente na avaliação fitossanitária ou de risco | |
| assessmentSource | String | Referência ao relatório ou documento que fundamenta a avaliação técnica do exemplar arbóreo | Pode corresponder a um identificador documental ou a um URL |
| structuralSupport | Boolean | Indica se o exemplar arbóreo dispõe de estruturas artificiais de suporte ou estabilização mecânica | Por exemplo, estruturas metálicas, cabos, escoras ou outros sistemas de sustentação |
| protectionFence | Boolean | Indica se o exemplar arbóreo dispõe de uma vedação ou de outra barreira física de proteção | |
| refGarden | Relationship | Referência à entidade do tipo `Garden` na qual se encontra localizado o exemplar arbóreo | Aplicável quando o exemplar se encontra integrado num jardim, parque ou espaço verde representado por uma entidade `Garden` |
| owner | Relationship | Referência(s) à entidade proprietária do exemplar arbóreo | |
| refProtectionAuthority | Relationship | Referência à entidade competente pela classificação ou proteção legal ou regulamentar do exemplar arbóreo | Por exemplo, o ICNF ou uma autarquia local |
| source | String | Identificação da fonte original da informação relativa ao exemplar arbóreo | Preferencialmente um URL |
| dataProvider | String | Identificação da entidade responsável pela disponibilização dos dados | |
| seeAlso | Array of URIs | Referências para recursos externos que disponibilizam informação complementar sobre o exemplar arbóreo | |
| dateCreated | DateTime | Data e hora de criação do registo do exemplar arbóreo | Representada de acordo com a norma ISO 8601 |
| dateModified | DateTime | Data e hora da última alteração ao registo do exemplar arbóreo | Representada de acordo com a norma ISO 8601 |

## Propriedades obrigatórias

Os atributos obrigatórios são:

- `id`
- `type`
- `name`
- `location`
- `address`
- `scientificName`
- `commonName`

### Propriedades obrigatórias condicionais

Quando `classificationStatus` é `publicInterest` ou `municipalInterest`, são também obrigatórios os atributos:

- `classificationCategory`
- `protectionReason`
- `species`
- `dateProtected`
- `height`
- `trunkDiameter`
- `crownDiameter`
- `datePlanted`
- `healthStatus`,
- `dateLastInspection`

Nestes casos, `protected`, quando disponibilizado, deve ser `true`. A categoria deve ser omitida quando não existe classificação efetiva, salvo se estiver documentada uma categoria histórica ou proposta. A proteção por outros regimes legais não implica o preenchimento de `protectionReason`.

Quando `protected`é `true`, então os seguintes atributos também são obrigatórios

- `protectionIdentifier`
- `protectionReason`

## Notas

Para alguns dos campos é requerida metainformação. A compatibilidade com a especificação acima é garantida, mas possibilita uma melhor interpretação dos valores incluídos nos campos.

A definição do modelo de dados no catálogo nacional de dados é um processo contínuo, podendo surgir alterações ao longo do tempo, que devem de ser incorporadas nos sistemas em produção. Além disso, o modelo permite a inclusão de atributos e de metainformação específica para determinados verticais. No entanto, esses atributos podem ser ignorados quando há integração de dados provenientes de várias entidades, sendo apenas usados os atributos aqui descritos.
