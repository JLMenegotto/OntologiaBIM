---
type: NBR15965_0P
título: Arquivo de consulta do tema NBR15965_0P
autor: Prof. José Luis Menegotto (UFRJ/POLI/DEG)
data: 14/12/2026 11:15:55
---
```yaml

Ontologia:
  Informação:
          DataHora: "14/12/2026 11:08:12"
          Projeto-Cidade: "Rio de Janeiro"
          Projeto-Endereço: "Athos da Silveira Ramos 149"
          Projeto-Prédio: "Centro de Tecnologia"
          Projeto-Tipo: "Universidade"
          Projeto-Organização: "Escola Politécnica da UFRJ"
          Autor: "Prof. José Luis Menegotto - DEG/POLI/UFRJ"

  Classes:
    - Classe: Erro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.Inespecíficos
      Definição:
        pt: "Classe que aponta um erro que não está catalogado na ontologia."
        es: "Clase que apunta a un error que no está catalogado en la ontología."
        en: "Class that points to an error that is not cataloged in the ontology."

    - Classe: Falta.Código
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Preenchimento
      Definição:
        pt: "Classe que aponta um erro de preenchimento de código faltante ou errado."
        es: "Clase que apunta a un error de finalización de código faltante o incorrecto."
        en: "Class that points to a missing or incorrect code completion error."

    - Classe: Falta.Data
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Preenchimento
      Definição:
        pt: "Classe que aponta um erro de preenchimento de falta de data."
        es: "Clase que apunta a una fecha de ausencia de error de relleno."
        en: "Class that points to a date missing fill error."

    - Classe: Falta.Nome
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Preenchimento
      Definição:
        pt: "Classe que aponta um erro de preenchimento de nome faltante ou errado."
        es: "Clase que apunta a un error de relleno de nombre faltante o incorrecto."
        en: "Class that points to a missing or incorrect name filling error."

    - Classe: Falta.Unidade
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Preenchimento
      Definição:
        pt: "Classe que aponta um erro de preenchimento de falta de unidade."
        es: "Clase que apunta a un error de relleno de unidades."
        en: "Class that points to a unit fill error."

    - Classe: Falta.Valor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Preenchimento
      Definição:
        pt: "Classe que aponta um erro de preenchimento de falta de valor."
        es: "Clase que apunta a un error de relleno de valor faltante."
        en: "Class that points to a missing value fill error."

    - Classe: Falta.Altimetria
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Posicionamento
      Definição:
        pt: "Classe que aponta um erro de posicionamento geográfico em altimetria. Análises energética, solar logística etc. comprometidas."
        es: "Clase que indica un error de posicionamiento geográfico en altimetría. Análisis de energía, solar, logística, etc. comprometidos."
        en: "Class indicating a geographic positioning error in altimetry. Energy, solar, logistics, etc. analyses compromised."

    - Classe: Falta.Geolocalizar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Posicionamento
      Definição:
        pt: "Classe que aponta um erro de posicionamento geográfico. Análises energética, solar logística etc. comprometidas."
        es: "Clase que indica un error de posicionamiento geográfico. Análisis de energía, solar, logística, etc., comprometidos."
        en: "Class indicating a geographic positioning error. Energy, solar, logistics, etc. analyses compromised."

    - Classe: Falta.Orientar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Posicionamento
      Definição:
        pt: "Classe que aponta um erro de posicionamento de orientação respecto ao Norte. Análises energética, solar logística etc. comprometidas."
        es: "Clase que indica un error de posicionamiento de orientación respecto al Norte. Análisis de energía, solar, logística, etc., comprometidos."
        en: "Class indicating a orientation positioning error relative to the North. Energy, solar, logistics, etc. analyses compromised."

    - Classe: Erro.Arquitetônico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Concepção
      Definição:
        pt: "Classe que aponta um erro de projeto relacionado com questões Arquitetônicas."
        es: "Clase que apunta a un error de diseño relacionado con problemas arquitectónicos."
        en: "Class that points to a design error related to Architectural issues."

    - Classe: Erro.de.Acabamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Concepção
      Definição:
        pt: "Classe que aponta um erro de projeto relacionado com questões de Acabamentos."
        es: "Clase que apunta a un error de diseño relacionado con problemas de acabado."
        en: "Class that points to a design error related to Finishing issues."

    - Classe: Erro.de.Circulação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Concepção
      Definição:
        pt: "Classe que aponta um erro de projeto relacionado com questões de Circulações."
        es: "Clase que apunta a un error de diseño relacionado con problemas de circulación."
        en: "Class that points to a design error related to Circulation issues."

    - Classe: Erro.de.Equipamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Concepção
      Definição:
        pt: "Classe que aponta um erro de projeto relacionado com questões de Equipamentos."
        es: "Clase que apunta a un error de diseño relacionado con problemas de equipo."
        en: "Class that points to a design error related to Equipment issues."

    - Classe: Erro.de.Implantação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Concepção
      Definição:
        pt: "Classe que aponta um erro de projeto relacionado com questões de Implantação."
        es: "Clase que apunta a un error de proyecto relacionado con problemas de despliegue."
        en: "Class that points to a project error related to Deployment issues."

    - Classe: Erro.de.Instalações
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Concepção
      Definição:
        pt: "Classe que aponta um erro de projeto relacionado com questões de Instalações."
        es: "Clase que apunta a un error de diseño relacionado con problemas de Instalaciones."
        en: "Class that points to a design error related to Installations issues."

    - Classe: Erro.de.Mobiliário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Concepção
      Definição:
        pt: "Classe que aponta um erro de projeto relacionado com questões de Mobiliário."
        es: "Clase que señala un error de diseño relacionado con problemas de muebles."
        en: "Class that points out a design error related to furniture issues."

    - Classe: Erro.de.Segurança
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Concepção
      Definição:
        pt: "Classe que aponta um erro de projeto relacionado com questões Segurança (Incêndio, Risco de queda, etc.)."
        es: "Clase que apunta a un error de diseño relacionado con problemas de seguridad (incendio, riesgo de caída, etc.)."
        en: "Class that points to a design error related to Safety issues (Fire, Risk of falling, etc.)."

    - Classe: Erro.Estrutural
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Concepção
      Definição:
        pt: "Classe que aponta um erro de projeto relacionado com questões Estruturais."
        es: "Clase que apunta a un error de diseño relacionado con problemas estructurales."
        en: "Class that points to a design error related to structural issues."

    - Classe: Erro.Funcional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Concepção
      Definição:
        pt: "Classe que aponta um erro de projeto relacionado com questões Funcionais."
        es: "Clase que apunta a un error de diseño relacionado con problemas funcionales."
        en: "Class that points to a design error related to Functional issues."

    - Classe: Erro.Legal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Concepção
      Definição:
        pt: "Classe que aponta um erro de projeto relacionado com questões Legais (Prefeituras, Códigos, Normas, etc)."
        es: "Clase que señala un error de diseño relacionado con cuestiones legales (ayuntamientos, códigos, normas, etc.)."
        en: "Class that points out a design error related to Legal issues (City Halls, Codes, Standards, etc.)."

    - Classe: Erro.Paisagístico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Concepção
      Definição:
        pt: "Classe que aponta um erro de projeto relacionado com questões Paisagísticas."
        es: "Clase que apunta a un error de diseño relacionado con problemas de paisaje."
        en: "Class that points to a design error related to Landscape issues."

    - Classe: Erro.Urbano
      Hierarquia:
        Niv1: Conceitos
        Niv2: Errados
        Niv3: Erros.Tipificados
        Niv4: Erros.de.Concepção
      Definição:
        pt: "Classe que aponta um erro de projeto relacionado com questões Urbanas."
        es: "Clase que señala un error de diseño relacionado con problemas urbanos."
        en: "Class that points to a design error related to Urban issues."

    - Classe: Raiz.IDS
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Raizes
      Definição:
        pt: "Declara a Raiz do arquivo IDS."
        es: "Declara la raíz del archivo IDS."
        en: "Declare the Root of the IDS file."

    - Classe: Meta.Título
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Metadados
      Definição:
        pt: "Declara um metadado para titular o IDS."
        es: "Declara un metadato para titular el IDS."
        en: "Declare a metadata to title the IDS."

    - Classe: Meta.Versão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Metadados
      Definição:
        pt: "Declara um metadado para versionar o IDS."
        es: "Declara un metadato para versionar el IDS."
        en: "Declare a metadata to version the IDS."

    - Classe: Meta.Autor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Metadados
      Definição:
        pt: "Declara um metadado para identificar o autor do IDS."
        es: "Declara un metadato para identificar al autor del IDS."
        en: "Declare a metadata to identify the author of the IDS."

    - Classe: Meta.Data
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Metadados
      Definição:
        pt: "Declara um metadado para identificar a data de criação do IDS."
        es: "Declara un metadato para identificar la fecha de creación del IDS."
        en: "Declare a metadata to identify the date of creation of the IDS."

    - Classe: Meta.Descrição
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Metadados
      Definição:
        pt: "Declara um metadado para descrever o conteúdo do IDS."
        es: "Declara metadatos para describir el contenido del IDS."
        en: "Declare metadata to describe the contents of the IDS."

    - Classe: Especificações
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Especificadores
      Definição:
        pt: "Declara a abertura da seção principal com todas as especificações."
        es: "Declara la apertura de la sección principal con todas las especificaciones."
        en: "Declare the opening of the main section with all the specifications."

    - Classe: Específica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Especificadores
      Definição:
        pt: "Declara a abertura de uma seção de especificação individualizada. "
        es: "Declara la apertura de una sección de especificaciones individualizada."
        en: "Declare the opening of an individualized specification section."

    - Classe: Específico.Ifc.Versão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Especificadores
      Definição:
        pt: "Declara a versão Ifc do objeto específico."
        es: "Declara la versión IFC del objeto específico."
        en: "Declare the Ifc version of the specific object."

    - Classe: Específico.Descrição
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Especificadores
      Definição:
        pt: "Declara a versão Ifc do objeto específico."
        es: "Declara la versión IFC del objeto específico."
        en: "Declare the Ifc version of the specific object."

    - Classe: Específico.Id
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Especificadores
      Definição:
        pt: "Declara a identificação individual do objeto específico."
        es: "Declara la identificación individual del objeto específico."
        en: "Declare the individual identification of the specific object."

    - Classe: Específico.Máximo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Especificadores
      Definição:
        pt: "Declara um valor de máximo do requisito."
        es: "Declara un valor máximo del requisito."
        en: "Declare a maximum value of the requirement."

    - Classe: Específico.Mínimo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Especificadores
      Definição:
        pt: "Declara um valor de mínimo aceitável do requisito."
        es: "Declara un valor mínimo aceptable del requisito."
        en: "Declare a minimum acceptable value of the requirement."

    - Classe: IDS.Faceta.Atributo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Aplicabilidade
      Definição:
        pt: "Declara uma faceta de filtragem por atributos nativos do IFC (ex.: Name, Description, Tag)."
        es: "Declara una faceta de filtrado por atributos nativos del IFC (por ejemplo, Nombre, Descripción, Etiqueta)."
        en: "Declare a filtering facet by native IFC attributes (e.g., Name, Description, Tag)."

    - Classe: IDS.Faceta.Classificação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Aplicabilidade
      Definição:
        pt: "Declara uma faceta de filtragem por código de classificação atribuído (ex.: UniClass, OmniClass)."
        es: "Declara una faceta de filtrado mediante código de ordenación asignado (por ejemplo, UniClass, OmniClass)."
        en: "Declare a filtering facet by assigned sort code (e.g., UniClass, OmniClass)."

    - Classe: IDS.Faceta.Entidade
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Aplicabilidade
      Definição:
        pt: "Declara uma faceta de filtragem por classe IFC e tipo predefinido (ex.: IfcWall, IfcDoor, IfcPipeSegment)."
        es: "Declara una faceta de filtrado por clase IFC y tipo predeterminado (por ejemplo, IfcWall, IfcDoor, IfcPipeSegment)."
        en: "Declare a filtering facet by IFC class and default type (e.g., IfcWall, IfcDoor, IfcPipeSegment)."

    - Classe: IDS.Faceta.Material
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Aplicabilidade
      Definição:
        pt: "Declara uma faceta de filtragem por elementos associados a um determinado material."
        es: "Declara una faceta de filtro por elementos asociados a un material particular."
        en: "Declare a filter facet by elements associated with a particular material."

    - Classe: IDS.Faceta.Parte.de
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Aplicabilidade
      Definição:
        pt: "Declara uma faceta de filtragem por elementos agregados ou localização (ex.: elementos contidos num determinado piso IfcBuildingStorey)."
        es: "Declara una faceta de filtrado por elementos agregados o ubicación (por ejemplo, elementos contenidos en un piso IfcBuildingStorey dado)."
        en: "Declare a filtering facet by aggregated elements or location (e.g., elements contained in a given IfcBuildingStorey floor)."

    - Classe: IDS.Faceta.Propriedade
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Aplicabilidade
      Definição:
        pt: "Declara uma faceta de filtragem por elementos que possuam uma propriedade ou valor específico."
        es: "Declara una faceta de filtrado por elementos que tienen una propiedad o valor específico."
        en: "Declare a filtering facet by elements that have a specific property or value."

    - Classe: IDS.Necessário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Requisitos
      Definição:
        pt: "Declara a necessidade do requisito (obrigatório, opcional ou proibido)."
        es: "Declara la necesidad del requisito (obligatorio, opcional o prohibido)."
        en: "Declare the need for the requirement (mandatory, optional, or prohibited)."

    - Classe: IDS.Válido
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Requisitos
      Definição:
        pt: "Declara o requisito que pode ser válidado."
        es: "Declara el requisito que puede ser validado como correcto."
        en: "Declare the requirement that can be validated as correct."

    - Classe: IDS.Propriedade.Set
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Requisitos
      Definição:
        pt: "Declara o conjunto Pset ao qual a propriedades pertence."
        es: "Declara el conjunto Pset al que pertenece la propiedad."
        en: "Declare the Pset set to which the property belongs."

    - Classe: IDS.Propriedade.Dado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Requisitos
      Definição:
        pt: "Declara tipo de dado da propriedade (Inteiro, Booleano, Real, Ângulo, etc)."
        es: "Declara el tipo de dato de la propiedad (Entero, Booleano, Real, Ángulo, etc.)."
        en: "Declare the property's data type (Integer, Boolean, Real, Angle, etc)."

    - Classe: IDS.Propriedade.Valor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Requisitos
      Definição:
        pt: "Declara o valor concreto da propriedade."
        es: "Declara el valor concreto de la propiedad."
        en: "Declare the concrete value of the property."

    - Classe: Pset
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Propriedades
      Definição:
        pt: "Declara um conjunto de propriedades Pset de IFC."
        es: "Declara un conjunto de propiedades IFC Pset."
        en: "Declare a set of IFC Pset properties."

    - Classe: CPset
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Propriedades
      Definição:
        pt: "Declara um conjunto customizado de propriedades CPset de IFC."
        es: "Declara un conjunto personalizado de propiedades IFC CPset."
        en: "Declare a custom set of IFC CPset properties."

    - Classe: Propriedade
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Propriedades
      Definição:
        pt: "Declara uma propriedade de IFC."
        es: "Declara una propiedad IFC."
        en: "Declare an IFC property."

    - Classe: GlobalId
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC GlobalId."
        es: "Declara el atributo nativo del IFC GlobalId."
        en: "Declare the native attribute of the IFC GlobalId."

    - Classe: Description
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC Description."
        es: "Declara el atributo nativo de la Descripción IFC."
        en: "Declare the native attribute of IFC Description."

    - Classe: ObjectType
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC ObjectType. Tipo customizado (usado quando PredefinedType é USERDEFINED)."
        es: "Declara el atributo nativo de IFC ObjectType. Custom Type (usado cuando PredefinedType es USERDEFINED)."
        en: "Declare the native attribute of IFC ObjectType. Custom Type (used when PredefinedType is USERDEFINED)."

    - Classe: Tag
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC Tag. Incorpora o ID de Revit como valor."
        es: "Declara el atributo nativo de la etiqueta IFC. Incorpora el ID de Revit como valor."
        en: "Declare the native attribute of the IFC Tag. Embodied the ID of Revit as a value."

    - Classe: LongName
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC LongName."
        es: "Declara el atributo nativo de IFC LongName."
        en: "Declare the native attribute of IFC LongName."

    - Classe: Valor.Específico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Valores
      Definição:
        pt: "Declara um valor especificado."
        es: "Declara un valor especificado."
        en: "Declare a specified value."

    - Classe: Valor.Estático
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Valores
      Definição:
        pt: "Declara um valor fixo ou estático."
        es: "Declara un valor fijo o estático."
        en: "Declare a fixed or static value."

    - Classe: Valor.Dinâmico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Valores
      Definição:
        pt: "Declara um valor modificável ou dinâmico com Regex"
        es: "Declara un valor modificable o dinámico con Regex."
        en: "Declare a modifiable or dynamic value with Regex"

    - Classe: Valor.Padronizado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Valores
      Definição:
        pt: "Declara a estrutura de um valor padronizado com Regex."
        es: "Declara la estructura de un valor padronizado con Regex."
        en: "Declare the structure of a registered security with Regex."

    - Classe: NBR.0M
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: ABNT
        Niv4: NBR.Parte
      Definição:
        pt: "Códigos ABNT do sistema de classificação da construção no Brasil - NBR 15.965 - 0M - Códigos de Materiais."
        es: "Códigos ABNT del sistema de clasificación de construcción en Brasil - NBR 15.965 - 0M - Códigos de materiales."
        en: "ABNT codes of the construction classification system in Brazil - NBR 15.965 - 0M - Material Codes."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "0M"

    - Classe: NBR.0P
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: ABNT
        Niv4: NBR.Parte
      Definição:
        pt: "Códigos ABNT do sistema de classificação da construção no Brasil - NBR 15.965 - 0P - Códigos de Propriedades."
        es: "Códigos ABNT del sistema de clasificación de la construcción en Brasil - NBR 15.965 - 0P - Códigos de propiedad."
        en: "ABNT codes of the construction classification system in Brazil - NBR 15.965 - 0P - Property Codes."
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "0P"

    - Classe: NBR.1D
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: ABNT
        Niv4: NBR.Parte
      Definição:
        pt: "Códigos ABNT do sistema de classificação da construção no Brasil - NBR 15.965 - 1D - Códigos de Disciplinas."
        es: "Códigos ABNT del sistema de clasificación de la construcción en Brasil - NBR 15.965 - 1D - Códigos temáticos."
        en: "ABNT codes of the construction classification system in Brazil - NBR 15.965 - 1D - Subject Codes."
      Elementos:
        classe.ifc: "[ IfcActor ]"
      Códigos:
        código.abnt: "1D"

    - Classe: NBR.1F
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: ABNT
        Niv4: NBR.Parte
      Definição:
        pt: "Códigos ABNT do sistema de classificação da construção no Brasil - NBR 15.965 - 1F - Códigos de Fases."
        es: "Códigos ABNT del sistema de clasificación de construcción en Brasil - NBR 15.965 - 1F - Códigos de fase."
        en: "ABNT codes of the construction classification system in Brazil - NBR 15.965 - 1F - Phase Codes."
      Elementos:
        categoria.revit: "[ OST_Phases ]"
        classe.ifc: "[ IfcTask ]"
      Códigos:
        código.abnt: "1F"

    - Classe: NBR.1S
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: ABNT
        Niv4: NBR.Parte
      Definição:
        pt: "Códigos ABNT do sistema de classificação da construção no Brasil - NBR 15.965 - 1S - Códigos de Serviços."
        es: "Códigos ABNT del sistema de clasificación de construcción en Brasil - NBR 15.965 - 1S - Códigos de servicio."
        en: "ABNT codes of the construction classification system in Brazil - NBR 15.965 - 1S - Service Codes."
      Elementos:
        classe.ifc: "[ IfcActor ]"
      Códigos:
        código.abnt: "1S"

    - Classe: NBR.2C
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: ABNT
        Niv4: NBR.Parte
      Definição:
        pt: "Códigos ABNT do sistema de classificação da construção no Brasil - NBR 15.965 - 2C - Códigos de Produtos Construtivos."
        es: "Códigos ABNT del sistema de clasificación de la construcción en Brasil - NBR 15.965 - 2C - Códigos de productos de construcción."
        en: "ABNT codes of the construction classification system in Brazil - NBR 15.965 - 2C - Construction Product Codes."
      Códigos:
        código.abnt: "2C"

    - Classe: NBR.2N
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: ABNT
        Niv4: NBR.Parte
      Definição:
        pt: "Códigos ABNT do sistema de classificação da construção no Brasil - NBR 15.965 - 2N - Códigos de Recursos Humanos."
        es: "Códigos ABNT del sistema de clasificación de la construcción en Brasil - NBR 15.965 - 2N - Códigos de Recursos Humanos."
        en: "ABNT codes of the construction classification system in Brazil - NBR 15.965 - 2N - Human Resources Codes."
      Códigos:
        código.abnt: "2N"

    - Classe: NBR.2Q
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: ABNT
        Niv4: NBR.Parte
      Definição:
        pt: "Códigos ABNT do sistema de classificação da construção no Brasil - NBR 15.965 - 2Q - Códigos de Equipamentos."
        es: "Códigos ABNT del sistema de clasificación de construcción en Brasil - NBR 15.965 - 2Q - Códigos de equipos."
        en: "ABNT codes of the construction classification system in Brazil - NBR 15.965 - 2Q - Equipment Codes."
      Códigos:
        código.abnt: "2Q"

    - Classe: NBR.3E
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: ABNT
        Niv4: NBR.Parte
      Definição:
        pt: "Códigos ABNT do sistema de classificação da construção no Brasil - NBR 15.965 - 3E - Códigos de Elementos da Construção."
        es: "Códigos ABNT del sistema de clasificación de construcción en Brasil - NBR 15.965 - 3E - Códigos de Elementos de Construcción."
        en: "ABNT codes of the construction classification system in Brazil - NBR 15.965 - 3E - Construction Element Codes."
      Códigos:
        código.abnt: "3E"

    - Classe: NBR.3R
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: ABNT
        Niv4: NBR.Parte
      Definição:
        pt: "Códigos ABNT do sistema de classificação da construção no Brasil - NBR 15.965 - 3R - Códigos de Recursos da Construção."
        es: "Códigos ABNT del sistema de clasificación de la construcción en Brasil - NBR 15.965 - 3R - Códigos de Recursos de Construcción."
        en: "ABNT codes of the construction classification system in Brazil - NBR 15.965 - 3R - Construction Resource Codes."
      Códigos:
        código.abnt: "3R"

    - Classe: NBR.4A
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: ABNT
        Niv4: NBR.Parte
      Definição:
        pt: "Códigos. ABNT do sistema de classificação da construção no Brasil - NBR 15.965 - 4A - Códigos de Ambientes."
        es: "Códigos. ABNT del sistema de clasificación de la construcción en Brasil - NBR 15.965 - 4A - Códigos Ambientales."
        en: "Codes. ABNT of the construction classification system in Brazil - NBR 15.965 - 4A - Environment Codes."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace : IfcRelSpaceBoundary : IfcSpaceType : IfcSpaceTypeEnum ]"
      Códigos:
        código.abnt: "4A"

    - Classe: NBR.4U
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: ABNT
        Niv4: NBR.Parte
      Definição:
        pt: "Códigos ABNT do sistema de classificação da construção no Brasil - NBR 15.965 - 4U - Códigos de Unidades Funcionais."
        es: "Códigos ABNT del sistema de clasificación de la construcción en Brasil - NBR 15.965 - 4U - Códigos de Unidad Funcional."
        en: "ABNT codes of the construction classification system in Brazil - NBR 15.965 - 4U - Functional Unit Codes."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcSpace : IfcRelSpaceBoundary : IfcSpaceType : IfcSpaceTypeEnum ]"
      Códigos:
        código.abnt: "4U"

    - Classe: NBR.5I
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: ABNT
        Niv4: NBR.Parte
      Definição:
        pt: "Códigos ABNT do sistema de classificação da construção no Brasil - NBR 15.965 - 5I - Códigos de Informação da Construção."
        es: "Códigos ABNT del sistema de clasificación de la construcción en Brasil - NBR 15.965 - 5I - Códigos de Información de la Construcción."
        en: "ABNT codes of the construction classification system in Brazil - NBR 15.965 - 5I - Construction Information Codes."
      Elementos:
        categoria.revit: "[ OST_Sheets : OST_TitleBlocks : OST_Revisions : OST_RevisionNumberingSequences ]"
        classe.ifc: "[ IfcAnnotation ]"
      Códigos:
        código.abnt: "5I"

    - Classe: SUS.Volume
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Caderno
        Niv4: SUS.Informação
      Definição:
        pt: "Volumes do Caderno SomaSUS. Sistema Único de Saúde no Brasil."
        es: "Volúmenes del Cuaderno SomaSUS. Sistema Unificado de Salud en Brasil."
        en: "Volumes of the SomaSUS Notebook. Unified Health System in Brazil."
      Elementos:
        categoria.revit: "[ OST_Sheets : OST_TitleBlocks : OST_Revisions : OST_RevisionNumberingSequences ]"
        classe.ifc: "[ IfcAnnotation ]"
      Códigos:
        código.abnt: "[ 5I.10.54.12.16 ]"

    - Classe: SUS.Area
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Ocupação
        Niv4: SUS.Ambientes
      Definição:
        pt: "Se refere a um ambiente não totalmente enclausurado do Sistema Único de Saúde no Brasil."
        es: "Se refiere a un entorno que no está completamente encerrado dentro del Sistema Único de Salud en Brasil."
        en: "It refers to an environment that is not entirely enclosed within the Unified Health System in Brazil."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPZone ]"
        classe.ifc: "[ IfcZone : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: SUS.Box
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Ocupação
        Niv4: SUS.Ambientes
      Definição:
        pt: "Se refere a um ambiente fechado e pequeno, normalmente para atender pacientes do Sistema Único de Saúde no Brasil."
        es: "Se refiere a un entorno cerrado y pequeño, normalmente destinado a atender a pacientes del Sistema Único de Salud en Brasil."
        en: "It refers to a closed and small environment, usually to serve patients from the Unified Health System in Brazil."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPZone ]"
        classe.ifc: "[ IfcZone : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: SUS.Consultório
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Ocupação
        Niv4: SUS.Ambientes
      Definição:
        pt: "Se refere a um ambiente de tipo consultório médico do Sistema Único de Saúde no Brasil."
        es: "Se refiere a un entorno tipo consulta médica del Sistema Único de Salud en Brasil."
        en: "It refers to a medical office-type environment of the Unified Health System in Brazil."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPZone ]"
        classe.ifc: "[ IfcZone : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: SUS.Enfermaria
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Ocupação
        Niv4: SUS.Ambientes
      Definição:
        pt: "Se refere a um ambiente equipado para cumprir funcões de enfermaria do Sistema Único de Saúde no Brasil."
        es: "Se refiere a un entorno equipado para desempeñar funciones de sala del Sistema Único de Salud en Brasil."
        en: "It refers to an environment equipped to perform ward functions of the Unified Health System in Brazil."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPZone ]"
        classe.ifc: "[ IfcZone : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: SUS.Laboratório
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Ocupação
        Niv4: SUS.Ambientes
      Definição:
        pt: "Se refere a um ambiente equipado para cumprir funcões laboratoriais do Sistema Único de Saúde no Brasil."
        es: "Se refiere a un entorno equipado para desempeñar funciones de laboratorio del Sistema Unificado de Salud en Brasil."
        en: "It refers to an environment equipped to perform laboratory functions of the Unified Health System in Brazil."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPZone ]"
        classe.ifc: "[ IfcZone : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: SUS.Piscina
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Ocupação
        Niv4: SUS.Ambientes
      Definição:
        pt: "Se refere a um ambiente fechado ou aberto para piscinas de tratamento médico do Sistema Único de Saúde no Brasil."
        es: "Se refiere a un entorno cerrado o abierto para las piscinas de tratamiento médico del Sistema Único de Salud en Brasil."
        en: "It refers to an enclosed or open environment for medical treatment pools of the Unified Health System in Brazil."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPZone ]"
        classe.ifc: "[ IfcZone : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: SUS.Posto
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Ocupação
        Niv4: SUS.Ambientes
      Definição:
        pt: "Se refere a um posto de enfermagem associado a uma enfermaria do Sistema Único de Saúde no Brasil."
        es: "Se refiere a un puesto de enfermería asociado a una sala del Sistema Único de Salud en Brasil."
        en: "It refers to a nursing post associated with a ward of the Unified Health System in Brazil."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPZone ]"
        classe.ifc: "[ IfcZone : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: SUS.Quarto
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Ocupação
        Niv4: SUS.Ambientes
      Definição:
        pt: "Se refere a um quarto de internação do Sistema Único de Saúde no Brasil."
        es: "Se refiere a una sala de hospitalización del Sistema Único de Salud en Brasil."
        en: "It refers to an inpatient room of the Unified Health System in Brazil."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPZone ]"
        classe.ifc: "[ IfcZone : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: SUS.Sala
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Ocupação
        Niv4: SUS.Ambientes
      Definição:
        pt: "Se refere a uma sala para funcionar como atendimento administrativo ou técnico do Sistema Único de Saúde no Brasil."
        es: "Se refiere a una sala destinada a servir como atención administrativa o técnica para el Sistema Unificado de Salud en Brasil."
        en: "It refers to a room intended to serve as administrative or technical care for the Unified Health System in Brazil."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPZone ]"
        classe.ifc: "[ IfcZone : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: SUS.Zoneamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Ocupação
        Niv4: SUS.Funcional
      Definição:
        pt: "Se refere a um zoneamento hospitalar definido do Sistema Único de Saúde no Brasil."
        es: "Se refiere a una zonificación hospitalaria definida por el Sistema Unificado de Salud en Brasil."
        en: "It refers to a hospital zoning defined by the Unified Health System in Brazil."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPZone ]"
        classe.ifc: "[ IfcZone : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: SUS.Unidade.Funcional
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Ocupação
        Niv4: SUS.Funcional
      Definição:
        pt: "São as Unidades funcionais hospitalares definidas no Sistema Único de Saúde do Brasil. "
        es: "Estas son las unidades hospitalarias funcionales definidas en el Sistema Unificado de Salud de Brasil."
        en: "These are the functional hospital units defined in the Unified Health System of Brazil."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPZone ]"
        classe.ifc: "[ IfcZone : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.74 ]"

    - Classe: SUS.Setor
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Ocupação
        Niv4: SUS.Funcional
      Definição:
        pt: "São os Setores hospitalares definidos pelo Sistema Único de Saúde do Brasil."
        es: "Estos son los sectores hospitalarios definidos por el Sistema Unificado de Salud de Brasil."
        en: "These are the hospital sectors defined by the Unified Health System of Brazil."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPZone ]"
        classe.ifc: "[ IfcZone : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.74 ]"

    - Classe: SUS.Robot
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Assistência.Médica
        Niv4: SUS.Equipamentos
      Definição:
        pt: "Equipamentos médicos robóticos usados nos hospitais do Sistema Único de Saúde do Brasil."
        es: "Equipamiento médico robótico utilizado en hospitales del Sistema Unificado de Salud de Brasil."
        en: "Robotic medical equipment used in hospitals of the Unified Health System of Brazil."
      Elementos:
        categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
        classe.ifc: "[ IfcMedicalDevice ]"
      Códigos:
        código.abnt: "[ 2C.74 ]"

    - Classe: SUS.Equipamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Assistência.Médica
        Niv4: SUS.Equipamentos
      Definição:
        pt: "Equipamentos médicos convencionais usados nos hospitais do Sistema Único de Saúde do Brasil."
        es: "Equipamiento médico convencional utilizado en hospitales del Sistema Único de Salud de Brasil."
        en: "Conventional medical equipment used in hospitals of the Unified Health System of Brazil."
      Elementos:
        categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
        classe.ifc: "[ IfcMedicalDevice ]"
      Códigos:
        código.abnt: "[ 2C.74 ]"

    - Classe: SUS.Dispositivo
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Assistência.Médica
        Niv4: SUS.Equipamentos
      Definição:
        pt: "Dispositivos médicos usados nos hospitais do Sistema Único de Saúde do Brasil."
        es: "Dispositivos médicos utilizados en hospitales del Sistema Unificado de Salud de Brasil."
        en: "Medical devices used in hospitals of the Unified Health System of Brazil."
      Elementos:
        categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
        classe.ifc: "[ IfcMedicalDevice ]"
      Códigos:
        código.abnt: "[ 2C.74 ]"

    - Classe: SUS.Instrumento
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Assistência.Médica
        Niv4: SUS.Equipamentos
      Definição:
        pt: "Instrumental médico utilizado nos hospitais do Sistema Único de Saúde do Brasil."
        es: "Instrumentos médicos utilizados en hospitales del Sistema Unificado de Salud de Brasil."
        en: "Medical instruments used in hospitals of the Unified Health System of Brazil."
      Elementos:
        categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
        classe.ifc: "[ IfcMedicalDevice ]"
      Códigos:
        código.abnt: "[ 2C.74 ]"

    - Classe: SUS.Mobília.de.Saúde
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Assistência.Médica
        Niv4: SUS.Equipamentos
      Definição:
        pt: "Mobiliário específico com função terapéutica para pacientes dos hospitais do Sistema Único de Saúde do Brasil."
        es: "Mobiliario específico con función terapéutica para pacientes en hospitales del Sistema Único de Salud de Brasil."
        en: "Specific furniture with therapeutic function for patients in hospitals of the Unified Health System of Brazil."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurniture ]"
      Códigos:
        código.abnt: "[ 2C.74 ]"

    - Classe: SUS.Mobília
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Assistência.Médica
        Niv4: SUS.Hotelaria
      Definição:
        pt: "Mobiliários comuns que não tem funcionalidade terapeútica usados nos hospitais do Sistema Único de Saúde do Brasil."
        es: "Mobiliario común que no tiene funcionalidad terapéutica utilizado en hospitales del Sistema Único de Salud de Brasil."
        en: "Common furniture that does not have therapeutic functionality used in hospitals of the Unified Health System of Brazil."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurniture ]"
      Códigos:
        código.abnt: "[ 2C.74 ]"

    - Classe: SUS.Rouparia
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Assistência.Médica
        Niv4: SUS.Hotelaria
      Definição:
        pt: "Roupa de cama usada em hospitais do Sistema Único de Saúde do Brasil."
        es: "Cama utilizada en hospitales del Sistema Unificado de Salud de Brasil."
        en: "Bedding used in hospitals of the Unified Health System of Brazil."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurniture ]"
      Códigos:
        código.abnt: "[ 2C.74 ]"

    - Classe: SUS.Alimentação
      Hierarquia:
        Niv1: Conceitos
        Niv2: SomaSUS
        Niv3: SUS.Assistência.Médica
        Niv4: SUS.Hotelaria
      Definição:
        pt: "Elementos para alimentação usados em hospitais do Sistema Único de Saúde do Brasil."
        es: "Elementos para alimentos utilizados en hospitales del Sistema Unificado de Salud Brasileño."
        en: "Elements for food used in hospitals of the Brazilian Unified Health System."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurniture ]"
      Códigos:
        código.abnt: "[ 2C.74 ]"

    - Classe: Continente
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Naturais
      Definição:
        pt: "Continente."
        es: "Continente."
        en: "Continent."

    - Classe: SubContinente
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Naturais
      Definição:
        pt: "SubContinente."
        es: "SubContinente."
        en: "SubContinent."

    - Classe: Bioma
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Naturais
      Definição:
        pt: "Região que define características da vida do ambiente natural."
        es: "Región que define las características de la vida en el entorno natural."
        en: "Region that defines characteristics of life in the natural environment."

    - Classe: País
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "País."
        es: "Country."
        en: "Country."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Nação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Nação"
        es: "Nación"
        en: "Nation"
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Região
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Região Geográfica do Brasil. do Brasil há 5 Regiões Geográficas principais."
        es: "Región geográfica de Brasil. de Brasil hay 5 regiones geográficas principales."
        en: "Geographical Region of Brazil. of Brazil there are 5 main Geographic Regions."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Região.Intermediária
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Região Geográfica Intermediária. Definidas pelo IBGE do Brasil há 133 Regiões Geográficas Intermediárias, de escala maior, são articuladas por capitais regionais ou grandes centros urbanos. Pensadas para organizar o território articulando as Regiões Geográficas Imediatas por meio de um polo de hierarquia superior diferenciado a partir dos fluxos de gestão privado e público e da existência de funções urbanas de maior complexidade."
        es: "Región Geográfica Intermedia. Definida por IBGE de Brasil, hay 133 Regiones Geográficas Intermedias, de mayor escala, articuladas por capitales regionales o grandes centros urbanos. Diseñadas para organizar el territorio articulando las Regiones Geográficas Inmediatas a través de un polo jerarquíco superior diferenciado basado en flujos de gestión privada y pública y en la existencia de funciones urbanas más complejas."
        en: "Intermediate Geographic Region. Defined by IBGE of Brazil, there are 133 Intermediate Geographic Regions, of larger scale, articulated by regional capitals or large urban centers. Designed to organize the territory by articulating the Immediate Geographic Regions through a differentiated higher hierarchy pole based on private and public management flows and the existence of more complex urban functions."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Região.Imediata
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Região Geográfica Imediata. Definidas pelo IBGE do Brasil há 510 Regiões Geográficas de escala menor, são articuladas por cidades médias e pequenas. É nesses centros que a população busca o que precisa no dia a dia: comprar produtos, procurar emprego, acessar serviços de saúde e educação e resolver questões em órgãos públicos, como INSS, Ministério do Trabalho e Justiça."
        es: "Región geográfica inmediata. Definida por IBGE do Brasil, hay 510 regiones geográficas de menor escala, organizadas por ciudades medianas y pequeñas. Es en estos centros donde la población busca lo que necesita en su vida diaria: comprar productos, buscar empleo, acceder a servicios de salud y educación, y resolver problemas con organismos públicos como el INSS, el Ministerio de Trabajo y Justicia."
        en: "Immediate Geographic Region. Defined by IBGE do Brasil, there are 510 smaller-scale Geographic Regions, which are organized by medium and small cities. It is in these centers that the population seeks what they need in daily life: buying products, looking for jobs, accessing health and education services, and solving issues with public agencies such as the INSS, Ministry of Labor, and Justice."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Estado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Estado."
        es: "Estado"
        en: "Status."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: UF
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Unidade Federativa do Brasil."
        es: "Unidad Federativa de Brasil"
        en: "Federative Unit of Brazil."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Província
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Província."
        es: "Provincia"
        en: "Province."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Capital
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Capital de um Estado do Brasil."
        es: "Capital"
        en: "Capital of a State of Brazil."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Capital.do.Sul
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Cidade Capital de um Estado localizado na região Sul do Brasil."
        es: "Ciudad capital de un Estado situado en la región sur de Brasil."
        en: "City Capital of a State located in the South region of Brazil."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Capital.do.Sudeste
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Cidade Capital de um Estado localizado na região Sudeste do Brasil."
        es: "Ciudad capital de un estado situado en la región sureste de Brasil."
        en: "City Capital of a State located in the Southeast region of Brazil."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Capital.do.Norte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Cidade Capital de um Estado localizado na região Norte do Brasil."
        es: "Ciudad capital de un Estado situado en la región norte de Brasil."
        en: "City Capital of a State located in the Northern region of Brazil."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Capital.do.Nordeste
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Cidade Capital de um Estado localizado na região Nordeste do Brasil."
        es: "Ciudad capital de un Estado situado en la región noreste de Brasil."
        en: "Capital City of a State located in the Northeast region of Brazil."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Capital.do.CentroOeste
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Cidade Capital de um Estado localizado na região Centro-Oeste do Brasil."
        es: "Ciudad capital de un Estado situado en la región centro-oeste de Brasil."
        en: "Capital City of a State located in the Central-West region of Brazil."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Cidade
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Cidade de Brasil."
        es: "Ciudad de Brasil."
        en: "City of Brazil."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Cidade.do.Sul
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Cidade localizada na região Sul do Brasil."
        es: "Ciudad situada en la región sur de Brasil."
        en: "City located in the South region of Brazil."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Cidade.do.Sudeste
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Cidade localizada na região Sudeste do Brasil."
        es: "Ciudad situada en la región sureste de Brasil."
        en: "City located in the Southeast region of Brazil."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Cidade.do.Norte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Cidade localizada na região Norte do Brasil."
        es: "Ciudad situada en la región norte de Brasil."
        en: "City located in the North region of Brazil."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Cidade.do.Nordeste
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Cidade localizada na região Nordeste do Brasil."
        es: "Ciudad situada en la región noreste de Brasil."
        en: "City located in the Northeast region of Brazil."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Cidade.do.CentroOeste
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Cidade localizada na região Centro-Oeste do Brasil."
        es: "Ciudad situada en la región centro-oeste de Brasil."
        en: "City located in the Central-West region of Brazil."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Metrópoli
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Metrópoli."
        es: "Metrópoli"
        en: "Metropolis."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Município
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Geográficas
        Niv4: Políticas
      Definição:
        pt: "Município."
        es: "Municipio"
        en: "Municipality."
      Elementos:
        classe.ifc: "[ IfcZone ]"

    - Classe: Região.Climática
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Térmicas
        Niv4: Bioclimáticas
      Definição:
        pt: "Região climática."
        es: "Region climática"
        en: "Climatic region."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Zona.Climática
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Térmicas
        Niv4: Bioclimáticas
      Definição:
        pt: "Zona climática."
        es: "Zona climática"
        en: "Climate zone."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Zona.Climática.Local
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Térmicas
        Niv4: Ilhas.de.Calor
      Definição:
        pt: "Zona climática local (ZCL) de acordo à metodologia de Stewart e Oke para qualificar ilhas de calor em áreas urbanas."
        es: "Zona climática local (ZCL) de acuerdo a la metodologia de Stewart y Oke para calificar islas de calor em areas urbanas"
        en: "Local climate zone (ZCL) according to the Stewart and Oke methodology to qualify heat islands in urban areas."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Estaca.de.Controle
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "Marcador de referência é referente de notação, localizado na faixa de domínio da rodovia, ferrovia ou outro sistema de transporte espaçados a distâncias uniformes."
        es: "Un marcador de referencia es un referente de notación, ubicado en el derecho de paso de una carretera, ferrocarril u otro sistema de transporte espaciado a distancias uniformes."
        en: "A reference marker is a notation reference, located in the right-of-way of a highway, railway, or other transportation system spaced at uniform distances."
      Elementos:
        classe.ifc: "[ IfcReferentSTATION ]"

    - Classe: Estação.de.Medição
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "Estação de medição."
        es: "Estación de medición."
        en: "Measurement station."
      Elementos:
        classe.ifc: "[ IfcReferentSUPERELEVATIONEVENT ]"

    - Classe: Largura.de.Pista
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "Tipo de evento que especifica a largura num local específico ao longo de um alinhamento de estrada."
        es: "Tipo de evento que especifica el ancho en una ubicación específica a lo largo de una alineación de carretera."
        en: "Event type that specifies the width at a specific location along a road alignment."
      Elementos:
        classe.ifc: "[ IfcGeographicElement ]"

    - Classe: Marco.de.Cruzamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "É a localização de uma interseção especificada pelo nome do referente. o local de intersecção das linhas de referência de ruas da intersecção. não é precisa ou determinística. "
        es: "Es la ubicación de una intersección especificada por el nombre del referente. La ubicación de intersección de las líneas de referencia de las calles de intersección. no es precisa ni determinista."
        en: "It is the location of an intersection specified by the referent name. The intersection location of the intersection street reference lines. is not precise or deterministic."
      Elementos:
        classe.ifc: "[ IfcReferentPOSITION ]"

    - Classe: Marco.de.Fronteira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "Representa onde um limite administrativo (cidade ou estado) ou de manutenção (empresas ou regionais diferentes) cruza o elemento linear (trilhos ou estradas) que está sendo medido. "
        es: "Representa donde un límite administrativo (municipal o estatal) o de mantenimiento (diferentes empresas o regional) cruza el elemento lineal (ferrocarriles o carreteras) que se está midiendo."
        en: "Represents where an administrative (city or state) or maintenance (different companies or regional) boundary crosses the linear element (rails or roads) being measured."
      Elementos:
        classe.ifc: "[ IfcReferentINTERSECTION ]"

    - Classe: Marco.de.Localização
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "Usado para descrever completamente uma localização referenciada linearmente, dada pelo elemento line."
        es: "Se utiliza para describir completamente una ubicación referenciada linealmente, dada por el elemento de línea."
        en: "Used to fully describe a linearly referenced location, given by the line element."
      Elementos:
        classe.ifc: "[ IfcReferentKILOPOINT ]"

    - Classe: Marco.de.Milha
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "Ponto de referencia localizado a cada milha terrestre (1.609,3 m)."
        es: "Punto de referencia situado en cada milla terrestre (1.609,3 m)."
        en: "Reference point located at every land mile (1,609.3 m)."
      Elementos:
        classe.ifc: "[ IfcReferentREFERENCEMARKER ]"

    - Classe: Marco.Geográfico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "A referência é a localização de um ponto de referência físico visível no campo."
        es: "La referencia es la ubicación de un punto de referencia físico visible en el campo."
        en: "Reference is the location of a visible physical reference point in the field."
      Elementos:
        classe.ifc: "[ IfcReferentMILEPOINT ]"

    - Classe: Marco.Quilométrico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "Ponto de referencia localizado a cada quilômetro (1.000 m)."
        es: "Punto de referencia ubicado cada kilómetro (1.000 m)."
        en: "Reference point located every kilometer (1,000 m)."
      Elementos:
        classe.ifc: "[ IfcReferentLANDMARK ]"

    - Classe: Marco.Referencial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "Define uma posição num deslocamento específico ao longo de uma curva de alinhamento."
        es: "Establece una posición en un desplazamiento específico a lo largo de una curva de alineación."
        en: "Sets a position at a specific offset along an alignment curve."
      Elementos:
        classe.ifc: "[ IfcReferentBOUNDARY ]"

    - Classe: Superelevação 
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Demarcadas
        Niv4: Marcos
      Definição:
        pt: "Especifica a superelevação (inclinação transversal) num local específico ao longo de um alinhamento de estrada, e o tipo de transição do local anterior. "
        es: "Especifica la elevación superior (pendiente transversal) en una ubicación específica a lo largo de una alineación de carretera y el tipo de transición desde la ubicación anterior."
        en: "Specifies the superelevation (cross slope) at a specific location along a road alignment, and the type of transition from the previous location."
      Elementos:
        classe.ifc: "[ IfcReferentWIDTHEVENT ]"

    - Classe: Geo.CRS
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Localizações
        Niv4: Posição.GEO
      Definição:
        pt: "Especifica a posição geográfica do projeto. Usada para localizar no sistema Lat-Long-Alt (Adicionada para usar com IFC4 em diante)."
        es: "Especifica la posición geográfica del proyecto. Se utiliza para localizar en el sistema Lat-Long-Alt (Añadido para su uso con IFC4 y versiones posteriores)."
        en: "Specifies the geographic position of the project. Used to locate in the Lat-Long-Alt system (Added for use with IFC4 and later)."
      Elementos:
        classe.ifc: "[ IfcCoordinateOperation : IfcProjectedCRS : IfcMapConversion ]"

    - Classe: Geo.Altitude
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Localizações
        Niv4: Posição.GEO
      Definição:
        pt: "Especifica a Altitude do projeto."
        es: "Especifica la altitud del proyecto."
        en: "Specifies the Altitude of the project."
      Elementos:
        classe.ifc: "[ IfcCoordinateOperation : IfcProjectedCRS : IfcMapConversion ]"

    - Classe: Geo.Latitude
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Localizações
        Niv4: Posição.GEO
      Definição:
        pt: "Especifica a Latitude do projeto."
        es: "Especifica la latitud del proyecto."
        en: "Specifies the Latitude of the project."
      Elementos:
        classe.ifc: "[ IfcCoordinateOperation : IfcProjectedCRS : IfcMapConversion ]"

    - Classe: Geo.Longitude
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Localizações
        Niv4: Posição.GEO
      Definição:
        pt: "Especifica a Longitude do projeto."
        es: "Especifica la duración del proyecto."
        en: "Specifies the project length."
      Elementos:
        classe.ifc: "[ IfcCoordinateOperation : IfcProjectedCRS : IfcMapConversion ]"

    - Classe: Geo.Eixo.Este
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Localizações
        Niv4: Posição.GEO
      Definição:
        pt: "Especifica a coordenada geográfica em UTM sobre o eixo Leste (Corresponde à direção da Longitude E-W)."
        es: "Especifica la coordenada geográfica en UTM sobre el eje Este (corresponde a la dirección de la longitud Este-O)."
        en: "Specifies the geographic coordinate in UTM over the East axis (Corresponds to the direction of Longitude E-W)."
      Elementos:
        classe.ifc: "[ IfcCoordinateOperation : IfcProjectedCRS : IfcMapConversion ]"

    - Classe: Geo.Eixo.Norte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Localizações
        Niv4: Posição.GEO
      Definição:
        pt: "Especifica a coordenada geográfica em UTM sobre o eixo Norte (Corresponde à direção da Latitude N-S)."
        es: "Especifica la coordenada geográfica en UTM sobre el eje norte (corresponde a la dirección de la latitud N-S)."
        en: "Specifies the geographic coordinate in UTM over the North axis (Corresponds to the direction of N-S Latitude)."
      Elementos:
        classe.ifc: "[ IfcCoordinateOperation : IfcProjectedCRS : IfcMapConversion ]"

    - Classe: Geo.Orientação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fronteiras
        Niv3: Localizações
        Niv4: Posição.GEO
      Definição:
        pt: "Especifica a orientação do projeto em relação ao Norte."
        es: "Especifica la orientación del proyecto respecto al Norte."
        en: "Specifies the orientation of the project relative to North."
      Elementos:
        classe.ifc: "[ IfcCoordinateOperation : IfcProjectedCRS : IfcMapConversion ]"

    - Classe: Area.de.Planejamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: Planejamento.Urbano
        Niv4: Zonificações
      Definição:
        pt: "Area de Planejamento (AP). É uma macrodivisão geográfica do município que orienta ações de planejamento urbano (desenvolvimento urbano a médio e longo prazo)."
        es: "Área de Planificación (AP). Es una macrodivisión geográfica del municipio que guía las acciones de planificación urbana (desarrollo urbano a medio y largo plazo)."
        en: "Planning Area (AP). It is a geographic macrodivision of the municipality that guides urban planning actions (urban development in the medium and long term)."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Região.Administrativa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: Planejamento.Urbano
        Niv4: Zonificações
      Definição:
        pt: "Região Administrativa (RA). É uma subdivisão territorial intermediária (menor que uma Área de Planejamento e maior que um bairro) voltada para a gestão local e a execução de serviços públicos."
        es: "Región Administrativa (RA). Es una subdivisión territorial intermedia (más pequeña que un Área de Planificación y más grande que un barrio) centrada en la gestión local y la ejecución de servicios públicos."
        en: "Administrative Region (RA). It is an intermediate territorial subdivision (smaller than a Planning Area and larger than a neighborhood) focused on local management and the execution of public services."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Area.de.Interesse.Especial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: Planejamento.Urbano
        Niv4: Zonificações
      Definição:
        pt: "Área de Interesse Especial (AIE). É uma delimitação territorial específica criada por lei dentro do zoneamento da cidade para receber regras urbanísticas diferenciadas."
        es: "Zona de Interés Especial (AIE). Es una delimitación territorial específica creada por ley dentro de la zonificación de la ciudad para recibir normas diferenciadas de planificación urbana."
        en: "Special Interest Area (AIE). It is a specific territorial delimitation created by law within the city's zoning to receive differentiated urban planning rules."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Area.Restringida
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: Planejamento.Urbano
        Niv4: Zonificações
      Definição:
        pt: "Área urbana com restrições de ocupação."
        es: "Zona urbana con restricciones de ocupación."
        en: "Urban area with occupancy restrictions."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Zona
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: Planejamento.Urbano
        Niv4: Zonificações
      Definição:
        pt: "Zonas da cidade de Rio de Janeiro. O zoneamento divide as macrozonas em Zonas e Subzonas para determinar o que pode ser construído em cada terreno."
        es: "Zonas de la ciudad de Río de Janeiro. La zonificación divide las macrozonas en zonas y subzonas para determinar qué se puede construir en cada parcela."
        en: "Zones of the city of Rio de Janeiro. Zoning divides macrozones into Zones and Subzones to determine what can be built on each plot."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Bairro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: Planejamento.Urbano
        Niv4: Zonificações
      Definição:
        pt: "Bairro da cidade."
        es: "Barrio urbano."
        en: "City neighborhood."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Zona.de.Uso
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: Planejamento.Urbano
        Niv4: Zonificações
      Definição:
        pt: "Zona de uso do zoneamento municipal da cidade de Rio de Janeiro."
        es: "Uso de la zona de zonificación municipal de la ciudad de Río de Janeiro."
        en: "Use zone of the municipal zoning of the city of Rio de Janeiro."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcZone ]"

    - Classe: Macrozona
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: Planejamento.Urbano
        Niv4: Zonificações
      Definição:
        pt: "Macrozona da cidade corresponde ao Macrozoneamento com diretrizes estratégicas de crescimento urbano."
        es: "La macrozona de la ciudad corresponde a la Macrozonación con directrices estratégicas para el crecimiento urbano."
        en: "The city's macrozone corresponds to the Macrozonation with strategic guidelines for urban growth."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcKerb ]"

    - Classe: Quadra
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: Planejamento.Urbano
        Niv4: Frações
      Definição:
        pt: "Quadra de um bairro. Unidade urbana delimitada por vias de acesso."
        es: "Bloque de barrio. Unidad urbana delimitada por vías de acceso."
        en: "Block of a neighborhood. Urban unit delimited by access roads."
      Elementos:
        categoria.revit: "[ OST_SiteProperty : OST_SitePropertyLineSegment : OST_Floors ]"
        classe.ifc: "[ IfcSite : IfcVirtualElement : IfcKerb ]"

    - Classe: Gleba
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: Planejamento.Urbano
        Niv4: Frações
      Definição:
        pt: "Terreno amplo que ainda não foi loteado."
        es: "Grandes terrenos que aún no han sido subdivididos."
        en: "Large land that has not yet been subdivided."
      Elementos:
        categoria.revit: "[ OST_SiteProperty : OST_SitePropertyLineSegment : OST_Floors ]"
        classe.ifc: "[ IfcSite : IfcVirtualElement : IfcKerb ]"

    - Classe: Loteamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: Planejamento.Urbano
        Niv4: Frações
      Definição:
        pt: "Loteamento urbano."
        es: "Subdivisión urbana."
        en: "Urban subdivision."
      Elementos:
        categoria.revit: "[ OST_SiteProperty : OST_SitePropertyLineSegment : OST_Floors ]"
        classe.ifc: "[ IfcSite : IfcVirtualElement : IfcKerb ]"

    - Classe: Parcela
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: Planejamento.Urbano
        Niv4: Frações
      Definição:
        pt: "Parcela urbana."
        es: "Parcela urbana."
        en: "Urban plot."
      Elementos:
        categoria.revit: "[ OST_SiteProperty : OST_SitePropertyLineSegment : OST_Floors ]"
        classe.ifc: "[ IfcSite : IfcVirtualElement : IfcKerb ]"

    - Classe: Lote
      Hierarquia:
        Niv1: Conceitos
        Niv2: Urbanísticos
        Niv3: Planejamento.Urbano
        Niv4: Frações
      Definição:
        pt: "Lote urbano."
        es: "Terreno urbano."
        en: "Urban lot."
      Elementos:
        categoria.revit: "[ OST_SiteProperty : OST_SitePropertyLineSegment : OST_Floors ]"
        classe.ifc: "[ IfcSite : IfcVirtualElement : IfcKerb ]"

    - Classe: Prédio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Prediais
        Niv4: Construídas
      Definição:
        pt: "Prédio."
        es: "Edificio."
        en: "Building."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Mass ]"
        classe.ifc: "[ IfcBuilding : IfcZone ]"

    - Classe: Bloco.Edificado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Prediais
        Niv4: Construídas
      Definição:
        pt: "Bloco predial edificado."
        es: "Bloque o ala de un edificio."
        en: "Built building block."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Mass ]"
        classe.ifc: "[ IfcBuilding : IfcZone ]"

    - Classe: Edifício
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Prediais
        Niv4: Construídas
      Definição:
        pt: "Edifício."
        es: "Edificio."
        en: "Building."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Mass ]"
        classe.ifc: "[ IfcBuilding : IfcZone ]"

    - Classe: Casa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Prediais
        Niv4: Construídas
      Definição:
        pt: "Casa."
        es: "Hogar."
        en: "Home."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Mass ]"
        classe.ifc: "[ IfcBuilding : IfcZone ]"

    - Classe: HIS
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Prediais
        Niv4: Construídas
      Definição:
        pt: "Habitação de Interesse Social."
        es: "Vivienda de interés social."
        en: "Social Interest Housing."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Mass ]"
        classe.ifc: "[ IfcBuilding : IfcZone ]"

    - Classe: Galpão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Prediais
        Niv4: Construídas
      Definição:
        pt: "Galpão."
        es: "Almacén."
        en: "Warehouse."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Mass ]"
        classe.ifc: "[ IfcBuilding : IfcZone ]"

    - Classe: Edícula
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Prediais
        Niv4: Construídas
      Definição:
        pt: "Edícula."
        es: "Edificio exterior."
        en: "Outbuilding."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Mass ]"
        classe.ifc: "[ IfcBuilding : IfcZone ]"

    - Classe: Unidade
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Funcionais
        Niv4: Organizativas
      Definição:
        pt: "Unidade."
        es: "Unidad."
        en: "Unit."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms ]"
        classe.ifc: "[ IfcSpace ]"

    - Classe: Setor.Urbano
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Funcionais
        Niv4: Organizativas
      Definição:
        pt: "Setor."
        es: "Sector."
        en: "Sector."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms ]"
        classe.ifc: "[ IfcSpace ]"

    - Classe: Divisão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Funcionais
        Niv4: Organizativas
      Definição:
        pt: "Divisão."
        es: "División."
        en: "Division."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms ]"
        classe.ifc: "[ IfcSpace ]"

    - Classe: Departamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Funcionais
        Niv4: Organizativas
      Definição:
        pt: "Departamento"
        es: "Departamento"
        en: "Department"
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms ]"
        classe.ifc: "[ IfcSpace ]"

    - Classe: Ambiente
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Funcionais
        Niv4: Distribuição
      Definição:
        pt: "Ambiente."
        es: "Medio ambiente."
        en: "Environment."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms ]"
        classe.ifc: "[ IfcSpace ]"

    - Classe: Apartamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Funcionais
        Niv4: Distribuição
      Definição:
        pt: "Apartamento"
        es: "Apartamento"
        en: "Apartment"
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms ]"
        classe.ifc: "[ IfcSpace ]"

    - Classe: Núcleo.de.Circulação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Funcionais
        Niv4: Distribuição
      Definição:
        pt: "Núcleo de Circulação."
        es: "Centro de Circulación."
        en: "Circulation Center."
      Elementos:
        categoria.revit: "[ OST_Areas : OST_Rooms ]"
        classe.ifc: "[ IfcSpace ]"

    - Classe: Hospital.Federal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Saúde
      Definição:
        pt: "Hospital Nacional."
        es: "Hospital Nacional."
        en: "National Hospital."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuilding ]"

    - Classe: Hospital.Estadual
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Saúde
      Definição:
        pt: "Hospital Estadual."
        es: "Hospital Estatal."
        en: "State Hospital."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuilding ]"

    - Classe: Hospital.Municipal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Saúde
      Definição:
        pt: "Hospital Municipal."
        es: "Hospital Municipal."
        en: "Municipal Hospital."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuilding ]"

    - Classe: UBS
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Saúde
      Definição:
        pt: "UBS Unidade Básica de Saúde. Atenção primária e preventiva de saúde ofereciada pelo SUS."
        es: "Unidad Básica de Salud UBS. Atención primaria y preventiva de salud proporcionada por SUS."
        en: "UBS Basic Health Unit. Primary and preventive health care provided by SUS."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuilding ]"

    - Classe: UPA
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Saúde
      Definição:
        pt: "UPA Unidade de Pronto Atendimento de Saúde. Urgências e emergências 24x7."
        es: "Unidad de Atención de Emergencias de UPA Health. Urgencias y emergencias 24/7."
        en: "UPA Health Emergency Care Unit. Urgencies and emergencies 24x7."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuilding ]"

    - Classe: Universidade.Federal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Educacionais
      Definição:
        pt: "Universidade Federal."
        es: "Universidad Federal."
        en: "Federal University."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuilding ]"

    - Classe: Universidade.Estadual
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Educacionais
      Definição:
        pt: "Universidade Estadual."
        es: "Universidad Estatal."
        en: "State University."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuilding ]"

    - Classe: Escola.Estadual
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Educacionais
      Definição:
        pt: "Escola Estadual."
        es: "Escuela estatal."
        en: "State School."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuilding ]"

    - Classe: Escola.Municipal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Educacionais
      Definição:
        pt: "Escola Municipal."
        es: "Escuela Municipal."
        en: "Municipal School."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuilding ]"

    - Classe: Colégio.de.Aplicação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Educacionais
      Definição:
        pt: "Os colégios de aplicação são instituições de ensino vinculadas a universidades, com a missão de integrar teoria e prática na formação de alunos e professores."
        es: "Los colegios de aplicación son instituciones educativas vinculadas a universidades, cuya misión es integrar teoría y práctica en la formación de estudiantes y profesores."
        en: "Application colleges are educational institutions linked to universities, with the mission of integrating theory and practice in the training of students and teachers."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuilding ]"

    - Classe: Instituiçao.de.Ensino.Militar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: Educacionais
      Definição:
        pt: "As instituições de ensino militar abrangem colegios militares de educação fundamental e média como as escolas de ensino profissional das Forças Armadas."
        es: "Las instituciones educativas militares incluyen escuelas militares de primaria y secundaria, como las escuelas vocacionales de las Fuerzas Armadas."
        en: "Military educational institutions include military elementary and secondary schools such as the Armed Forces vocational schools."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuilding ]"

    - Classe: Estação.Meteorológica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: INMET
      Definição:
        pt: "Estação Meteorológica gerenciada pelo Instituto Nacional de Meteorologia (INMET) dependente do Ministério de Agricultura e Pecuária."
        es: "Estación Meteorológica gestionada por el Instituto Nacional de Meteorología (INMET), dependiente del Ministerio de Agricultura y Ganadería."
        en: "Meteorological Station managed by the National Institute of Meteorology (INMET), dependent on the Ministry of Agriculture and Livestock."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcGeographicElement ]"

    - Classe: Estação.Meteorológica.Automática
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: INMET
      Definição:
        pt: "Estação Meteorológica automática gerenciada pelo Instituto Nacional de Meteorologia (INMET) dependente do Ministério de Agricultura e Pecuária."
        es: "Estación Meteorológica Automática gestionada por el Instituto Nacional de Meteorología (INMET), dependiente del Ministerio de Agricultura y Ganadería."
        en: "Automatic Meteorological Station managed by the National Institute of Meteorology (INMET), dependent on the Ministry of Agriculture and Livestock."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcGeographicElement ]"

    - Classe: Estação.Meteorológica.Convencional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: INMET
      Definição:
        pt: "Estação Meteorológica convencional gerenciada pelo Instituto Nacional de Meteorologia (INMET) dependente do Ministério de Agricultura e Pecuária."
        es: "Estación Meteorológica Convencional gestionada por el Instituto Nacional de Meteorología (INMET) bajo el Ministerio de Agricultura y Ganadería."
        en: "Conventional Meteorological Station managed by the National Institute of Meteorology (INMET) under the Ministry of Agriculture and Livestock."
      Elementos:
        categoria.revit: "[ OST_SpecialityEquipment ]"
        classe.ifc: "[ IfcGeographicElement ]"

    - Classe: Area.Densa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: IBGE
      Definição:
        pt: "Indice do IBGE - Quantidade de habitantes por quilômetro quadrado medida pelo Instituto Brasileiro de Geografia e Estatística."
        es: "Índice IBGE - Número de habitantes por kilómetro cuadrado medido por el Instituto Brasileño de Geografía y Estadística."
        en: "IBGE index - Number of inhabitants per square kilometer measured by the Brazilian Institute of Geography and Statistics."

    - Classe: Area.Pouco.Densa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: IBGE
      Definição:
        pt: "Indice do IBGE - Quantidade de habitantes por quilômetro quadrado medida pelo Instituto Brasileiro de Geografia e Estatística."
        es: "Índice IBGE - Número de habitantes por kilómetro cuadrado medido por el Instituto Brasileño de Geografía y Estadística."
        en: "IBGE index - Number of inhabitants per square kilometer measured by the Brazilian Institute of Geography and Statistics."

    - Classe: IDU
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: IBGE
      Definição:
        pt: "Indice do IBGE - IDU (Indice de Desenvolvimento Urbano) avalia a qualidade de vida e acesso a serviços urbanos medido pelo Instituto Brasileiro de Geografia e Estatística."
        es: "Índice IBGE - IDU (Índice de Desarrollo Urbano) evalúa la calidad de vida y el acceso a los servicios urbanos medidos por el Instituto Brasileño de Geografía y Estadística."
        en: "IBGE Index - IDU (Urban Development Index) assesses quality of life and access to urban services measured by the Brazilian Institute of Geography and Statistics."

    - Classe: Taxa.Urbanização
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: IBGE
      Definição:
        pt: "Indice do IBGE - Proporção entre população urbana e rural medida pelo Instituto Brasileiro de Geografia e Estatística."
        es: "Índice IBGE - Proporción entre población urbana y rural medida por el Instituto Brasileño de Geografía y Estadística."
        en: "IBGE index - Proportion between urban and rural population measured by the Brazilian Institute of Geography and Statistics."

    - Classe: Expansão.Urbana
      Hierarquia:
        Niv1: Conceitos
        Niv2: Institucionais
        Niv3: Serviços.Públicos
        Niv4: IBGE
      Definição:
        pt: "Indice do IBGE - Medida de crescimento físico das cidades estabelecida pelo Instituto Brasileiro de Geografia e Estatística."
        es: "Índice IBGE - Medida del crecimiento físico de las ciudades establecida por el Instituto Brasileño de Geografía y Estadística."
        en: "IBGE index - Measure of physical growth of cities established by the Brazilian Institute of Geography and Statistics."

    - Classe: Macro.Auxiliar
      Hierarquia:
        Niv1: API
        Niv2: API.Textuais
        Niv3: API.Macros
        Niv4: API.Macro
      Definição:
        pt: "Classe que define uma Função Auxiliar (helper) numa aplicação codificada textualmente."
        es: "Clase que define una Función Auxiliar en una aplicación codificada en texto."
        en: "Class that defines a Helper Function in a text-coded application."

    - Classe: Macro.Global
      Hierarquia:
        Niv1: API
        Niv2: API.Textuais
        Niv3: API.Macros
        Niv4: API.Macro
      Definição:
        pt: "Classe que define uma Função Global numa aplicação codificada textualmente."
        es: "Clase que define una Función Global en una aplicación codificada en texto."
        en: "Class that defines a Global Function in a text-encoded application."

    - Classe: Macro.Local
      Hierarquia:
        Niv1: API
        Niv2: API.Textuais
        Niv3: API.Macros
        Niv4: API.Macro
      Definição:
        pt: "Classe que define uma Função Local numa aplicação codificada textualmente."
        es: "Clase que define una Función Local en una aplicación codificada en texto."
        en: "Class that defines a Local Function in a text-encoded application."

    - Classe: Método.de.Filtragem
      Hierarquia:
        Niv1: API
        Niv2: API.Textuais
        Niv3: API.Métodos
        Niv4: API.Método
      Definição:
        pt: "Classe que define um método que serve para filtrar objetos numa aplicação."
        es: "Clase que define un método utilizado para filtrar objetos en una aplicación."
        en: "Class that defines a method used to filter objects in an application."

    - Classe: Método.de.Seleção
      Hierarquia:
        Niv1: API
        Niv2: API.Textuais
        Niv3: API.Métodos
        Niv4: API.Método
      Definição:
        pt: "Classe que define um método que serve para selecionar objetos numa aplicação."
        es: "Clase que define un método utilizado para seleccionar objetos en una aplicación."
        en: "Class that defines a method used to select objects in an application."

    - Classe: Método.de.Modelagem
      Hierarquia:
        Niv1: API
        Niv2: API.Textuais
        Niv3: API.Métodos
        Niv4: API.Método
      Definição:
        pt: "Classe que define um método que serve para modelar objetos numa aplicação."
        es: "Clase que define un método utilizado para modelar objetos en una aplicación."
        en: "Class that defines a method used to model objects in an application."

    - Classe: Método.de.Geometria
      Hierarquia:
        Niv1: API
        Niv2: API.Textuais
        Niv3: API.Métodos
        Niv4: API.Método
      Definição:
        pt: "Classe que define um método que serve para definir a geometria dos objetos numa aplicação."
        es: "Clase que define un método utilizado para definir la geometría de objetos en una aplicación."
        en: "Class that defines a method used to define the geometry of objects in an application."

    - Classe: Função.de.Código
      Hierarquia:
        Niv1: API
        Niv2: API.Visuais
        Niv3: API.Métodos.Visuais
        Niv4: API.Método.Visual
      Definição:
        pt: "Classe que define um método visual em formato funcional."
        es: "Clase que define un método visual en formato funcional."
        en: "Class that defines a visual method in functional format."

    - Classe: Bloco.de.Código
      Hierarquia:
        Niv1: API
        Niv2: API.Visuais
        Niv3: API.Métodos.Visuais
        Niv4: API.Método.Visual
      Definição:
        pt: "Classe que define um método visual em um bloco de código."
        es: "Clase que define un método visual en un bloque de código."
        en: "Class that defines a visual method in a code block."

    - Classe: Requer.Dimensão
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Formais
        Niv4: Especificação.Dimensional
      Definição:
        pt: "Declara especificações dimensionais dos elementos."
        es: "Declara especificaciones dimensionales de los elementos."
        en: "Declare dimensional specifications of the elements."

    - Classe: Requer.Sítio
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Funcionais
        Niv4: Especificação.Espacial
      Definição:
        pt: "Declara especificações de Situação."
        es: "Declara las especificaciones del sitio."
        en: "Declare Site Specifications."

    - Classe: Requer.Edifício
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Funcionais
        Niv4: Especificação.Espacial
      Definição:
        pt: "Declara especificações gerais para o Edifício"
        es: "Declara las especificaciones de construcción"
        en: "Declare Building Specifications"

    - Classe: Requer.Bloco
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Funcionais
        Niv4: Especificação.Espacial
      Definição:
        pt: "Declara especificações de Bloco."
        es: "Declara las especificaciones del bloque."
        en: "Declare Block specifications."

    - Classe: Requer.Zona
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Funcionais
        Niv4: Especificação.Espacial
      Definição:
        pt: "Declara especificações de Zona."
        es: "Declara las especificaciones de la zona."
        en: "Declare Zone specifications."
      Elementos:
        categoria.revit: "[ OST_MEPZone ]"
        classe.ifc: "[ IfcSpace ]"

    - Classe: Requer.Andar
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Funcionais
        Niv4: Especificação.Espacial
      Definição:
        pt: "Declara especificações gerais para o Andar."
        es: "Declara las especificaciones del suelo."
        en: "Declare Floor specifications."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.07 ]"

    - Classe: Requer.Ambiente
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Funcionais
        Niv4: Especificação.Espacial
      Definição:
        pt: "Declara especificações de Ambiente."
        es: "Declara las especificaciones de los espacios."
        en: "Declare Environment specifications."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: Requer.Parede
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Materiais
        Niv4: Especificação.Alvenarias
      Definição:
        pt: "Declara especificações de Paredes."
        es: "Declara las especificaciones de los muros."
        en: "Declare the specifications of the walls."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Requer.Porta
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Materiais
        Niv4: Especificação.Esquadrias
      Definição:
        pt: "Declara especificações de Portas."
        es: "Declara las especificaciones de las puertas."
        en: "Declare the specifications of the doors."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"

    - Classe: Requer.Janela
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Materiais
        Niv4: Especificação.Esquadrias
      Definição:
        pt: "Declara especificações de Janelas."
        es: "Declara las especificaciones de las ventanas."
        en: "Declare the specifications of the windows."
      Elementos:
        categoria.revit: "[ OST_Windows ]"
        classe.ifc: "[ IfcWindow ]"

    - Classe: Requer.Material
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Materiais
        Niv4: Especificação.Material
      Definição:
        pt: "Declara especificações de Materiais."
        es: "Declara las especificaciones de materiales."
        en: "Declare material specifications."
      Elementos:
        categoria.revit: "[ OST_Materials ]"
        classe.ifc: "[ IfcMaterial ]"

    - Classe: Requer.Térmica
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Materiais
        Niv4: Especificação.Térmicas
      Definição:
        pt: "Declara especificações relativas a eficiência térmica."
        es: "Declara especificaciones de eficiencia térmica."
        en: "Declare specifications for thermal efficiency."

    - Classe: Requer.Acústica
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Materiais
        Niv4: Especificação.Acústicas
      Definição:
        pt: "Declara especificações relativas a eficiência acústica."
        es: "Declara especificaciones relacionadas con la eficiencia acústica."
        en: "Declare specifications relating to acoustic efficiency."

    - Classe: Requer.Resistência
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Materiais
        Niv4: Especificação.Estrutural
      Definição:
        pt: "Declara especificações estruturais dos elementos."
        es: "Declara las especificaciones estructurales de los elementos."
        en: "Declare structural specifications of the elements."

    - Classe: Requer.Incêndio
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Materiais
        Niv4: Especificação.Bombeiros
      Definição:
        pt: "Declara especificações de combate a incêndio para atender ao Corpo de Bombeiros."
        es: "Declara especificaciones de extinción de incendios para satisfacer las necesidades del Departamento de Bomberos."
        en: "Declare fire-fighting specifications to meet the needs of the Fire Department."

    - Classe: Requer.Opcional
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Materiais
        Niv4: Especificação.Alternativa
      Definição:
        pt: "Declara especificações de elementos opcionais do projeto. (ids.cardinalidade.min = '0' ids.cardinalidade.max = 'unbounded')"
        es: "Declara especificaciones de elementos opcionales del proyecto. (ids.cardinalidade.min = '0' ids.cardinalidade.max = 'unbounded')"
        en: "Declare specifications for optional elements used in the project. (ids.cardinalidade.min = '0' ids.cardinalidade.max = 'unbounded')"

    - Classe: Requer.Material.Proibido
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Proibidas
        Niv4: Especificação.Proibidos
      Definição:
        pt: "Declara especificações de elementos que não devem ser utilizados no projeto. (ids.cardinalidade.min = '0' ids.cardinalidade.max = '0')"
        es: "Declara especificaciones de elementos que no deben ser utilizados em el proyecto. (ids.cardinalidade.min = '0' ids.cardinalidade.max = '0')"
        en: "Declare specifications for elements that should not be used in the project. (ids.cardinalidade.min = '0' ids.cardinalidade.max = '0')"

    - Classe: Requer.NãoUsar
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Proibidas
        Niv4: Especificação.Proibidos
      Definição:
        pt: "Declara especificações de elementos que não devem ser utilizados no projeto. (ids.cardinalidade.min = '0' ids.cardinalidade.max = '0')"
        es: "Declara especificaciones de elementos que no deben ser utilizados em el proyecto. (ids.cardinalidade.min = '0' ids.cardinalidade.max = '0')"
        en: "Declare specifications for elements that should not be used in the project. (ids.cardinalidade.min = '0' ids.cardinalidade.max = '0')"

    - Classe: BIMBR.Requer
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: BIMBR.Especificações
        Niv4: BIMBR.Especificação
      Definição:
        pt: "Declara que é um requisito correspondente à definição da Estratégia Nacional BIM BR."
        es: "Declara que es un requisito correspondiente a la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a requirement corresponding to the definition of the National BIM BR Strategy."

    - Classe: BIMBR.Código
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: BIMBR.Especificações
        Niv4: BIMBR.Especificação
      Definição:
        pt: "Declara que é um código catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un código catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a Code in the definition of the National BIM BR Strategy."

    - Classe: BIMBR.Aplicar
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: BIMBR.Especificações
        Niv4: BIMBR.Especificação
      Definição:
        pt: "Declara que é uma condicção de aplicação do requisito correspondente à definição da Estratégia Nacional BIM BR."
        es: "Declara que es una condición para aplicar el requisito correspondiente a la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a condition for applying the requirement corresponding to the definition of the National BIM BR Strategy."

    - Classe: BIMBR.Anexo
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: BIMBR.Especificações
        Niv4: BIMBR.Especificação
      Definição:
        pt: "Declara que é um Anexo catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un Anexo catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is an Annex cataloged in the definition of the National BIM BR Strategy."

    - Classe: BIMBR.Fase
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: BIMBR.Especificações
        Niv4: BIMBR.Especificação
      Definição:
        pt: "Declara que é uma Fase catalogada na definição da Estratégia Nacional BIM BR."
        es: "Declara que es una fase catalogada en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a Phase cataloged in the definition of the National BIM BR Strategy."
      Códigos:
        código.abnt: "[ 1F ]"

    - Classe: BIMBR.Modificador
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: BIMBR.Especificações
        Niv4: BIMBR.Especificação
      Definição:
        pt: "Declara que é um Modificador catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un modificador catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a Modifier cataloged in the definition of the National BIM BR Strategy."

    - Classe: BIMBR.Objeto
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: BIMBR.Especificações
        Niv4: BIMBR.Especificação
      Definição:
        pt: "Declara que é um Objeto catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un Objeto catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is an Object cataloged in the definition of the National BIM BR Strategy."

    - Classe: BIMBR.Regime
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: BIMBR.Especificações
        Niv4: BIMBR.Especificação
      Definição:
        pt: "Declara que é um Regime catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un régimen catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a Regime cataloged in the definition of the National BIM BR Strategy."

    - Classe: BIMBR.Transição
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: BIMBR.Especificações
        Niv4: BIMBR.Especificação
      Definição:
        pt: "Declara que é uma Transição catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es una transición catalogada en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a Transition cataloged in the definition of the National BIM BR Strategy."

    - Classe: BIMBR.Uso
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: BIMBR.Especificações
        Niv4: BIMBR.Especificação
      Definição:
        pt: "Declara que é um Uso BIM catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un Uso BIM catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a BIM Use cataloged in the definition of the National BIM BR Strategy."

    - Classe: NBR.P.Acústica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Acústicas"
        es: "Norma NBR 15965 - Propiedades acústicas"
        en: "NBR 15965 Standard - Acoustic Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.60.90 ]"

    - Classe: NBR.P.Ambiental
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Ambientais"
        es: "Norma NBR 15965 - Propiedades Medioambientales"
        en: "NBR 15965 Standard - Environmental Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.99 ]"

    - Classe: NBR.P.Barométrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Barométricas"
        es: "Norma NBR 15965 - Propiedades barométricas"
        en: "NBR 15965 Standard - Barometric Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.97 ]"

    - Classe: NBR.P.Acabamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Acabamento"
        es: "Norma NBR 15965 - Propiedades de acabado"
        en: "NBR 15965 Standard - Finishing Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.40.20.24 ]"

    - Classe: NBR.P.Combustão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Combustão"
        es: "Norma NBR 15965 - Propiedades de combustión"
        en: "NBR 15965 Standard - Combustion Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.60.60 ]"

    - Classe: NBR.P.Consumo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Consumo"
        es: "Norma NBR 15965 - Propiedades de consumo"
        en: "NBR 15965 Standard - Consumer Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.40.30 ]"

    - Classe: NBR.P.Custo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Custos e Compras"
        es: "Norma NBR 15965 - Propiedades de costos"
        en: "NBR 15965 Standard - Cost Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.30.20.41 ]"

    - Classe: NBR.P.Desempenho
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Desempenho"
        es: "Norma NBR 15965 - Propiedades de prestaciones"
        en: "NBR 15965 Standard - Performance Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.60.10 ]"

    - Classe: NBR.P.Durabilidade
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Durabilidade"
        es: "Norma NBR 15965 - Propiedades de durabilidad"
        en: "NBR 15965 Standard - Durability Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.60.50 ]"

    - Classe: NBR.P.Endereçamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Endereçamento"
        es: "Norma NBR 15965 - Propiedades de direccionamiento"
        en: "NBR 15965 Standard - Addressing Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.10 ]"

    - Classe: NBR.P.Envoltória
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Envoltória"
        es: "Norma NBR 15965 - Propiedades de envolvente"
        en: "NBR 15965 Standard - Envelope Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.60.70 ]"

    - Classe: NBR.P.Fornecimento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Fornecimento"
        es: "Norma NBR 15965 - Propiedades de suministro"
        en: "NBR 15965 Standard - Supply Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.40.20 ]"

    - Classe: NBR.P.Instalação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Instalação"
        es: "Norma NBR 15965 - Propiedades de instalación"
        en: "NBR 15965 Standard - Installation Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.40.50 ]"

    - Classe: NBR.P.GeoLocalização
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Localização"
        es: "Norma NBR 15965 - Propiedades de ubicación"
        en: "NBR 15965 Standard - Location Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.20 ]"

    - Classe: NBR.P.Permeabilidade
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Permeabilidade"
        es: "Norma NBR 15965 - Propiedades de permeabilidad"
        en: "NBR 15965 Standard - Permeability Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.60.80 ]"

    - Classe: NBR.P.Resultado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Resultado da Construção"
        es: "Norma NBR 15965 - Propiedades de resultados de la construcción"
        en: "NBR 15965 Standard - Construction Results Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.10.40 ]"

    - Classe: NBR.P.Sustentabilidade
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Sustentabilidade"
        es: "Norma NBR 15965 - Propiedades sostenibles"
        en: "NBR 15965 Standard - Sustainability Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.70 ]"

    - Classe: NBR.P.Tolerância
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Tolerâncias"
        es: "Norma NBR 15965 - Propiedades de tolerancias"
        en: "NBR 15965 Standard - Tolerance Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.60.20 ]"

    - Classe: NBR.P.Dimensional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Dimensionais"
        es: "Norma NBR 15965 - Propiedades dimensionales"
        en: "NBR 15965 Standard - Dimensional Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50 ]"

    - Classe: NBR.P.Estrutural
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Estruturais"
        es: "Norma NBR 15965 - Propiedades estructurales"
        en: "NBR 15965 Standard - Structural Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.92 ]"

    - Classe: NBR.P.Física
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Físicas"
        es: "Norma NBR 15965 - Propiedades físicas"
        en: "NBR 15965 Standard - Physical Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.10 ]"

    - Classe: NBR.P.Formal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Formais"
        es: "Norma NBR 15965 - Propiedades formales"
        en: "NBR 15965 Standard - Formal Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.20 ]"

    - Classe: NBR.P.Funcional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Ocupação"
        es: "Norma NBR 15965 - Propiedades de ocupación"
        en: "NBR 15965 Standard - Occupancy Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.60.30 ]"

    - Classe: NBR.P.Gasosa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Gasosa"
        es: "Norma NBR 15965 - Propiedades gaseosas"
        en: "NBR 15965 Standard - Gaseous Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.93 ]"

    - Classe: NBR.P.Identificadora
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de identificação"
        es: "Norma NBR 15965 - Propiedades de identificación"
        en: "NBR 15965 Standard - ID Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.10.50 ]"

    - Classe: NBR.P.Líquida
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Líquida"
        es: "Norma NBR 15965 - Propiedades líquidas"
        en: "NBR 15965 Standard - Liquid Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.94 ]"

    - Classe: NBR.P.Massa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades da Massa"
        es: "Norma NBR 15965 - Propiedades masa"
        en: "NBR 15965 Standard - Mass Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.95 ]"

    - Classe: NBR.P.Força
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades de Força"
        es: "Norma NBR 15965 - Propiedades fuerza"
        en: "NBR 15965 Standard - Force Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.96 ]"

    - Classe: NBR.P.Legal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Legais"
        es: "Norma NBR 15965 - Propiedades legales"
        en: "NBR 15965 Standard - Legal Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.90 ]"

    - Classe: NBR.P.Magnética
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Magnéticas"
        es: "Norma NBR 15965 - Propiedades magnéticas"
        en: "NBR 15965 Standard - Magnetic Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.98 ]"

    - Classe: NBR.P.Mecânica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Mecânicas"
        es: "Norma NBR 15965 - Propiedades mecánicas"
        en: "NBR 15965 Standard - Mechanical Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.60.40 ]"

    - Classe: NBR.P.Modular
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Modulares"
        es: "Norma NBR 15965 - Propiedades modulares"
        en: "NBR 15965 Standard - Modular Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.50.08 , 0P.50.50.08 ]"

    - Classe: NBR.P.Predial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Prediais"
        es: "Norma NBR 15965 - Propiedades de la construcción"
        en: "NBR 15965 Standard - Building Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.70 ]"

    - Classe: NBR.P.Predial.de.Automação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Prediais de Automação"
        es: "Norma NBR 15965 - Automatización de Propiedades de Edificios"
        en: "NBR 15965 Standard - Building Automation Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.70.10 ]"

    - Classe: NBR.P.Predial.de.Climatização
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Prediais de Climatização"
        es: "Norma NBR 15965 - Propiedades para edificios de aire acondicionado"
        en: "NBR 15965 Standard - Building Properties for Air Conditioning"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.70.08 ]"

    - Classe: NBR.P.Predial.de.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Prediais de Elétrica"
        es: "Norma NBR 15965 - Propiedades de la Electricidad en la Construcción"
        en: "NBR 15965 Standard - Building Properties of Electrical"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.70.20 ]"

    - Classe: NBR.P.Predial.de.Energia
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Prediais de Energia"
        es: "Norma NBR 15965 - Propiedades energéticas de la construcción"
        en: "NBR 15965 Standard - Building Energy Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.70.60 ]"

    - Classe: NBR.P.Predial.de.Incêndio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Prediais de Incêndio"
        es: "Norma NBR 15965 - Propiedades de Edificios contra Incendios"
        en: "NBR 15965 Standard - Building Fire Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.70.04 ]"

    - Classe: NBR.P.Predial.de.Luminotécnica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Prediais de Luminotécnica"
        es: "Norma NBR 15965 - Propiedades de la iluminación en el edificio"
        en: "NBR 15965 Standard - Building Lighting Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.70.30 ]"

    - Classe: NBR.P.Predial.de.Telecom
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Prediais de Telecom"
        es: "Norma NBR 15965 - Propiedades de Edificios de Telecomunicaciones"
        en: "NBR 15965 Standard - Building Telecom Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.70.40 ]"

    - Classe: NBR.P.Predial.de.Tubulação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Prediais de Tubulação"
        es: "Norma NBR 15965 - Propiedades de construcción de tuberías"
        en: "NBR 15965 Standard - Building Piping Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.70.06 ]"

    - Classe: NBR.P.Predial.de.Segurança
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Prediais de Segurança"
        es: "Norma NBR 15965 - Propiedades de Seguridad"
        en: "NBR 15965 Standard - Building Safety Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.70.50 ]"

    - Classe: NBR.P.Química
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Químicas"
        es: "Norma NBR 15965 - Propiedades químicas"
        en: "NBR 15965 Standard - Chemical Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.80 ]"

    - Classe: NBR.P.Relacional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Relacionais"
        es: "Norma NBR 15965 - Propiedades Relacionales"
        en: "NBR 15965 Standard - Relational Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.60 ]"

    - Classe: NBR.P.Telecom
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Telecomunicações"
        es: "Norma NBR 15965 - Propiedades Telecomunicaciones"
        en: "NBR 15965 Standard - Telecom Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.10.60 ]"

    - Classe: NBR.P.Temporal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Temporais"
        es: "Norma NBR 15965 - Propiedades de tiempo"
        en: "NBR 15965 Standard - Temporal Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.30 ]"

    - Classe: NBR.P.Térmica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Térmicas"
        es: "Norma NBR 15965 - Propiedades térmicas"
        en: "NBR 15965 Standard - Thermal Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.91 ]"

    - Classe: NBR.P.Volumétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Propriedades
      Definição:
        pt: "Norma NBR 15965 - Propriedades Volumétricas"
        es: "Norma NBR 15965 - Propiedades volumétricas"
        en: "NBR 15965 Standard - Volumetric Properties"
      Elementos:
        categoria.revit: "[ BuiltInParameter ]"
        classe.ifc: "[ IfcProperty : IfcIdentifier : IfcText ]"
      Códigos:
        código.abnt: "[ 0P.50.50 ]"

  Individuos:
    - Indivíduo:
        nome: G_Erro.01
        classe: Erro
        Fatos:
          descrição: "A classe Erro é utilizada para incorporar um erro não tipificado na ontologia. O prefixo G_ indica que é um indivíduo de domínio Geral."

    - Indivíduo:
        nome: G_Rio.Sirgas
        classe: Geo.CRS
        Fatos:
          descrição: "Rio de Janeiro = EPSG:31983 - SIRGAS 2000 / UTM zone 23S"
          descrição: "Sistema (CRS) oficial adotado pelo Instituto Pereira Passos - IPP, Prefeitura do Rio e IBGE. Coordinate Reference System (CRS) ou Sistema de Referência de Coordenadas (SRC)."

    - Indivíduo:
        nome: G_Rio.WGS84
        classe: Geo.CRS
        Fatos:
          descrição: "Rio de Janeiro = EPSG:4674 - WGS 84 (Coordenadas geográficas globais; padrão de GPS e GeoJSON)."
          descrição: "Coordinate Reference System (CRS) ou Sistema de Referência de Coordenadas (SRC)"

    - Indivíduo:
        nome: G_Rio.UTM
        classe: Geo.CRS
        Fatos:
          descrição: "Rio de Janeiro = EPSG:4326 - WGS 84 / Pseudo-Mercator (Usado em Google Maps, OpenStreetMap e mapas web)."
          descrição: "Coordinate Reference System (CRS) ou Sistema de Referência de Coordenadas (SRC)"

    - Indivíduo:
        nome: IDS_NACIONAL
        classe: BIMBR.Especificações
        Fatos:
          descrição: "Conteiner principal da Especificação mínima de requisitos BIM para administração publica."

    - Indivíduo:
        nome: IDS_NACIONAL_Anexos
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NACIONAL"
          descrição: "Conteiner dos apêndices de requisitos BIM para administração publica."

    - Indivíduo:
        nome: IDS_NACIONAL_Aplicabilidade
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NACIONAL"
          descrição: "Conteiner das condições de aplicabilidade dos requisitos catalogadas."

    - Indivíduo:
        nome: IDS_NACIONAL_Disciplinas
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NACIONAL"
          descrição: "Conteiner das disciplinas catalogadas para requisitos BIM na administração publica."

    - Indivíduo:
        nome: IDS_NACIONAL_Requisitos
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NACIONAL"
          descrição: "Conteiner dos requisitos catalogadas para requisitos BIM na administração publica."

    - Indivíduo:
        nome: IDS_NAC_Anexo_A
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Anexos"
          descrição: "Conteiner do apêndice A de requisitos BIM para administração publica."
          usado.para: "Identificar, objetos, circunstâncias, fases, usos e todos os campos codificados. É o que ativa o resto da planilha."
          quem.preenche: "Parte requerente; no repasse, o gestor do programa pode entregá-la pronta"
          quando.preencher: "Antes do edital."

    - Indivíduo:
        nome: IDS_NAC_Anexo_B
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Anexos"
          descrição: "Conteiner do apêndice B de requisitos BIM para administração publica."
          usado.para: "Para cada uso selecionado: decisão apoiada, resultado, marco, evidência."
          quem.preenche: "Parte requerente"
          quando.preencher: "Antes do edital."

    - Indivíduo:
        nome: IDS_NAC_Anexo_C
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Anexos"
          descrição: "Conteiner do apêndice C de requisitos BIM para administração publica."
          usado.para: "Declara o que cada objeto do modelo deve conter em cada fase. O órgão que preenche só amplia."
          quem.preenche: "Padrão nacional; o órgão pode ampliar"
          quando.preencher: "Antes do edital."

    - Indivíduo:
        nome: IDS_NAC_Anexo_D
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Anexos"
          descrição: "Conteiner do apêndice D de requisitos BIM para administração publica."
          usado.para: "Marcos, contêineres, formatos, responsáveis."
          quem.preenche: "Órgão fixa os marcos; a fornecedora detalha na mobilização"
          quando.preencher: "Base antes do edital; detalhe após a assinatura."

    - Indivíduo:
        nome: IDS_NAC_Anexo_E
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Anexos"
          descrição: "Conteiner do apêndice E de requisitos BIM para administração publica."
          usado.para: "Como a fornecedora líder vai atender ao Anexo. A aba E é a lista de conferência do órgão."
          quem.preenche: "Parte fornecedora líder elabora; o órgão confere na aba E e aprova"
          quando.preencher: "Após a assinatura (pré-contratual só se a ficha exigir)."

    - Indivíduo:
        nome: IDS_NAC_Anexo_F
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Anexos"
          descrição: "Conteiner do apêndice F de requisitos BIM para administração publica."
          usado.para: "EAP, seleção dos elementos, extração, composição, trilha de medição."
          quem.preenche: "Parte requerente fixa a EAP e a medição; a fornecedora líder completa a seleção dos elementos e a regra de extração"
          quando.preencher: "EAP e medição antes do edital; o restante antes da extração."

    - Indivíduo:
        nome: IDS_NAC_Anexo_G
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Anexos"
          descrição: "Conteiner do apêndice G de requisitos BIM para administração publica."
          usado.para: "Definir os métodos, as tolerâncias, as evidências e a gravidade de cada verificação."
          quem.preenche: "Parte requerente fixa; a fornecedora autoverifica"
          quando.preencher: "Antes do edital (padrão nacional pré-preenchido)."

    - Indivíduo:
        nome: IDS_NAC_Anexo_H
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Anexos"
          descrição: "Conteiner do apêndice H de requisitos BIM para administração publica."
          usado.para: "Modelos, levantamentos, bibliotecas e documentos que o órgão entrega."
          quem.preenche: "Parte requerente"
          quando.preencher: "Antes do edital."

    - Indivíduo:
        nome: IDS_NAC_Anexo_I
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Anexos"
          descrição: "Conteiner do apêndice I de requisitos BIM para administração publica."
          usado.para: "Dados e documentos para a operação, sistema de destino, responsável pela atualização."
          quem.preenche: "Operação/manutenção define; a fornecedora entrega"
          quando.preencher: "Antes do edital, se houver transição para a operação."

    - Indivíduo:
        nome: IDS_NAC_Anexo_J
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Anexos"
          descrição: "Conteiner do apêndice J de requisitos BIM para administração publica."
          usado.para: "Decisões que alteram prazo, escopo ou conteúdo da informação."
          quem.preenche: "Quem decide"
          quando.preencher: "Iniciado antes do edital. Mantido durante o contrato."

    - Indivíduo:
        nome: IDS_NAC_Bloco_1
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          descrição: "Conteiner do Bloco 1 do apêndice A de requisitos BIM para administração publica."
          bimbr.eixo: "Modificador"
          descrição: "MD-2 Lotes ou contratos simultâneos"
          como.registrar: "S ou N (seção 4.3)"
          bimbr.valor: "Colocar o valor do projeto"
          bimbr.ficha.bloco: "Bloco 1  — Identificação (reaproveitar o que o Termo de Referência e, no repasse, o Transferegov/ObrasGov já registram)"

    - Indivíduo:
        nome: IDS_NAC_Bloco_2
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          descrição: "Conteiner do Bloco 2 do apêndice A de requisitos BIM para administração publica."
          bimbr.eixo: "Modificador"
          descrição: "MD-3 Financiador, gestor do programa ou mandatária (repasse)"
          como.registrar: "S ou N (seção 4.3)"
          bimbr.valor: "Colocar o valor do projeto"
          bimbr.ficha.bloco: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: IDS_NAC_Bloco_3
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          descrição: "Conteiner do Bloco 3 do apêndice A de requisitos BIM para administração publica."
          bimbr.eixo: "Modificador"
          descrição: "MD-3 Financiador, gestor do programa ou mandatária (repasse)"
          como.registrar: "S ou N (seção 4.3)"
          bimbr.valor: "Colocar o valor do projeto"
          bimbr.ficha.bloco: "Bloco 3 — Parâmetros técnicos da contratação (valores padrão nacionais quando o órgão não fixar outro)"

    - Indivíduo:
        nome: IDS_NAC_Bloco_4
        classe: BIMBR.Anexo
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          descrição: "Conteiner do Bloco 4 do apêndice A de requisitos BIM para administração publica."
          bimbr.eixo: "Modificador"
          descrição: "MD-3 Financiador, gestor do programa ou mandatária (repasse)"
          como.registrar: "S ou N (seção 4.3)"
          bimbr.valor: "Colocar o valor do projeto"
          bimbr.ficha.bloco: "Bloco 4 — Informação para a análise do repasse (só com MD-3)"

    - Indivíduo:
        nome: IDS_NAC_B_01
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_B"
          bimbr.apêndice: "Anexo B"
          bimbr.coluna: "Uso BIM"
          que.registrar: "Código da lista nacional (U-01 a U-15, seção 5.1) ou uso adicional declarado (RQ-5.03)."
          quem.registra: "null requerente"
          quando.registrar: "null requerente"

    - Indivíduo:
        nome: IDS_NAC_B_02
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_B"
          bimbr.apêndice: "Anexo B"
          bimbr.coluna: "Decisão apoiada"
          que.registrar: "Uma das decisões do RQ-4.02, com a fase em que ocorre."
          quem.registra: "null requerente"
          quando.registrar: "null requerente"

    - Indivíduo:
        nome: IDS_NAC_B_03
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_B"
          bimbr.apêndice: "Anexo B"
          bimbr.coluna: "Requisitos"
          que.registrar: "Identificadores RQ deste Anexo que o uso ativa (seção 5.1). Requisitos fixos do cap. 6 são listados uma vez, na linha 'Padrão de informação'."
          quem.registra: "null requerente"
          quando.registrar: "null requerente"

    - Indivíduo:
        nome: IDS_NAC_B_04
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_B"
          bimbr.apêndice: "Anexo B"
          bimbr.coluna: "Resultado esperado"
          que.registrar: "O que o uso produz, em uma frase verificável (seção 5.1 ou definição do uso adicional)."
          quem.registra: "null requerente"
          quando.registrar: "null requerente"

    - Indivíduo:
        nome: IDS_NAC_B_05
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_B"
          bimbr.apêndice: "Anexo B"
          bimbr.coluna: "Marco de entrega"
          que.registrar: "Marco do Apêndice D em que o resultado é submetido."
          quem.registra: "null requerente"
          quando.registrar: "null requerente"

    - Indivíduo:
        nome: IDS_NAC_B_06
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_B"
          bimbr.apêndice: "Anexo B"
          bimbr.coluna: "Verificação"
          que.registrar: "Tipos de verificação (A, G, T) e linha do Apêndice G."
          quem.registra: "null requerente"
          quando.registrar: "null requerente"

    - Indivíduo:
        nome: IDS_NAC_B_07
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_B"
          bimbr.apêndice: "Anexo B"
          bimbr.coluna: "Evidência"
          que.registrar: "Documento ou registro que prova o atendimento (relatório IDS, relatório de coordenação, planilha com ART, ata de aceite)."
          quem.registra: "null requerente"
          quando.registrar: "null requerente"

    - Indivíduo:
        nome: IDS_NAC_B_08
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_B"
          bimbr.apêndice: "Anexo B"
          bimbr.coluna: "Responsável"
          que.registrar: "PFL para produzir; PR para aceitar; financiador quando executa a verificação A (RQ-1.05)."
          quem.registra: "null requerente"
          quando.registrar: "null requerente"

    - Indivíduo:
        nome: IDS_NAC_D_01
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_D"
          bimbr.apêndice: "Anexo D"
          bimbr.coluna: "Marco"
          que.registrar: "Identificador (M1, M2…), nome, fase (F0–F7) e decisão do RQ-4.02. Um marco de aceite por fase abrangida é sempre exigido (RQ-7.01)."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_D_02
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_D"
          bimbr.apêndice: "Anexo D"
          bimbr.coluna: "Data ou evento"
          que.registrar: "Data-limite ou evento ('30 dias após aceite de M2'). Preferir evento quando o cronograma depender de aceites."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_D_03
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_D"
          bimbr.apêndice: "Anexo D"
          bimbr.coluna: "Contêiner"
          que.registrar: "Nome do contêiner (regra do RQ-6.08 ou 'conforme BEP') e tipo: modelo IFC, federado, relatório, documento derivado."
          quem.registra: "Parte requerente; PFL detalha"
          quando.registrar: "Antes do edital, BEP"

    - Indivíduo:
        nome: IDS_NAC_D_04
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_D"
          bimbr.apêndice: "Anexo D"
          bimbr.coluna: "Disciplina ou sistema"
          que.registrar: "Da lista do RQ-6.03."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_D_05
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_D"
          bimbr.apêndice: "Anexo D"
          bimbr.coluna: "Formato"
          que.registrar: "IFC no esquema declarado, PDF/A, BCF, planilha. Formato complementar só se previsto no TR com justificativa (RQ-6.04), sempre além do IFC."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_D_06
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_D"
          bimbr.apêndice: "Anexo D"
          bimbr.coluna: "Responsável"
          que.registrar: "PFL (produz); PR (aceita); financiador (verificação A), quando houver."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_D_07
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_D"
          bimbr.apêndice: "Anexo D"
          bimbr.coluna: "Estado esperado após aceite"
          que.registrar: "Estado da ABNT PR 1015 esperado após o marco (RQ-8.04); em marco de aceite, 'Publicado'."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_D_08
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_D"
          bimbr.apêndice: "Anexo D"
          bimbr.coluna: "Dependências"
          que.registrar: "Contêineres que precisam estar aceitos antes (por exemplo, arquitetura aceita antes de instalações no mesmo marco)."
          quem.registra: "PFL, no BEP"
          quando.registrar: "BEP"

    - Indivíduo:
        nome: IDS_NAC_D_09
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_D"
          bimbr.apêndice: "Anexo D"
          bimbr.coluna: "Verificação"
          que.registrar: "Linhas do Apêndice G aplicáveis."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_E_01
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_E"
          bimbr.apêndice: "Anexo E"
          bimbr.coluna: "Seção, título, conteúdo mínimo e requisito"
          que.registrar: "Roteiro do Apêndice E do Anexo. Já preenchidos; não alterar."
          quem.registra: "Padrão nacional"
          quando.registrar: "—"

    - Indivíduo:
        nome: IDS_NAC_E_02
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_E"
          bimbr.apêndice: "Anexo E"
          bimbr.coluna: "Atende?"
          que.registrar: "S (atende), Parcial ou N (não atende)."
          quem.registra: "Parte requerente"
          quando.registrar: "Ao receber cada revisão do BEP"

    - Indivíduo:
        nome: IDS_NAC_E_03
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_E"
          bimbr.apêndice: "Anexo E"
          bimbr.coluna: "Observação do órgão"
          que.registrar: "O que falta ou deve ser corrigido, com referência à página ou item do BEP."
          quem.registra: "Parte requerente"
          quando.registrar: "Ao receber cada revisão do BEP"

    - Indivíduo:
        nome: IDS_NAC_F_01
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_F"
          bimbr.apêndice: "Anexo F"
          bimbr.coluna: "Grupo (1º nível da EAP)"
          que.registrar: "Conforme o RQ-10.01: estrutura definida pelo órgão; referência orientativa: grupos B.2 a B.10 do Anexo B da ABNT NBR 12721."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_F_02
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_F"
          bimbr.apêndice: "Anexo F"
          bimbr.coluna: "CodigoEAP"
          que.registrar: "Código do pacote (RQ-10.02), único no empreendimento; é o valor gravado na propriedade CodigoEAP dos elementos (RQ-6.15)."
          quem.registra: "PR define a estrutura; PFL codifica"
          quando.registrar: "Antes do edital; F3"

    - Indivíduo:
        nome: IDS_NAC_F_03
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_F"
          bimbr.apêndice: "Anexo F"
          bimbr.coluna: "Seleção dos elementos"
          que.registrar: "Entidade IFC e PredefinedType, propriedade (por exemplo, LoadBearing) e, quando útil, a classe do sistema de classificação adotado."
          quem.registra: "PFL"
          quando.registrar: "F3"

    - Indivíduo:
        nome: IDS_NAC_F_04
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_F"
          bimbr.apêndice: "Anexo F"
          bimbr.coluna: "Regra de extração"
          que.registrar: "Grandeza do IFC (Qto_), camada do IfcMaterialLayerSet ou propriedade; dedução ou agregação; arredondamento; unidade e, quando diferir da unidade da composição de referência, a regra de conversão (RQ-10.05, RQ-10.06, RQ-10.16)."
          quem.registra: "PFL, conforme cap. 10"
          quando.registrar: "F3"

    - Indivíduo:
        nome: IDS_NAC_F_05
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_F"
          bimbr.apêndice: "Anexo F"
          bimbr.coluna: "Item da planilha"
          que.registrar: "Preenchido só quando o pacote tiver mais de uma regra de extração: número do item da planilha orçamentária a que a regra se refere. Nos demais casos fica em branco, e a ligação com os itens é a da planilha (RQ-10.09). Item sem representação no modelo é marcado como tal, com remissão à memória de cálculo (RQ-10.07)."
          quem.registra: "PFL"
          quando.registrar: "F3"

    - Indivíduo:
        nome: IDS_NAC_F_06
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_F"
          bimbr.apêndice: "Anexo F"
          bimbr.coluna: "Medição"
          que.registrar: "Preço unitário: grandeza medida por pacote. Demais regimes: evento(s) de pagamento a que o pacote contribui (tabela de eventos)."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_G_01
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_G"
          bimbr.apêndice: "Anexo G"
          bimbr.coluna: "Requisito"
          que.registrar: "Identificador RQ ou item do Apêndice C."
          quem.registra: "Padrão nacional; o órgão acrescenta linhas"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_G_02
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_G"
          bimbr.apêndice: "Anexo G"
          bimbr.coluna: "Dimensão"
          que.registrar: "Interoperabilidade, referenciamento, estrutura espacial, identificação, classificação, coordenação, alfanumérica, documental, governança da entrega."
          quem.registra: "Padrão nacional"
          quando.registrar: "Fixo"

    - Indivíduo:
        nome: IDS_NAC_G_03
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_G"
          bimbr.apêndice: "Anexo G"
          bimbr.coluna: "Critério 19650-4"
          que.registrar: "Ambiente comum de dados, conformidade, continuidade, comunicação, consistência ou completude — seção 7 da ABNT NBR ISO 19650-4 (RQ-11.06)."
          quem.registra: "Padrão nacional"
          quando.registrar: "Fixo"

    - Indivíduo:
        nome: IDS_NAC_G_04
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_G"
          bimbr.apêndice: "Anexo G"
          bimbr.coluna: "Tipo de verificação"
          que.registrar: "A (IDS), G (coordenação), T (técnica)."
          quem.registra: "Padrão nacional"
          quando.registrar: "Fixo"

    - Indivíduo:
        nome: IDS_NAC_G_05
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_G"
          bimbr.apêndice: "Anexo G"
          bimbr.coluna: "Método"
          que.registrar: "Como se testa."
          quem.registra: "Padrão nacional"
          quando.registrar: "Fixo"

    - Indivíduo:
        nome: IDS_NAC_G_06
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_G"
          bimbr.apêndice: "Anexo G"
          bimbr.coluna: "Tolerância"
          que.registrar: "Limite aceito; o órgão ajusta."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_G_07
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_G"
          bimbr.apêndice: "Anexo G"
          bimbr.coluna: "Severidade"
          que.registrar: "Bloqueante, maior, menor (RQ-11.08). Falhas do cap. 6 são bloqueantes."
          quem.registra: "Padrão nacional"
          quando.registrar: "Fixo"

    - Indivíduo:
        nome: IDS_NAC_G_08
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_G"
          bimbr.apêndice: "Anexo G"
          bimbr.coluna: "Evidência e responsável"
          que.registrar: "Relatório IDS, de coordenação, BCF, parecer; PFL autoverifica, PR (ou financiador) verifica."
          quem.registra: "Padrão nacional"
          quando.registrar: "Fixo"

    - Indivíduo:
        nome: IDS_NAC_G_09
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_G"
          bimbr.apêndice: "Anexo G"
          bimbr.coluna: "Prazo"
          que.registrar: "Prazo de verificação do RQ-11.10, fixado no TR."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_H_01
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_H"
          bimbr.apêndice: "Anexo H"
          bimbr.coluna: "Recurso"
          que.registrar: "Nome e tipo (modelo de referência ou do ativo, levantamento, programa de necessidades, biblioteca, padrão, manual)."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_H_02
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_H"
          bimbr.apêndice: "Anexo H"
          bimbr.coluna: "Identificação e revisão"
          que.registrar: "Código, título, revisão, data; contêiner no CDE."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_H_03
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_H"
          bimbr.apêndice: "Anexo H"
          bimbr.coluna: "Formato e acesso"
          que.registrar: "IFC, PDF/A, planilha, nuvem de pontos etc.; onde se obtém."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_H_04
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_H"
          bimbr.apêndice: "Anexo H"
          bimbr.coluna: "Natureza"
          que.registrar: "Padrão a cumprir · recurso de referência · levantamento · modelo fornecido."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_H_05
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_H"
          bimbr.apêndice: "Anexo H"
          bimbr.coluna: "Confiabilidade"
          que.registrar: "Verificado (o órgão responde); não verificado (a PFL confere); indicativo (só orientação)."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_H_06
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_H"
          bimbr.apêndice: "Anexo H"
          bimbr.coluna: "Restrições"
          que.registrar: "Direitos autorais, sigilo, dados pessoais, validade."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_H_07
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_H"
          bimbr.apêndice: "Anexo H"
          bimbr.coluna: "Limitações encontradas"
          que.registrar: "Inconsistências apontadas pela PFL na mobilização e decisão do órgão."
          quem.registra: "PFL registra; PR decide"
          quando.registrar: "Mobilização"

    - Indivíduo:
        nome: IDS_NAC_I_01
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_I"
          bimbr.apêndice: "Anexo I"
          bimbr.coluna: "Objeto do ativo"
          que.registrar: "Classe IFC e tipo dos elementos que o órgão mantém; referência ao Apêndice C, fase F7."
          quem.registra: "Parte requerente (manutenção)"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_I_02
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_I"
          bimbr.apêndice: "Anexo I"
          bimbr.coluna: "Informação exigida"
          que.registrar: "Propriedades (Pset_ da ABNT NBR ISO 16739-1 ou do conjunto do órgão): identificação, localização, sistema atendido, fabricante, modelo, série, garantia, data de instalação, condição e estado operacional na entrega, criticidade para o funcionamento do prédio, com a fonte de cada dado (documento, placa do equipamento ou levantamento). Dado indisponível fica vazio (RQ-6.06) e é listado, com o motivo, na entrega para operação."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_I_03
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_I"
          bimbr.apêndice: "Anexo I"
          bimbr.coluna: "Documentos"
          que.registrar: "Manual de uso, operação e manutenção (ABNT NBR 14037), programa de manutenção (ABNT NBR 5674), manuais dos equipamentos, certificados, testes de comissionamento e garantias, associados ao elemento ou à edificação por IfcDocumentInformation; e as instruções de atualização do modelo e dos dados (RQ-12.07)."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_I_04
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_I"
          bimbr.apêndice: "Anexo I"
          bimbr.coluna: "Dados de manutenção e desempenho"
          que.registrar: "Quando a operação os usar: vida útil de projeto e histórico de intervenções, como propriedades do elemento (coluna 'Informação exigida'); consumo de energia e de água referenciado ao identificador do sistema ou do ambiente, sem exigir sensores ou medição automática."
          quem.registra: "Operação/manutenção define"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_I_05
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_I"
          bimbr.apêndice: "Anexo I"
          bimbr.coluna: "Sistema de destino"
          que.registrar: "Sistema de gestão de ativos ou manutenção do órgão e formato de importação (IFC, tabela acordada); exigência de que o como construído seja importável sem recodificação. Quando os dados ficarem nesse sistema, o modelo guarda o identificador de ligação, a fonte oficial e a data da última sincronização."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_I_06
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_I"
          bimbr.apêndice: "Anexo I"
          bimbr.coluna: "Codificação de ativos"
          que.registrar: "Código de patrimônio ou de manutenção do órgão, em propriedade nomeada, ligado ao GlobalId."
          quem.registra: "PR define; PFL grava"
          quando.registrar: "F6"

    - Indivíduo:
        nome: IDS_NAC_I_07
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_I"
          bimbr.apêndice: "Anexo I"
          bimbr.coluna: "Responsável pela atualização"
          que.registrar: "Quem mantém o modelo do ativo após o recebimento, com que periodicidade ou gatilho. A cada intervenção, o modelo guarda a data e a referência ao registro no sistema de manutenção; a ordem de serviço permanece nesse sistema."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: IDS_NAC_J_07
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_J"
          bimbr.apêndice: "Anexo J"
          bimbr.coluna: "Identificador"
          que.registrar: "RD-nnn, sequencial no contrato."
          quem.registra: "Parte requerente"
          quando.registrar: "Na decisão"

    - Indivíduo:
        nome: IDS_NAC_J_08
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_J"
          bimbr.apêndice: "Anexo J"
          bimbr.coluna: "Data e responsável"
          que.registrar: "Data; fiscal técnico ou gestor do contrato que decide."
          quem.registra: "Parte requerente"
          quando.registrar: "Na decisão"

    - Indivíduo:
        nome: IDS_NAC_J_09
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_J"
          bimbr.apêndice: "Anexo J"
          bimbr.coluna: "Requisito afetado"
          que.registrar: "Identificador RQ ou item dos Apêndices C, D, G, com o trecho afetado."
          quem.registra: "Parte requerente"
          quando.registrar: "Na decisão"

    - Indivíduo:
        nome: IDS_NAC_J_10
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_J"
          bimbr.apêndice: "Anexo J"
          bimbr.coluna: "Decisão"
          que.registrar: "O que muda, em uma frase; contêineres e marcos atingidos."
          quem.registra: "Parte requerente"
          quando.registrar: "Na decisão"

    - Indivíduo:
        nome: IDS_NAC_J_11
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_J"
          bimbr.apêndice: "Anexo J"
          bimbr.coluna: "Motivo"
          que.registrar: "Fato de origem; referência à ocorrência (BCF, relatório de verificação, ata)."
          quem.registra: "Parte requerente"
          quando.registrar: "Na decisão"

    - Indivíduo:
        nome: IDS_NAC_J_12
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_J"
          bimbr.apêndice: "Anexo J"
          bimbr.coluna: "Vigência"
          que.registrar: "Marco(s) para os quais vale; se permanente, dizê-lo."
          quem.registra: "Parte requerente"
          quando.registrar: "Na decisão"

    - Indivíduo:
        nome: IDS_NAC_J_13
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_J"
          bimbr.apêndice: "Anexo J"
          bimbr.coluna: "Risco e medida compensatória"
          que.registrar: "Efeito sobre a informação e mitigação (obrigatório em desvio de requisito)."
          quem.registra: "Parte requerente"
          quando.registrar: "Na decisão"

    - Indivíduo:
        nome: IDS_NAC_J_14
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_J"
          bimbr.apêndice: "Anexo J"
          bimbr.coluna: "Efeito sobre prazo, preço e apêndices"
          que.registrar: "Se altera cronograma ou valor; quais apêndices são revisados e em que revisão."
          quem.registra: "Parte requerente"
          quando.registrar: "Na decisão"

    - Indivíduo:
        nome: IDS_NAC_J_15
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_J"
          bimbr.apêndice: "Anexo J"
          bimbr.coluna: "Aprovação"
          que.registrar: "Autoridade que aprova, quando diferente de quem decide."
          quem.registra: "Parte requerente"
          quando.registrar: "Na decisão"

    - Indivíduo:
        nome: IDS_NAC_A1.01
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A1.01"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 1"
          é.pertencente.a: "IDS_NAC_Bloco_1"
          é.bimbr.origem: "IDS_NAC_RQ-1.01"
          descrição: "identificação do TR e do processo"
          como.registrar: "Número do Termo de Referência e do processo administrativo. Copiar do TR."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A1.02
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A1.02"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 1"
          é.pertencente.a: "IDS_NAC_Bloco_1"
          é.bimbr.origem: "IDS_NAC_RQ-1.01"
          descrição: "objeto: projeto, obra, projeto e obra, fiscalização, outro"
          como.registrar: "Uma das opções: projeto, obra, projeto e obra, fiscalização ou outro. O detalhe (OB-1 a OB-9) vai no campo A2.02."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A1.03
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A1.03"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 1"
          é.pertencente.a: "IDS_NAC_Bloco_1"
          é.bimbr.origem: "IDS_NAC_RQ-1.01"
          descrição: "nome e código do empreendimento"
          como.registrar: "Nome e código do empreendimento. O código é o mesmo usado em IfcProject.Name (RQ-6.06) e nos nomes dos contêineres."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.OB
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.OB"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_Objeto"
          descrição: "Objeto da contratação (seção 4.2)"
          como.registrar: "OB-1 levantamento · OB-2 só projeto · OB-3 adaptação de projeto de referência e obra · OB-4 obra com projeto em modelos BIM · OB-5 obra com projeto em desenhos 2D · OB-6 projeto e obra · OB-7 operação e manutenção · OB-8 concessão/PPP · OB-9 gerenciamento ou apoio"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.RG
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.RG"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_Regime"
          descrição: "Regime de execução (Lei nº 14.133/2021, art. 46)"
          como.registrar: "Define a trilha de medição (RQ-10.15): preço unitário → quantidade por pacote; demais regimes → eventos de pagamento."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.MD1
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.MD1"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_Modificador"
          descrição: "MD-1 Edificação existente ou terreno com interferências"
          como.registrar: "S ou N (seção 4.3)"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.MD2
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.MD2"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_Modificador"
          descrição: "MD-2 Lotes ou contratos simultâneos"
          como.registrar: "S ou N (seção 4.3)"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.MD3
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.MD3"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_Modificador"
          descrição: "MD-3 Financiador, gestor do programa ou mandatária (repasse)"
          como.registrar: "S ou N (seção 4.3)"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.MD4
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.MD4"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_Modificador"
          descrição: "MD-4 Execução direta pela equipe do órgão"
          como.registrar: "S ou N (seção 4.3)"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.F0
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.F0"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_Fase"
          descrição: "F0 Planejamento e condições existentes"
          como.registrar: "S ou N (seção 4.4; RQ-1.02)"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.F1
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.F1"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_Fase"
          descrição: "F1 Estudo preliminar"
          como.registrar: "S ou N (seção 4.4; RQ-1.02)"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.F2
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.F2"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_Fase"
          descrição: "F2 Anteprojeto"
          como.registrar: "S ou N (seção 4.4; RQ-1.02)"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.F3
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.F3"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_Fase"
          descrição: "F3 Projeto básico"
          como.registrar: "S ou N (seção 4.4; RQ-1.02)"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.F4
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.F4"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_Fase"
          descrição: "F4 Projeto executivo"
          como.registrar: "S ou N (seção 4.4; RQ-1.02)"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.F5
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.F5"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_Fase"
          descrição: "F5 Execução"
          como.registrar: "S ou N (seção 4.4; RQ-1.02)"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.F6
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.F6"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_Fase"
          descrição: "F6 Como construído e recebimento"
          como.registrar: "S ou N (seção 4.4; RQ-1.02)"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.F7
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.F7"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_Fase"
          descrição: "F7 Operação e manutenção"
          como.registrar: "S ou N (seção 4.4; RQ-1.02)"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.U01
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.U01"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_UsoBIM"
          descrição: "U-01 Levantamento das condições existentes"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.U02
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.U02"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_UsoBIM"
          descrição: "U-02 Programa, alternativas e desempenho"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.U03
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.U03"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_UsoBIM"
          descrição: "U-03 Elaboração dos modelos das disciplinas"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.U04
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.U04"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_UsoBIM"
          descrição: "U-04 Detecção de interferências e compatibilização"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.U05
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.U05"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_UsoBIM"
          descrição: "U-05 Revisão dos modelos"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.U06
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.U06"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_UsoBIM"
          descrição: "U-06 Extração de quantitativos"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.U07
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.U07"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_UsoBIM"
          descrição: "U-07 Documentação gráfica extraída dos modelos"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.U08
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.U08"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_UsoBIM"
          descrição: "U-08 Orçamentação"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.U09
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.U09"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_UsoBIM"
          descrição: "U-09 Planejamento da execução"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.U10
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.U10"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_UsoBIM"
          descrição: "U-10 Controle da execução"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.U11
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.U11"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_UsoBIM"
          descrição: "U-11 Atualização como construído"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.U12
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.U12"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_UsoBIM"
          descrição: "U-12 Gerenciamento e manutenção"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.U13
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.U13"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_UsoBIM"
          descrição: "U-13 Renovação e fim de vida"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.U14
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.U14"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_UsoBIM"
          descrição: "U-14 Saúde e segurança"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.U15
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.U15"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_UsoBIM"
          descrição: "U-15 Visualização e comunicação"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.TR
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.TR"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.eixo: "IDS_NAC_Transição"
          descrição: "Há transição para operação/manutenção ao fim do contrato?"
          como.registrar: "S ativa o Apêndice I (RQ-7.08, RQ-12.07)."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.01
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.01"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-1.02"
          descrição: "fases abrangidas"
          como.registrar: "Preenchido automaticamente a partir dos seletores do bloco 2."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.02
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.02"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-4.01"
          descrição: "OB-1 a OB-9"
          como.registrar: "Preenchido automaticamente a partir dos seletores do bloco 2."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.03
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.03"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-4.01"
          descrição: "MD-1 a MD-4, se houver"
          como.registrar: "Preenchido automaticamente a partir dos seletores do bloco 2."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.04
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.04"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-4.01"
          descrição: "regime do art. 46 da Lei nº 14.133/2021"
          como.registrar: "Preenchido automaticamente a partir dos seletores do bloco 2."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.05
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.05"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-4.02"
          descrição: "outras decisões do órgão, se houver"
          como.registrar: "Lista do RQ-4.02 mais as do órgão; cada uma ligada a um marco do Apêndice D."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.06
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.06"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-4.09"
          descrição: "precisão posicional e dimensional"
          como.registrar: "Tolerância do levantamento, em centímetros, por tipo de elemento se necessário (por exemplo, ± 2 cm em elementos construídos; ± 5 cm em redes enterradas)."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.07
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.07"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-4.09"
          descrição: "o que se levanta: envoltória, interiores, redes, terreno"
          como.registrar: "O que entra no levantamento: envoltória, interiores, redes, terreno, ou combinação. O que não entra é declarado como não levantado."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.08
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.08"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-4.09"
          descrição: "topografia, varredura a laser, fotogrametria, cadastro"
          como.registrar: "Métodos admitidos; mais de um pode ser indicado. Em branco, qualquer método que atinja a precisão declarada."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.09
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.09"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-4.10"
          descrição: "o que pode e o que não pode ser alterado na adaptação"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.10
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.10"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-4.12"
          descrição: "periodicidade ou evento de atualização"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.11
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.11"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-4.13"
          descrição: "periodicidade da auditoria"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.12
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.12"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-4.14"
          descrição: "propriedade e valores, por exemplo: Existente, Demolir, Novo"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.13
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.13"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-4.15"
          descrição: "parte requerente, gerenciadora (OB-9) ou lote líder"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.14
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.14"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-5.01"
          descrição: "usos selecionados U-01 a U-15"
          como.registrar: "Preenchido automaticamente a partir dos seletores do bloco 2."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.15
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.15"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-5.03"
          descrição: "usos adicionais do órgão, se houver"
          como.registrar: "Seis itens obrigatórios por uso: nome, definição, fases, resultado, evidência, requisitos no Apêndice C."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.16
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.16"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-7.01"
          descrição: "marcos intermediários, se houver"
          como.registrar: "Além do marco de aceite de cada fase, que é sempre exigido. Detalhar no Apêndice D."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.17
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.17"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-7.06"
          descrição: "ampliações do órgão ao Apêndice C, se houver"
          como.registrar: "Só ampliação; a tabela nacional mínima não pode ser reduzida."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.18
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.18"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-8.01"
          descrição: "parte requerente (padrão) ou parte fornecedora líder, com as condições de acesso e de entrega do acervo"
          como.registrar: "Parte requerente por padrão."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.19
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.19"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-8.04"
          descrição: "correspondência dos rótulos da plataforma; estações internas de verificação, se houver"
          como.registrar: "Só quando a plataforma usar rótulos diferentes de E, C, P e A: indicar a correspondência. Estações internas de verificação, se houver, como subdivisões de Compartilhado."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.20
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.20"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-8.06"
          descrição: "regra de nomenclatura de arquivos: a mesma do A3.04"
          como.registrar: "Preenchido automaticamente: igual ao A3.04 (RQ-6.08). Complementar aos metadados."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.21
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.21"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-8.12"
          descrição: "periodicidade"
          como.registrar: "Periodicidade da cópia de segurança do acervo, compatível com o ritmo de entregas (por exemplo, diária ou semanal)."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.22
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.22"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-8.12"
          descrição: "localização da hospedagem dos dados e regime de transferência internacional, conforme a Lei nº 13.709/2018"
          como.registrar: "Onde os dados ficam hospedados (país) e se há transferência internacional, conforme a Lei nº 13.709/2018."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.23
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.23"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-9.01"
          descrição: "BEP pré-contratual exigido na proposta: sim / não"
          como.registrar: "Sim ou não. Se sim, dizer se é pontuado, nos limites da Lei nº 14.133/2021."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.24
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.24"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-9.02"
          descrição: "prazo de entrega do BEP"
          como.registrar: "Fixado no TR; após a reunião de partida e antes da primeira entrega. [No TR]"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.25
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.25"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-9.07"
          descrição: "treinamento da equipe do órgão: não exigido / exigido, com carga mínima"
          como.registrar: "Exigido automaticamente se o CDE for da fornecedora; caso contrário, o órgão decide.  [No TR ou no BEP]"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.26
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.26"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-11.10"
          descrição: "prazo de verificação, em dias úteis"
          como.registrar: "Prazo da parte requerente para verificar cada entrega, em dias úteis. Compatibilizar com o cronograma do TR."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.27
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.27"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-11.10"
          descrição: "prazo de reapresentação, em dias úteis"
          como.registrar: "Prazo da parte fornecedora líder para reapresentar uma entrega devolvida, em dias úteis."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.28
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.28"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-11.10"
          descrição: "número máximo de reapresentações"
          como.registrar: "Número máximo de reapresentações da mesma entrega antes de configurar inexecução parcial."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.29
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.29"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-11.12"
          descrição: "modelo de registro de decisão"
          como.registrar: "Modelo do órgão ou o modelo nacional (Apêndice J)."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.30
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.30"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-12.04"
          descrição: "marco de atualização do como construído"
          como.registrar: "Marco em que o como construído é atualizado durante a execução; sugestão: a cada medição.  [Antes do edital (obra)]"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A2.31
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A2.31"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 2"
          é.pertencente.a: "IDS_NAC_Bloco_2"
          é.bimbr.origem: "IDS_NAC_RQ-12.08"
          descrição: "prazo de guarda, conforme tabela de temporalidade do órgão"
          como.registrar: "Prazo de guarda dos modelos e registros conforme a tabela de temporalidade do órgão."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.01
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.01"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-6.01"
          descrição: "esquema IFC (hoje IFC4 ou IFC4X3_ADD2)"
          como.registrar: "Esquema vigente na data do edital (hoje IFC4 ou IFC4X3_ADD2); mudança entre marcos só pelo próprio RQ-6.01."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.02
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.02"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-6.03"
          descrição: "disciplinas e sistemas da contratação"
          como.registrar: "Lista fechada; cada item gera um contêiner IFC."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.03
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.03"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-6.06"
          descrição: "código"
          como.registrar: "Código do empreendimento, gravado em IfcProject.Name. Sem código próprio do órgão, é o número do contrato ou, na falta dele, o do processo."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.04
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.04"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-6.08"
          descrição: "regra de nomenclatura do órgão ou 'conforme BEP'"
          como.registrar: "Regra do órgão ou 'conforme BEP'."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.05
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.05"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-6.10"
          descrição: "convenção de nomes de pavimento"
          como.registrar: "Por exemplo: '00 Térreo', '01 Pavimento 1', '-01 Subsolo'."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.06
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.06"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-6.11"
          descrição: "nome da propriedade de catálogo do órgão; sugestão CodigoAmbiente"
          como.registrar: "Só quando o órgão já mantém o código do tipo de ambiente como propriedade; caso contrário, em branco e o código vai em ObjectType."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.07
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.07"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-6.11"
          descrição: "programa de necessidades e seu catálogo de ambientes"
          como.registrar: "Programa de necessidades anexo ao TR e o catálogo de tipos de ambiente. Vários ambientes podem ter o mesmo código de catálogo; o Name é único por ambiente."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.08
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.08"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-6.12"
          descrição: "sistema de classificação adotado: nome e edição ou versão"
          como.registrar: "Nome do sistema de classificação da informação da construção e edição ou versão adotada. A correspondência IFC → classes é fornecida no Apêndice C (aba de correspondência) ou no Apêndice H."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.09
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.09"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-6.15"
          descrição: "nome do conjunto de propriedades da contratação, por exemplo SIGLA_Contratacao"
          como.registrar: "Nome do conjunto de propriedades da contratação, por exemplo SIGLA_Contratacao. Ativo apenas com uso de quantitativos, orçamento, planejamento ou medição."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.10
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.10"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-6.15"
          descrição: "referência da EAP"
          como.registrar: "Referência da EAP: 'Apêndice F' ou o documento do órgão que a define."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.11
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.11"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-6.17"
          descrição: "metro ou milímetro"
          como.registrar: "Unidade de comprimento dos modelos: metro ou milímetro, a mesma em todos os contêineres."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.12
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.12"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-6.18"
          descrição: "fase"
          como.registrar: "Fase em que a origem comum de projeto é fixada; em geral a primeira fase abrangida."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.13
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.13"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-6.19"
          descrição: "código EPSG da zona UTM"
          como.registrar: "Código EPSG da zona UTM do empreendimento em SIRGAS 2000 (por exemplo, 31982 para a zona 22S)."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.14
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.14"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-10.01"
          descrição: "estrutura do primeiro nível da EAP (referência orientativa: grupos B.2 a B.10 do Anexo B da ABNT NBR 12721)"
          como.registrar: "0"
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.15
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.15"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-10.02"
          descrição: "estrutura do código, por exemplo GG.PP.pp"
          como.registrar: "Estrutura do código, por exemplo GG.PP.pp; o primeiro nível é o declarado no RQ-10.01."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.16
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.16"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-10.04"
          descrição: "fase a partir da qual os quantitativos do modelo são a referência"
          como.registrar: "Em geral, projeto executivo."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.17
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.17"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-10.09"
          descrição: "sistema de referência de custo e data-base"
          como.registrar: "Sistema de custos de referência (SINAPI, SICRO ou sistema do ente) e mês e ano de referência dos preços. Com recursos da União, o sistema segue o Decreto nº 7.983/2013."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.18
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.18"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-10.14"
          descrição: "lista, por exemplo: NaoIniciado, EmExecucao, Concluido, Removido"
          como.registrar: "Lista fechada dos valores de StatusExecucao; sugestão: NaoIniciado, EmExecucao, Concluido, Removido."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.19
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.19"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-10.14"
          descrição: "periodicidade ou marco de atualização"
          como.registrar: "Quando a parte fornecedora líder atualiza StatusExecucao e DataConclusao; sugestão: a cada medição."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.20
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.20"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-10.15"
          descrição: "trilha de medição: quantidade por pacote (preço unitário) ou eventos de pagamento (demais regimes)"
          como.registrar: "Decorre do regime: preço unitário → quantidade por pacote; demais regimes → tabela de eventos de pagamento (art. 46, § 9º). Detalhe no Apêndice F."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.21
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.21"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-10.18"
          descrição: "registros de campo digitais admitidos: fotografias, imagens 360°, vídeo, ortomosaico, nuvem de pontos"
          como.registrar: "Lista dos tipos de registro de campo admitidos como evidência complementar (fotografia, 360°, vídeo, ortomosaico, nuvem de pontos) ou 'não admitidos'. Não substituem o StatusExecucao nem o fiscal."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.22
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.22"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-11.04"
          descrição: "IDS aplicável"
          como.registrar: "Em branco se for o IDS nacional do esquema declarado; preencher só se o órgão usar IDS próprio ampliado."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A3.23
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A3.23"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 3"
          é.pertencente.a: "IDS_NAC_Bloco_3"
          é.bimbr.origem: "IDS_NAC_RQ-11.04"
          descrição: "tolerâncias de interferência e posição"
          como.registrar: "Tolerâncias por par de disciplinas; o detalhe vai na matriz de verificação (Apêndice G)."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_A4.01
        classe: BIMBR.Código
        Fatos:
          é.pertencente.a: "IDS_NAC_Anexo_A"
          bimbr.código: "A4.01"
          bimbr.apêndice: "Anexo A"
          bimbr.ficha.bloco: "Bloco 4"
          é.pertencente.a: "IDS_NAC_Bloco_4"
          é.bimbr.origem: "IDS_NAC_RQ-1.05"
          descrição: "condições do financiador: CDE, IDS e pontos de decisão em que atua"
          como.registrar: "Só com o modificador MD-3 (transferência de recursos da União ou de outro ente). Indicar o CDE do financiador, o IDS que ele executa e em que marcos atua."
          bimbr.valor: "Colocar o valor do projeto"

    - Indivíduo:
        nome: IDS_NAC_Fase
        classe: BIMBR.Fase
        Fatos:
          é.pertencente.a: "IDS_NACIONAL"

    - Indivíduo:
        nome: IDS_NAC_Modificador
        classe: BIMBR.Modificador
        Fatos:
          é.pertencente.a: "IDS_NACIONAL"

    - Indivíduo:
        nome: IDS_NAC_Objeto
        classe: BIMBR.Objeto
        Fatos:
          é.pertencente.a: "IDS_NACIONAL"

    - Indivíduo:
        nome: IDS_NAC_Regime
        classe: BIMBR.Regime
        Fatos:
          é.pertencente.a: "IDS_NACIONAL"

    - Indivíduo:
        nome: IDS_NAC_Transição
        classe: BIMBR.Transição
        Fatos:
          é.pertencente.a: "IDS_NACIONAL"

    - Indivíduo:
        nome: IDS_NAC_UsoBIM
        classe: BIMBR.Uso
        Fatos:
          é.pertencente.a: "IDS_NACIONAL"

    - Indivíduo:
        nome: IDS_NAC_RQ-1.01
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-1.01"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Este Anexo integra o Termo de Referência [A1.01 identificação do TR e do processo] e aplica-se à contratação de [A1.02 objeto: projeto, obra, projeto e obra, fiscalização, outro] do empreendimento [A1.03 nome e código do empreendimento]."

    - Indivíduo:
        nome: IDS_NAC_RQ-1.02
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-1.02"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O Anexo regula a produção, a troca, a gestão, a verificação, o aceite e a preservação da informação do empreendimento em BIM, nas fases [A2.01 fases abrangidas]. Não regula a solução técnica de projeto nem a execução física da obra, que seguem o Termo de Referência e as normas técnicas aplicáveis."

    - Indivíduo:
        nome: IDS_NAC_RQ-1.03
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-1.03"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Em caso de divergência, prevalecem, nesta ordem: o Termo de Referência; este Anexo; os apêndices preenchidos pela parte requerente (Apêndices A a J); o Plano de Execução BIM da parte fornecedora líder, que não pode reduzir requisito deste Anexo. Requisitos de natureza F não são alterados pela parte requerente; os de natureza P são completados na ficha de aplicabilidade; os de natureza C só se aplicam quando a ficha ativa a condição correspondente. Desvio de requisito F só é admitido com justificativa técnica registrada na ficha e publicada com o edital."

    - Indivíduo:
        nome: IDS_NAC_RQ-1.04
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-1.04"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte fornecedora líder deve ler o Anexo integralmente e declarar, na proposta ou no Plano de Execução BIM pré-contratual quando exigido, que tem capacidade de cumpri-lo, indicando eventuais pontos que dependam de informação a ser fornecida pela parte requerente."

    - Indivíduo:
        nome: IDS_NAC_RQ-1.05
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-1.05"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : GP ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_MD3-T"
          quando.aplica: "Recursos de transferência (MD-3)."
          bimbr.ativo: "Não"
          bimbr.requisito: "Quando a obra ou o serviço for financiado por transferência de recursos da União, o instrumento de repasse condiciona a transferência à aplicação deste Anexo, nos termos do art. 5º, § 1º, do Decreto nº 10.306/2020. Nesse caso, o ente financiador define os requisitos de informação de seu interesse (capítulo 4) e pode executar a verificação automatizada (A) e receber as entregas no seu CDE [A4.01 condições do financiador: CDE, IDS e pontos de decisão em que atua], sem afastar as responsabilidades da parte requerente perante a parte fornecedora líder."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.01
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.01"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_06-08-09-10"
          quando.aplica: "Usos U-06-U-08-U-09 ou U-10 selecionados."
          bimbr.ativo: "Não"
          bimbr.requisito: "Quando a ficha de aplicabilidade ativar quantitativos, orçamento, planejamento ou acompanhamento da execução, a parte requerente define a EAP no Apêndice F antes da publicação do edital, com o primeiro nível [A3.14 estrutura do primeiro nível da EAP (referência orientativa: grupos B.2 a B.10 do Anexo B da ABNT NBR 12721)]."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.02
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.02"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_06-08-09-10"
          quando.aplica: "Usos U-06-U-08-U-09 ou U-10 selecionados."
          bimbr.ativo: "Não"
          bimbr.requisito: "Os níveis seguintes da EAP são definidos pela parte requerente, conforme a ABNT NBR ISO 21511 (decomposição completa, sem sobreposição, regra dos 100 %), até o nível do pacote de trabalho, que é a unidade de medição e de acompanhamento. Cada pacote tem um código único (CodigoEAP), estável durante toda a contratação, com a estrutura [A3.15 estrutura do código, por exemplo GG.PP.pp]."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.03
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.03"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_06-08-09-10"
          quando.aplica: "Usos U-06-U-08-U-09 ou U-10 selecionados."
          bimbr.ativo: "Não"
          bimbr.requisito: "Cada elemento do modelo pertence a um único pacote da EAP (RQ-6.15); cada pacote pertence a um único grupo do primeiro nível. Um item da planilha orçamentária pode abranger mais de um pacote; nesse caso, a quantidade do item é a soma das quantidades por pacote do relatório de quantitativos (RQ-10.08), e a quantidade atribuída a cada pacote consta de coluna ou tabela anexa à planilha (item × pacote × quantidade), elaborada a partir do relatório de quantitativos, que é a base do valor previsto de cada pacote (RQ-10.13); para item sem representação no modelo, a repartição vem da memória de cálculo (RQ-10.07). Pacote não se confunde com composição de custo: um pacote reúne os itens (composições) necessários a uma parte identificável da obra, e um mesmo elemento pode alimentar vários itens do seu pacote e, quando o Apêndice F assim declarar, itens de outros pacotes (por exemplo, a camada de reboco da parede alimenta o pacote de revestimentos), sem receber mais de um CodigoEAP. A mesma EAP, com os mesmos códigos, é usada no modelo, na planilha orçamentária, no cronograma físico-financeiro e nos boletins de medição; alteração da EAP depois da assinatura só por registro de decisão (Apêndice J) e, quando afetar preço ou prazo, por aditivo."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.04
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.04"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_06-F"
          quando.aplica: "Uso U-06 selecionado-Apêndice F preenchido."
          bimbr.ativo: "Não"
          bimbr.requisito: "Os quantitativos dos serviços indicados no Apêndice F como extraíveis do modelo são obtidos do modelo IFC, por pacote (CodigoEAP) e por elemento (GlobalId), a partir das grandezas e propriedades declaradas no Apêndice F, na fase [A3.16 fase a partir da qual os quantitativos do modelo são a referência]. A classificação pelo sistema adotado serve para localizar e agrupar os elementos; a correspondência com a composição de custo é declarada no Apêndice F e não depende de tabela de correspondência entre a norma e o sistema de custos."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.05
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.05"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_06"
          quando.aplica: "Uso U-06 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "Para cada serviço extraível, o Apêndice F declara, antes da extração e com aprovação da parte requerente: a grandeza do IFC usada (contagem, comprimento, área, volume, ou propriedade específica); a unidade; as inclusões e exclusões; as deduções (por exemplo, vãos); e o arredondamento. Regra não declarada não pode ser exigida nem invocada."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.06
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.06"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_06"
          quando.aplica: "Uso U-06 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "O critério de medição do modelo deve ser o mesmo da composição de custo de referência do sistema declarado na ficha (RQ-10.09). Quando divergirem, o Apêndice F declara a regra de conversão entre a quantidade do modelo e a quantidade orçada."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.07
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.07"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_06"
          quando.aplica: "Uso U-06 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "Quantitativos que não possam ser extraídos do modelo (serviços iniciais, administração da obra, itens sem representação geométrica, ajustes por regra externa) são acompanhados de memória de cálculo que indique a origem e o método, e são identificados no Apêndice F como sem representação no modelo."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.08
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.08"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_06"
          quando.aplica: "Uso U-06 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "Cada extração gera um relatório de quantitativos: planilha ou arquivo de dados exportado da ferramenta de extração, com o contêiner e a revisão do modelo de origem, a data, a ferramenta e, para cada pacote (CodigoEAP), as quantidades por grandeza e a lista dos elementos (GlobalId) de que vieram. O relatório é publicado no CDE junto com o contêiner. A cada nova revisão do modelo, um relatório de divergência lista as quantidades que mudaram e por quê."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.09
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.09"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_08"
          quando.aplica: "Uso U-08 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "A planilha orçamentária traz, para cada item, o CodigoEAP do pacote ou dos pacotes que abrange e o código da composição de referência. O sistema de referência de custo e a data-base dos preços são [A3.17 sistema de referência de custo e data-base]; com recursos da União, a referência segue o Decreto nº 7.983/2013: SINAPI para edificações, SICRO para infraestrutura de transportes, ou sistema justificado nos termos do decreto."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.10
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.10"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_08"
          quando.aplica: "Uso U-08 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "A correspondência entre item de orçamento, pacote e elementos do modelo é conferida cruzando a planilha orçamentária (RQ-10.09), que traz o CodigoEAP de cada item, com o Apêndice F, que registra, para cada pacote e, quando o pacote tiver mais de uma regra de extração, para cada item, a grandeza do modelo que o quantifica e o critério de seleção dos elementos (entidade, tipo, propriedade ou classificação). Todo item é rastreável a pelo menos um pacote; todo elemento do modelo é rastreável a pelo menos um item, salvo elementos declarados como de referência ou sem custo direto."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.11
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.11"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_08"
          quando.aplica: "Uso U-08 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "A planilha orçamentária e a memória de cálculo dos quantitativos têm anotação ou registro de responsabilidade técnica (ART ou RRT), conforme o art. 10 do Decreto nº 7.983/2013, e integram o projeto que acompanha o edital."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.12
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.12"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_08"
          quando.aplica: "Uso U-08 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "A revisão do orçamento acompanha a revisão do modelo: quando o relatório de divergência (RQ-10.08) altera quantidade de um item, a planilha é revisada e a revisão é referenciada ao contêiner e à revisão do modelo que a originou."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.13
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.13"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_08-09"
          quando.aplica: "Usos U-08 ou U-09 selecionados."
          bimbr.ativo: "Não"
          bimbr.requisito: "O cronograma físico-financeiro, exigido na minuta de contrato pelo art. 12 do Decreto nº 7.983/2013 com a especificação física completa das etapas, é estruturado por pacote da EAP: um pacote pode ter mais de uma atividade, uma atividade pertence a um único pacote e cada atividade traz o CodigoEAP. O valor previsto de cada pacote é a soma, item a item, da quantidade atribuída ao pacote multiplicada pelo preço unitário do item, e a soma dos pacotes é igual ao valor do contrato. Sem o uso U-06, a parte requerente fornece a planilha orçamentária e a tabela item × pacote (RQ-10.03), listadas no Apêndice H."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.14
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.14"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_10"
          quando.aplica: "Uso U-10 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "Quando a ficha de aplicabilidade ativar o acompanhamento da execução, cada elemento do modelo recebe, no conjunto de propriedades da contratação (RQ-6.15), as propriedades StatusExecucao, com valor da lista fechada [A3.18 lista, por exemplo: NaoIniciado, EmExecucao, Concluido, Removido], e DataConclusao (data). As propriedades são atualizadas pela parte fornecedora líder a cada marco [A3.19 periodicidade ou marco de atualização] e verificadas pela fiscalização."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.15
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.15"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_10"
          quando.aplica: "Uso U-10 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "A sistemática de medição decorre do regime de execução declarado na ficha (RQ-4.01) e é registrada no Apêndice F antes do edital, em uma de duas trilhas. Na empreitada por preço unitário, mede-se a quantidade executada de cada pacote (unidades, comprimento, área ou volume dos elementos executados), extraída do modelo pela regra do Apêndice F. Nos regimes por preço global, empreitada integral, tarefa, contratação integrada e semi-integrada, a medição é por etapas do cronograma físico-financeiro vinculadas a metas de resultado (Lei nº 14.133/2021, art. 46, § 9º): o Apêndice F traz a tabela de eventos de pagamento, com a etapa ou o resultado, o critério de conclusão, a evidência e o valor ou percentual de cada evento, e o modelo com StatusExecucao atualizado é a evidência de que a etapa se concluiu — não a origem de uma quantidade a pagar. Cada evento indica os pacotes (CodigoEAP) ou a parte de pacote (lista de elementos) a que se refere; um evento pode reunir vários pacotes, e um pacote pode ser pago em mais de um evento. A trilha aplicável é [A3.20 trilha de medição: quantidade por pacote (preço unitário) ou eventos de pagamento (demais regimes)]."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.16
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.16"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_06-10"
          quando.aplica: "Usos U-06 ou U-10 selecionados."
          bimbr.ativo: "Não"
          bimbr.requisito: "Serviço que não corresponde a um elemento próprio do modelo — camada de material (chapisco, emboço, reboco, pintura em parede multicamada), insumo ou serviço auxiliar de uma composição (argamassa de assentamento, formas, escoramento, andaimes) — não exige elemento adicional. Camada de material tem quantidade extraída do IfcMaterialLayerSet do elemento que a contém (espessura da camada e área da face, com as deduções declaradas), e sua execução é registrada na medição pela lista dos elementos em que foi executada (GlobalId), sem propriedade adicional no modelo. Insumo ou serviço auxiliar é medido com o pacote do elemento que o contém, pela composição de referência. A camada pode pertencer a pacote diferente do elemento que a contém; o vínculo é declarado no Apêndice F pelo material da camada, e o StatusExecucao do elemento refere-se ao seu próprio pacote. Quando o órgão quiser acompanhar a execução do revestimento no próprio modelo, exige no Apêndice C que ele seja modelado como elemento próprio (IfcCovering) ou exportado como parte da parede (IfcBuildingElementPart agregada ao IfcWall), com CodigoEAP e StatusExecucao; nesse caso, o Apêndice F indica se a quantidade vem da parede ou das partes, para que nada seja contado duas vezes. A exportação das camadas com espessura, ou dos revestimentos como elemento próprio ou parte, quando exigidos, é conferida no teste de interoperabilidade (RQ-9.09)."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.17
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.17"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_10"
          quando.aplica: "Uso U-10 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "O boletim de medição lista, por CodigoEAP, os pacotes medidos e, em cada um, os itens da planilha correspondentes (preço unitário) ou os eventos de pagamento concluídos (demais regimes), com a quantidade ou o evento, o valor, a referência ao contêiner e à revisão do modelo em que o StatusExecucao foi atualizado e, para serviços de camada ou eventos parciais, a lista dos elementos (GlobalId) a que a medição se refere. A medição da execução física não aguarda aceite; a divergência entre o boletim e o modelo é tratada no RQ-12.02. A partir desses dados, a parte requerente pode apurar, por pacote e por grupo, o avanço físico e o valor previsto, medido e pago em cada data, em qualquer regime; o Anexo não impõe indicadores, impõe que os dados que os permitem existam e sejam consistentes."

    - Indivíduo:
        nome: IDS_NAC_RQ-10.18
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-10.18"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL : PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_GEO"
          quando.aplica: "Ficha admite registros de campo georreferenciados."
          bimbr.ativo: "Ver ficha"
          bimbr.requisito: "Quando a ficha de aplicabilidade o admitir [A3.21 registros de campo digitais admitidos: fotografias, imagens 360°, vídeo, ortomosaico, nuvem de pontos], registros de campo georreferenciados podem integrar a evidência de execução e de medição, desde que carreguem data, autoria, localização, contrato, revisão do modelo de referência e vínculo ao elemento, ao pacote (CodigoEAP) ou ao marco a que se referem, e sejam publicados no CDE. Os registros complementam e não substituem a atualização do StatusExecucao nem a responsabilidade do fiscal que atesta o avanço físico; a vistoria remota, quando a fonte de recursos e o Termo de Referência a admitirem, apoia-se neles."

    - Indivíduo:
        nome: IDS_NAC_RQ-11.01
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-11.01"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente designa, por ato próprio e antes da primeira entrega: o gestor do contrato; o fiscal técnico; e o responsável pela gestão da informação, que pode ser o próprio fiscal. Os nomes constam do ato de designação, não deste Anexo."

    - Indivíduo:
        nome: IDS_NAC_RQ-11.02
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-11.02"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Sempre que houver Plano de Execução BIM (RQ-9.02), a parte fornecedora líder designa nele: o responsável técnico pela informação de cada disciplina ou frente, com ART ou RRT; e o coordenador BIM, responsável pela federação, pela compatibilização, pelo controle de qualidade e autoverificação e pela comunicação com a parte requerente, com ART ou RRT que inclua essa atividade. A função pode ser acumulada com a de responsável técnico de uma disciplina quando a carga e a qualificação o permitirem."

    - Indivíduo:
        nome: IDS_NAC_RQ-11.03
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-11.03"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "null"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A responsabilidade pelo conteúdo da informação é da parte fornecedora líder até o aceite e permanece quanto a vícios ocultos nos termos do contrato. A verificação pela parte requerente não transfere essa responsabilidade."

    - Indivíduo:
        nome: IDS_NAC_RQ-11.04
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-11.04"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ A : G : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Toda entrega formal passa por três tipos de verificação: A, verificação automatizada de esquema e de requisitos pelo IDS nacional do esquema declarado e das fases abrangidas ou, se o órgão adotar outro, pelo [A3.22 IDS aplicável]; G, verificação geométrica e de coordenação conforme a matriz de verificação (Apêndice G), com tolerâncias [A3.23 tolerâncias de interferência e posição]; T, análise técnica e documental pela equipe da parte requerente."

    - Indivíduo:
        nome: IDS_NAC_RQ-11.05
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-11.05"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte fornecedora líder executa a verificação A antes de submeter e, quando a entrega envolver mais de uma disciplina, também a verificação G, anexando os relatórios correspondentes (relatório IDS, relatório de coordenação, ocorrências BCF abertas e fechadas). A parte requerente faz triagem antes da análise técnica: identificação conforme o capítulo 6, arquivos legíveis, relatórios de autoverificação presentes, vínculo ao plano de entregas (Apêndice D) e estado correto no CDE. Pacote que falhe na triagem é devolvido sem análise, e o prazo de verificação não se inicia."

    - Indivíduo:
        nome: IDS_NAC_RQ-11.06
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-11.06"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente repete a verificação A com o mesmo IDS, diretamente ou por quem o Apêndice G indicar (apoio técnico ou, com MD-3, o financiador), pode amostrar a verificação G e realiza a verificação T, aplicando os critérios da seção 7 da ABNT NBR ISO 19650-4 (ambiente comum de dados, conformidade, continuidade, comunicação, consistência, completude). Resultado conforme na verificação A não comprova adequação técnica, normativa ou funcional; o aceite exige a verificação T. O resultado dos três tipos de verificação é registrado em relatório de verificação único por entrega, com identificação do contêiner e da revisão, data de submissão, resultado de cada tipo de verificação, não conformidades com o RQ violado, resultado final, prazo de reapresentação, se houver, responsável e data."

    - Indivíduo:
        nome: IDS_NAC_RQ-11.07
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-11.07"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Os critérios de aceite de cada entrega constam da matriz de verificação (Apêndice G), preenchida antes do início da produção. Nenhuma geometria, propriedade, classificação, documento, formato ou evidência constitui causa autônoma de rejeição se não decorrer de requisito identificável neste Anexo, nos apêndices preenchidos, no edital ou no contrato. Requisito novo ou alterado durante a execução é formalizado por registro de decisão e avaliado quanto a escopo, prazo, custo e aceite antes de ser exigido; quando afetar preço ou prazo, depende de aditivo."

    - Indivíduo:
        nome: IDS_NAC_RQ-11.08
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-11.08"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O resultado da verificação é um de três: Conforme; Conforme com ressalvas, quando as não conformidades não impedem o uso da informação para a decisão daquele ponto, com lista de correções e prazo; Não conforme, com devolução. Cada não conformidade é classificada por severidade: bloqueante (impede o uso pretendido, a decisão, a medição ou o recebimento), maior (compromete requisito relevante, corrigível sem invalidar o pacote), menor (baixo impacto) ou observação (recomendação, sem caráter de não conformidade). Uma não conformidade bloqueante determina o resultado Não conforme; maiores e menores admitem Conforme com ressalvas. Cada ressalva tem identificação, responsável, prazo e comprovação da correção, registrados no CDE; ressalva não corrigida no prazo é não conformidade na entrega seguinte e não pode ser reaberta como nova ressalva; nenhuma ressalva relativa à informação exigida permanece aberta no recebimento definitivo. Os requisitos do capítulo 6 só admitem Conforme ou Não conforme."

    - Indivíduo:
        nome: IDS_NAC_RQ-11.09
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-11.09"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "As evidências da verificação (relatórios IDS, relatórios de coordenação, arquivos BCF, pareceres e listas de verificação) são registradas no CDE, vinculadas ao contêiner e à revisão verificados, e integram o processo administrativo."

    - Indivíduo:
        nome: IDS_NAC_RQ-11.10
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-11.10"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente verifica em até [A2.26 prazo de verificação, em dias úteis] da submissão. A parte fornecedora líder reapresenta em até [A2.27 prazo de reapresentação, em dias úteis] da devolução. Reapresentações além de [A2.28 número máximo de reapresentações] por entrega configuram inexecução parcial, nos termos do Termo de Referência."

    - Indivíduo:
        nome: IDS_NAC_RQ-11.11
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-11.11"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O aceite é ato formal do fiscal técnico, identificando contêiner, revisão e resultado, registrado no CDE e no processo administrativo. O aceite muda o estado do contêiner para Publicado (ABNT NBR ISO 19650-1) e é condição para a medição correspondente."

    - Indivíduo:
        nome: IDS_NAC_RQ-11.12
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-11.12"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Decisões da parte requerente que alterem prazo, escopo ou conteúdo da informação (por exemplo, dispensa justificada de um item da matriz, mudança de fase, aceite com ressalvas) são registradas em registro de decisão, no modelo [A2.29 modelo de registro de decisão], publicado no CDE e referenciando o requisito afetado pelo seu identificador."

    - Indivíduo:
        nome: IDS_NAC_RQ-12.01
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-12.01"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_MD4-Sem"
          quando.aplica: "Sem o modificador MD-4."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A medição das parcelas que correspondem a entregas de informação (projeto, modelo de execução, como construído) depende do aceite (RQ-11.11) dos contêineres previstos para o ponto de decisão correspondente no Apêndice D. Submeter uma entrega não gera direito a medição, e o início da etapa seguinte pressupõe a conclusão e a aprovação da anterior (Lei nº 14.133/2021, art. 46, § 6º); não há aceite tácito, salvo disposição expressa do contrato."

    - Indivíduo:
        nome: IDS_NAC_RQ-12.02
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-12.02"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_10a"
          quando.aplica: "Uso U-10 selecionado-sem o modificador MD-4."
          bimbr.ativo: "Não"
          bimbr.requisito: "Quando o acompanhamento da execução estiver ativado, a medição física segue a trilha do RQ-10.15 e o boletim do RQ-10.17. Divergência entre o boletim e o StatusExecucao dos elementos do pacote suspende a medição do pacote ou do evento até a correção; para camadas de material, a conferência é feita pela lista de elementos do boletim (RQ-10.16)."

    - Indivíduo:
        nome: IDS_NAC_RQ-12.03
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-12.03"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_MD4-Sem"
          quando.aplica: "Sem o modificador MD-4."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Entregas aceitas com ressalvas (RQ-11.08) são medidas; a lista de correções e o prazo constam do relatório de verificação, e o não atendimento no prazo é tratado como não conformidade na medição seguinte."

    - Indivíduo:
        nome: IDS_NAC_RQ-12.04
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-12.04"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : G : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_11-F5-F6"
          quando.aplica: "Fases F5–F6 abrangidas (uso U-11)."
          bimbr.ativo: "Não"
          bimbr.requisito: "Quando a fase de execução estiver abrangida e o uso U-11 for selecionado, o modelo é atualizado progressivamente durante a obra para refletir o executado, a cada marco [A2.30 marco de atualização do como construído], com StatusExecucao e DataConclusao, quando o acompanhamento da execução estiver ativado (RQ-10.14), e com a geometria e as propriedades alteradas em relação ao projeto."

    - Indivíduo:
        nome: IDS_NAC_RQ-12.05
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-12.05"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_11-F5-F6"
          quando.aplica: "Fases F5–F6 abrangidas (uso U-11)."
          bimbr.ativo: "Não"
          bimbr.requisito: "A revisão final do como construído é entregue antes do recebimento definitivo, acompanhada de relatório de diferenças entre projeto e executado, por disciplina ou, quando houver EAP, por pacote, com referência às ocorrências BCF e aos registros de decisão que motivaram cada alteração."

    - Indivíduo:
        nome: IDS_NAC_RQ-12.06
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-12.06"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_MD4-Sem"
          quando.aplica: "Sem o modificador MD-4."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O recebimento provisório do objeto, ou de etapa, pressupõe que todos os contêineres previstos no Apêndice D para aquele ponto estejam no estado Publicado no CDE. O recebimento definitivo pressupõe a entrega final do RQ-12.07 e, quando aplicável, o como construído do RQ-12.05 e a informação para operação do Apêndice I, verificada por amostragem conforme o Apêndice G e aceita com a participação da área que vai operar o ativo. Prazos e efeitos dos recebimentos são os do art. 140 da Lei nº 14.133/2021 e do Termo de Referência ou, na concessão e na parceria público-privada (OB-8), os do contrato de concessão."

    - Indivíduo:
        nome: IDS_NAC_RQ-12.07
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-12.07"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL : PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A entrega final consolida, no CDE: todos os contêineres publicados, na última revisão (os IFC, quando houver); os documentos derivados; os arquivos de autoria, quando exigidos (RQ-6.04); os relatórios de extração (quando houver), de verificação e de aceite; os registros de decisão; a exportação do acervo do RQ-8.13, que já contém as ocorrências BCF e a trilha de auditoria; e, quando ativada a informação para operação, as instruções de atualização do modelo e dos dados (Apêndice I, linha Documentos). Antes do recebimento definitivo, a parte requerente confirma a abertura e a leitura do acervo exportado em visualizador de IFC independente do software de autoria e do CDE da contratação. Com o modificador MD-3, a entrega final é a evidência técnica da prestação de contas do instrumento de repasse, e o gestor do programa indica no Apêndice D quais contêineres a instruem."

    - Indivíduo:
        nome: IDS_NAC_RQ-12.08
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-12.08"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente preserva o acervo da entrega final em formatos abertos, com os metadados do RQ-8.06, pelo prazo [A2.31 prazo de guarda, conforme tabela de temporalidade do órgão], em repositório institucional de sua responsabilidade."

    - Indivíduo:
        nome: IDS_NAC_RQ-12.09
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-12.09"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_MD4-Sem"
          quando.aplica: "Sem o modificador MD-4."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Os direitos autorais patrimoniais disponíveis sobre projetos, modelos e demais contêineres entregues são cedidos à parte requerente, sem limitação, no ato da contratação, conforme o art. 6º, IX, do Decreto nº 10.306/2020, mediante declaração da parte fornecedora líder. Órgãos não abrangidos pelo decreto definem a cessão ou a licença no Termo de Referência, assegurando no mínimo o uso, a reprodução e a atualização da informação para operação, manutenção e novas contratações sobre o mesmo ativo. Sigilo conforme o Termo de Referência e a legislação."

    - Indivíduo:
        nome: IDS_NAC_RQ-12.10
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-12.10"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Casos omissos e dúvidas de interpretação deste Anexo são resolvidos pela parte requerente por registro de decisão (Apêndice J), respeitando a ordem de prevalência do RQ-1.03 e sem criar requisito novo fora das hipóteses de aditivo. Nova versão do Anexo Nacional BIM não altera contratos em curso; a adoção em contrato vigente depende de aditivo e de registro de decisão."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.01
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.01"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente declara na ficha de aplicabilidade o objeto da contratação [A2.02 OB-1 a OB-9], os modificadores aplicáveis [A2.03 MD-1 a MD-4, se houver] e o regime de execução [A2.04 regime do art. 46 da Lei nº 14.133/2021]. Os requisitos condicionais deste Anexo são ativados conforme o declarado; objeto não declarado impede a publicação do edital com este Anexo."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.02
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.02"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente identifica as decisões administrativas que a informação deve apoiar, entre: aprovação de cada fase abrangida; aprovação do orçamento de referência; medição; recebimento provisório e definitivo; transição para a operação; aceite de intervenção na operação; reversão ao poder concedente; e [A2.05 outras decisões do órgão, se houver]. Cada decisão é associada a um marco do plano de entregas (Apêndice D)."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.03
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.03"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Todo requisito de troca de informação exigido da parte fornecedora líder deve rastrear-se, na matriz de requisitos (Apêndice B), a uma decisão do RQ-4.02 e a um uso BIM selecionado no capítulo 5. Requisito sem essa ligação não é exigível."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.04
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.04"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente declara no inventário (Apêndice H), antes do edital, os recursos que fornece à parte fornecedora líder: modelos de referência ou do ativo, levantamentos, programa de necessidades, bibliotecas de objetos, padrões e modelos de documento, com versão e grau de confiabilidade (verificado, não verificado, indicativo). A parte fornecedora líder pode confiar no que é declarado verificado e deve conferir o restante."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.05
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.05"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : GP : MA ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_MD3"
          quando.aplica: "Modificador MD-3."
          bimbr.ativo: "Não"
          bimbr.requisito: "Com o modificador MD-3, a ficha de aplicabilidade identifica o gestor do programa, a mandatária ou agente financeiro, quando houver, e o ente executor, e declara o que cada um faz com a informação: definir requisitos, verificar por IDS (verificação A, por amostragem ou integral), receber entregas no próprio CDE, ou apenas ser informado. Os requisitos de interesse desses atores constam da ficha como requisitos da parte requerente, sem duplicidade de exigência à parte fornecedora líder (RQ-1.05). A verificação pela mandatária não transfere a ela a responsabilidade técnica pelo projeto, pelo orçamento ou pela execução."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.06
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.06"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_OB_03-04"
          quando.aplica: "Objetos OB-3 e OB-4 (modelos fornecidos)."
          bimbr.ativo: "Não"
          bimbr.requisito: "Nos objetos OB-3 e OB-4, os modelos que a parte requerente fornece devem cumprir o capítulo 6 e estar no estado Publicado no CDE antes da publicação do edital, com relatório de verificação automatizada anexo. Adaptações e atualizações feitas pela parte fornecedora líder são revisões próprias, com registro de decisão, sem alterar o contêiner fornecido."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.07
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.07"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_MD1"
          quando.aplica: "Modificador MD-1."
          bimbr.ativo: "Não"
          bimbr.requisito: "Com o modificador MD-1, a parte requerente declara na ficha se fornece levantamento das condições existentes (fase F0), com método, data, precisão e cobertura, ou se o levantamento faz parte do objeto contratado. Sem levantamento declarado, a parte fornecedora líder não responde por divergência entre o existente e o modelado."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.08
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.08"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_OB_06"
          quando.aplica: "Objeto OB-6."
          bimbr.ativo: "Não"
          bimbr.requisito: "No objeto OB-6, a ficha de aplicabilidade e os Apêndices A a D, G e H estão completos no anteprojeto (contratação integrada) ou no projeto básico (contratação semi-integrada) que integra o edital, porque a parte fornecedora líder os usa para precificar o projeto que ainda vai elaborar. Alteração posterior desses apêndices é alteração do objeto."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.09
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.09"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ G : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_OB_01"
          quando.aplica: "Objeto OB-1 ou levantamento incluído em outro objeto."
          bimbr.ativo: "Não"
          bimbr.requisito: "No objeto OB-1, ou quando o levantamento integrar outro objeto, a ficha declara a precisão exigida [A2.06 precisão posicional e dimensional], a cobertura [A2.07 o que se levanta: envoltória, interiores, redes, terreno] e o método admitido [A2.08 topografia, varredura a laser, fotogrametria, cadastro]. O produto é o modelo do existente conforme o capítulo 6 e o Apêndice C (fase F0), acompanhado de relatório de precisão e de proveniência; elementos não levantados são declarados como tal, e não inferidos."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.10
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.10"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_OB_03"
          quando.aplica: "Objeto OB-3."
          bimbr.ativo: "Não"
          bimbr.requisito: "No objeto OB-3, a parte requerente declara os limites de alteração do projeto de referência [A2.09 o que pode e o que não pode ser alterado na adaptação]. A parte fornecedora líder registra toda alteração como revisão própria, com memorial de adaptação e registro de decisão, e responde pelo que alterou; o autor do projeto de referência permanece responsável pelo que não foi alterado. Elementos alterados recebem marcação declarada no Apêndice C do órgão. O modelo adaptado, em IFC e com o histórico das alterações, é devolvido a quem forneceu o projeto de referência e, quando houver, à mandatária, nos marcos do Apêndice D, para que a informação não se perca entre a referência, a adaptação, a execução e a análise."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.11
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.11"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : G : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_OB_05"
          quando.aplica: "Objeto OB-5."
          bimbr.ativo: "Não"
          bimbr.requisito: "No objeto OB-5, a parte fornecedora líder produz, antes da execução de cada frente e como primeiro marco do Apêndice D, o modelo de execução em IFC a partir do projeto licitado, conforme o capítulo 6 e o Apêndice C na fase F4. A parte fornecedora líder responde pela fidelidade do modelo ao projeto licitado; divergência encontrada é ocorrência (BCF) resolvida pela parte requerente antes da execução, e não decisão da parte fornecedora líder. O modelo de execução aceito é a base do como construído (capítulo 12)."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.12
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.12"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_OB_07"
          quando.aplica: "Objeto OB-7."
          bimbr.ativo: "Não"
          bimbr.requisito: "No objeto OB-7, o modelo do ativo fornecido (Apêndice H) ou produzido no início do contrato é a referência da operação. Cada intervenção que altere elemento, sistema ou espaço gera atualização do modelo e dos dados do Apêndice I, entregue no marco definido [A2.10 periodicidade ou evento de atualização] e aceita conforme o capítulo 11. No mesmo marco, a parte fornecedora líder confere por amostragem a correspondência entre o modelo, o sistema de manutenção do órgão e o ativo físico e corrige as divergências. A ABNT NBR ISO 19650-3 orienta o processo; a informação permanece do órgão e é entregue íntegra ao fim do contrato (RQ-12.07 e RQ-12.09)."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.13
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.13"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_OB_08"
          quando.aplica: "Objeto OB-8."
          bimbr.ativo: "Não"
          bimbr.requisito: "No objeto OB-8, o poder concedente é a parte requerente. A informação de projeto, obra e operação é mantida durante todo o prazo conforme este Anexo, com auditoria da informação [A2.11 periodicidade da auditoria] e reversão, ao fim do contrato ou nos marcos previstos, de todos os contêineres em formato aberto, com o modelo do ativo atualizado e legível sem software da concessionária. A reversão da informação é condição do encerramento."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.14
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.14"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_MD1"
          quando.aplica: "Modificador MD-1."
          bimbr.ativo: "Não"
          bimbr.requisito: "Com o modificador MD-1, elementos existentes mantidos, existentes a demolir e novos são distinguidos por propriedade declarada no Apêndice C do órgão [A2.12 propriedade e valores, por exemplo: Existente, Demolir, Novo], e o modelo do existente não é alterado além do levantado."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.15
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.15"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ G : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_MD2"
          quando.aplica: "Modificador MD-2."
          bimbr.ativo: "Não"
          bimbr.requisito: "Com o modificador MD-2, a ficha designa quem federa os modelos dos lotes e mantém a origem comum [A2.13 parte requerente, gerenciadora (OB-9) ou lote líder]. Cada lote entrega conforme este Anexo e responde pelas interferências internas; interferências entre lotes são registradas como ocorrências do órgão e resolvidas por registro de decisão."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.16
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.16"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_MD4"
          quando.aplica: "Modificador MD-4."
          bimbr.ativo: "Não"
          bimbr.requisito: "Com o modificador MD-4, a equipe própria do órgão assume as obrigações da parte fornecedora líder, inclusive o Plano de Execução BIM; a verificação e o aceite cabem a setor distinto do que produz. O Anexo é adotado por ato do órgão e vale como padrão interno. Não há medição para pagamento, recebimento contratual nem cessão de direitos: o aceite interno de cada fase e a entrega final (RQ-12.07) encerram a produção."

    - Indivíduo:
        nome: IDS_NAC_RQ-4.17
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-4.17"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Antes de publicar o edital, a parte requerente declara na ficha de aplicabilidade as providências prévias que a habilitam a receber e verificar a informação: CDE operacional (RQ-8.01); equipe própria, financiador ou apoio contratado (OB-9) para as verificações A, G e T; procedimento de verificação definido e, convém, testado em modelo de exemplo; e capacitação da equipe de fiscalização na leitura de modelos e relatórios. Providência não atendida é registrada com prazo e responsável; a ausência de CDE operacional impede o recebimento da primeira entrega."

    - Indivíduo:
        nome: IDS_NAC_RQ-5.01
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-5.01"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente seleciona na ficha de aplicabilidade os usos da lista nacional que se aplicam à contratação: [A2.14 usos selecionados U-01 a U-15]. Sempre que a contratação incluir produção de projeto, os usos U-03 a U-07 são obrigatórios nas fases abrangidas que correspondem ao momento de cada uso (seção 5.1). Essa regra é do próprio Anexo e está alinhada ao art. 4º do Decreto nº 10.306/2020."

    - Indivíduo:
        nome: IDS_NAC_RQ-5.02
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-5.02"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Uso não selecionado não gera requisito, não é avaliado e não pode fundamentar rejeição. Os requisitos do capítulo 6 aplicam-se independentemente dos usos selecionados."

    - Indivíduo:
        nome: IDS_NAC_RQ-5.03
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-5.03"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente pode declarar usos adicionais [A2.15 usos adicionais do órgão, se houver], cada um com: nome; definição em uma frase; fases em que se aplica; resultado esperado; evidência de verificação; requisitos de informação que ativa no Apêndice C. Uso adicional sem esses seis itens não é exigível."

    - Indivíduo:
        nome: IDS_NAC_RQ-5.04
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-5.04"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Cada uso selecionado tem, na matriz de requisitos (Apêndice B), a decisão que apoia (RQ-4.02), o resultado esperado, o marco em que o resultado é entregue e a evidência de verificação (Apêndice G). O resultado é o critério de aceite do uso; a ferramenta que o produz é escolha da parte fornecedora líder (seção 3.2)."

    - Indivíduo:
        nome: IDS_NAC_RQ-5.05
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-5.05"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A inclusão de uso após a publicação do edital só é admitida por aditivo, com revisão dos Apêndices B, C, D e G e do preço, quando couber."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.01
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.01"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Os modelos devem ser entregues no formato IFC, conforme a ABNT NBR ISO 16739-1, no [A3.01 esquema IFC (hoje IFC4 ou IFC4X3_ADD2)] declarado na ficha de aplicabilidade, na versão vigente na data de publicação do edital, e confirmado no Plano de Execução BIM. O esquema declarado vale para toda a contratação; a mudança de esquema entre marcos é admitida quando prevista na ficha ou aprovada por registro de decisão (Apêndice J), com atualização do Plano de Execução BIM, do plano de entregas e do IDS aplicável, preservação das revisões anteriores e teste de que identificadores, propriedades e relações exigidos permanecem íntegros após a conversão."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.02
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.02"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Cada arquivo IFC deve ser válido contra o esquema declarado (sem erros de sintaxe nem de estrutura) antes de ser submetido. Pode ser usado qualquer validador de esquema IFC — por exemplo, o serviço de validação da buildingSMART ou verificador equivalente — e o relatório acompanha a entrega."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.03
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.03"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Os modelos são entregues em um contêiner IFC por disciplina ou sistema, conforme a lista [A3.02 disciplinas e sistemas da contratação], contendo cada um apenas os elementos da sua disciplina. Subdivisão adicional (por edificação, bloco, zona ou fase) é admitida quando justificada no Plano de Execução BIM, mantidas a identificação do RQ-6.06, a origem comum, a ausência de duplicidade e a possibilidade de reunir e verificar os contêineres em conjunto."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.04
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.04"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Este Anexo não exige arquivos de autoria em formato nativo de software. Quando a parte requerente os requerer, o faz por requisito próprio do Termo de Referência, com justificativa formal (seção 3.2), sempre como complemento ao IFC e nunca em sua substituição; nesse caso, a versão do software acompanha o arquivo. A ausência de arquivo de autoria não afeta a verificação nem o aceite da informação, que se dão sobre o IFC."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.05
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.05"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Os arquivos devem ser entregues sem senha, sem compactação proprietária e sem vínculo a arquivos externos não entregues. Os relatórios de verificação, coordenação e extração são entregues em formato legível sem software específico (PDF/A) e, quando registrarem ocorrências, também em BCF."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.06
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.06"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Conjunto mínimo de identificação, em cada contêiner IFC: na entidade IfcProject, o código do empreendimento em Name ([A3.03 código]), o nome em LongName e a fase em Phase, com o nome legível da fase abrangida (F0 a F7, por exemplo Projeto básico), sem concatenação de códigos; na entidade IfcSite, o endereço do empreendimento (país, UF, município, CEP, logradouro), no atributo SiteAddress (IfcPostalAddress) quando o esquema for IFC4 e no conjunto Pset_Address quando for IFC4X3_ADD2; na entidade IfcBuilding, o nome da edificação em LongName e o uso em Pset_BuildingCommon.OccupancyType; no esquema IFC4X3_ADD2, o tipo de intervenção em Pset_ProjectCommon.ProjectType (NEWBUILD, RENOVATION, MODIFICATION, REPAIR, OPERATIONMAINTENANCE); as partes requerente e fornecedora líder como atores (IfcActor com IfcOrganization, Identification = CNPJ), e, quando designados, o gestor e o fiscal do contrato e o responsável técnico de cada disciplina (IfcActor com IfcPerson, Identification = matrícula ou registro profissional, nunca CPF); o instrumento contratual (tipo e número) e o documento de responsabilidade técnica (ART ou RRT, com número) como IfcDocumentInformation associados ao IfcProject. A substituição do gestor ou do fiscal do contrato vale a partir da revisão seguinte de cada contêiner e não obriga a reemitir os já publicados. Sem código próprio do órgão, o código do empreendimento é o número do contrato ou, na falta dele, o do processo. Campo que não se aplica ao empreendimento fica vazio, sem N/A ou equivalente."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.07
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.07"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "As informações de identificação do empreendimento devem ser idênticas em todos os contêineres do mesmo empreendimento e iguais às do modelo de referência fornecido pela parte requerente, quando houver. Quando o empreendimento tiver identificador no Cadastro Integrado de Projetos de Investimento (CIPI, ObrasGov), esse identificador é registrado no IfcProject, na propriedade IdentificadorCIPI do conjunto de propriedades da contratação, e como metadado do empreendimento no CDE (RQ-8.06); ele não substitui o código do empreendimento nem identifica contêineres."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.08
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.08"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A identificação vive dentro do modelo. O nome do arquivo segue a regra de nomenclatura [A3.04 regra de nomenclatura do órgão ou conforme BEP] e não substitui os campos do RQ-6.06."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.09
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.09"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Todo contêiner deve ter a hierarquia espacial IfcProject → IfcSite → IfcBuilding → IfcBuildingStorey, com um IfcSite por terreno e ao menos um IfcBuilding. Empreendimento com mais de uma edificação ou bloco pode usar um IfcBuilding para cada um ou um único IfcBuilding para o conjunto; a opção é declarada no Plano de Execução BIM e vale para todas as disciplinas. No segundo caso, o plano diz como cada bloco é identificado. Todo elemento físico deve estar contido em um pavimento (IfcBuildingStorey); elementos que atravessam pavimentos são contidos no pavimento em que se iniciam, e não são admitidos elementos fora da estrutura espacial."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.10
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.10"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Os pavimentos devem ter Name conforme a convenção [A3.05 convenção de nomes de pavimento], idêntico em todas as disciplinas, e Elevation com a cota real do pavimento."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.11
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.11"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Os ambientes devem ser modelados como IfcSpace, com: Name igual ao identificador único do ambiente no empreendimento (o número da planta); LongName igual à denominação; e o código de catálogo do tipo de ambiente do programa de necessidades registrado em ObjectType (local previsto pela ABNT NBR ISO 16739-1 para a categoria funcional do espaço) ou, quando o órgão já o mantiver como propriedade, na propriedade [A3.06 nome da propriedade de catálogo do órgão; sugestão CodigoAmbiente] do conjunto de propriedades da contratação, declarada na ficha de aplicabilidade. Referência: [A3.07 programa de necessidades e seu catálogo de ambientes]. Obrigatório nas fases indicadas no Apêndice C. Todo IfcSpace está contido em um pavimento e tem área e volume calculáveis a partir da geometria."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.12
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.12"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Todo elemento físico, todo IfcSpace e cada IfcBuilding recebem classificação pelo sistema de classificação da informação da construção declarado na ficha [A3.08 sistema de classificação adotado: nome e edição ou versão], nas tabelas que esse sistema destina, respectivamente, aos elementos da construção, aos espaços e aos tipos de edificação. A classificação é registrada como IfcClassificationReference (Identification = código; Name = termo) associada a IfcClassification com o nome e a edição do sistema, nas fases indicadas no Apêndice C. A correspondência entre entidade IFC, PredefinedType e classe do sistema adotado é fornecida pela parte requerente (Apêndice C, aba de correspondência, ou Apêndice H); código em propriedade de texto livre não vale como classificação."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.13
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.13"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O código de classificação de cada elemento é o da tabela de correspondência fornecida pela parte requerente (RQ-6.12). Quando o sistema não detalhar o elemento, admite-se o código do nível superior disponível, registrado no Plano de Execução BIM; a lacuna do sistema não é não conformidade da parte fornecedora líder."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.14
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.14"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O identificador global (GlobalId) de cada objeto deve permanecer o mesmo entre revisões do modelo enquanto o objeto for o mesmo. Um GlobalId novo só é admitido quando o objeto é de fato outro (substituído, dividido ou recriado), e a mudança consta do registro de revisão."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.15
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.15"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_06-08-09-10"
          quando.aplica: "Usos U-06-U-08-U-09 ou U-10 selecionados."
          bimbr.ativo: "Não"
          bimbr.requisito: "Quando a ficha de aplicabilidade ativar quantitativos, orçamento, planejamento ou medição, cada elemento físico deve ter o conjunto de propriedades [A3.09 nome do conjunto de propriedades da contratação, por exemplo SIGLA_Contratacao] — nome próprio do órgão, sem o prefixo Pset_, reservado pela ABNT NBR ISO 16739-1 aos conjuntos do esquema — com a propriedade CodigoEAP (texto), contendo o código do pacote da estrutura analítica [A3.10 referência da EAP] a que o elemento pertence. Um elemento pertence a um único pacote."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.16
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.16"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Propriedades exigidas pela parte requerente além do RQ-6.15 devem estar listadas na matriz de nível de informação necessária (Apêndice C), com nome, tipo de dado, unidade e fase. Propriedade não listada não é exigível. Propriedade que já exista na ABNT NBR ISO 16739-1 é exigida no seu conjunto de origem (Pset_ ou Qto_), com o nome exato da norma; propriedade própria da parte requerente vai a conjunto com nome próprio, sem os prefixos Pset_ e Qto_, reservados aos conjuntos do esquema, nem prefixo reservado a normas brasileiras, e com nome sem espaços, acentos ou caracteres especiais."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.17
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.17"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "As unidades do projeto devem ser as do Sistema Internacional: comprimento em [A3.11 metro ou milímetro], área em metro quadrado, volume em metro cúbico, declaradas em IfcUnitAssignment e iguais em todos os contêineres."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.18
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.18"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ G ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Todos os contêineres do empreendimento compartilham a mesma origem e orientação de projeto. A parte requerente as define no inventário de recursos fornecidos (Apêndice H), por modelo de referência, levantamento topográfico, desenho ou texto que indique o ponto de origem, a cota de referência e a direção do norte. Na falta dessa definição, a parte fornecedora líder as fixa até a fase [A3.12 fase]. Em qualquer caso, ficam registradas no Plano de Execução BIM. A federação dos modelos não pode exigir deslocamento ou rotação."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.19
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.19"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O IfcSite deve conter as coordenadas geográficas do ponto de referência do terreno (RefLatitude, RefLongitude, RefElevation) no sistema geodésico SIRGAS 2000. Quando o esquema permitir, a correspondência entre a origem de projeto e o sistema de coordenadas projetadas deve ser registrada em IfcMapConversion e IfcProjectedCRS, com o código EPSG [A3.13 código EPSG da zona UTM]."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.20
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.20"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ G : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Cada elemento usa a entidade IFC e, quando o esquema prevê, o tipo predefinido (PredefinedType) correspondentes à sua função: uma parede não é modelada como laje, uma porta não é modelada como mobiliário. Não são admitidos elementos duplicados (mesma geometria e posição em um mesmo contêiner ou entre contêineres de disciplinas diferentes), salvo elementos de referência declarados no Plano de Execução BIM."

    - Indivíduo:
        nome: IDS_NAC_RQ-6.21
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-6.21"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Elementos genéricos (IfcBuildingElementProxy e, no IFC4X3_ADD2, também IfcBuiltElement usado sem subtipo) só são admitidos quando o esquema não oferecer entidade adequada ao elemento. Cada uso é justificado e listado no Plano de Execução BIM, com a identificação dos elementos e a classificação, pelo sistema adotado, que supre a semântica ausente. O IDS lista os elementos genéricos do modelo; a parte requerente confere essa lista com o Plano de Execução BIM, e elemento genérico não listado é não conformidade."

    - Indivíduo:
        nome: IDS_NAC_RQ-7.01
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-7.01"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Cada fase abrangida pela contratação (RQ-1.02) tem um marco de aceite de fase, no qual a totalidade da informação daquela fase é submetida para a decisão correspondente do RQ-4.02. A parte requerente pode fixar marcos intermediários [A2.16 marcos intermediários, se houver], declarados no plano de entregas (Apêndice D) antes do edital."

    - Indivíduo:
        nome: IDS_NAC_RQ-7.02
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-7.02"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O plano de entregas (Apêndice D) lista, para cada marco: os contêineres a entregar; a disciplina ou sistema; o formato (RQ-6.01); a fase (RQ-6.06); a parte responsável; o estado esperado no CDE após o aceite; as dependências entre contêineres; e a referência aos critérios de verificação (Apêndice G). O plano é preenchido pela parte requerente antes do edital e detalhado pela parte fornecedora líder no Plano de Execução BIM sem alterar marcos nem conteúdo."

    - Indivíduo:
        nome: IDS_NAC_RQ-7.03
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-7.03"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A entrega em cada marco é um pacote fechado: todos os contêineres listados para o marco, submetidos juntos no CDE, acompanhados dos relatórios de autoverificação (RQ-11.05) e de uma lista de conteúdo. Pacote com contêiner faltante ou relatório ausente não é recebido para verificação e o prazo de análise não se inicia."

    - Indivíduo:
        nome: IDS_NAC_RQ-7.04
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-7.04"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : G : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O pacote de um marco de projeto contém, no mínimo: um contêiner IFC por disciplina (RQ-6.03); o modelo federado ou a instrução de federação (origem comum, RQ-6.18); o relatório de verificação IDS; o relatório de coordenação com as ocorrências BCF quando houver mais de uma disciplina; e os documentos derivados listados no Apêndice D para a fase (memoriais, quantitativos, orçamento, cronograma, conforme os usos selecionados)."

    - Indivíduo:
        nome: IDS_NAC_RQ-7.05
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-7.05"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente estabelece no Termo de Referência o prazo de análise de cada pacote e o prazo de reapresentação (RQ-11.10), por marco e proporcionais ao tamanho do pacote. Alteração de marco, de conteúdo de pacote ou de prazo após a assinatura é registrada em registro de decisão (RQ-11.12) e refletida no Apêndice D e no Plano de Execução BIM, com nova revisão publicada no CDE."

    - Indivíduo:
        nome: IDS_NAC_RQ-7.06
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-7.06"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A matriz de nível de informação necessária (Apêndice C) é a única fonte do que cada objeto deve conter em cada fase, em informação geométrica, alfanumérica e documentação, conforme a ISO 7817-1. A parte requerente adota a tabela nacional mínima e a amplia em [A2.17 ampliações do órgão ao Apêndice C, se houver]; não pode reduzi-la. A única exceção é a dispensa de um item para um marco específico, quando a fase não permitir produzi-lo (por exemplo, dado de fabricante antes da especificação do produto), por registro de decisão (RQ-11.12) que identifique o item e o marco."

    - Indivíduo:
        nome: IDS_NAC_RQ-7.07
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-7.07"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "null"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Informação não exigida no Apêndice C para a fase não é avaliada e sua ausência não constitui não conformidade. Informação além da exigida é admitida, mas não pode contradizer a exigida nem comprometer a legibilidade do contêiner."

    - Indivíduo:
        nome: IDS_NAC_RQ-7.08
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-7.08"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A informação exigida em uma fase é mantida e atualizada nas fases seguintes: o pacote de uma fase contém a informação das fases anteriores abrangidas, na versão vigente, de modo que o modelo de cada fase seja completo por si. Isso não significa copiar todo o acervo para a operação: o que passa à fase F7 é o que o Apêndice I seleciona, com rastreabilidade ao acervo preservado (RQ-12.08)."

    - Indivíduo:
        nome: IDS_NAC_RQ-7.09
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-7.09"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Os documentos derivados (desenhos, memoriais, planilhas, relatórios, imagens e vistas) são contêineres do plano de entregas, com a mesma fase e revisão do modelo de que derivam. Os desenhos seguem as normas brasileiras de representação da disciplina (para arquitetura, ABNT NBR 6492). Divergência entre documento derivado e modelo é não conformidade do critério de consistência (RQ-11.06)."

    - Indivíduo:
        nome: IDS_NAC_RQ-7.10
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-7.10"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_U_14"
          quando.aplica: "Uso U-14 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "Quando o uso U-14 for selecionado, a parte fornecedora líder entrega, junto com o modelo de cada fase abrangida, um registro dos riscos à saúde e à segurança que permanecem para a execução, a operação e a manutenção, estruturado conforme a ABNT NBR ISO 19650-6. Cada risco é vinculado ao elemento ou ao espaço do modelo (GlobalId), e o registro é atualizado no como construído e entregue a quem opera (Apêndice I)."

    - Indivíduo:
        nome: IDS_NAC_RQ-8.01
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-8.01"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O CDE da contratação é fornecido e administrado por [A2.18 parte requerente (padrão) ou parte fornecedora líder, com as condições de acesso e de entrega do acervo]. A administração inclui a criação de credenciais, a definição de permissões e a guarda da trilha de auditoria. A verificação e o aceite ocorrem exclusivamente no CDE da contratação; o CDE interno da parte fornecedora líder, quando existir, serve à produção e não é usado pela parte requerente para fiscalizar. Quando o CDE da contratação for fornecido pela parte fornecedora líder, a mudança de estado para Publicado e Arquivado cabe à parte requerente, a trilha de auditoria e a exportação do acervo (RQ-8.07, RQ-8.13) são conferidas pela parte requerente a cada marco, e o acesso do órgão não cessa com o contrato antes da entrega final."

    - Indivíduo:
        nome: IDS_NAC_RQ-8.02
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-8.02"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A solução adotada deve ser proporcional ao porte da contratação. Plataforma dedicada ou repositório controlado são admitidos, desde que garantam: estados da informação (RQ-8.04), permissões por papel (RQ-8.07), preservação de revisões (RQ-8.08) e trilha de auditoria (RQ-8.07). A solução é declarada na ficha de aplicabilidade e confirmada no Plano de Execução BIM."

    - Indivíduo:
        nome: IDS_NAC_RQ-8.03
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-8.03"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Toda entrega formal de contêiner de informação ocorre no CDE. Contêiner enviado por outro meio (correio eletrônico, mídia física, link avulso) não é considerado entregue para fins de prazo, verificação, aceite ou medição."

    - Indivíduo:
        nome: IDS_NAC_RQ-8.04
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-8.04"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O CDE da contratação opera com os quatro estados da informação da ABNT NBR ISO 19650-1 e da ABNT PR 1015: Em andamento (E), Compartilhado (C), Publicado (P) e Arquivado (A). Quando a plataforma usar rótulos próprios, a parte requerente declara na ficha de aplicabilidade a correspondência de cada rótulo com esses quatro estados [A2.19 correspondência dos rótulos da plataforma; estações internas de verificação, se houver]. Estações internas de verificação, se existirem, são subdivisões do estado Compartilhado e não criam estado novo. Cada contêiner tem, a qualquer momento, um único estado."

    - Indivíduo:
        nome: IDS_NAC_RQ-8.05
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-8.05"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Transições: de Em andamento para Compartilhado, pela parte fornecedora líder, após a autoverificação e a autorização da submissão do RQ-11.05 (ABNT NBR ISO 19650-2, 5.7.2 e 5.7.3); de Compartilhado para Publicado, apenas pela parte requerente, no ato de aceite do RQ-11.11; para Arquivado, quando uma revisão posterior do mesmo contêiner for publicada ou ao encerramento (capítulo 12). Contêiner devolvido como não conforme retorna a Em andamento, com o resultado da verificação registrado no CDE, e é reapresentado como nova revisão (ABNT NBR ISO 19650-2, 5.7.4). O estado é um metadado do contêiner no CDE; quando a plataforma não tiver esse recurso, admite-se indicar o estado pela pasta, desde que o histórico da plataforma registre cada mudança (quem, quando e de qual estado para qual)."

    - Indivíduo:
        nome: IDS_NAC_RQ-8.06
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-8.06"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Cada contêiner no CDE carrega, no mínimo, os metadados: estado; finalidade da emissão, que corresponde ao código de estado da ABNT NBR ISO 19650-1 (para informação, para coordenação, para aprovação, para execução, como construído); revisão; fase (mesma lista da seção 4.4); disciplina ou sistema (mesma lista do RQ-6.03); autor; data de submissão; e, quando aceito, data e responsável pelo aceite. O empreendimento carrega, como metadados de nível superior, o código do empreendimento, o tipo e o número do instrumento contratual e, quando houver, o identificador CIPI (RQ-6.07). A regra de nomenclatura de arquivos [A2.20 regra de nomenclatura de arquivos: a mesma do A3.04] é complementar e não dispensa os metadados; o nome do contêiner é estável ao longo da contratação, e a revisão é registrada como metadado, não no nome. Quando a plataforma não tiver campos de metadados, eles são registrados em lista de entregas mantida no próprio CDE, e a revisão pode constar do nome do arquivo."

    - Indivíduo:
        nome: IDS_NAC_RQ-8.07
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-8.07"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O acesso ao CDE é concedido por papel (seção 4.1; RQ-11.01 e RQ-11.02), com credencial nominal por pessoa; credenciais compartilhadas não são admitidas, e a relação de papéis e permissões consta do Plano de Execução BIM. Órgãos de controle interno e externo recebem, a pedido e sem ônus, perfil de leitura sobre todo o acervo e a trilha de auditoria, inclusive quando o CDE não for da parte requerente. O CDE mantém trilha de auditoria de todas as ações sobre contêineres (envio, mudança de estado, download, exclusão lógica), com identificação de quem, o quê e quando, exportável em formato aberto a pedido de qualquer das partes."

    - Indivíduo:
        nome: IDS_NAC_RQ-8.08
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-8.08"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Qualquer alteração em contêiner Compartilhado ou Publicado gera nova revisão. As revisões anteriores são preservadas, sem sobrescrita nem exclusão, e a sequência de revisões fica visível no CDE."

    - Indivíduo:
        nome: IDS_NAC_RQ-8.09
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-8.09"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Ocorrências sobre os modelos (interferências, dúvidas, pendências, não conformidades da verificação automatizada (A) ou geométrica (G)) são registradas em formato BCF, referenciando o GlobalId dos elementos envolvidos, o contêiner e a revisão. O modelo não é retransmitido a cada ocorrência."

    - Indivíduo:
        nome: IDS_NAC_RQ-8.10
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-8.10"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Comunicações formais que produzam efeito contratual (aprovação, devolução, aceite, alteração de prazo ou escopo) são registradas no CDE e no processo administrativo, com referência cruzada entre os dois registros."

    - Indivíduo:
        nome: IDS_NAC_RQ-8.11
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-8.11"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Cada ocorrência BCF tem um responsável, um prazo e um estado (aberta, em tratamento, resolvida, fechada). O fechamento é ato de quem abriu a ocorrência ou da parte requerente."

    - Indivíduo:
        nome: IDS_NAC_RQ-8.12
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-8.12"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O administrador do CDE mantém cópia de segurança do acervo com periodicidade [A2.21 periodicidade] e plano de continuidade em caso de indisponibilidade da plataforma, e declara na ficha [A2.22 localização da hospedagem dos dados e regime de transferência internacional, conforme a Lei nº 13.709/2018]. A parte requerente avalia, de forma proporcional e conforme a ABNT NBR ISO 19650-5, se o empreendimento contém informação sensível (segurança pública, instalações críticas) e, em caso positivo, declara na ficha de aplicabilidade as restrições de acesso e de compartilhamento. Dados pessoais são tratados conforme a Lei nº 13.709/2018 (LGPD)."

    - Indivíduo:
        nome: IDS_NAC_RQ-8.13
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-8.13"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Ao encerramento do contrato, ou quando a parte requerente solicitar, o acervo completo do CDE é exportado em formatos abertos — contêineres em todas as revisões, metadados, ocorrências BCF e trilha de auditoria — e migrado para o repositório institucional da parte requerente preservando os metadados do RQ-8.06 e a relação entre revisões. A exportação integra a entrega final (RQ-12.07)."

    - Indivíduo:
        nome: IDS_NAC_RQ-9.01
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-9.01"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_BEP"
          quando.aplica: "Ficha exige BEP pré-contratual."
          bimbr.ativo: "Ver ficha"
          bimbr.requisito: "Quando a ficha de aplicabilidade o exigir [A2.23 BEP pré-contratual exigido na proposta: sim / não], a proponente apresenta com a proposta o Plano de Execução BIM pré-contratual, com: abordagem para atender ao Anexo; equipe proposta e funções; capacidade e experiência em BIM; plano de mobilização; riscos identificados para a entrega da informação. Serve à análise de capacidade e ao entendimento dos requisitos (ABNT NBR ISO 19650-2, 5.3.2); só é pontuado se o edital assim dispuser, nos limites da Lei nº 14.133/2021."

    - Indivíduo:
        nome: IDS_NAC_RQ-9.02
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-9.02"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre-A"
          quando.aplica: "Sempre - valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Sempre que a contratação incluir produção de informação em BIM, a parte fornecedora líder entrega o Plano de Execução BIM pós-contratual no prazo fixado no Termo de Referência [A2.24 prazo de entrega do BEP], após a reunião de partida e antes da primeira entrega. O plano é aprovado pela parte requerente antes da primeira submissão; entrega feita sem BEP aprovado não é recebida."

    - Indivíduo:
        nome: IDS_NAC_RQ-9.03
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-9.03"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Conteúdo mínimo do BEP pós-contratual (modelo no Apêndice E): identificação do contrato e do empreendimento (RQ-6.06); usos selecionados e resultados (cap. 5); equipe, com o responsável técnico de cada disciplina e o coordenador BIM (RQ-11.02); matriz de responsabilidades por contêiner; softwares e versões que a equipe usará e esquema IFC declarado (RQ-6.01), como informação, sem gerar requisito; origem de projeto e georreferenciamento (RQ-6.18, 6.19); plano de entregas detalhado por equipe, coerente com o Apêndice D; rotina de coordenação, federação e autoverificação (RQ-11.05); uso do CDE (cap. 8) e nomenclatura (RQ-6.08); riscos para a entrega da informação e respostas (ABNT NBR ISO 19650-2, 5.3.6); gestão de mudanças do próprio plano; treinamento previsto. A parte fornecedora líder declara no BEP os objetos, bibliotecas e componentes de terceiros com restrição de licença ou de uso; a entrega em IFC não pode depender deles para ser lida, verificada ou atualizada."

    - Indivíduo:
        nome: IDS_NAC_RQ-9.04
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-9.04"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O BEP não altera, reduz nem condiciona requisito deste Anexo ou dos apêndices preenchidos. Onde o BEP divergir, prevalece o Anexo (RQ-1.03). A aprovação do BEP pela parte requerente não convalida divergência."

    - Indivíduo:
        nome: IDS_NAC_RQ-9.05
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-9.05"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O BEP é atualizado sempre que mudar equipe, ferramenta, marco ou método relevante, com nova revisão publicada no CDE e comunicada à parte requerente. Mudança que afete marco ou conteúdo de pacote exige registro de decisão (RQ-11.12)."

    - Indivíduo:
        nome: IDS_NAC_RQ-9.06
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-9.06"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A equipe da parte fornecedora líder inclui profissionais habilitados nas disciplinas do objeto, com ART ou RRT, e experiência em produção de informação em BIM demonstrada no BEP (Decreto nº 10.306/2020, art. 6º, VII e § 2º). A qualificação técnica exigível na licitação é a do edital, nos termos do art. 67 da Lei nº 14.133/2021; o BEP não a substitui nem a amplia."

    - Indivíduo:
        nome: IDS_NAC_RQ-9.07
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-9.07"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_CDE"
          quando.aplica: "CDE fornecido pela parte fornecedora líder ou treinamento exigido na ficha."
          bimbr.ativo: "Ver ficha"
          bimbr.requisito: "Quando o CDE da contratação for fornecido pela parte fornecedora líder (RQ-8.01), ou quando a ficha o exigir [A2.25 treinamento da equipe do órgão: não exigido / exigido, com carga mínima], a parte fornecedora líder treina a equipe da parte requerente, sem ônus, no acesso ao CDE, na leitura dos modelos em visualizador de IFC e na leitura dos relatórios de verificação, com carga e momento definidos no BEP. O treinamento não inclui software de autoria."

    - Indivíduo:
        nome: IDS_NAC_RQ-9.08
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-9.08"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente realiza reunião de partida com a parte fornecedora líder após a assinatura, com pauta mínima: leitura conjunta da ficha de aplicabilidade e dos apêndices preenchidos; entrega dos recursos do Apêndice H; acesso ao CDE; calendário de marcos; prazo e conteúdo do BEP. A ata é o primeiro registro publicado no CDE."

    - Indivíduo:
        nome: IDS_NAC_RQ-9.09
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-9.09"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Antes da primeira entrega, a parte fornecedora líder executa teste de interoperabilidade: exporta amostra de cada disciplina em IFC no esquema declarado, com classificação, espaços e propriedades da contratação; executa o IDS do Anexo; submete no CDE com os metadados do RQ-8.06. O relatório do teste integra o BEP aprovado. Quando uma informação exigida não passar ao IFC, o relatório indica a causa (limitação da ferramenta, erro de configuração da exportação ou falta de classe adequada no esquema) e o tratamento adotado. Falha no teste é corrigida antes da primeira entrega, sem prorrogar marco."

    - Indivíduo:
        nome: IDS_NAC_RQ-9.10
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Requisitos"
          bimbr.código: "RQ-9.10"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL : PR ]"
          bimbr.verificar: "[ T ]"
          é.quando.aplica: "IDS_NACIONAL_Aplica_Sempre"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Os recursos fornecidos pela parte requerente e declarados verificados no Apêndice H (modelo de referência, bibliotecas com classificação e propriedades da contratação, modelos de documento) devem ser usados como fornecidos. A parte fornecedora líder comunica, na mobilização, inconsistência encontrada neles; a correção é da parte requerente e registrada em registro de decisão."

    - Indivíduo:
        nome: IDS_NAC_C-03
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "C-03"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Comum"
          bimbr.objeto: "Edificação"
          entidade.ifc: "IfcBuilding"
          tipo.ifc: "[ — ]"
          descrição: "Classe de tipo de edificação (tabela de edificações do sistema adotado) — um código por edificação"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Tipos de edificação"

    - Indivíduo:
        nome: IDS_NAC_C-05
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "C-05"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Comum"
          bimbr.objeto: "Ambiente"
          entidade.ifc: "IfcSpace"
          tipo.ifc: "[ — ]"
          descrição: "Classe de espaço (tabela de espaços do sistema adotado)"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Espaços"

    - Indivíduo:
        nome: IDS_NAC_A-01
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "A-01"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Arquitetura"
          bimbr.objeto: "Parede de vedação"
          entidade.ifc: "IfcWall"
          tipo.ifc: "[ STANDARD : PARTITIONING ]"
          descrição: "Parede"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_A-02
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "A-02"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Arquitetura"
          bimbr.objeto: "Porta"
          entidade.ifc: "IfcDoor"
          tipo.ifc: "[ DOOR ]"
          descrição: "Portas"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_A-03
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "A-03"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Arquitetura"
          bimbr.objeto: "Janela"
          entidade.ifc: "IfcWindow"
          tipo.ifc: "[ WINDOW ]"
          descrição: "Janelas"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_A-04
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "A-04"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Arquitetura"
          bimbr.objeto: "Revestimento de piso"
          entidade.ifc: "IfcCovering"
          tipo.ifc: "[ FLOORING ]"
          descrição: "Revestimento de piso"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_A-05
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "A-05"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Arquitetura"
          bimbr.objeto: "Forro"
          entidade.ifc: "IfcCovering"
          tipo.ifc: "[ CEILING ]"
          descrição: "Forros"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_A-06
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "A-06"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Arquitetura"
          bimbr.objeto: "Revestimento de parede"
          entidade.ifc: "IfcCovering"
          tipo.ifc: "[ CLADDING ]"
          descrição: "Acabamento de parede"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_A-07
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "A-07"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Arquitetura"
          bimbr.objeto: "Cobertura / telhado"
          entidade.ifc: "IfcRoof"
          tipo.ifc: "[ — ]"
          descrição: "Telhado"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_A-08
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "A-08"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Arquitetura"
          bimbr.objeto: "Escada"
          entidade.ifc: "IfcStair"
          tipo.ifc: "[ — ]"
          descrição: "Escada"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_A-09
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "A-09"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Arquitetura"
          bimbr.objeto: "Rampa"
          entidade.ifc: "IfcRamp"
          tipo.ifc: "[ — ]"
          descrição: "Rampa"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_A-10
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "A-10"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Arquitetura"
          bimbr.objeto: "Guarda-corpo / corrimão"
          entidade.ifc: "IfcRailing"
          tipo.ifc: "[ GUARDRAIL : HANDRAIL ]"
          descrição: "Guarda-corpo · Corrimão"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_A-11
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "A-11"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Arquitetura"
          bimbr.objeto: "Aparelho sanitário"
          entidade.ifc: "IfcSanitaryTerminal"
          tipo.ifc: "[ WASHHANDBASIN : TOILETPAN : SINK : SHOWER ]"
          descrição: "Elementos terminais em instalações hidráulicas"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_E-01
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "E-01"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Estrutura"
          bimbr.objeto: "Fundação direta (sapata, bloco, radier)"
          entidade.ifc: "IfcFooting"
          tipo.ifc: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          descrição: "Sapata · Bloco de fundação · Radier"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_E-02
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "E-02"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Estrutura"
          bimbr.objeto: "Estaca"
          entidade.ifc: "IfcPile"
          tipo.ifc: "[ — ]"
          descrição: "Estaca"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_E-03
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "E-03"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Estrutura"
          bimbr.objeto: "Pilar"
          entidade.ifc: "IfcColumn"
          tipo.ifc: "[ COLUMN ]"
          descrição: "Pilar"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_E-04
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "E-04"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Estrutura"
          bimbr.objeto: "Viga"
          entidade.ifc: "IfcBeam"
          tipo.ifc: "[ BEAM ]"
          descrição: "Viga"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_E-05
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "E-05"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Estrutura"
          bimbr.objeto: "Laje"
          entidade.ifc: "IfcSlab"
          tipo.ifc: "[ FLOOR : ROOF : BASESLAB ]"
          descrição: "Laje"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_E-06
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "E-06"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Estrutura"
          bimbr.objeto: "Parede estrutural"
          entidade.ifc: "IfcWall"
          tipo.ifc: "[ STANDARD : SHEAR ]"
          descrição: "Parede"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-01
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-01"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Tubulação de água"
          entidade.ifc: "IfcPipeSegment"
          tipo.ifc: "[ RIGIDSEGMENT ]"
          descrição: "Elementos distribuidores em instalações hidráulicas"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-02
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-02"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Conexão hidráulica"
          entidade.ifc: "IfcPipeFitting"
          tipo.ifc: "[ — ]"
          descrição: "Elementos conectores em instalações hidráulicas"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-03
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-03"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Registro / válvula"
          entidade.ifc: "IfcValve"
          tipo.ifc: "[ — ]"
          descrição: "Elementos controladores de fluxo em instalações hidráulicas"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-04
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-04"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Reservatório"
          entidade.ifc: "IfcTank"
          tipo.ifc: "[ STORAGE ]"
          descrição: "Elementos para reservação de água potável"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-05
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-05"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Tubulação de esgoto / pluvial"
          entidade.ifc: "IfcPipeSegment"
          tipo.ifc: "[ RIGIDSEGMENT : GUTTER ]"
          descrição: "Elementos distribuidores em instalações sanitárias · Esgotamento de águas pluviais"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-06
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-06"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Caixa de inspeção / gordura / passagem"
          entidade.ifc: "IfcDistributionChamberElement"
          tipo.ifc: "[ INSPECTIONCHAMBER : TRENCH : SUMP ]"
          descrição: "Elementos de inspeção de instalações sanitárias"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-07
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-07"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Quadro de distribuição"
          entidade.ifc: "IfcElectricDistributionBoard"
          tipo.ifc: "[ DISTRIBUTIONBOARD : CONSUMERUNIT ]"
          descrição: "Quadro de distribuição residencial · Painel geral de baixa tensão"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-08
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-08"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Disjuntor / dispositivo de proteção"
          entidade.ifc: "IfcProtectiveDevice"
          tipo.ifc: "[ CIRCUITBREAKER : RESIDUALCURRENTCIRCUITBREAKER ]"
          descrição: "Disjuntores"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-09
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-09"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Eletroduto / eletrocalha"
          entidade.ifc: "IfcCableCarrierSegment"
          tipo.ifc: "[ CONDUITSEGMENT : CABLETRAYSEGMENT ]"
          descrição: "Condutos"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-10
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-10"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Circuito / condutor"
          entidade.ifc: "IfcCableSegment"
          tipo.ifc: "[ CABLESEGMENT : CONDUCTORSEGMENT ]"
          descrição: "Circuitos · Elementos condutores de corrente"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-11
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-11"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Tomada"
          entidade.ifc: "IfcOutlet"
          tipo.ifc: "[ POWEROUTLET : DATAOUTLET ]"
          descrição: "Elementos para o fornecimento de corrente"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-12
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-12"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Interruptor"
          entidade.ifc: "IfcSwitchingDevice"
          tipo.ifc: "[ TOGGLESWITCH ]"
          descrição: "Interruptores"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-13
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-13"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Luminária"
          entidade.ifc: "IfcLightFixture"
          tipo.ifc: "[ POINTSOURCE : DIRECTIONSOURCE ]"
          descrição: "Elementos de iluminação de uso geral · Iluminação de emergência"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-14
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-14"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Equipamento de climatização"
          entidade.ifc: "IfcUnitaryEquipment"
          tipo.ifc: "[ SPLITSYSTEM : AIRCONDITIONINGUNIT ]"
          descrição: "Elementos de expansão direta – unidades compactas"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-15
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-15"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Duto de ar"
          entidade.ifc: "IfcDuctSegment"
          tipo.ifc: "[ RIGIDSEGMENT ]"
          descrição: "Duto rígido · Duto de ar de exaustão"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-16
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-16"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Difusor / grelha"
          entidade.ifc: "IfcAirTerminal"
          tipo.ifc: "[ DIFFUSER : GRILLE : REGISTER ]"
          descrição: "Elementos para difusão de ar"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-17
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-17"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Hidrante / extintor"
          entidade.ifc: "IfcFireSuppressionTerminal"
          tipo.ifc: "[ HOSEREEL : FIREHYDRANT ]"
          descrição: "Elementos para controle de crescimento e supressão de incêndio"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-18
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-18"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "Detector / alarme / sinalização de emergência"
          entidade.ifc: "IfcSensor / IfcAlarm"
          tipo.ifc: "[ SMOKESENSOR : BELL : LIGHT ]"
          descrição: "Detecção de incêndio · Alerta de incêndio"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NAC_I-19
        classe: BIMBR.Requer
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Disciplinas"
          bimbr.código: "I-19"
          é.pertencente.a: "IDS_NAC_Anexo_C"
          bimbr.disciplina: "Instalações"
          bimbr.objeto: "SPDA (captação, descida, aterramento)"
          entidade.ifc: "IfcCableSegment / IfcJunctionBox"
          tipo.ifc: "[ — ]"
          descrição: "Elementos de sistemas de proteção a descargas atmosféricas"
          código.órgão: "Código no sistema adotado (preenchido pelo órgão)"
          bimbr.tabela.do.sistema: "Elementos da construção"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_BEP
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ Ficha exige BEP pré-contratual ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_CDE
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ CDE fornecido pela parte fornecedora líder ou treinamento exigido na ficha ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_GEO
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ Ficha admite registros de campo georreferenciados ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_MD1
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ Modificador MD-1 ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_MD2
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ Modificador MD-2 ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_MD3
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ Modificador MD-3 ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_MD3-T
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ Modificador MD-3 Recursos de transferência ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_MD4
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ Modificador MD-4 ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_MD4-Sem
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ MD-4 Sem Modificador ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_OB_01
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ OB-1 ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_OB_03
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ OB-3 ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_OB_03-04
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ OB-3 : OB-4 modelos fornecidos ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_OB_05
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ OB-5 ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_OB_06
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ OB-6 ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_OB_07
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ OB-7 ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_OB_08
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ OB-8 ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_Sempre
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ Sempre ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_Sempre-A
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ Sempre - valor no Apêndice A ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_U_06
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ U-06 Selecionado ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_U_06-08-09-10
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ U-06 : U-08 : U-09 : U-10 ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_U_06-10
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ U-06 : U-10 Selecionados ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_U_06-F
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ U-06 Selecionado Apêndice F preenchido]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_U_08
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ U-08 Selecionado ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_U_08-09
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ U-08 : U09 Selecionados ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_U_10
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ U-10 Selecionado ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_U_10a
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ U-10 Selecionado-sem modificador MD-4 ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_U_11-F5-F6
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ U-11 : F5 : F6 abrangidas ]"

    - Indivíduo:
        nome: IDS_NACIONAL_Aplica_U_14
        classe: BIMBR.Aplicar
        Fatos:
          é.pertencente.a: "IDS_NACIONAL_Aplicabilidade"
          quando.aplica: "[ U-14 Selecionado ]"

    - Indivíduo:
        nome: NBR15965
        classe: Normativos
        Fatos:
          norma: "NBR 15.965"
          tema: "Normas"
          subtema: "Classificação de Projeto e Construção"
          descrição: "Norma Brasileira para a classificação de objetos da construção"

    - Indivíduo:
        nome: 0P.Parte2
        classe: NBR.Parte
        Fatos:
          é.pertencente.a: "NBR15965"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Normas"
          subtema: "Parte 2 da NBR 15.965"
          descrição: "Parte 2 - Publicada em 2012"

    - Indivíduo:
        nome: 0P
        classe: NBR.0P
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Normas"
          subtema: "Propriedades"
          descrição: "Propriedades dos objetos - Derivada de Tabela 49 da Omniclass"

    - Indivíduo:
        nome: 0P.10
        classe: NBR.P.Endereçamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Endereçamento"
          descrição: "Propriedades de identificação"

    - Indivíduo:
        nome: 0P.10.10.00
        classe: NBR.P.Endereçamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Endereçamento"
          descrição: "Códigos de identificação das edificações"

    - Indivíduo:
        nome: 0P.10.10.00.00
        classe: NBR.P.Endereçamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Endereçamento"
          descrição: "Nome da edificação"

    - Indivíduo:
        nome: 0P.10.10.01
        classe: NBR.P.Endereçamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Endereçamento"
          descrição: "Código de identificação do local"

    - Indivíduo:
        nome: 0P.10.10.03
        classe: NBR.P.Endereçamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Endereçamento"
          descrição: "Tipo de local"

    - Indivíduo:
        nome: 0P.10.10.05
        classe: NBR.P.Endereçamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Endereçamento"
          descrição: "Código de identificação do marco"

    - Indivíduo:
        nome: 0P.10.10.07
        classe: NBR.P.Endereçamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Endereçamento"
          descrição: "Grupo da edificação"

    - Indivíduo:
        nome: 0P.10.10.11
        classe: NBR.P.Endereçamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Endereçamento"
          descrição: "Número da edificação"

    - Indivíduo:
        nome: 0P.10.10.13
        classe: NBR.P.Endereçamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Endereçamento"
          descrição: "Endereço"

    - Indivíduo:
        nome: 0P.10.10.13.01
        classe: NBR.P.Endereçamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Endereçamento"
          descrição: "Tipo de logradouro"

    - Indivíduo:
        nome: 0P.10.10.13.02
        classe: NBR.P.Endereçamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Endereçamento"
          descrição: "Nome do logradouro"

    - Indivíduo:
        nome: 0P.10.10.13.03
        classe: NBR.P.Endereçamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Endereçamento"
          descrição: "Número no logradouro"

    - Indivíduo:
        nome: 0P.10.10.13.04
        classe: NBR.P.Endereçamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Endereçamento"
          descrição: "Complemento no logradouro"

    - Indivíduo:
        nome: 0P.10.10.13.05
        classe: NBR.P.Endereçamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Endereçamento"
          descrição: "Código de Endereçamento Postal CEP"

    - Indivíduo:
        nome: 0P.10.20
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação funcional"
          descrição: "Identificações de ambientes"

    - Indivíduo:
        nome: 0P.10.20.01
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação funcional"
          descrição: "Número do pavimento"

    - Indivíduo:
        nome: 0P.10.20.03
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação funcional"
          descrição: "Nome designado do ambiente"

    - Indivíduo:
        nome: 0P.10.20.05
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação funcional"
          descrição: "Nome padrão do ambiente"

    - Indivíduo:
        nome: 0P.10.20.07
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação funcional"
          descrição: "Número designado do ambiente"

    - Indivíduo:
        nome: 0P.10.20.09
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação funcional"
          descrição: "Número do ambiente"

    - Indivíduo:
        nome: 0P.10.20.11
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação funcional"
          descrição: "Rota de fuga"

    - Indivíduo:
        nome: 0P.10.30
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação funcional"
          descrição: "Identificações de ocupação"

    - Indivíduo:
        nome: 0P.10.30.01
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação funcional"
          descrição: "Classe de ocupação"

    - Indivíduo:
        nome: 0P.10.30.03
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação funcional"
          descrição: "Grupo funcional dos ocupantes"

    - Indivíduo:
        nome: 0P.10.30.05
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação funcional"
          descrição: "Demografia dos ocupantes"

    - Indivíduo:
        nome: 0P.10.30.07
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação funcional"
          descrição: "Ocupantes animais"

    - Indivíduo:
        nome: 0P.10.40.00
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Identificações de resultados de serviço de construção"

    - Indivíduo:
        nome: 0P.10.40.01
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Categoria"

    - Indivíduo:
        nome: 0P.10.40.01.01
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Subcategoria"

    - Indivíduo:
        nome: 0P.10.40.03
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Versão"

    - Indivíduo:
        nome: 0P.10.40.05
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Atributo Material ID Ref (padrão gbXML)"

    - Indivíduo:
        nome: 0P.10.40.07
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Atributo Object ID (padrão gbXML)"

    - Indivíduo:
        nome: 0P.10.40.09
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Classe IFC (lndustry Foundation Classes - ISO/PAS16739)"

    - Indivíduo:
        nome: 0P.10.40.11
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "IFD (International Framework for Dictionaries - IS012006-3)"

    - Indivíduo:
        nome: 0P.10.40.13
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Tipo de etiqueta"

    - Indivíduo:
        nome: 0P.10.40.15
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "RFID (Radio Frequency ID)"

    - Indivíduo:
        nome: 0P.10.40.17
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Código de barras"

    - Indivíduo:
        nome: 0P.10.40.19
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Número de rastreamento"

    - Indivíduo:
        nome: 0P.10.40.21
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Fonte dos dados"

    - Indivíduo:
        nome: 0P.10.40.21.01
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Número da posição"

    - Indivíduo:
        nome: 0P.10.40.21.02
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Referência do detalhe"

    - Indivíduo:
        nome: 0P.10.40.21.03
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Revisão atual"

    - Indivíduo:
        nome: 0P.10.40.21.04
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Certificado por"

    - Indivíduo:
        nome: 0P.10.40.21.05
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Aprovado por"

    - Indivíduo:
        nome: 0P.10.40.21.06
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Projetado por"

    - Indivíduo:
        nome: 0P.10.40.21.07
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Verificado por"

    - Indivíduo:
        nome: 0P.10.40.21.08
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Desenhado por"

    - Indivíduo:
        nome: 0P.10.40.21.09
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Caminho do arquivo"

    - Indivíduo:
        nome: 0P.10.40.21.10
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Emitido para"

    - Indivíduo:
        nome: 0P.10.40.21.11
        classe: NBR.P.Resultado
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de resultados de serviço de construção"
          descrição: "Emitido por"

    - Indivíduo:
        nome: 0P.10.50
        classe: NBR.P.Identificadora
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de produtos"
          descrição: "Identificações do produto"

    - Indivíduo:
        nome: 0P.10.50.01
        classe: NBR.P.Identificadora
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de produtos"
          descrição: "Nome da marca"

    - Indivíduo:
        nome: 0P.10.50.03
        classe: NBR.P.Identificadora
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de produtos"
          descrição: "Nome do fabricante"

    - Indivíduo:
        nome: 0P.10.50.05
        classe: NBR.P.Identificadora
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de produtos"
          descrição: "Número SKU (stock keeping unit)"

    - Indivíduo:
        nome: 0P.10.50.07
        classe: NBR.P.Identificadora
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de produtos"
          descrição: "Número EAN (European Article Number)"

    - Indivíduo:
        nome: 0P.10.50.09
        classe: NBR.P.Identificadora
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de produtos"
          descrição: "Marca registrada"

    - Indivíduo:
        nome: 0P.10.50.11
        classe: NBR.P.Identificadora
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de produtos"
          descrição: "Código UPC (Universal Product Code)"

    - Indivíduo:
        nome: 0P.10.60
        classe: NBR.P.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de comunicações"
          descrição: "Identificações de comunicação"

    - Indivíduo:
        nome: 0P.10.60.01
        classe: NBR.P.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de comunicações"
          descrição: "URL (Uniform Resource Locator)"

    - Indivíduo:
        nome: 0P.10.60.03
        classe: NBR.P.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de comunicações"
          descrição: "Código do pais na Internet"

    - Indivíduo:
        nome: 0P.10.60.05
        classe: NBR.P.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de comunicações"
          descrição: "Número de telefone"

    - Indivíduo:
        nome: 0P.10.60.07
        classe: NBR.P.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de comunicações"
          descrição: "Número de fax"

    - Indivíduo:
        nome: 0P.10.60.09
        classe: NBR.P.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de comunicações"
          descrição: "Endereço de email"

    - Indivíduo:
        nome: 0P.10.60.11
        classe: NBR.P.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Identificação de comunicações"
          descrição: "Endereço IP"

    - Indivíduo:
        nome: 0P.20
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Propriedades de localização"

    - Indivíduo:
        nome: 0P.20.10
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Locação geográfica"

    - Indivíduo:
        nome: 0P.20.10.01
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Latitude"

    - Indivíduo:
        nome: 0P.20.10.02
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Longitude"

    - Indivíduo:
        nome: 0P.20.10.03
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Altitude"

    - Indivíduo:
        nome: 0P.20.10.05
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Posição GPS"

    - Indivíduo:
        nome: 0P.20.10.06
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "WGS84"

    - Indivíduo:
        nome: 0P.20.10.07
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Orientação na bússola"

    - Indivíduo:
        nome: 0P.20.20
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Divisão geopolítica"

    - Indivíduo:
        nome: 0P.20.20.01
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Pais"

    - Indivíduo:
        nome: 0P.20.20.02
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Região"

    - Indivíduo:
        nome: 0P.20.20.03
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Estado"

    - Indivíduo:
        nome: 0P.20.20.04
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Região metropolitana"

    - Indivíduo:
        nome: 0P.20.20.05
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Município"

    - Indivíduo:
        nome: 0P.20.20.06
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Divisão municipal"

    - Indivíduo:
        nome: 0P.20.20.07
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Autoridade com jurisdição"

    - Indivíduo:
        nome: 0P.20.20.08
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Distrito para zoneamento"

    - Indivíduo:
        nome: 0P.20.20.09
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Distrito para planejamento"

    - Indivíduo:
        nome: 0P.20.20.10
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Descrição legal"

    - Indivíduo:
        nome: 0P.20.20.11
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Lote / terreno"

    - Indivíduo:
        nome: 0P.20.30
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Localização de fabricantes e produtos"

    - Indivíduo:
        nome: 0P.20.30.01
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Local da fabricação"

    - Indivíduo:
        nome: 0P.20.30.02
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Local da montagem"

    - Indivíduo:
        nome: 0P.20.30.03
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Local da armazenagem"

    - Indivíduo:
        nome: 0P.20.30.04
        classe: NBR.P.GeoLocalização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Geo Localização"
          descrição: "Local da colheita"

    - Indivíduo:
        nome: 0P.30
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Propriedades de tempo o custo"

    - Indivíduo:
        nome: 0P.30.10
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Propriedades de prazo e programação"

    - Indivíduo:
        nome: 0P.30.10.01
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Idade"

    - Indivíduo:
        nome: 0P.30.10.02
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Faixa de idade"

    - Indivíduo:
        nome: 0P.30.10.03
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Intervalo de tempo"

    - Indivíduo:
        nome: 0P.30.10.04
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Incremento de tempo"

    - Indivíduo:
        nome: 0P.30.10.05
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo decorrido"

    - Indivíduo:
        nome: 0P.30.10.06
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo de vida"

    - Indivíduo:
        nome: 0P.30.10.07
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo de vida estimado"

    - Indivíduo:
        nome: 0P.30.10.08
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data da compra"

    - Indivíduo:
        nome: 0P.30.10.09
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data da extração"

    - Indivíduo:
        nome: 0P.30.10.10
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data da colheita"

    - Indivíduo:
        nome: 0P.30.10.11
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data da fabricação"

    - Indivíduo:
        nome: 0P.30.10.12
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data da atualização"

    - Indivíduo:
        nome: 0P.30.10.13
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Atributo DayType (padrao gbXML)"

    - Indivíduo:
        nome: 0P.30.10.14
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo de aprovisionamento"

    - Indivíduo:
        nome: 0P.30.10.15
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo de preparação"

    - Indivíduo:
        nome: 0P.30.10.16
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo de execução"

    - Indivíduo:
        nome: 0P.30.10.17
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo do processo"

    - Indivíduo:
        nome: 0P.30.10.18
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo de espera inativo"

    - Indivíduo:
        nome: 0P.30.10.19
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo de ciclo"

    - Indivíduo:
        nome: 0P.30.10.20
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo de fluxo"

    - Indivíduo:
        nome: 0P.30.10.21
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data de envio"

    - Indivíduo:
        nome: 0P.30.10.22
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Horário do envio"

    - Indivíduo:
        nome: 0P.30.10.23
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Horário da entrega"

    - Indivíduo:
        nome: 0P.30.10.24
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data da entrega"

    - Indivíduo:
        nome: 0P.30.10.25
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data de início de instalação"

    - Indivíduo:
        nome: 0P.30.10.26
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data final de instalação"

    - Indivíduo:
        nome: 0P.30.10.26.01
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo de pega"

    - Indivíduo:
        nome: 0P.30.10.26.02
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Prazo de consumo"

    - Indivíduo:
        nome: 0P.30.10.26.03
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Prazo de validade"

    - Indivíduo:
        nome: 0P.30.10.26.04
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo de secagem ao toque"

    - Indivíduo:
        nome: 0P.30.10.26.05
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo de recobrimento"

    - Indivíduo:
        nome: 0P.30.10.26.06
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo de cura"

    - Indivíduo:
        nome: 0P.30.10.27
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data de inspeção no local"

    - Indivíduo:
        nome: 0P.30.10.28
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data de teste no local"

    - Indivíduo:
        nome: 0P.30.10.29
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data do aceite"

    - Indivíduo:
        nome: 0P.30.10.30
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data do comissionamento"

    - Indivíduo:
        nome: 0P.30.10.31
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Fase do projeto"

    - Indivíduo:
        nome: 0P.30.10.31.31.01
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Fase de criação"

    - Indivíduo:
        nome: 0P.30.10.31.31.02
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Fase de demolição"

    - Indivíduo:
        nome: 0P.30.10.32
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo de resposta do serviço"

    - Indivíduo:
        nome: 0P.30.10.33
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data de arrnazenamento"

    - Indivíduo:
        nome: 0P.30.10.34
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Tempo máximo de armazenamento"

    - Indivíduo:
        nome: 0P.30.10.35
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Operações a manutenção"

    - Indivíduo:
        nome: 0P.30.10.35.01
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Cronograma de depreciação"

    - Indivíduo:
        nome: 0P.30.10.35.02
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Cronograma de manutenção"

    - Indivíduo:
        nome: 0P.30.10.36
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data de descomissionamento"

    - Indivíduo:
        nome: 0P.30.10.37
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data de demolição"

    - Indivíduo:
        nome: 0P.30.10.38
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data de descarte"

    - Indivíduo:
        nome: 0P.30.10.39
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data de reciclagem"

    - Indivíduo:
        nome: 0P.30.10.40
        classe: NBR.P.Temporal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Temporais"
          descrição: "Data de remoção"

    - Indivíduo:
        nome: 0P.30.20.41
        classe: NBR.P.Custo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Custos"
          descrição: "Propriedades de custo"

    - Indivíduo:
        nome: 0P.30.20.41.01
        classe: NBR.P.Custo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Custos"
          descrição: "Tipo de moeda"

    - Indivíduo:
        nome: 0P.30.20.41.02
        classe: NBR.P.Custo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Custos"
          descrição: "Preço unitario"

    - Indivíduo:
        nome: 0P.30.20.41.03
        classe: NBR.P.Custo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Custos"
          descrição: "Custo de atacado"

    - Indivíduo:
        nome: 0P.30.20.41.04
        classe: NBR.P.Custo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Custos"
          descrição: "Custo de varejo"

    - Indivíduo:
        nome: 0P.30.20.41.05
        classe: NBR.P.Custo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Custos"
          descrição: "Preço de venda sugerido pelo fabricante"

    - Indivíduo:
        nome: 0P.30.20.41.06
        classe: NBR.P.Custo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Custos"
          descrição: "Desconto de custo"

    - Indivíduo:
        nome: 0P.30.20.41.07
        classe: NBR.P.Custo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Custos"
          descrição: "Custo de frete"

    - Indivíduo:
        nome: 0P.30.20.41.08
        classe: NBR.P.Custo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Custos"
          descrição: "Custo de instalação"

    - Indivíduo:
        nome: 0P.30.20.41.09
        classe: NBR.P.Custo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Custos"
          descrição: "Condições de compra"

    - Indivíduo:
        nome: 0P.40
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Propriedades do fornecimento"

    - Indivíduo:
        nome: 0P.40.10
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Propriedades do fabricante"

    - Indivíduo:
        nome: 0P.40.10.01
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Limitações do fabricante"

    - Indivíduo:
        nome: 0P.40.10.02
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Identificação do fabricante"

    - Indivíduo:
        nome: 0P.40.10.03
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Experiência do fabricante"

    - Indivíduo:
        nome: 0P.40.10.04
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Taxa de produção do fabricante"

    - Indivíduo:
        nome: 0P.40.10.04.01
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Nível de gerenciamento"

    - Indivíduo:
        nome: 0P.40.10.04.02
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Nível dos operadores"

    - Indivíduo:
        nome: 0P.40.10.04.03
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Nível dos controladores"

    - Indivíduo:
        nome: 0P.40.10.04.04
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Nível de campo"

    - Indivíduo:
        nome: 0P.40.10.05
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Nome do projetista"

    - Indivíduo:
        nome: 0P.40.10.06
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Método de fabricação"

    - Indivíduo:
        nome: 0P.40.10.07
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Certificação do fabricante"

    - Indivíduo:
        nome: 0P.40.20
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Propriedades do produto"

    - Indivíduo:
        nome: 0P.40.20.01
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Nome do produto"

    - Indivíduo:
        nome: 0P.40.20.03
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Em estoque"

    - Indivíduo:
        nome: 0P.40.20.04
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Pré-montado"

    - Indivíduo:
        nome: 0P.40.20.05
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Certificação do produto"

    - Indivíduo:
        nome: 0P.40.20.06
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Embalagem"

    - Indivíduo:
        nome: 0P.40.20.07
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Nível de qualidade"

    - Indivíduo:
        nome: 0P.40.20.08
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Grau"

    - Indivíduo:
        nome: 0P.40.20.08.01
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Residencial"

    - Indivíduo:
        nome: 0P.40.20.08.02
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Comercial"

    - Indivíduo:
        nome: 0P.40.20.08.03
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Pesado"

    - Indivíduo:
        nome: 0P.40.20.08.04
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Extra pesado"

    - Indivíduo:
        nome: 0P.40.20.09
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Espécie"

    - Indivíduo:
        nome: 0P.40.20.10
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Construção do produto"

    - Indivíduo:
        nome: 0P.40.20.10.00
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Características do produto"

    - Indivíduo:
        nome: 0P.40.20.10.01
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Tipo de superfície"

    - Indivíduo:
        nome: 0P.40.20.10.02
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Tipo de substrato"

    - Indivíduo:
        nome: 0P.40.20.11
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Estilo"

    - Indivíduo:
        nome: 0P.40.20.12
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Padrão"

    - Indivíduo:
        nome: 0P.40.20.13
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Padrão de relevo"

    - Indivíduo:
        nome: 0P.40.20.13.01
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Altura do padrão de relevo"

    - Indivíduo:
        nome: 0P.40.20.13.02
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Escala do padrão de relevo"

    - Indivíduo:
        nome: 0P.40.20.14
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Perfurações"

    - Indivíduo:
        nome: 0P.40.20.15
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Capa do produto"

    - Indivíduo:
        nome: 0P.40.20.16
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Modificações do produto"

    - Indivíduo:
        nome: 0P.40.20.17
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Configurações de fábrica"

    - Indivíduo:
        nome: 0P.40.20.18
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Acesso para manutenção"

    - Indivíduo:
        nome: 0P.40.20.20
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Acessórios"

    - Indivíduo:
        nome: 0P.40.20.21
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Opções"

    - Indivíduo:
        nome: 0P.40.20.22
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Cor"

    - Indivíduo:
        nome: 0P.40.20.22.01
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Cor interna"

    - Indivíduo:
        nome: 0P.40.20.22.02
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Cor externa"

    - Indivíduo:
        nome: 0P.40.20.22.03
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Codificação de cores"

    - Indivíduo:
        nome: 0P.40.20.22.04
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Lote da tinta"

    - Indivíduo:
        nome: 0P.40.20.22.05
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Cor integral"

    - Indivíduo:
        nome: 0P.40.20.23
        classe: NBR.P.Fornecimento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Fornecimento"
          descrição: "Orientação"

    - Indivíduo:
        nome: 0P.40.20.24
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Acabamento"

    - Indivíduo:
        nome: 0P.40.20.24.01
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Acabamento aplicado"

    - Indivíduo:
        nome: 0P.40.20.24.02
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Acabamento integral"

    - Indivíduo:
        nome: 0P.40.20.24.03
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Acabamento da face"

    - Indivíduo:
        nome: 0P.40.20.24.04
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Material de acabamento em campo"

    - Indivíduo:
        nome: 0P.40.20.24.05
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Método de acabamento em campo"

    - Indivíduo:
        nome: 0P.40.20.24.06
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Textura"

    - Indivíduo:
        nome: 0P.40.20.24.07
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Arremate"

    - Indivíduo:
        nome: 0P.40.20.24.08
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Acabamento de teto"

    - Indivíduo:
        nome: 0P.40.20.24.09
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Acabamento de parede"

    - Indivíduo:
        nome: 0P.40.20.24.10
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Acabamento de piso"

    - Indivíduo:
        nome: 0P.40.20.24.11
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Brilho"

    - Indivíduo:
        nome: 0P.40.20.24.12
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Polimento"

    - Indivíduo:
        nome: 0P.40.20.24.13
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Patina"

    - Indivíduo:
        nome: 0P.40.20.25
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Tratamento"

    - Indivíduo:
        nome: 0P.40.20.25.01
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Tratamento anti-microbiano"

    - Indivíduo:
        nome: 0P.40.20.25.02
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Tratamento de pressão"

    - Indivíduo:
        nome: 0P.40.20.25.03
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Tratamento fogo-retardante"

    - Indivíduo:
        nome: 0P.40.20.25.04
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Tratamento com herbicida"

    - Indivíduo:
        nome: 0P.40.20.25.05
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Tratamento com pesticida"

    - Indivíduo:
        nome: 0P.40.20.25.06
        classe: NBR.P.Acabamento
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acabamentos"
          descrição: "Tratamento anti-corrosivo"

    - Indivíduo:
        nome: 0P.40.30
        classe: NBR.P.Consumo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Garantias"
          descrição: "Propriedades da garantia"

    - Indivíduo:
        nome: 0P.40.30.01
        classe: NBR.P.Consumo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Garantias"
          descrição: "Tipo de garantia do fabricante"

    - Indivíduo:
        nome: 0P.40.30.02
        classe: NBR.P.Consumo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Garantias"
          descrição: "Termos de garantia do fabricante"

    - Indivíduo:
        nome: 0P.40.30.03
        classe: NBR.P.Consumo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Garantias"
          descrição: "Tipo de garantia dos instaladores"

    - Indivíduo:
        nome: 0P.40.30.04
        classe: NBR.P.Consumo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Garantias"
          descrição: "Termos de garantia dos instaladores"

    - Indivíduo:
        nome: 0P.40.30.05
        classe: NBR.P.Consumo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Garantias"
          descrição: "Localização do serviço de garantia"

    - Indivíduo:
        nome: 0P.40.30.06
        classe: NBR.P.Consumo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Garantias"
          descrição: "Período de garantia"

    - Indivíduo:
        nome: 0P.40.30.06.01
        classe: NBR.P.Consumo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Garantias"
          descrição: "Data de início da garantia"

    - Indivíduo:
        nome: 0P.40.30.06.02
        classe: NBR.P.Consumo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Garantias"
          descrição: "Data de término da garantia"

    - Indivíduo:
        nome: 0P.40.40
        classe: NBR.P.Consumo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Garantias"
          descrição: "Propriedades do transporte"

    - Indivíduo:
        nome: 0P.40.40.01
        classe: NBR.P.Consumo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Garantias"
          descrição: "Método de transporte"

    - Indivíduo:
        nome: 0P.40.40.02
        classe: NBR.P.Consumo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Garantias"
          descrição: "Tipo de transportador"

    - Indivíduo:
        nome: 0P.40.40.03
        classe: NBR.P.Consumo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Garantias"
          descrição: "Embalagem para transporte"

    - Indivíduo:
        nome: 0P.40.40.04
        classe: NBR.P.Consumo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Garantias"
          descrição: "Protocolo de entrega"

    - Indivíduo:
        nome: 0P.40.40.05
        classe: NBR.P.Consumo
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Garantias"
          descrição: "Termos de entrega"

    - Indivíduo:
        nome: 0P.40.50
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Propriedades de instalação"

    - Indivíduo:
        nome: 0P.40.50.01
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Configuração de instalação"

    - Indivíduo:
        nome: 0P.40.50.02
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Preparação da superfície"

    - Indivíduo:
        nome: 0P.40.50.03
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Método de instalação"

    - Indivíduo:
        nome: 0P.40.50.03.01
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Método mecânico de conexão"

    - Indivíduo:
        nome: 0P.40.50.03.02
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Método por aderência"

    - Indivíduo:
        nome: 0P.40.50.03.03
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Método por sobreposição"

    - Indivíduo:
        nome: 0P.40.50.03.04
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Método por lastro"

    - Indivíduo:
        nome: 0P.40.50.03.05
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Método por adesivo"

    - Indivíduo:
        nome: 0P.40.50.04
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Método de fixação"

    - Indivíduo:
        nome: 0P.40.50.05
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Tipo de fixador"

    - Indivíduo:
        nome: 0P.40.50.06
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Propriedades do instalador"

    - Indivíduo:
        nome: 0P.40.50.06.01
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Experiência do instalador"

    - Indivíduo:
        nome: 0P.40.50.06.02
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Qualificação do instalador"

    - Indivíduo:
        nome: 0P.40.50.07
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Taxa de aplicação"

    - Indivíduo:
        nome: 0P.40.50.07.01
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Taxa de aplicação teórica"

    - Indivíduo:
        nome: 0P.40.50.07.02
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Taxa de aplicação real"

    - Indivíduo:
        nome: 0P.40.50.08
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Cobertura"

    - Indivíduo:
        nome: 0P.40.50.08.01
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Cobertura teórica"

    - Indivíduo:
        nome: 0P.40.50.08.02
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Cobertura real"

    - Indivíduo:
        nome: 0P.40.50.09
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Método de cotagem"

    - Indivíduo:
        nome: 0P.40.50.10
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Método de união"

    - Indivíduo:
        nome: 0P.40.50.10.01
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Tipo Junta / conexão"

    - Indivíduo:
        nome: 0P.40.50.10.02
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Tipo costura"

    - Indivíduo:
        nome: 0P.40.50.11
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Temperatura ambiente durante a instalação"

    - Indivíduo:
        nome: 0P.40.50.12
        classe: NBR.P.Instalação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Instalação"
          descrição: "Método de limpeza"

    - Indivíduo:
        nome: 0P.50
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Propriedades físicas"

    - Indivíduo:
        nome: 0P.50.10
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Propriedades de quantidade"

    - Indivíduo:
        nome: 0P.50.10.01
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Unidade de medida"

    - Indivíduo:
        nome: 0P.50.10.01.01
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Métrica"

    - Indivíduo:
        nome: 0P.50.10.01.02
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Imperial"

    - Indivíduo:
        nome: 0P.50.10.01.03
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Único"

    - Indivíduo:
        nome: 0P.50.10.01.04
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Conjunto"

    - Indivíduo:
        nome: 0P.50.10.01.05
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Par"

    - Indivíduo:
        nome: 0P.50.10.01.06
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Número"

    - Indivíduo:
        nome: 0P.50.10.01.07
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Quantidade de substáncia"

    - Indivíduo:
        nome: 0P.50.10.01.08
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Concentração"

    - Indivíduo:
        nome: 0P.50.10.01.09
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Distribução"

    - Indivíduo:
        nome: 0P.50.10.01.10
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Capacidade"

    - Indivíduo:
        nome: 0P.50.10.01.11
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Rendimento"

    - Indivíduo:
        nome: 0P.50.10.01.12
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Tamanho médio"

    - Indivíduo:
        nome: 0P.50.10.01.13
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Tamanho do Iote"

    - Indivíduo:
        nome: 0P.50.10.01.14
        classe: NBR.P.Física
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Físicas"
          descrição: "Requisitos de espaço livre"

    - Indivíduo:
        nome: 0P.50.20
        classe: NBR.P.Formal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Formais"
          descrição: "Propriedades de forma"

    - Indivíduo:
        nome: 0P.50.20.01
        classe: NBR.P.Formal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Formais"
          descrição: "Forma"

    - Indivíduo:
        nome: 0P.50.20.02
        classe: NBR.P.Formal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Formais"
          descrição: "Contomo"

    - Indivíduo:
        nome: 0P.50.20.03
        classe: NBR.P.Formal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Formais"
          descrição: "Geometria"

    - Indivíduo:
        nome: 0P.50.20.04
        classe: NBR.P.Formal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Formais"
          descrição: "Modular"

    - Indivíduo:
        nome: 0P.50.20.05
        classe: NBR.P.Formal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Formais"
          descrição: "Lado - esquerdo ou direito"

    - Indivíduo:
        nome: 0P.50.20.06
        classe: NBR.P.Formal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Formais"
          descrição: "Perfil"

    - Indivíduo:
        nome: 0P.50.20.07
        classe: NBR.P.Formal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Formais"
          descrição: "Face"

    - Indivíduo:
        nome: 0P.50.20.08
        classe: NBR.P.Formal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Formais"
          descrição: "Aresta"

    - Indivíduo:
        nome: 0P.50.20.09
        classe: NBR.P.Formal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Formais"
          descrição: "Borda"

    - Indivíduo:
        nome: 0P.50.20.10
        classe: NBR.P.Formal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Formais"
          descrição: "Vértice"

    - Indivíduo:
        nome: 0P.50.20.11
        classe: NBR.P.Formal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Formais"
          descrição: "Ponto"

    - Indivíduo:
        nome: 0P.50.30
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Dimensões simples"

    - Indivíduo:
        nome: 0P.50.30.01
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Tamanho padrão ou personalizado"

    - Indivíduo:
        nome: 0P.50.30.02
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Comprimento"

    - Indivíduo:
        nome: 0P.50.30.03
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Largura"

    - Indivíduo:
        nome: 0P.50.30.04
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Distância"

    - Indivíduo:
        nome: 0P.50.30.05
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Vão"

    - Indivíduo:
        nome: 0P.50.30.06
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Altura"

    - Indivíduo:
        nome: 0P.50.30.06.01
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Altura do peitoril"

    - Indivíduo:
        nome: 0P.50.30.06.02
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Altura de topo"

    - Indivíduo:
        nome: 0P.50.30.07
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Profundidade"

    - Indivíduo:
        nome: 0P.50.30.08
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Espessura"

    - Indivíduo:
        nome: 0P.50.30.08.01
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Espessura da cobertura"

    - Indivíduo:
        nome: 0P.50.30.08.02
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Espessura do produto"

    - Indivíduo:
        nome: 0P.50.30.08.03
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Espessura de filme seco"

    - Indivíduo:
        nome: 0P.50.30.09
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Bitola"

    - Indivíduo:
        nome: 0P.50.30.10
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Raio"

    - Indivíduo:
        nome: 0P.50.30.11
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Espaçamento"

    - Indivíduo:
        nome: 0P.50.40
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Dimensões de área"

    - Indivíduo:
        nome: 0P.50.40.01
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Dimensões angulares"

    - Indivíduo:
        nome: 0P.50.40.02
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Dimensão arbitrária"

    - Indivíduo:
        nome: 0P.50.40.03
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Area de locação líquida"

    - Indivíduo:
        nome: 0P.50.40.04
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Area de piso por ocupante"

    - Indivíduo:
        nome: 0P.50.40.05
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Area de piso equivalente"

    - Indivíduo:
        nome: 0P.50.40.06
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Diâmetro intemo"

    - Indivíduo:
        nome: 0P.50.40.07
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Diâmetro extemo"

    - Indivíduo:
        nome: 0P.50.40.08
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Circunferência"

    - Indivíduo:
        nome: 0P.50.40.09
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Perímetro"

    - Indivíduo:
        nome: 0P.50.40.10
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Ângulo no plano"

    - Indivíduo:
        nome: 0P.50.40.11
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Elevação"

    - Indivíduo:
        nome: 0P.50.40.12
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Caimento"

    - Indivíduo:
        nome: 0P.50.40.13
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Ângulo de inclinação"

    - Indivíduo:
        nome: 0P.50.40.14
        classe: NBR.P.Dimensional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Dimensionais"
          descrição: "Ângulo sólido"

    - Indivíduo:
        nome: 0P.50.50
        classe: NBR.P.Volumétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Volumétricas"
          descrição: "Volumes"

    - Indivíduo:
        nome: 0P.50.50.01
        classe: NBR.P.Volumétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Volumétricas"
          descrição: "Volume de líquido"

    - Indivíduo:
        nome: 0P.50.50.02
        classe: NBR.P.Volumétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Volumétricas"
          descrição: "Volume seco"

    - Indivíduo:
        nome: 0P.50.50.03
        classe: NBR.P.Volumétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Volumétricas"
          descrição: "Volume específico"

    - Indivíduo:
        nome: 0P.50.50.04
        classe: NBR.P.Volumétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Volumétricas"
          descrição: "Volume por unidade de tempo"

    - Indivíduo:
        nome: 0P.50.50.05
        classe: NBR.P.Volumétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Volumétricas"
          descrição: "Volume de infiltração de ar"

    - Indivíduo:
        nome: 0P.50.50.06
        classe: NBR.P.Volumétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Volumétricas"
          descrição: "Volume específico do ar"

    - Indivíduo:
        nome: 0P.50.50.07
        classe: NBR.P.Volumétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Volumétricas"
          descrição: "Volume de infiltração de agua"

    - Indivíduo:
        nome: 0P.50.50.08
        classe: NBR.P.Modular
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Módulos"
          descrição: "Módulo de seção"

    - Indivíduo:
        nome: 0P.50.50.09
        classe: NBR.P.Modular
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Módulos"
          descrição: "Momento de inércia de área"

    - Indivíduo:
        nome: 0P.50.60
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Medidas relacionais"

    - Indivíduo:
        nome: 0P.50.60.01
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Aceleração"

    - Indivíduo:
        nome: 0P.50.60.02
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Aceleração angular"

    - Indivíduo:
        nome: 0P.50.60.03
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Razão de aspecto"

    - Indivíduo:
        nome: 0P.50.60.04
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Variável dependente"

    - Indivíduo:
        nome: 0P.50.60.05
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Valor dependente"

    - Indivíduo:
        nome: 0P.50.60.06
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Frequência"

    - Indivíduo:
        nome: 0P.50.60.07
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "ldade relativa"

    - Indivíduo:
        nome: 0P.50.60.08
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Umidade relativa"

    - Indivíduo:
        nome: 0P.50.60.09
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Potência relativa"

    - Indivíduo:
        nome: 0P.50.60.10
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Variação relativa"

    - Indivíduo:
        nome: 0P.50.60.11
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Som relativo"

    - Indivíduo:
        nome: 0P.50.60.12
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Tempo relativo"

    - Indivíduo:
        nome: 0P.50.60.13
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Frequência rotacional"

    - Indivíduo:
        nome: 0P.50.60.14
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Velocidade"

    - Indivíduo:
        nome: 0P.50.60.15
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Unidade de análise"

    - Indivíduo:
        nome: 0P.50.60.16
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Vetor de velocidade"

    - Indivíduo:
        nome: 0P.50.60.16.01
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Velocidade angular"

    - Indivíduo:
        nome: 0P.50.60.16.02
        classe: NBR.P.Relacional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Relacionais"
          descrição: "Velocidade relativa"

    - Indivíduo:
        nome: 0P.50.70
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Propriedades de sustentabilidade"

    - Indivíduo:
        nome: 0P.50.70.01
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Reutilização de materials e da edificação"

    - Indivíduo:
        nome: 0P.50.70.01.01
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Materiais recuperados"

    - Indivíduo:
        nome: 0P.50.70.01.02
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Materiais renovados"

    - Indivíduo:
        nome: 0P.50.70.01.03
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Materiais reutilizados"

    - Indivíduo:
        nome: 0P.50.70.01.04
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Reutilização de paredes existentes"

    - Indivíduo:
        nome: 0P.50.70.01.05
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Reutilização pavimentos existentes"

    - Indivíduo:
        nome: 0P.50.70.01.06
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Reutilização de telhado existente"

    - Indivíduo:
        nome: 0P.50.70.02
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Método de colheita"

    - Indivíduo:
        nome: 0P.50.70.03
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Método de extração"

    - Indivíduo:
        nome: 0P.50.70.04
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Conteúdo de reciclados"

    - Indivíduo:
        nome: 0P.50.70.04.01
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Conteúdo de reciclado por massa"

    - Indivíduo:
        nome: 0P.50.70.04.02
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Conteúdo de reciclado pós-industrial"

    - Indivíduo:
        nome: 0P.50.70.04.03
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Conteúdo de reciclado pré-consumo"

    - Indivíduo:
        nome: 0P.50.70.04.04
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Conteúdo de reciclado pós-consumo"

    - Indivíduo:
        nome: 0P.50.70.05
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Materiais rapidamente renovaveis"

    - Indivíduo:
        nome: 0P.50.70.06
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Materiais não-renováveis"

    - Indivíduo:
        nome: 0P.50.70.07
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Certificação de produtos sustentáveis"

    - Indivíduo:
        nome: 0P.50.70.08
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Certificação de fabricação sustentável"

    - Indivíduo:
        nome: 0P.50.70.08.01
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Índice de consumo de água"

    - Indivíduo:
        nome: 0P.50.70.08.02
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Emissões de COV (compostos orgânicos voláteis)"

    - Indivíduo:
        nome: 0P.50.70.08.03
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Resíduos reciclados"

    - Indivíduo:
        nome: 0P.50.70.08.04
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Resíduos líquidos"

    - Indivíduo:
        nome: 0P.50.70.08.05
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Poluição do ar"

    - Indivíduo:
        nome: 0P.50.70.08.06
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Emissões tóxicas"

    - Indivíduo:
        nome: 0P.50.70.08.07
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Poluição particulada"

    - Indivíduo:
        nome: 0P.50.70.09
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Analise do ciclo de vida (ACV)"

    - Indivíduo:
        nome: 0P.50.70.09.01
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Inventário do ciclo de vida"

    - Indivíduo:
        nome: 0P.50.70.09.02
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Análise do custo do ciclo de vida"

    - Indivíduo:
        nome: 0P.50.70.09.03
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Avaliação de impacto do ciclo de vida (AICV)"

    - Indivíduo:
        nome: 0P.50.70.09.04
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Impacto ambiental"

    - Indivíduo:
        nome: 0P.50.70.09.05
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Emissões de gases de efeito estufa"

    - Indivíduo:
        nome: 0P.50.70.10
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Declaração ambiental do produto"

    - Indivíduo:
        nome: 0P.50.70.11
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Pegada ecológica da cadeia de suprimentos"

    - Indivíduo:
        nome: 0P.50.70.12
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Manejo ambiental"

    - Indivíduo:
        nome: 0P.50.70.13
        classe: NBR.P.Sustentabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Sustentabilidade"
          descrição: "Relocabilidade"

    - Indivíduo:
        nome: 0P.50.80
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Propriedades da composição química"

    - Indivíduo:
        nome: 0P.50.80.01
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Liga - Témpera"

    - Indivíduo:
        nome: 0P.50.80.02
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Biodegradabilidade"

    - Indivíduo:
        nome: 0P.50.80.03
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Envelhecimento quimico"

    - Indivíduo:
        nome: 0P.50.80.03.01
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Taxa de corrossão"

    - Indivíduo:
        nome: 0P.50.80.03.02
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Energia de ativação"

    - Indivíduo:
        nome: 0P.50.80.03.03
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Taxa de hidratação"

    - Indivíduo:
        nome: 0P.50.80.03.04
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Taxa de difusão"

    - Indivíduo:
        nome: 0P.50.80.04
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Composição química"

    - Indivíduo:
        nome: 0P.50.80.05
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Compatibilidade"

    - Indivíduo:
        nome: 0P.50.80.06
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Materiais constituintes"

    - Indivíduo:
        nome: 0P.50.80.07
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Maleabilidade"

    - Indivíduo:
        nome: 0P.50.80.08
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Solubilidade"

    - Indivíduo:
        nome: 0P.50.80.09
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Expansão"

    - Indivíduo:
        nome: 0P.50.80.10
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Encolhimento"

    - Indivíduo:
        nome: 0P.50.80.11
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Constante dielétrica"

    - Indivíduo:
        nome: 0P.50.80.12
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Constante galvânica"

    - Indivíduo:
        nome: 0P.50.80.13
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Matéria-prima"

    - Indivíduo:
        nome: 0P.50.80.14
        classe: NBR.P.Química
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Composição química"
          descrição: "Odor"

    - Indivíduo:
        nome: 0P.50.90
        classe: NBR.P.Legal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Regulamentada"
          descrição: "Propriedades de conteúdo regulamentado"

    - Indivíduo:
        nome: 0P.50.90.01
        classe: NBR.P.Legal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Regulamentada"
          descrição: "Teor de COV"

    - Indivíduo:
        nome: 0P.50.90.02
        classe: NBR.P.Legal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Regulamentada"
          descrição: "Conformidade de COV"

    - Indivíduo:
        nome: 0P.50.90.03
        classe: NBR.P.Legal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Regulamentada"
          descrição: "Conteúdo de amianto"

    - Indivíduo:
        nome: 0P.50.90.04
        classe: NBR.P.Legal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Regulamentada"
          descrição: "Conteúdo de formaldeido"

    - Indivíduo:
        nome: 0P.50.90.05
        classe: NBR.P.Legal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Regulamentada"
          descrição: "Conteúdo de chumbo"

    - Indivíduo:
        nome: 0P.50.90.06
        classe: NBR.P.Legal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Regulamentada"
          descrição: "Resistêcia à radição"

    - Indivíduo:
        nome: 0P.50.90.07
        classe: NBR.P.Legal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Regulamentada"
          descrição: "Conteúdo agressivo ao ozônio"

    - Indivíduo:
        nome: 0P.50.90.08
        classe: NBR.P.Legal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Regulamentada"
          descrição: "Poluentes persistentes - bioacumulativos e tôxicos"

    - Indivíduo:
        nome: 0P.50.90.09
        classe: NBR.P.Legal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Regulamentada"
          descrição: "Emissões de clorofluorcarbono (CFC)"

    - Indivíduo:
        nome: 0P.50.90.10
        classe: NBR.P.Legal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Regulamentada"
          descrição: "Emissões de hidroclorofluorocarbonos (HCFC)"

    - Indivíduo:
        nome: 0P.50.90.11
        classe: NBR.P.Legal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Regulamentada"
          descrição: "Conteúdos tóxicos"

    - Indivíduo:
        nome: 0P.50.90.12
        classe: NBR.P.Legal
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Regulamentada"
          descrição: "Toxicidade ecológica"

    - Indivíduo:
        nome: 0P.50.91
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Propriedades de temperatura"

    - Indivíduo:
        nome: 0P.50.91.01
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura absoluta"

    - Indivíduo:
        nome: 0P.50.91.02
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura ambiente"

    - Indivíduo:
        nome: 0P.50.91.02.01
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura ambiente exterior"

    - Indivíduo:
        nome: 0P.50.91.02.02
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura ambiente para a instalação"

    - Indivíduo:
        nome: 0P.50.91.03
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura de fragilidade"

    - Indivíduo:
        nome: 0P.50.91.04
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura de projeto"

    - Indivíduo:
        nome: 0P.50.91.05
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Tipos de temperatura"

    - Indivíduo:
        nome: 0P.50.91.05.01
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura de condensacão"

    - Indivíduo:
        nome: 0P.50.91.05.02
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura de deflexão"

    - Indivíduo:
        nome: 0P.50.91.05.03
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura no solo"

    - Indivíduo:
        nome: 0P.50.91.05.04
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura média"

    - Indivíduo:
        nome: 0P.50.91.05.05
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura de radiação"

    - Indivíduo:
        nome: 0P.50.91.05.06
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura do ar interno"

    - Indivíduo:
        nome: 0P.50.91.05.07
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura do ar extemo"

    - Indivíduo:
        nome: 0P.50.91.05.08
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura de fomecimento do ar"

    - Indivíduo:
        nome: 0P.50.91.05.09
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura da superffcie"

    - Indivíduo:
        nome: 0P.50.91.05.10
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura de bulbo seco no verso"

    - Indivíduo:
        nome: 0P.50.91.05.11
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura de bubo seco no invemo"

    - Indivíduo:
        nome: 0P.50.91.05.12
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura de bulbo úmido"

    - Indivíduo:
        nome: 0P.50.91.05.13
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura de bulbo úmido no verão"

    - Indivíduo:
        nome: 0P.50.91.05.14
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Pontos de temperatura"

    - Indivíduo:
        nome: 0P.50.91.06
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura mínima"

    - Indivíduo:
        nome: 0P.50.91.06.01
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura máxima"

    - Indivíduo:
        nome: 0P.50.91.06.02
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura do ponto de ebulição"

    - Indivíduo:
        nome: 0P.50.91.06.03
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura do ponto de orvalho"

    - Indivíduo:
        nome: 0P.50.91.06.04
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura do ponto de ignição"

    - Indivíduo:
        nome: 0P.50.91.06.05
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperature do ponto de congelamento"

    - Indivíduo:
        nome: 0P.50.91.06.06
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperature do ponto de fusao"

    - Indivíduo:
        nome: 0P.50.91.06.07
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Valor alvo do resfriamento"

    - Indivíduo:
        nome: 0P.50.91.06.08
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Valor alvo do aquecimento"

    - Indivíduo:
        nome: 0P.50.91.07
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Faixas de temperatura"

    - Indivíduo:
        nome: 0P.50.91.07.01
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Faixa de temperatura aceitável"

    - Indivíduo:
        nome: 0P.50.91.07.02
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Fabta de temperatura do ciclo"

    - Indivíduo:
        nome: 0P.50.91.07.03
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Faixa de temperatura de serviço"

    - Indivíduo:
        nome: 0P.50.91.07.04
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Faixa de média diária"

    - Indivíduo:
        nome: 0P.50.91.07.05
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Delta T"

    - Indivíduo:
        nome: 0P.50.91.08
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperaturas das faces (estado)"

    - Indivíduo:
        nome: 0P.50.91.08.01
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura de transição de fase"

    - Indivíduo:
        nome: 0P.50.91.08.02
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Pressão de transição de fase"

    - Indivíduo:
        nome: 0P.50.91.08.03
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura de transição do vidro"

    - Indivíduo:
        nome: 0P.50.91.08.04
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura de Curie"

    - Indivíduo:
        nome: 0P.50.91.08.05
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura de Néel"

    - Indivíduo:
        nome: 0P.50.91.08.06
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura do Ponto Triplo"

    - Indivíduo:
        nome: 0P.50.91.09
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Aumento de temperatura"

    - Indivíduo:
        nome: 0P.50.91.10
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Intervalo de temperatura"

    - Indivíduo:
        nome: 0P.50.91.11
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Temperatura diferencial"

    - Indivíduo:
        nome: 0P.50.91.12
        classe: NBR.P.Térmica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Térmicas"
          descrição: "Indice de calor"

    - Indivíduo:
        nome: 0P.50.92
        classe: NBR.P.Estrutural
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Estruturais"
          descrição: "Propriedades de carga estrutural"

    - Indivíduo:
        nome: 0P.50.92.01
        classe: NBR.P.Estrutural
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Estruturais"
          descrição: "Cargas estáticas"

    - Indivíduo:
        nome: 0P.50.92.01.01
        classe: NBR.P.Estrutural
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Estruturais"
          descrição: "Método de ensaio de dureza"

    - Indivíduo:
        nome: 0P.50.92.02
        classe: NBR.P.Estrutural
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Estruturais"
          descrição: "Cargas dinâmicas"

    - Indivíduo:
        nome: 0P.50.92.02.01
        classe: NBR.P.Estrutural
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Estruturais"
          descrição: "Carga de projeto"

    - Indivíduo:
        nome: 0P.50.92.02.02
        classe: NBR.P.Estrutural
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Estruturais"
          descrição: "Carga de vento"

    - Indivíduo:
        nome: 0P.50.92.02.03
        classe: NBR.P.Estrutural
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Estruturais"
          descrição: "Carga de neve"

    - Indivíduo:
        nome: 0P.50.92.02.04
        classe: NBR.P.Estrutural
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Estruturais"
          descrição: "Carga viva horizontal"

    - Indivíduo:
        nome: 0P.50.92.02.05
        classe: NBR.P.Estrutural
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Estruturais"
          descrição: "Carga de impacto"

    - Indivíduo:
        nome: 0P.50.92.02.06
        classe: NBR.P.Estrutural
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Estruturais"
          descrição: "Carga sísmica"

    - Indivíduo:
        nome: 0P.50.92.02.07
        classe: NBR.P.Estrutural
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Estruturais"
          descrição: "Carregamento móvel"

    - Indivíduo:
        nome: 0P.50.93
        classe: NBR.P.Gasosa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Gasosa"
          descrição: "Propriedades do ar e de outros gases"

    - Indivíduo:
        nome: 0P.50.93.01
        classe: NBR.P.Gasosa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Gasosa"
          descrição: "Qualidade do ar interno"

    - Indivíduo:
        nome: 0P.50.93.02
        classe: NBR.P.Gasosa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Gasosa"
          descrição: "Transmissão de vapor"

    - Indivíduo:
        nome: 0P.50.93.03
        classe: NBR.P.Gasosa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Gasosa"
          descrição: "Poluentes critério (criteria air pollutants)"

    - Indivíduo:
        nome: 0P.50.93.04
        classe: NBR.P.Gasosa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Gasosa"
          descrição: "Nivel de dióxido de carbono"

    - Indivíduo:
        nome: 0P.50.93.05
        classe: NBR.P.Gasosa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Gasosa"
          descrição: "Nivel de metano"

    - Indivíduo:
        nome: 0P.50.93.06
        classe: NBR.P.Gasosa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Gasosa"
          descrição: "Nivel óxido nitroso"

    - Indivíduo:
        nome: 0P.50.93.07
        classe: NBR.P.Gasosa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Gasosa"
          descrição: "Nivel de smog"

    - Indivíduo:
        nome: 0P.50.93.08
        classe: NBR.P.Gasosa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Gasosa"
          descrição: "Visibilidade"

    - Indivíduo:
        nome: 0P.50.94
        classe: NBR.P.Líquida
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Líquidos"
          descrição: "Propriedades dos líquidos"

    - Indivíduo:
        nome: 0P.50.94.01
        classe: NBR.P.Líquida
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Líquidos"
          descrição: "Concentração Iíquida"

    - Indivíduo:
        nome: 0P.50.94.02
        classe: NBR.P.Líquida
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Líquidos"
          descrição: "Taxa de evaporação dos Iíquidos"

    - Indivíduo:
        nome: 0P.50.94.03
        classe: NBR.P.Líquida
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Líquidos"
          descrição: "pH dos líquidos"

    - Indivíduo:
        nome: 0P.50.94.04
        classe: NBR.P.Líquida
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Líquidos"
          descrição: "Expansão higrométrica"

    - Indivíduo:
        nome: 0P.50.94.05
        classe: NBR.P.Líquida
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Líquidos"
          descrição: "Higroscopicidade"

    - Indivíduo:
        nome: 0P.50.94.06
        classe: NBR.P.Líquida
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Líquidos"
          descrição: "Viscosidade do fluido"

    - Indivíduo:
        nome: 0P.50.94.07
        classe: NBR.P.Líquida
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Líquidos"
          descrição: "Densidade do fluido"

    - Indivíduo:
        nome: 0P.50.95
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Propriedades de massa"

    - Indivíduo:
        nome: 0P.50.95.01
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Massa"

    - Indivíduo:
        nome: 0P.50.95.01.01
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Massa por unidade de comprimento"

    - Indivíduo:
        nome: 0P.50.95.01.02
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Massa por unidade de área"

    - Indivíduo:
        nome: 0P.50.95.01.03
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Massa por unidade de tempo"

    - Indivíduo:
        nome: 0P.50.95.01.04
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Massa molar"

    - Indivíduo:
        nome: 0P.50.95.02
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Peso"

    - Indivíduo:
        nome: 0P.50.95.02.01
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Classificação de peso"

    - Indivíduo:
        nome: 0P.50.95.02.02
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Peso do frete"

    - Indivíduo:
        nome: 0P.50.95.03
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Densidade"

    - Indivíduo:
        nome: 0P.50.95.03.01
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Densidade da massa"

    - Indivíduo:
        nome: 0P.50.95.03.02
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Densidade da gravidade específica"

    - Indivíduo:
        nome: 0P.50.95.03.03
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Densidade do momento angular"

    - Indivíduo:
        nome: 0P.50.95.03.04
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Densidade do momento de inércia"

    - Indivíduo:
        nome: 0P.50.95.03.05
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Densidade do momento"

    - Indivíduo:
        nome: 0P.50.95.04
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Gravidade especifica"

    - Indivíduo:
        nome: 0P.50.95.05
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Momento"

    - Indivíduo:
        nome: 0P.50.95.05.01
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Momento angular"

    - Indivíduo:
        nome: 0P.50.95.06
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Eficiência da troca"

    - Indivíduo:
        nome: 0P.50.95.07
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Teor de umidade inicial"

    - Indivíduo:
        nome: 0P.50.95.08
        classe: NBR.P.Massa
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Massa"
          descrição: "Teor de umidade final"

    - Indivíduo:
        nome: 0P.50.96
        classe: NBR.P.Força
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Forças"
          descrição: "Propriedades de força"

    - Indivíduo:
        nome: 0P.50.96.01
        classe: NBR.P.Força
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Forças"
          descrição: "Força - propriedades gerais"

    - Indivíduo:
        nome: 0P.50.96.02
        classe: NBR.P.Força
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Forças"
          descrição: "Forças aplicadas"

    - Indivíduo:
        nome: 0P.50.96.03
        classe: NBR.P.Força
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Forças"
          descrição: "Força por unidade de comprimento"

    - Indivíduo:
        nome: 0P.50.96.04
        classe: NBR.P.Força
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Forças"
          descrição: "Tensão superficial"

    - Indivíduo:
        nome: 0P.50.96.05
        classe: NBR.P.Força
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Forças"
          descrição: "Impulso em relação à massa"

    - Indivíduo:
        nome: 0P.50.96.06
        classe: NBR.P.Força
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Forças"
          descrição: "Viscosidade"

    - Indivíduo:
        nome: 0P.50.96.06.01
        classe: NBR.P.Força
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Forças"
          descrição: "Viscosidade dinâmica"

    - Indivíduo:
        nome: 0P.50.96.06.02
        classe: NBR.P.Força
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Forças"
          descrição: "Viscosidade cinemática"

    - Indivíduo:
        nome: 0P.50.96.07
        classe: NBR.P.Força
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Forças"
          descrição: "Momento de força"

    - Indivíduo:
        nome: 0P.50.96.08
        classe: NBR.P.Força
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Forças"
          descrição: "Momento de Inércia"

    - Indivíduo:
        nome: 0P.50.96.09
        classe: NBR.P.Força
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Forças"
          descrição: "Torque"

    - Indivíduo:
        nome: 0P.50.96.10
        classe: NBR.P.Força
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Forças"
          descrição: "Força eletromotriz"

    - Indivíduo:
        nome: 0P.50.97
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Propriedades da pressão"

    - Indivíduo:
        nome: 0P.50.97.01
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Pressão absoluta"

    - Indivíduo:
        nome: 0P.50.97.02
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Pressão do ar"

    - Indivíduo:
        nome: 0P.50.97.02.01
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Pressão estática de ar cíclica"

    - Indivíduo:
        nome: 0P.50.97.02.02
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Pressão estática de ar uniforme"

    - Indivíduo:
        nome: 0P.50.97.03
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Pressão ambiente"

    - Indivíduo:
        nome: 0P.50.97.04
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Pressões aplicadas"

    - Indivíduo:
        nome: 0P.50.97.05
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Pressão atmosférica"

    - Indivíduo:
        nome: 0P.50.97.06
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Pressão calibrada"

    - Indivíduo:
        nome: 0P.50.97.07
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Pressão projetada"

    - Indivíduo:
        nome: 0P.50.97.08
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Pressão do medidor"

    - Indivíduo:
        nome: 0P.50.97.09
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Vazamento sob pressão"

    - Indivíduo:
        nome: 0P.50.97.10
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Pressão residual"

    - Indivíduo:
        nome: 0P.50.97.11
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Pressão estática"

    - Indivíduo:
        nome: 0P.50.97.12
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Diferencial de pressão estática"

    - Indivíduo:
        nome: 0P.50.97.13
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Queda de pressão"

    - Indivíduo:
        nome: 0P.50.97.14
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Pressão de vácuo"

    - Indivíduo:
        nome: 0P.50.97.15
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Pressão de vapor"

    - Indivíduo:
        nome: 0P.50.97.16
        classe: NBR.P.Barométrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Barométrica / pressão"
          descrição: "Pressão de vento"

    - Indivíduo:
        nome: 0P.50.98
        classe: NBR.P.Magnética
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Magnéticas"
          descrição: "Propriedades do magnetismo"

    - Indivíduo:
        nome: 0P.50.98.01
        classe: NBR.P.Magnética
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Magnéticas"
          descrição: "Fluxo magnético"

    - Indivíduo:
        nome: 0P.50.98.02
        classe: NBR.P.Magnética
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Magnéticas"
          descrição: "Potencial vetorial magnético"

    - Indivíduo:
        nome: 0P.50.98.03
        classe: NBR.P.Magnética
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Magnéticas"
          descrição: "Permeância magnética"

    - Indivíduo:
        nome: 0P.50.98.04
        classe: NBR.P.Magnética
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Magnéticas"
          descrição: "Indutáncia mútua"

    - Indivíduo:
        nome: 0P.50.98.05
        classe: NBR.P.Magnética
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Magnéticas"
          descrição: "Diferença de potencial magnético"

    - Indivíduo:
        nome: 0P.50.98.06
        classe: NBR.P.Magnética
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Magnéticas"
          descrição: "Força magnetomotriz"

    - Indivíduo:
        nome: 0P.50.98.07
        classe: NBR.P.Magnética
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Magnéticas"
          descrição: "Indução magnética"

    - Indivíduo:
        nome: 0P.50.99
        classe: NBR.P.Ambiental
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Ambientais"
          descrição: "Propriedades ambientais"

    - Indivíduo:
        nome: 0P.50.99.01
        classe: NBR.P.Ambiental
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Ambientais"
          descrição: "Classificação sísmica"

    - Indivíduo:
        nome: 0P.50.99.02
        classe: NBR.P.Ambiental
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Ambientais"
          descrição: "Critérios de projeto"

    - Indivíduo:
        nome: 0P.50.99.03
        classe: NBR.P.Ambiental
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Ambientais"
          descrição: "Velocidade do vento"

    - Indivíduo:
        nome: 0P.50.99.04
        classe: NBR.P.Ambiental
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Ambientais"
          descrição: "Classe climática"

    - Indivíduo:
        nome: 0P.50.99.05
        classe: NBR.P.Ambiental
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Ambientais"
          descrição: "Concentração de ozônio"

    - Indivíduo:
        nome: 0P.50.99.06
        classe: NBR.P.Ambiental
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Ambientais"
          descrição: "Características do terreno"

    - Indivíduo:
        nome: 0P.50.99.07
        classe: NBR.P.Ambiental
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Ambientais"
          descrição: "Tipo de corpo d'água"

    - Indivíduo:
        nome: 0P.60
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Propriedades de desempenho"

    - Indivíduo:
        nome: 0P.60.10
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Propriedades de ensaio"

    - Indivíduo:
        nome: 0P.60.10.01
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Método de ensaio"

    - Indivíduo:
        nome: 0P.60.10.02
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Autoridade de ensaio"

    - Indivíduo:
        nome: 0P.60.10.03
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Condições de ensaio"

    - Indivíduo:
        nome: 0P.60.10.04
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Padrão de referência"

    - Indivíduo:
        nome: 0P.60.10.05
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Protocolo de inspeção"

    - Indivíduo:
        nome: 0P.60.10.06
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Ensaio de fábrica"

    - Indivíduo:
        nome: 0P.60.10.06.01
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Método de inspeção de fábrica"

    - Indivíduo:
        nome: 0P.60.10.06.02
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Data do ensaio de fábrica"

    - Indivíduo:
        nome: 0P.60.10.06.03
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Método de ensaio de fábrica"

    - Indivíduo:
        nome: 0P.60.10.06.04
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Nível de conformidade da fábrica"

    - Indivíduo:
        nome: 0P.60.10.06.05
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Grau de referência da fábrica"

    - Indivíduo:
        nome: 0P.60.10.07
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Ensaio de campo"

    - Indivíduo:
        nome: 0P.60.10.07.01
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Método de inspeção de campo"

    - Indivíduo:
        nome: 0P.60.10.07.02
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Método de teste de campo"

    - Indivíduo:
        nome: 0P.60.10.07.03
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Nível de conformidade em campo"

    - Indivíduo:
        nome: 0P.60.10.07.04
        classe: NBR.P.Desempenho
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho"
          descrição: "Grau de referência em campo"

    - Indivíduo:
        nome: 0P.60.20
        classe: NBR.P.Tolerância
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Tolerâncias"
          descrição: "Propriedades de tolerância"

    - Indivíduo:
        nome: 0P.60.20.01
        classe: NBR.P.Tolerância
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Tolerâncias"
          descrição: "Tolerância à deflexão"

    - Indivíduo:
        nome: 0P.60.20.02
        classe: NBR.P.Tolerância
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Tolerâncias"
          descrição: "Tolerância dimensional"

    - Indivíduo:
        nome: 0P.60.20.02.01
        classe: NBR.P.Tolerância
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Tolerâncias"
          descrição: "Tolerância de planicidade"

    - Indivíduo:
        nome: 0P.60.20.02.02
        classe: NBR.P.Tolerância
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Tolerâncias"
          descrição: "Tolerância de comprimento"

    - Indivíduo:
        nome: 0P.60.20.02.03
        classe: NBR.P.Tolerância
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Tolerâncias"
          descrição: "Tolerância de espessura"

    - Indivíduo:
        nome: 0P.60.20.02.04
        classe: NBR.P.Tolerância
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Tolerâncias"
          descrição: "Tolerância à deformação"

    - Indivíduo:
        nome: 0P.60.20.02.05
        classe: NBR.P.Tolerância
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Tolerâncias"
          descrição: "Tolerância de largura"

    - Indivíduo:
        nome: 0P.60.20.02.06
        classe: NBR.P.Tolerância
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Tolerâncias"
          descrição: "Inclinação"

    - Indivíduo:
        nome: 0P.60.20.03
        classe: NBR.P.Tolerância
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Tolerâncias"
          descrição: "Tolerância da forma"

    - Indivíduo:
        nome: 0P.60.20.04
        classe: NBR.P.Tolerância
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Tolerâncias"
          descrição: "Tolerância de instalação"

    - Indivíduo:
        nome: 0P.60.20.05
        classe: NBR.P.Tolerância
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Tolerâncias"
          descrição: "Aprumamento"

    - Indivíduo:
        nome: 0P.60.20.06
        classe: NBR.P.Tolerância
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Tolerâncias"
          descrição: "Esquadrejamento"

    - Indivíduo:
        nome: 0P.60.20.07
        classe: NBR.P.Tolerância
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Tolerâncias"
          descrição: "Nivelamento"

    - Indivíduo:
        nome: 0P.60.20.08
        classe: NBR.P.Tolerância
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Tolerâncias"
          descrição: "Tolerância da textura"

    - Indivíduo:
        nome: 0P.60.30
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Propriedades de função e de uso"

    - Indivíduo:
        nome: 0P.60.30.01
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Eficiência funcional"

    - Indivíduo:
        nome: 0P.60.30.02
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Limitações funcionais"

    - Indivíduo:
        nome: 0P.60.30.03
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Método de operação"

    - Indivíduo:
        nome: 0P.60.30.03.01
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Operação manual"

    - Indivíduo:
        nome: 0P.60.30.03.02
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Operação elétrica"

    - Indivíduo:
        nome: 0P.60.30.03.03
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Operação pneumática"

    - Indivíduo:
        nome: 0P.60.30.04
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Capacidade Funcional"

    - Indivíduo:
        nome: 0P.60.30.04.01
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Ocupação máxima"

    - Indivíduo:
        nome: 0P.60.30.04.02
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Capacidade operacional"

    - Indivíduo:
        nome: 0P.60.30.04.03
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Capacidade avaliada"

    - Indivíduo:
        nome: 0P.60.30.04.04
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Capacidade de interrupção"

    - Indivíduo:
        nome: 0P.60.30.04.05
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Capacidade cíclica"

    - Indivíduo:
        nome: 0P.60.30.05
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Desempenho em conformidade"

    - Indivíduo:
        nome: 0P.60.30.06
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Taxa de cobertura"

    - Indivíduo:
        nome: 0P.60.30.07
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Facilidade de"

    - Indivíduo:
        nome: 0P.60.30.07.01
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Facilidade de acrescentar em"

    - Indivíduo:
        nome: 0P.60.30.07.02
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Facilidade de aplicação"

    - Indivíduo:
        nome: 0P.60.30.07.03
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Facilidade de montagem"

    - Indivíduo:
        nome: 0P.60.30.07.04
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Facilidade de instalação"

    - Indivíduo:
        nome: 0P.60.30.07.05
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Facilidade de movimentação"

    - Indivíduo:
        nome: 0P.60.30.07.06
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Facilidade de colocação"

    - Indivíduo:
        nome: 0P.60.30.07.07
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Facilidade de relocação"

    - Indivíduo:
        nome: 0P.60.30.07.08
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Facilidade de remoção"

    - Indivíduo:
        nome: 0P.60.30.07.09
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Facilidade de armazenamento"

    - Indivíduo:
        nome: 0P.60.30.08
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Manutenabilidade"

    - Indivíduo:
        nome: 0P.60.30.09
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Adequação"

    - Indivíduo:
        nome: 0P.60.30.09.01
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Adequado para exposição externa"

    - Indivíduo:
        nome: 0P.60.30.09.02
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Adequado para imersão continua"

    - Indivíduo:
        nome: 0P.60.30.09.03
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Adequado para contato com o solo"

    - Indivíduo:
        nome: 0P.60.30.09.04
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Adequado para uso marítimo"

    - Indivíduo:
        nome: 0P.60.30.10
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Trabalhabilidade"

    - Indivíduo:
        nome: 0P.60.30.11
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Resistência às intempéries"

    - Indivíduo:
        nome: 0P.60.30.12
        classe: NBR.P.Funcional
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Funcionais"
          descrição: "Resíduos produzidos com o uso"

    - Indivíduo:
        nome: 0P.60.40
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Propriedades de resistência"

    - Indivíduo:
        nome: 0P.60.40.01
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Força de adesão"

    - Indivíduo:
        nome: 0P.60.40.02
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Flexibilidade"

    - Indivíduo:
        nome: 0P.60.40.03
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Momento de flexão"

    - Indivíduo:
        nome: 0P.60.40.04
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Raio de dobra"

    - Indivíduo:
        nome: 0P.60.40.05
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência à dobra"

    - Indivíduo:
        nome: 0P.60.40.06
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Força de união"

    - Indivíduo:
        nome: 0P.60.40.07
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Compressibilidade"

    - Indivíduo:
        nome: 0P.60.40.08
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência compressiva"

    - Indivíduo:
        nome: 0P.60.40.09
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Força compressiva"

    - Indivíduo:
        nome: 0P.60.40.10
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência à deformação"

    - Indivíduo:
        nome: 0P.60.40.11
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Ductilidade"

    - Indivíduo:
        nome: 0P.60.40.12
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Elasticidade"

    - Indivíduo:
        nome: 0P.60.40.13
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Alongamento"

    - Indivíduo:
        nome: 0P.60.40.13.01
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Alongamento no escoamento"

    - Indivíduo:
        nome: 0P.60.40.13.02
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Alongamento final"

    - Indivíduo:
        nome: 0P.60.40.14
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência ao desprendimento"

    - Indivíduo:
        nome: 0P.60.40.15
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência à fadiga"

    - Indivíduo:
        nome: 0P.60.40.16
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência da fibra"

    - Indivíduo:
        nome: 0P.60.40.17
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência à flexão"

    - Indivíduo:
        nome: 0P.60.40.17.01
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência à flexão - paralela"

    - Indivíduo:
        nome: 0P.60.40.17.02
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência à flexão - perpendicular"

    - Indivíduo:
        nome: 0P.60.40.18
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Energia de fratura"

    - Indivíduo:
        nome: 0P.60.40.19
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência à fratura"

    - Indivíduo:
        nome: 0P.60.40.20
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Fricção"

    - Indivíduo:
        nome: 0P.60.40.21
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Dureza"

    - Indivíduo:
        nome: 0P.60.40.22
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência ao impacto"

    - Indivíduo:
        nome: 0P.60.40.23
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência ao ataque intencional"

    - Indivíduo:
        nome: 0P.60.40.23.01
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência a roubo"

    - Indivíduo:
        nome: 0P.60.40.23.02
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência balística"

    - Indivíduo:
        nome: 0P.60.40.23.03
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência ao estouro"

    - Indivíduo:
        nome: 0P.60.40.23.04
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência a projétil"

    - Indivíduo:
        nome: 0P.60.40.24
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Força do campo magnético"

    - Indivíduo:
        nome: 0P.60.40.25
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Módulo de elasticidade"

    - Indivíduo:
        nome: 0P.60.40.26
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência à descarnação"

    - Indivíduo:
        nome: 0P.60.40.27
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Limite proporcional"

    - Indivíduo:
        nome: 0P.60.40.28
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência à punção"

    - Indivíduo:
        nome: 0P.60.40.28.01
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência à perfuração estática"

    - Indivíduo:
        nome: 0P.60.40.28.02
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência à perfuração dinâmica"

    - Indivíduo:
        nome: 0P.60.40.29
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Força de lançamento"

    - Indivíduo:
        nome: 0P.60.40.30
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência ao cisalhamento"

    - Indivíduo:
        nome: 0P.60.40.31
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Rigidez"

    - Indivíduo:
        nome: 0P.60.40.32
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Tensão mecânica"

    - Indivíduo:
        nome: 0P.60.40.33
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Fadiga"

    - Indivíduo:
        nome: 0P.60.40.34
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Avaliação de fadiga"

    - Indivíduo:
        nome: 0P.60.40.35
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Tensão de superfície"

    - Indivíduo:
        nome: 0P.60.40.36
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência ao rasgo"

    - Indivíduo:
        nome: 0P.60.40.37
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Força de rasgo"

    - Indivíduo:
        nome: 0P.60.40.38
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Força de tração"

    - Indivíduo:
        nome: 0P.60.40.39
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Força máxima"

    - Indivíduo:
        nome: 0P.60.40.40
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência à carga do vento uniforme"

    - Indivíduo:
        nome: 0P.60.40.41
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "vibração"

    - Indivíduo:
        nome: 0P.60.40.42
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Resistência à pressão do vento ascendente"

    - Indivíduo:
        nome: 0P.60.40.43
        classe: NBR.P.Mecânica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Mecânicas"
          descrição: "Tensão de escoamento"

    - Indivíduo:
        nome: 0P.60.50
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Propriedades de durabilidade"

    - Indivíduo:
        nome: 0P.60.50.01
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência à abrasão"

    - Indivíduo:
        nome: 0P.60.50.02
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência ao mal uso"

    - Indivíduo:
        nome: 0P.60.50.03
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência aos ácidos"

    - Indivíduo:
        nome: 0P.60.50.04
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência aos álcoois"

    - Indivíduo:
        nome: 0P.60.50.05
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência a animais"

    - Indivíduo:
        nome: 0P.60.50.06
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência a bactérias"

    - Indivíduo:
        nome: 0P.60.50.07
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência química"

    - Indivíduo:
        nome: 0P.60.50.08
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência à corrosão"

    - Indivíduo:
        nome: 0P.60.50.09
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência à rachadura"

    - Indivíduo:
        nome: 0P.60.50.10
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência ao apodrecimento"

    - Indivíduo:
        nome: 0P.60.50.11
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência à degradação"

    - Indivíduo:
        nome: 0P.60.50.12
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Taxa de delaminação"

    - Indivíduo:
        nome: 0P.60.50.13
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência ao desbotamento"

    - Indivíduo:
        nome: 0P.60.50.14
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência à fadiga"

    - Indivíduo:
        nome: 0P.60.50.15
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Coeficiente de atrito"

    - Indivíduo:
        nome: 0P.60.50.16
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência a fungos"

    - Indivíduo:
        nome: 0P.60.50.17
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência à colisão"

    - Indivíduo:
        nome: 0P.60.50.18
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência a entalhes"

    - Indivíduo:
        nome: 0P.60.50.19
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência ao infravermelho"

    - Indivíduo:
        nome: 0P.60.50.20
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência aos Insetos"

    - Indivíduo:
        nome: 0P.60.50.21
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Lubrificação"

    - Indivíduo:
        nome: 0P.60.50.22
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Durabilidade da manutenção"

    - Indivíduo:
        nome: 0P.60.50.23
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Durabilidade mecânica"

    - Indivíduo:
        nome: 0P.60.50.24
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência a microorganismos"

    - Indivíduo:
        nome: 0P.60.50.25
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência ao mofo"

    - Indivíduo:
        nome: 0P.60.50.26
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência ao ozónio"

    - Indivíduo:
        nome: 0P.60.50.27
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência ao crescimento de plantas"

    - Indivíduo:
        nome: 0P.60.50.28
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência a manchas"

    - Indivíduo:
        nome: 0P.60.50.29
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência a cupim"

    - Indivíduo:
        nome: 0P.60.50.30
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência ao choque térmico"

    - Indivíduo:
        nome: 0P.60.50.31
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Resistência ultravioleta (UV)"

    - Indivíduo:
        nome: 0P.60.50.32
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Coeficiente de desgaste"

    - Indivíduo:
        nome: 0P.60.50.33
        classe: NBR.P.Durabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Durabilidade"
          descrição: "Taxa de desgaste"

    - Indivíduo:
        nome: 0P.60.60
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Propriedades de combustão"

    - Indivíduo:
        nome: 0P.60.60.01
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Fonte de calor artificial"

    - Indivíduo:
        nome: 0P.60.60.02
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Combustibilidade"

    - Indivíduo:
        nome: 0P.60.60.03
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Índice de resistência ao fogo"

    - Indivíduo:
        nome: 0P.60.60.04
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Severidade do fogo"

    - Indivíduo:
        nome: 0P.60.60.05
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Fonte do fogo"

    - Indivíduo:
        nome: 0P.60.60.06
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Tipo de fogo"

    - Indivíduo:
        nome: 0P.60.60.07
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Propagação da chama"

    - Indivíduo:
        nome: 0P.60.60.08
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "índice de propagação da chama"

    - Indivíduo:
        nome: 0P.60.60.09
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Inflamabilidade"

    - Indivíduo:
        nome: 0P.60.60.10
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Ignitibilidade"

    - Indivíduo:
        nome: 0P.60.60.11
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Taxa de liberação de calor"

    - Indivíduo:
        nome: 0P.60.60.12
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Densidade da fumaça"

    - Indivíduo:
        nome: 0P.60.60.13
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Índice de emissão de fumaça"

    - Indivíduo:
        nome: 0P.60.60.14
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Fumaça produzida"

    - Indivíduo:
        nome: 0P.60.60.15
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Características de queima da superfície"

    - Indivíduo:
        nome: 0P.60.60.16
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Resistência à explosão"

    - Indivíduo:
        nome: 0P.60.60.17
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Resistência ao fogo"

    - Indivíduo:
        nome: 0P.60.60.18
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Resistência à ignição"

    - Indivíduo:
        nome: 0P.60.60.19
        classe: NBR.P.Combustão
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Combustão"
          descrição: "Fluxo crítico radiante"

    - Indivíduo:
        nome: 0P.60.70
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Propriedades da envoltória"

    - Indivíduo:
        nome: 0P.60.70.01
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Absortância"

    - Indivíduo:
        nome: 0P.60.70.02
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Infiltração de ar"

    - Indivíduo:
        nome: 0P.60.70.03
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Estanqueidade ao ar"

    - Indivíduo:
        nome: 0P.60.70.04
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Vazamento de ar"

    - Indivíduo:
        nome: 0P.60.70.05
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Penetração da água"

    - Indivíduo:
        nome: 0P.60.70.06
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Fator de resistência de condensação"

    - Indivíduo:
        nome: 0P.60.70.07
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Valor R"

    - Indivíduo:
        nome: 0P.60.70.08
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Valor R no Sistema Internacional (RSI)"

    - Indivíduo:
        nome: 0P.60.70.09
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Valor U"

    - Indivíduo:
        nome: 0P.60.70.10
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "USI"

    - Indivíduo:
        nome: 0P.60.70.11
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Densidade de isolamento"

    - Indivíduo:
        nome: 0P.60.70.12
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Perfil de isolamento"

    - Indivíduo:
        nome: 0P.60.70.12.01
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Inclinado"

    - Indivíduo:
        nome: 0P.60.70.12.02
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Plano"

    - Indivíduo:
        nome: 0P.60.70.13
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Propriedades das aberturas"

    - Indivíduo:
        nome: 0P.60.70.13.01
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Tipo de abertura"

    - Indivíduo:
        nome: 0P.60.70.13.02
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Número da abertura"

    - Indivíduo:
        nome: 0P.60.70.13.03
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Transmitância da abertura"

    - Indivíduo:
        nome: 0P.60.70.13.04
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Reflectância da abertura"

    - Indivíduo:
        nome: 0P.60.70.13.05
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Emitância da abertura"

    - Indivíduo:
        nome: 0P.60.70.13.06
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Condutividade da abertura"

    - Indivíduo:
        nome: 0P.60.70.14
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Coeficiente de ganho de calor solar (SHGC)"

    - Indivíduo:
        nome: 0P.60.70.15
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Coeficiente de sombreamento"

    - Indivíduo:
        nome: 0P.60.70.16
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Coeficiente de transferência de calor"

    - Indivíduo:
        nome: 0P.60.70.17
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Calor específico"

    - Indivíduo:
        nome: 0P.60.70.18
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Energia térmica interna"

    - Indivíduo:
        nome: 0P.60.70.19
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Coeficiente de expansão térmica linear"

    - Indivíduo:
        nome: 0P.60.70.20
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Resistência térmica de longo prazo"

    - Indivíduo:
        nome: 0P.60.70.21
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Entrada de calor específico"

    - Indivíduo:
        nome: 0P.60.70.22
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Ruptura térmica"

    - Indivíduo:
        nome: 0P.60.70.23
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Condutância térmica"

    - Indivíduo:
        nome: 0P.60.70.24
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Condutividade térmica"

    - Indivíduo:
        nome: 0P.60.70.25
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Difusividade Térmica"

    - Indivíduo:
        nome: 0P.60.70.26
        classe: NBR.P.Envoltória
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Desempenho da Envoltória"
          descrição: "Isolamento térmico"

    - Indivíduo:
        nome: 0P.60.80
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Propriedades de permeabilidade e de resistência à umidade"

    - Indivíduo:
        nome: 0P.60.80.01
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Resistência á condensação"

    - Indivíduo:
        nome: 0P.60.80.02
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Resistência ao congelamento e descongelamento"

    - Indivíduo:
        nome: 0P.60.80.03
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Resistência ao gelo"

    - Indivíduo:
        nome: 0P.60.80.04
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Permeabilidade do gás"

    - Indivíduo:
        nome: 0P.60.80.05
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Permeabilidade percentual"

    - Indivíduo:
        nome: 0P.60.80.06
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Permeabilidade magnética"

    - Indivíduo:
        nome: 0P.60.80.07
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Resistência à absorção de umidade"

    - Indivíduo:
        nome: 0P.60.80.08
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Teor de umidade"

    - Indivíduo:
        nome: 0P.60.80.09
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Permeabilidade dos poluentes"

    - Indivíduo:
        nome: 0P.60.80.10
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Porosidade"

    - Indivíduo:
        nome: 0P.60.80.11
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Resistência à unidade ascendente"

    - Indivíduo:
        nome: 0P.60.80.12
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Permeabilidade ao vapor"

    - Indivíduo:
        nome: 0P.60.80.13
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Resistência ao vapor"

    - Indivíduo:
        nome: 0P.60.80.14
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Permeabilidade"

    - Indivíduo:
        nome: 0P.60.80.15
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Absorção de água"

    - Indivíduo:
        nome: 0P.60.80.16
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Resistência à absorção de água"

    - Indivíduo:
        nome: 0P.60.80.17
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Resistência a água"

    - Indivíduo:
        nome: 0P.60.80.18
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Resistência permeabilidade à água"

    - Indivíduo:
        nome: 0P.60.80.19
        classe: NBR.P.Permeabilidade
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Permeabilidade"
          descrição: "Absorção de água pela superfície"

    - Indivíduo:
        nome: 0P.60.90
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Propriedades acústicas"

    - Indivíduo:
        nome: 0P.60.90.01
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Impedância acústica"

    - Indivíduo:
        nome: 0P.60.90.02
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Tempo de reverberação"

    - Indivíduo:
        nome: 0P.60.90.03
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Nivel de ruído"

    - Indivíduo:
        nome: 0P.60.90.04
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Coeficiente de redução de ruido  (NRC)"

    - Indivíduo:
        nome: 0P.60.90.05
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Absorção acústica"

    - Indivíduo:
        nome: 0P.60.90.06
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Absorção do som"

    - Indivíduo:
        nome: 0P.60.90.07
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Média de absorção sonora (SAA)"

    - Indivíduo:
        nome: 0P.60.90.08
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Atenuação do som"

    - Indivíduo:
        nome: 0P.60.90.09
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Densidade de energia sonora"

    - Indivíduo:
        nome: 0P.60.90.10
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Fluxo de energia sonora"

    - Indivíduo:
        nome: 0P.60.90.11
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Frequência do som"

    - Indivíduo:
        nome: 0P.60.90.12
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Isolação acústica"

    - Indivíduo:
        nome: 0P.60.90.13
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Isolação sonora"

    - Indivíduo:
        nome: 0P.60.90.14
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Intensidade do som"

    - Indivíduo:
        nome: 0P.60.90.15
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Isolamento do som"

    - Indivíduo:
        nome: 0P.60.90.16
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Potência sonora"

    - Indivíduo:
        nome: 0P.60.90.17
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Pressão sonora"

    - Indivíduo:
        nome: 0P.60.90.18
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Velocidade do som"

    - Indivíduo:
        nome: 0P.60.90.19
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Reflectância do som"

    - Indivíduo:
        nome: 0P.60.90.20
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Classe de transmissão sonora"

    - Indivíduo:
        nome: 0P.60.90.21
        classe: NBR.P.Acústica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Acústicas"
          descrição: "Inteligibilidade da fala"

    - Indivíduo:
        nome: 0P.70
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Propriedades dos serviços prediais"

    - Indivíduo:
        nome: 0P.70.02
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Propriedades gerais dos serviços prediais"

    - Indivíduo:
        nome: 0P.70.02.01
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Precisão"

    - Indivíduo:
        nome: 0P.70.02.02
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Área de cobertura"

    - Indivíduo:
        nome: 0P.70.02.03
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Capacidade do sistema"

    - Indivíduo:
        nome: 0P.70.02.04
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Componentes"

    - Indivíduo:
        nome: 0P.70.02.05
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Conexões"

    - Indivíduo:
        nome: 0P.70.02.06
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Constituintes"

    - Indivíduo:
        nome: 0P.70.02.07
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Peças"

    - Indivíduo:
        nome: 0P.70.02.08
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Equipamentos do sistema"

    - Indivíduo:
        nome: 0P.70.02.09
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Tipo de equipamento"

    - Indivíduo:
        nome: 0P.70.02.10
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Nome do sistema"

    - Indivíduo:
        nome: 0P.70.02.11
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Controles"

    - Indivíduo:
        nome: 0P.70.02.12
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Fator de vazão"

    - Indivíduo:
        nome: 0P.70.02.13
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Configuração do fluxo"

    - Indivíduo:
        nome: 0P.70.02.14
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Direção do fluxo"

    - Indivíduo:
        nome: 0P.70.02.15
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Método de conversão do fluxo"

    - Indivíduo:
        nome: 0P.70.02.16
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Vazão projetada"

    - Indivíduo:
        nome: 0P.70.02.17
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Instrumentação"

    - Indivíduo:
        nome: 0P.70.02.18
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Entradas"

    - Indivíduo:
        nome: 0P.70.02.19
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Saídas"

    - Indivíduo:
        nome: 0P.70.02.20
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Método de perda"

    - Indivíduo:
        nome: 0P.70.02.21
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Modo"

    - Indivíduo:
        nome: 0P.70.02.22
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Número de elementos"

    - Indivíduo:
        nome: 0P.70.02.23
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Conexões de manutenção"

    - Indivíduo:
        nome: 0P.70.02.24
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Tipo de sensor"

    - Indivíduo:
        nome: 0P.70.02.25
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Zona do sensor"

    - Indivíduo:
        nome: 0P.70.02.26
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Texto de detalhes do sensor"

    - Indivíduo:
        nome: 0P.70.02.27
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Localização do sensor"

    - Indivíduo:
        nome: 0P.70.02.28
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Tipo de sistema"

    - Indivíduo:
        nome: 0P.70.02.29
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Tipo de serviço"

    - Indivíduo:
        nome: 0P.70.02.30
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Limitações do sistema"

    - Indivíduo:
        nome: 0P.70.02.31
        classe: NBR.P.Predial
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial"
          descrição: "Zona"

    - Indivíduo:
        nome: 0P.70.04
        classe: NBR.P.Predial.de.Incêndio
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Incêndio"
          descrição: "Propriedades dos sistemas de proteção contra incêndios"

    - Indivíduo:
        nome: 0P.70.04.01
        classe: NBR.P.Predial.de.Incêndio
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Incêndio"
          descrição: "Classe de proteção contra incêndios"

    - Indivíduo:
        nome: 0P.70.04.02
        classe: NBR.P.Predial.de.Incêndio
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Incêndio"
          descrição: "Tipo de sprinkler"

    - Indivíduo:
        nome: 0P.70.06
        classe: NBR.P.Predial.de.Tubulação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Tubulação"
          descrição: "Propriedades de sistemas de tubulação"

    - Indivíduo:
        nome: 0P.70.06.01
        classe: NBR.P.Predial.de.Tubulação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Tubulação"
          descrição: "Doméstico de água fria"

    - Indivíduo:
        nome: 0P.70.06.02
        classe: NBR.P.Predial.de.Tubulação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Tubulação"
          descrição: "Doméstico de água quente"

    - Indivíduo:
        nome: 0P.70.06.03
        classe: NBR.P.Predial.de.Tubulação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Tubulação"
          descrição: "Esgoto"

    - Indivíduo:
        nome: 0P.70.06.04
        classe: NBR.P.Predial.de.Tubulação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Tubulação"
          descrição: "Água residual"

    - Indivíduo:
        nome: 0P.70.06.05
        classe: NBR.P.Predial.de.Tubulação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Tubulação"
          descrição: "Água pluvial"

    - Indivíduo:
        nome: 0P.70.06.06
        classe: NBR.P.Predial.de.Tubulação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Tubulação"
          descrição: "Água dos bombeiros"

    - Indivíduo:
        nome: 0P.70.06.07
        classe: NBR.P.Predial.de.Tubulação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Tubulação"
          descrição: "Volume total de líquido na tubulação"

    - Indivíduo:
        nome: 0P.70.06.08
        classe: NBR.P.Predial.de.Tubulação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Tubulação"
          descrição: "Número de terminações hidráulicas"

    - Indivíduo:
        nome: 0P.70.08
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Propriedades dos sistemas de climatização"

    - Indivíduo:
        nome: 0P.70.08.01
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Tipo de sistema de climatização"

    - Indivíduo:
        nome: 0P.70.08.02
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Eficiência do sistema de climatização"

    - Indivíduo:
        nome: 0P.70.08.03
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Cargas do sistema de climatização"

    - Indivíduo:
        nome: 0P.70.08.03.01
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Carga projetada do sistema de climatização por área"

    - Indivíduo:
        nome: 0P.70.08.03.02
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Carga efetiva do sistema de climatização"

    - Indivíduo:
        nome: 0P.70.08.03.03
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Outras cargas projetadas do sistema de climatização por área"

    - Indivíduo:
        nome: 0P.70.08.03.04
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Outras cargas efetivas do sistema de climatização"

    - Indivíduo:
        nome: 0P.70.08.03.05
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Carga de aquecimento calculada"

    - Indivíduo:
        nome: 0P.70.08.03.06
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Carga de aquecimento projetada"

    - Indivíduo:
        nome: 0P.70.08.03.07
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Carga de resfriamento calculada"

    - Indivíduo:
        nome: 0P.70.08.03.08
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Carga de resfriamento projetada"

    - Indivíduo:
        nome: 0P.70.08.03.09
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Carga de resfriamento da zona"

    - Indivíduo:
        nome: 0P.70.08.04
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Fluxo de ar do ar condicionado"

    - Indivíduo:
        nome: 0P.70.08.04.01
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Fluxo de fornecimento de ar especificado"

    - Indivíduo:
        nome: 0P.70.08.04.02
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Fluxo de fornecimento de ar calculado"

    - Indivíduo:
        nome: 0P.70.08.04.03
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Fluxo de fornecimento de ar real"

    - Indivíduo:
        nome: 0P.70.08.04.04
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Fluxo de ar do retomo"

    - Indivíduo:
        nome: 0P.70.08.04.05
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Fluxo de ar do insuflamento (exaustor) especificado"

    - Indivíduo:
        nome: 0P.70.08.04.06
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Fluxo de ar do insuflamento (exaustor) efetivo"

    - Indivíduo:
        nome: 0P.70.08.05
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Tipo de cálculo de volume de ar"

    - Indivíduo:
        nome: 0P.70.08.06
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Capacidade do ar condicionado"

    - Indivíduo:
        nome: 0P.70.08.06.01
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Unidade de capacidade"

    - Indivíduo:
        nome: 0P.70.08.06.02
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Capacidade de aquecimento"

    - Indivíduo:
        nome: 0P.70.08.06.03
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Capacidade total de refrigeração"

    - Indivíduo:
        nome: 0P.70.08.06.04
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Capacidade sensível de refrigeração"

    - Indivíduo:
        nome: 0P.70.08.06.05
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Refrigeração latente"

    - Indivíduo:
        nome: 0P.70.08.06.06
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Taxa de refrigeração de calor sensível"

    - Indivíduo:
        nome: 0P.70.08.07
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Condicionamento do ar"

    - Indivíduo:
        nome: 0P.70.08.07.01
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Unidade de condicionamento"

    - Indivíduo:
        nome: 0P.70.08.07.02
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Condicionamento com aquecimento"

    - Indivíduo:
        nome: 0P.70.08.07.03
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Condicionamento com refrigeração"

    - Indivíduo:
        nome: 0P.70.08.07.04
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Condicionamento com aquecimento e refrigeração"

    - Indivíduo:
        nome: 0P.70.08.07.05
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Sem condicionamento"

    - Indivíduo:
        nome: 0P.70.08.07.06
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Ventilado"

    - Indivíduo:
        nome: 0P.70.08.07.07
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Naturalmente ventilado"

    - Indivíduo:
        nome: 0P.70.08.08
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Controles do ar condicionado"

    - Indivíduo:
        nome: 0P.70.08.08.01
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Controle de ventilador de ar condicionado"

    - Indivíduo:
        nome: 0P.70.08.08.02
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Controle de bomba de ar condicionado"

    - Indivíduo:
        nome: 0P.70.08.08.03
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Controle de válvula de ar condicionado"

    - Indivíduo:
        nome: 0P.70.08.09
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Coeficiente K"

    - Indivíduo:
        nome: 0P.70.08.10
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Resultados calculados do ar condicionado"

    - Indivíduo:
        nome: 0P.70.08.10.01
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Carga total de pico de refrigeração"

    - Indivíduo:
        nome: 0P.70.08.10.02
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Mês e hora de pico de refrigeração"

    - Indivíduo:
        nome: 0P.70.08.10.03
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Carga de pico de resfriamento sensível"

    - Indivíduo:
        nome: 0P.70.08.10.04
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Máxima capacidade de refrigeração"

    - Indivíduo:
        nome: 0P.70.08.10.05
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Pico do fluxo de ar de arrefecimento"

    - Indivíduo:
        nome: 0P.70.08.10.06
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Pico da carga de aquecimento"

    - Indivíduo:
        nome: 0P.70.08.10.07
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Pico do fluxo de ar de aquecimento"

    - Indivíduo:
        nome: 0P.70.08.11
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Verificação de cálculos do ar condicionado"

    - Indivíduo:
        nome: 0P.70.08.11.01
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Densidade de carga de refrigeração"

    - Indivíduo:
        nome: 0P.70.08.11.02
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Densidade de fluxo de refrigeração"

    - Indivíduo:
        nome: 0P.70.08.11.03
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Fluxo / carga de refrigeração"

    - Indivíduo:
        nome: 0P.70.08.11.04
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Área / carga de refrigeração"

    - Indivíduo:
        nome: 0P.70.08.11.05
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Densidade de carga de aquecimento"

    - Indivíduo:
        nome: 0P.70.08.11.06
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Densidade de fluxo de aquecimento"

    - Indivíduo:
        nome: 0P.70.08.12
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Classe MERV (Minimum Efficiency Reporting Value)"

    - Indivíduo:
        nome: 0P.70.08.13
        classe: NBR.P.Predial.de.Climatização
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Climatização"
          descrição: "Fator de coil bypass do fabricante"

    - Indivíduo:
        nome: 0P.70.10
        classe: NBR.P.Predial.de.Automação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Automação"
          descrição: "Propriedades dos sistemas de automação integrada"

    - Indivíduo:
        nome: 0P.70.10.01
        classe: NBR.P.Predial.de.Automação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Automação"
          descrição: "Standard Network Variable Type (SNVT)"

    - Indivíduo:
        nome: 0P.70.10.02
        classe: NBR.P.Predial.de.Automação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Automação"
          descrição: "Atributo control type (gbXML)"

    - Indivíduo:
        nome: 0P.70.10.03
        classe: NBR.P.Predial.de.Automação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Automação"
          descrição: "Unidades de engenharia esperadas"

    - Indivíduo:
        nome: 0P.70.10.04
        classe: NBR.P.Predial.de.Automação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Automação"
          descrição: "Identificação do nó"

    - Indivíduo:
        nome: 0P.70.10.05
        classe: NBR.P.Predial.de.Automação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Automação"
          descrição: "Endereço de domínio"

    - Indivíduo:
        nome: 0P.70.10.06
        classe: NBR.P.Predial.de.Automação
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Automação"
          descrição: "Endereço de sub-rede"

    - Indivíduo:
        nome: 0P.70.20
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Propriedades dos Sistemas Elétricos"

    - Indivíduo:
        nome: 0P.70.20.01
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Amperagem"

    - Indivíduo:
        nome: 0P.70.20.02
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Tensão elétrica"

    - Indivíduo:
        nome: 0P.70.20.03
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Queda de tensão"

    - Indivíduo:
        nome: 0P.70.20.04
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Fonte elétrica"

    - Indivíduo:
        nome: 0P.70.20.05
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Fator de potência elétrica"

    - Indivíduo:
        nome: 0P.70.20.06
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Estado do fator de potência elétrica"

    - Indivíduo:
        nome: 0P.70.20.07
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Propriedades de correntes elétricas"

    - Indivíduo:
        nome: 0P.70.20.07.01
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Consumo de corrente"

    - Indivíduo:
        nome: 0P.70.20.07.02
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Densidade de corrente elétrica"

    - Indivíduo:
        nome: 0P.70.20.07.03
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Corrente verdadeira"

    - Indivíduo:
        nome: 0P.70.20.07.04
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Fase e corrente verdadeiras"

    - Indivíduo:
        nome: 0P.70.20.08
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Propriedades de cargas elétricas"

    - Indivíduo:
        nome: 0P.70.20.08.01
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Classificação de carga"

    - Indivíduo:
        nome: 0P.70.20.08.02
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Carga verdadeira"

    - Indivíduo:
        nome: 0P.70.20.08.03
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Carga equilibrada"

    - Indivíduo:
        nome: 0P.70.20.09
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Propriedades de painéis elétricos"

    - Indivíduo:
        nome: 0P.70.20.09.01
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Nome do Painel"

    - Indivíduo:
        nome: 0P.70.20.09.02
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Número do Painel"

    - Indivíduo:
        nome: 0P.70.20.09.03
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Número de Pólos"

    - Indivíduo:
        nome: 0P.70.20.09.04
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Número máximo de disjuntores"

    - Indivíduo:
        nome: 0P.70.20.09.05
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Classificações principais"

    - Indivíduo:
        nome: 0P.70.20.09.06
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Carga e fase aparentes"

    - Indivíduo:
        nome: 0P.70.20.10
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Propriedades de circuitos"

    - Indivíduo:
        nome: 0P.70.20.10.01
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Nome do circuito"

    - Indivíduo:
        nome: 0P.70.20.10.02
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Número do circuito"

    - Indivíduo:
        nome: 0P.70.20.10.03
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Nome da carga do circuito"

    - Indivíduo:
        nome: 0P.70.20.10.04
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Circuito dedicado"

    - Indivíduo:
        nome: 0P.70.20.10.05
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Tipo de fio"

    - Indivíduo:
        nome: 0P.70.20.10.06
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Bitola do fio"

    - Indivíduo:
        nome: 0P.70.20.10.07
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Número de condutores"

    - Indivíduo:
        nome: 0P.70.20.10.08
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Número de condutores vivos"

    - Indivíduo:
        nome: 0P.70.20.10.09
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Número de condutores neutros"

    - Indivíduo:
        nome: 0P.70.20.10.10
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Número de condutores de aterramento"

    - Indivíduo:
        nome: 0P.70.20.11
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Demandas estimadas e conectadas"

    - Indivíduo:
        nome: 0P.70.20.11.01
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Demanda estimada total do ar condicionado"

    - Indivíduo:
        nome: 0P.70.20.11.02
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Potência de ar condicionado total conectado"

    - Indivíduo:
        nome: 0P.70.20.11.03
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Demanda estimada total de iluminação"

    - Indivíduo:
        nome: 0P.70.20.11.04
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Potência total de iluminação conectada"

    - Indivíduo:
        nome: 0P.70.20.11.05
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Demanda estimada total de potência"

    - Indivíduo:
        nome: 0P.70.20.11.06
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Potência total conectada"

    - Indivíduo:
        nome: 0P.70.20.11.07
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Outras demandas totais estimadas"

    - Indivíduo:
        nome: 0P.70.20.11.08
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Outros totais conectados"

    - Indivíduo:
        nome: 0P.70.20.11.09
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Demanda total estimada"

    - Indivíduo:
        nome: 0P.70.20.11.10
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Total conectado"

    - Indivíduo:
        nome: 0P.70.20.12
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Constante dielétrica relativa"

    - Indivíduo:
        nome: 0P.70.20.13
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Resistência de aterramento"

    - Indivíduo:
        nome: 0P.70.20.14
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Admitância elétrica"

    - Indivíduo:
        nome: 0P.70.20.15
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Capacitância elétrica"

    - Indivíduo:
        nome: 0P.70.20.16
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Carga elétrica"

    - Indivíduo:
        nome: 0P.70.20.17
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Densidade de carga elétrica"

    - Indivíduo:
        nome: 0P.70.20.18
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Condutância elétrica"

    - Indivíduo:
        nome: 0P.70.20.19
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Condutividade elétrica"

    - Indivíduo:
        nome: 0P.70.20.20
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Intensidade de campo elétrico"

    - Indivíduo:
        nome: 0P.70.20.21
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Densidade de fluxo elétrico"

    - Indivíduo:
        nome: 0P.70.20.22
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Frequência elétrica"

    - Indivíduo:
        nome: 0P.70.20.23
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Indutância elétrica"

    - Indivíduo:
        nome: 0P.70.20.24
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Isolamento elétrico"

    - Indivíduo:
        nome: 0P.70.20.25
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Diferença de potencial elétrico"

    - Indivíduo:
        nome: 0P.70.20.26
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Relutância elétrica"

    - Indivíduo:
        nome: 0P.70.20.27
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Resistência Elétrica"

    - Indivíduo:
        nome: 0P.70.20.28
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Susceptância elétrica"

    - Indivíduo:
        nome: 0P.70.20.29
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Permissividade elétrica"

    - Indivíduo:
        nome: 0P.70.20.30
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Fase elétrica"

    - Indivíduo:
        nome: 0P.70.20.31
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Impedância de entrada"

    - Indivíduo:
        nome: 0P.70.20.32
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Impedância de saída"

    - Indivíduo:
        nome: 0P.70.20.33
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Auto-indutância"

    - Indivíduo:
        nome: 0P.70.20.34
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Estado sólido"

    - Indivíduo:
        nome: 0P.70.20.35
        classe: NBR.P.Predial.de.Elétrica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Elétrica"
          descrição: "Conteúdo de surto"

    - Indivíduo:
        nome: 0P.70.30
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Propriedades dos Sistemas de Iluminação"

    - Indivíduo:
        nome: 0P.70.30.01
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Níveis de iluminação IEEE"

    - Indivíduo:
        nome: 0P.70.30.02
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Iluminação estimada média"

    - Indivíduo:
        nome: 0P.70.30.03
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Lux (*)"

    - Indivíduo:
        nome: 0P.70.30.04
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Ofuscamento"

    - Indivíduo:
        nome: 0P.70.30.05
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Indice de ofuscamento"

    - Indivíduo:
        nome: 0P.70.30.07
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Iluminância"

    - Indivíduo:
        nome: 0P.70.30.08
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Absorção da luz"

    - Indivíduo:
        nome: 0P.70.30.09
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Brilho luminoso"

    - Indivíduo:
        nome: 0P.70.30.10
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Plano de trabalho para cálculo de iluminação"

    - Indivíduo:
        nome: 0P.70.30.11
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Emissão luminosa"

    - Indivíduo:
        nome: 0P.70.30.12
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Exposição luminosa"

    - Indivíduo:
        nome: 0P.70.30.13
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Iluminância da luz"

    - Indivíduo:
        nome: 0P.70.30.14
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Polarização da luz"

    - Indivíduo:
        nome: 0P.70.30.15
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Reflectância da luz"

    - Indivíduo:
        nome: 0P.70.30.16
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Indice de refração da luz"

    - Indivíduo:
        nome: 0P.70.30.17
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Fonte de luz"

    - Indivíduo:
        nome: 0P.70.30.18
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Transmissão de luz"

    - Indivíduo:
        nome: 0P.70.30.19
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Controles de iluminação"

    - Indivíduo:
        nome: 0P.70.30.19.01
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Identificação do controle de iluminação"

    - Indivíduo:
        nome: 0P.70.30.20
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Luminância"

    - Indivíduo:
        nome: 0P.70.30.20.01
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Lumens por lâmpada"

    - Indivíduo:
        nome: 0P.70.30.20.02
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Eficiência luminosa"

    - Indivíduo:
        nome: 0P.70.30.20.03
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Fluxo luminoso"

    - Indivíduo:
        nome: 0P.70.30.20.04
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Intensidade luminosa"

    - Indivíduo:
        nome: 0P.70.30.21
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Refletância"

    - Indivíduo:
        nome: 0P.70.30.21.01
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Refletância do teto"

    - Indivíduo:
        nome: 0P.70.30.21.02
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Refletância da parede"

    - Indivíduo:
        nome: 0P.70.30.21.03
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Refletância do piso"

    - Indivíduo:
        nome: 0P.70.30.21.04
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Refletância solar"

    - Indivíduo:
        nome: 0P.70.30.21.05
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "índice de refletância solar"

    - Indivíduo:
        nome: 0P.70.30.22
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Razão da cavidade do recinto (RCR)"

    - Indivíduo:
        nome: 0P.70.30.23
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Translucência"

    - Indivíduo:
        nome: 0P.70.30.24
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Transparência"

    - Indivíduo:
        nome: 0P.70.30.25
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Opacidade"

    - Indivíduo:
        nome: 0P.70.30.26
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Luz ultravioleta"

    - Indivíduo:
        nome: 0P.70.30.27
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Luz visível"

    - Indivíduo:
        nome: 0P.70.30.28
        classe: NBR.P.Predial.de.Luminotécnica
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Luminotécnica"
          descrição: "Transmitância de luz visível"

    - Indivíduo:
        nome: 0P.70.40
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Propriedades de sistemas de comunicação"

    - Indivíduo:
        nome: 0P.70.40.01
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Categoria do cabo"

    - Indivíduo:
        nome: 0P.70.40.02
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Classificação do cabo"

    - Indivíduo:
        nome: 0P.70.40.03
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Certificação do cabo"

    - Indivíduo:
        nome: 0P.70.40.04
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Material do cabo"

    - Indivíduo:
        nome: 0P.70.40.05
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Especificação do cabo"

    - Indivíduo:
        nome: 0P.70.40.06
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Teminações do cabo"

    - Indivíduo:
        nome: 0P.70.40.07
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Tipo de cabo"

    - Indivíduo:
        nome: 0P.70.40.07.01
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Par trançado sem blindagem (UTP)"

    - Indivíduo:
        nome: 0P.70.40.07.02
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Par trançado"

    - Indivíduo:
        nome: 0P.70.40.08
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Número de fibras"

    - Indivíduo:
        nome: 0P.70.40.09
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Tipo de fibra"

    - Indivíduo:
        nome: 0P.70.40.09.01
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Fibra óptica"

    - Indivíduo:
        nome: 0P.70.40.09.02
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Não condutiva"

    - Indivíduo:
        nome: 0P.70.40.09.03
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Uso geral"

    - Indivíduo:
        nome: 0P.70.40.09.04
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Pleno de comunicação"

    - Indivíduo:
        nome: 0P.70.40.09.05
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Pleno vertical de comunicação"

    - Indivíduo:
        nome: 0P.70.40.10
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Blindagem"

    - Indivíduo:
        nome: 0P.70.40.11
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Escolha do conjunto de sinais"

    - Indivíduo:
        nome: 0P.70.40.12
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Tipo de sinal"

    - Indivíduo:
        nome: 0P.70.40.12.01
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Banda larga"

    - Indivíduo:
        nome: 0P.70.40.12.02
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Modulado"

    - Indivíduo:
        nome: 0P.70.40.13
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Relação sinal-ruído"

    - Indivíduo:
        nome: 0P.70.40.14
        classe: NBR.P.Predial.de.Telecom
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Telecom"
          descrição: "Especificação de desempenho de transmissão"

    - Indivíduo:
        nome: 0P.70.50
        classe: NBR.P.Predial.de.Segurança
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de segurança física e patrimonial"
          descrição: "Propriedades de sistemas de segurança física e patrimonial"

    - Indivíduo:
        nome: 0P.70.50.01
        classe: NBR.P.Predial.de.Segurança
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de segurança física e patrimonial"
          descrição: "Tipo de alarme"

    - Indivíduo:
        nome: 0P.70.50.02
        classe: NBR.P.Predial.de.Segurança
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de segurança física e patrimonial"
          descrição: "Código de status"

    - Indivíduo:
        nome: 0P.70.50.03
        classe: NBR.P.Predial.de.Segurança
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de segurança física e patrimonial"
          descrição: "Trilha de auditagem"

    - Indivíduo:
        nome: 0P.70.50.04
        classe: NBR.P.Predial.de.Segurança
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de segurança física e patrimonial"
          descrição: "Estado do sistema"

    - Indivíduo:
        nome: 0P.70.50.05
        classe: NBR.P.Predial.de.Segurança
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de segurança física e patrimonial"
          descrição: "Capacidade da bateria de reserva"

    - Indivíduo:
        nome: 0P.70.50.06
        classe: NBR.P.Predial.de.Segurança
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de segurança física e patrimonial"
          descrição: "Ponto de controle"

    - Indivíduo:
        nome: 0P.70.50.07
        classe: NBR.P.Predial.de.Segurança
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de segurança física e patrimonial"
          descrição: "Tipo de mostrador"

    - Indivíduo:
        nome: 0P.70.50.08
        classe: NBR.P.Predial.de.Segurança
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de segurança física e patrimonial"
          descrição: "Capacidade falha segura"

    - Indivíduo:
        nome: 0P.70.50.09
        classe: NBR.P.Predial.de.Segurança
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de segurança física e patrimonial"
          descrição: "Pontos lógicos"

    - Indivíduo:
        nome: 0P.70.50.10
        classe: NBR.P.Predial.de.Segurança
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de segurança física e patrimonial"
          descrição: "Tipo de relatório"

    - Indivíduo:
        nome: 0P.70.50.11
        classe: NBR.P.Predial.de.Segurança
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de segurança física e patrimonial"
          descrição: "Área reportada"

    - Indivíduo:
        nome: 0P.70.50.12
        classe: NBR.P.Predial.de.Segurança
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de segurança física e patrimonial"
          descrição: "Ponto de terminação"

    - Indivíduo:
        nome: 0P.70.50.13
        classe: NBR.P.Predial.de.Segurança
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de segurança física e patrimonial"
          descrição: "Registro de horário"

    - Indivíduo:
        nome: 0P.70.60
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Propriedades de sistemas de energia"

    - Indivíduo:
        nome: 0P.70.60.01
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Consumo de energia"

    - Indivíduo:
        nome: 0P.70.60.02
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Demanda de energia"

    - Indivíduo:
        nome: 0P.70.60.03
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Unidade de energia"

    - Indivíduo:
        nome: 0P.70.60.04
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Energia por unidade área tempo"

    - Indivíduo:
        nome: 0P.70.60.05
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Densidade de energia"

    - Indivíduo:
        nome: 0P.70.60.06
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Eficiência energética"

    - Indivíduo:
        nome: 0P.70.60.06.01
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Medição de eficiência energética"

    - Indivíduo:
        nome: 0P.70.60.06.02
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Verificação da eficiência energética"

    - Indivíduo:
        nome: 0P.70.60.06.03
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Eficiência de água"

    - Indivíduo:
        nome: 0P.70.60.06.04
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Eficiência de combustível"

    - Indivíduo:
        nome: 0P.70.60.07
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Densidade de fluxo de calor"

    - Indivíduo:
        nome: 0P.70.60.08
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Absorção de energia de impacto"

    - Indivíduo:
        nome: 0P.70.60.09
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Energia potencial"

    - Indivíduo:
        nome: 0P.70.60.10
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Potência de saída"

    - Indivíduo:
        nome: 0P.70.60.11
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Radância"

    - Indivíduo:
        nome: 0P.70.60.12
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Intensidade radiante"

    - Indivíduo:
        nome: 0P.70.60.13
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Irradiação"

    - Indivíduo:
        nome: 0P.70.60.14
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Energia específica"

    - Indivíduo:
        nome: 0P.70.60.15
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Energia solar total"

    - Indivíduo:
        nome: 0P.70.60.16
        classe: NBR.P.Predial.de.Energia
        Fatos:
          é.pertencente.a: "0P.Parte2"
          norma: "NBR 15.965"
          parte: "Parte 2"
          tema: "Propriedades"
          subtema: "Serviço predial de Energia"
          descrição: "Reflectância da energia solar total"

---
