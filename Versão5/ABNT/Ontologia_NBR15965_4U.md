---
type: NBR15965_4U
título: Arquivo de consulta do tema NBR15965_4U
autor: Prof. José Luis Menegotto (UFRJ/POLI/DEG)
data: 13/12/2026 15:26:42
---
```yaml

Ontologia:
  Informação:
          DataHora: "13/12/2026 15:10:11"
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
        en: "Declares the need for the requirement (mandatory, optional, or prohibited)."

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
        en: "Declares a set of IFC Pset properties."

    - Classe: CPset
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Propriedades
      Definição:
        pt: "Declara um conjunto customizado de propriedades CPset de IFC."
        es: "Declara un conjunto personalizado de propiedades IFC CPset."
        en: "Declares a custom set of IFC CPset properties."

    - Classe: Propriedade
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Propriedades
      Definição:
        pt: "Declara uma propriedade de IFC."
        es: "Declara una propiedad IFC."
        en: "Declares an IFC property."

    - Classe: GlobalId
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC GlobalId."
        es: "Declara el atributo nativo del IFC GlobalId."
        en: "Declares the native attribute of the IFC GlobalId."

    - Classe: Description
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC Description."
        es: "Declara el atributo nativo de la Descripción IFC."
        en: "Declares the native attribute of IFC Description."

    - Classe: ObjectType
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC ObjectType. Tipo customizado (usado quando PredefinedType é USERDEFINED)."
        es: "Declara el atributo nativo de IFC ObjectType. Custom Type (usado cuando PredefinedType es USERDEFINED)."
        en: "Declares the native attribute of IFC ObjectType. Custom Type (used when PredefinedType is USERDEFINED)."

    - Classe: Tag
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC Tag. Incorpora o ID de Revit como valor."
        es: "Declara el atributo nativo de la etiqueta IFC. Incorpora el ID de Revit como valor."
        en: "Declares the native attribute of the IFC Tag. Embodied the ID of Revit as a value."

    - Classe: LongName
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC LongName."
        es: "Declara el atributo nativo de IFC LongName."
        en: "Declares the native attribute of IFC LongName."

    - Classe: Valor.Específico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Valores
      Definição:
        pt: "Declara um valor especificado."
        es: "Declara un valor especificado."
        en: "Declares a specified value."

    - Classe: Valor.Estático
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Valores
      Definição:
        pt: "Declara um valor fixo ou estático."
        es: "Declara un valor fijo o estático."
        en: "Declares a fixed or static value."

    - Classe: Valor.Dinâmico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Especificações
        Niv3: IDS
        Niv4: Valores
      Definição:
        pt: "Declara um valor modificável ou dinâmico com Regex"
        es: "Declara un valor modificable o dinámico con Regex."
        en: "Declares a modifiable or dynamic value with Regex"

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
        en: "Declares dimensional specifications of the elements."

    - Classe: Requer.Sítio
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Funcionais
        Niv4: Especificação.Espacial
      Definição:
        pt: "Declara especificações de Situação."
        es: "Declara las especificaciones del sitio."
        en: "Declares Site Specifications."

    - Classe: Requer.Edifício
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Funcionais
        Niv4: Especificação.Espacial
      Definição:
        pt: "Declara especificações gerais para o Edifício"
        es: "Declara las especificaciones de construcción"
        en: "Declares Building Specifications"

    - Classe: Requer.Bloco
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Funcionais
        Niv4: Especificação.Espacial
      Definição:
        pt: "Declara especificações de Bloco."
        es: "Declara las especificaciones del bloque."
        en: "Declares Block specifications."

    - Classe: Requer.Zona
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Funcionais
        Niv4: Especificação.Espacial
      Definição:
        pt: "Declara especificações de Zona."
        es: "Declara las especificaciones de la zona."
        en: "Declares Zone specifications."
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
        en: "Declares Floor specifications."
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
        en: "Declares Environment specifications."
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
        en: "Declares specifications for thermal efficiency."

    - Classe: Requer.Acústica
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Materiais
        Niv4: Especificação.Acústicas
      Definição:
        pt: "Declara especificações relativas a eficiência acústica."
        es: "Declara especificaciones relacionadas con la eficiencia acústica."
        en: "Declares specifications relating to acoustic efficiency."

    - Classe: Requer.Resistência
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Materiais
        Niv4: Especificação.Estrutural
      Definição:
        pt: "Declara especificações estruturais dos elementos."
        es: "Declara las especificaciones estructurales de los elementos."
        en: "Declares structural specifications of the elements."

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
        en: "Declares specifications for optional elements used in the project. (ids.cardinalidade.min = '0' ids.cardinalidade.max = 'unbounded')"

    - Classe: Requer.Material.Proibido
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Proibidas
        Niv4: Especificação.Proibidos
      Definição:
        pt: "Declara especificações de elementos que não devem ser utilizados no projeto. (ids.cardinalidade.min = '0' ids.cardinalidade.max = '0')"
        es: "Declara especificaciones de elementos que no deben ser utilizados em el proyecto. (ids.cardinalidade.min = '0' ids.cardinalidade.max = '0')"
        en: "Declares specifications for elements that should not be used in the project. (ids.cardinalidade.min = '0' ids.cardinalidade.max = '0')"

    - Classe: Requer.NãoUsar
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.Proibidas
        Niv4: Especificação.Proibidos
      Definição:
        pt: "Declara especificações de elementos que não devem ser utilizados no projeto. (ids.cardinalidade.min = '0' ids.cardinalidade.max = '0')"
        es: "Declara especificaciones de elementos que no deben ser utilizados em el proyecto. (ids.cardinalidade.min = '0' ids.cardinalidade.max = '0')"
        en: "Declares specifications for elements that should not be used in the project. (ids.cardinalidade.min = '0' ids.cardinalidade.max = '0')"

    - Classe: Requer.BIM.BR
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Especificações.BIMBR
        Niv4: Especificação.BIMBR
      Definição:
        pt: "Declara que é uma especificação correspondente à definição da Estratégia Nacional BIM BR."
        es: "Declara que es una especificación correspondiente a las definiciones de la Estratagia Nacional BIM BR."
        en: "Declares that it is a specification corresponding to the definition of the National BIM BR Strategy."

    - Classe: NBR.U.Fundiária
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade Fundiária"
        es: "Unidad terrestre"
        en: "Land Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.02 ]"

    - Classe: NBR.U.Agroindustrial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade Agroindustrial"
        es: "Unidad agroindustrial"
        en: "Agroindustrial Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.06 ]"

    - Classe: NBR.U.Extractivista
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade Extractivista"
        es: "Unidad Extractivista"
        en: "Extractivist Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.10 ]"

    - Classe: NBR.U.Industria.de.Transformação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade da Industria de Transformação"
        es: "Unidad industrial de fabricación"
        en: "Manufacturing Industry Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.14 ]"

    - Classe: NBR.U.Saneamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade de Saneamento"
        es: "Unidad de Saneamiento"
        en: "Sanitation Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.18 ]"

    - Classe: NBR.U.Setor.Elétrico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade do Setor Elétrico"
        es: "Unidad del Sector Eléctrico"
        en: "Electric Sector Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.22 ]"

    - Classe: NBR.U.Habitação.e.Comercial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade Habitação ou Comercial"
        es: "Unidad residencial o comercial"
        en: "Residential or Commercial Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.26 ]"

    - Classe: NBR.U.Infraestrutura
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade de Infraestrutura"
        es: "Unidad de Infraestructura"
        en: "Infrastructure Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.30 ]"

    - Classe: NBR.U.Comercial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade Comercial"
        es: "Unidad comercial"
        en: "Commercial Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.34 ]"

    - Classe: NBR.U.Logística.Transporte.Corréio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade Logística Transporte ou Corréio"
        es: "Unidad logística, transporte o tráfico"
        en: "Logistics Unit, Transport or Traffic"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.38 ]"

    - Classe: NBR.U.Turismo.Lazer
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade de Turismo Lazer"
        es: "Unidad de Turismo de Ocio"
        en: "Leisure Tourism Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.42 ]"

    - Classe: NBR.U.Comunicação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade de Comunicação"
        es: "Unidad de Comunicaciones"
        en: "Communication Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.46 ]"

    - Classe: NBR.U.Atividade.Financeira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade de Atividade Financeira"
        es: "Unidad de Actividad Financiera"
        en: "Financial Activity Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.50 ]"

    - Classe: NBR.U.Atividade.Imobiliária
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade de Atividade Imobiliária"
        es: "Unidad de Actividad Inmobiliaria"
        en: "Real Estate Activity Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.54 ]"

    - Classe: NBR.U.Atividade.Técnica.Científica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade de Atividade Técnica Científica"
        es: "Unidad de Actividad Técnica Científica"
        en: "Scientific Technical Activity Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.58 ]"

    - Classe: NBR.U.Serviço.Complementar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade de Serviço Complementar"
        es: "Unidad de Servicio Complementario"
        en: "Complementary Service Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.62 ]"

    - Classe: NBR.U.Administração.Pública
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade de Administração Pública"
        es: "Unidad de Administración Pública"
        en: "Public Administration Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.66 ]"

    - Classe: NBR.U.Educacional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade Educacional"
        es: "Unidad educativa"
        en: "Educational Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.70 ]"

    - Classe: NBR.U.Saúde.e.Serviço.Social
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade de Saúde e Serviço Social"
        es: "Unidad de Salud y Servicios Sociales"
        en: "Health and Social Service Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.74 ]"

    - Classe: NBR.U.Arte.Cultura.e.Esportes
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade de Arte, Cultura ou Esportes"
        es: "Unidad de Arte, Cultura o Deportes"
        en: "Art, Culture or Sports Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.78 ]"

    - Classe: NBR.U.Organização.Social
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade de Organização Social"
        es: "Unidad de Organización Social"
        en: "Social Organization Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.82 ]"

    - Classe: NBR.U.Atividade.Diplomática
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.U.Unidade
      Definição:
        pt: "Unidade de Atividade Diplomática"
        es: "Unidad de Actividad Diplomática"
        en: "Diplomatic Activity Unit"
      Elementos:
        categoria.revit: "[ OST_Mass : OST_Areas : OST_Rooms : OST_MEPSpaces : OST_MEPSystemZone ]"
        classe.ifc: "[ IfcBuilding : IfcSpace ]"
      Códigos:
        código.abnt: "[ 4U.86 ]"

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
        nome: REQNAC_001
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 1"
          bimbr.código: "A1.01"
          bimbr.origem: "RQ-1.01"
          descrição: "identificação do TR e do processo"
          como.registrar: "Número do Termo de Referência e do processo administrativo. Copiar do TR."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Identificação (reaproveitar o que o Termo de Referência e, no repasse, o Transferegov/ObrasGov já registram)"

    - Indivíduo:
        nome: REQNAC_002
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 1"
          bimbr.código: "A1.02"
          bimbr.origem: "RQ-1.01"
          descrição: "objeto: projeto, obra, projeto e obra, fiscalização, outro"
          como.registrar: "Uma das opções: projeto, obra, projeto e obra, fiscalização ou outro. O detalhe (OB-1 a OB-9) vai no campo A2.02."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Identificação (reaproveitar o que o Termo de Referência e, no repasse, o Transferegov/ObrasGov já registram)"

    - Indivíduo:
        nome: REQNAC_003
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 1"
          bimbr.código: "A1.03"
          bimbr.origem: "RQ-1.01"
          descrição: "nome e código do empreendimento"
          como.registrar: "Nome e código do empreendimento. O código é o mesmo usado em IfcProject.Name (RQ-6.06) e nos nomes dos contêineres."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Identificação (reaproveitar o que o Termo de Referência e, no repasse, o Transferegov/ObrasGov já registram)"

    - Indivíduo:
        nome: REQNAC_004
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.OB"
          bimbr.eixo: "Objeto"
          descrição: "Objeto da contratação (seção 4.2)"
          como.registrar: "OB-1 levantamento · OB-2 só projeto · OB-3 adaptação de projeto de referência e obra · OB-4 obra com projeto em modelos BIM · OB-5 obra com projeto em desenhos 2D · OB-6 projeto e obra · OB-7 operação e manutenção · OB-8 concessão/PPP · OB-9 gerenciamento ou apoio"
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_005
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.RG"
          bimbr.eixo: "Regime"
          descrição: "Regime de execução (Lei nº 14.133/2021, art. 46)"
          como.registrar: "Define a trilha de medição (RQ-10.15): preço unitário → quantidade por pacote; demais regimes → eventos de pagamento."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_006
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.MD1"
          bimbr.eixo: "Modificador"
          descrição: "MD-1 Edificação existente ou terreno com interferências"
          como.registrar: "S ou N (seção 4.3)"
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_007
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.MD2"
          bimbr.eixo: "Modificador"
          descrição: "MD-2 Lotes ou contratos simultâneos"
          como.registrar: "S ou N (seção 4.3)"
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_008
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.MD3"
          bimbr.eixo: "Modificador"
          descrição: "MD-3 Financiador, gestor do programa ou mandatária (repasse)"
          como.registrar: "S ou N (seção 4.3)"
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_009
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.MD4"
          bimbr.eixo: "Modificador"
          descrição: "MD-4 Execução direta pela equipe do órgão"
          como.registrar: "S ou N (seção 4.3)"
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_010
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.F0"
          bimbr.eixo: "Fase"
          descrição: "F0 Planejamento e condições existentes"
          como.registrar: "S ou N (seção 4.4; RQ-1.02)"
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_011
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.F1"
          bimbr.eixo: "Fase"
          descrição: "F1 Estudo preliminar"
          como.registrar: "S ou N (seção 4.4; RQ-1.02)"
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_012
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.F2"
          bimbr.eixo: "Fase"
          descrição: "F2 Anteprojeto"
          como.registrar: "S ou N (seção 4.4; RQ-1.02)"
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_013
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.F3"
          bimbr.eixo: "Fase"
          descrição: "F3 Projeto básico"
          como.registrar: "S ou N (seção 4.4; RQ-1.02)"
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_014
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.F4"
          bimbr.eixo: "Fase"
          descrição: "F4 Projeto executivo"
          como.registrar: "S ou N (seção 4.4; RQ-1.02)"
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_015
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.F5"
          bimbr.eixo: "Fase"
          descrição: "F5 Execução"
          como.registrar: "S ou N (seção 4.4; RQ-1.02)"
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_016
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.F6"
          bimbr.eixo: "Fase"
          descrição: "F6 Como construído e recebimento"
          como.registrar: "S ou N (seção 4.4; RQ-1.02)"
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_017
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.F7"
          bimbr.eixo: "Fase"
          descrição: "F7 Operação e manutenção"
          como.registrar: "S ou N (seção 4.4; RQ-1.02)"
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_018
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.U01"
          bimbr.eixo: "Uso BIM"
          descrição: "U-01 Levantamento das condições existentes"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_019
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.U02"
          bimbr.eixo: "Uso BIM"
          descrição: "U-02 Programa, alternativas e desempenho"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_020
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.U03"
          bimbr.eixo: "Uso BIM"
          descrição: "U-03 Elaboração dos modelos das disciplinas"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_021
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.U04"
          bimbr.eixo: "Uso BIM"
          descrição: "U-04 Detecção de interferências e compatibilização"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_022
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.U05"
          bimbr.eixo: "Uso BIM"
          descrição: "U-05 Revisão dos modelos"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_023
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.U06"
          bimbr.eixo: "Uso BIM"
          descrição: "U-06 Extração de quantitativos"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_024
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.U07"
          bimbr.eixo: "Uso BIM"
          descrição: "U-07 Documentação gráfica extraída dos modelos"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_025
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.U08"
          bimbr.eixo: "Uso BIM"
          descrição: "U-08 Orçamentação"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_026
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.U09"
          bimbr.eixo: "Uso BIM"
          descrição: "U-09 Planejamento da execução"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_027
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.U10"
          bimbr.eixo: "Uso BIM"
          descrição: "U-10 Controle da execução"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_028
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.U11"
          bimbr.eixo: "Uso BIM"
          descrição: "U-11 Atualização como construído"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_029
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.U12"
          bimbr.eixo: "Uso BIM"
          descrição: "U-12 Gerenciamento e manutenção"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_030
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.U13"
          bimbr.eixo: "Uso BIM"
          descrição: "U-13 Renovação e fim de vida"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_031
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.U14"
          bimbr.eixo: "Uso BIM"
          descrição: "U-14 Saúde e segurança"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_032
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.U15"
          bimbr.eixo: "Uso BIM"
          descrição: "U-15 Visualização e comunicação"
          como.registrar: "S ou N (seção 5.1; RQ-5.01). Com produção de projeto, U-03 a U-07 são obrigatórios."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_033
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.TR"
          bimbr.eixo: "Transição"
          descrição: "Há transição para operação/manutenção ao fim do contrato?"
          como.registrar: "S ativa o Apêndice I (RQ-7.08, RQ-12.07)."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_034
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.01"
          bimbr.origem: "RQ-1.02"
          descrição: "fases abrangidas"
          como.registrar: "Preenchido automaticamente a partir dos seletores do bloco 2."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_035
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.02"
          bimbr.origem: "RQ-4.01"
          descrição: "OB-1 a OB-9"
          como.registrar: "Preenchido automaticamente a partir dos seletores do bloco 2."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_036
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.03"
          bimbr.origem: "RQ-4.01"
          descrição: "MD-1 a MD-4, se houver"
          como.registrar: "Preenchido automaticamente a partir dos seletores do bloco 2."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_037
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.04"
          bimbr.origem: "RQ-4.01"
          descrição: "regime do art. 46 da Lei nº 14.133/2021"
          como.registrar: "Preenchido automaticamente a partir dos seletores do bloco 2."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_038
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.05"
          bimbr.origem: "RQ-4.02"
          descrição: "outras decisões do órgão, se houver"
          como.registrar: "Lista do RQ-4.02 mais as do órgão; cada uma ligada a um marco do Apêndice D."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_039
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.06"
          bimbr.origem: "RQ-4.09"
          descrição: "precisão posicional e dimensional"
          como.registrar: "Tolerância do levantamento, em centímetros, por tipo de elemento se necessário (por exemplo, ± 2 cm em elementos construídos; ± 5 cm em redes enterradas)."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_040
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.07"
          bimbr.origem: "RQ-4.09"
          descrição: "o que se levanta: envoltória, interiores, redes, terreno"
          como.registrar: "O que entra no levantamento: envoltória, interiores, redes, terreno, ou combinação. O que não entra é declarado como não levantado."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_041
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.08"
          bimbr.origem: "RQ-4.09"
          descrição: "topografia, varredura a laser, fotogrametria, cadastro"
          como.registrar: "Métodos admitidos; mais de um pode ser indicado. Em branco, qualquer método que atinja a precisão declarada."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_042
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.09"
          bimbr.origem: "RQ-4.10"
          descrição: "o que pode e o que não pode ser alterado na adaptação"
          como.registrar: "null"
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_043
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.10"
          bimbr.origem: "RQ-4.12"
          descrição: "periodicidade ou evento de atualização"
          como.registrar: "null"
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_044
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.11"
          bimbr.origem: "RQ-4.13"
          descrição: "periodicidade da auditoria"
          como.registrar: "null"
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_045
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.12"
          bimbr.origem: "RQ-4.14"
          descrição: "propriedade e valores, por exemplo: Existente, Demolir, Novo"
          como.registrar: "null"
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_046
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.13"
          bimbr.origem: "RQ-4.15"
          descrição: "parte requerente, gerenciadora (OB-9) ou lote líder"
          como.registrar: "0"
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_047
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.14"
          bimbr.origem: "RQ-5.01"
          descrição: "usos selecionados U-01 a U-15"
          como.registrar: "Preenchido automaticamente a partir dos seletores do bloco 2."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_048
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.15"
          bimbr.origem: "RQ-5.03"
          descrição: "usos adicionais do órgão, se houver"
          como.registrar: "Seis itens obrigatórios por uso: nome, definição, fases, resultado, evidência, requisitos no Apêndice C."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_049
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.16"
          bimbr.origem: "RQ-7.01"
          descrição: "marcos intermediários, se houver"
          como.registrar: "Além do marco de aceite de cada fase, que é sempre exigido. Detalhar no Apêndice D."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_050
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.17"
          bimbr.origem: "RQ-7.06"
          descrição: "ampliações do órgão ao Apêndice C, se houver"
          como.registrar: "Só ampliação; a tabela nacional mínima não pode ser reduzida."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_051
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.18"
          bimbr.origem: "RQ-8.01"
          descrição: "parte requerente (padrão) ou parte fornecedora líder, com as condições de acesso e de entrega do acervo"
          como.registrar: "Parte requerente por padrão."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_052
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.19"
          bimbr.origem: "RQ-8.04"
          descrição: "correspondência dos rótulos da plataforma; estações internas de verificação, se houver"
          como.registrar: "Só quando a plataforma usar rótulos diferentes de E, C, P e A: indicar a correspondência. Estações internas de verificação, se houver, como subdivisões de Compartilhado."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_053
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.20"
          bimbr.origem: "RQ-8.06"
          descrição: "regra de nomenclatura de arquivos: a mesma do A3.04"
          como.registrar: "Preenchido automaticamente: igual ao A3.04 (RQ-6.08). Complementar aos metadados."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_054
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.21"
          bimbr.origem: "RQ-8.12"
          descrição: "periodicidade"
          como.registrar: "Periodicidade da cópia de segurança do acervo, compatível com o ritmo de entregas (por exemplo, diária ou semanal)."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_055
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.22"
          bimbr.origem: "RQ-8.12"
          descrição: "localização da hospedagem dos dados e regime de transferência internacional, conforme a Lei nº 13.709/2018"
          como.registrar: "Onde os dados ficam hospedados (país) e se há transferência internacional, conforme a Lei nº 13.709/2018."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_056
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.23"
          bimbr.origem: "RQ-9.01"
          descrição: "BEP pré-contratual exigido na proposta: sim / não"
          como.registrar: "Sim ou não. Se sim, dizer se é pontuado, nos limites da Lei nº 14.133/2021."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_057
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.24"
          bimbr.origem: "RQ-9.02"
          descrição: "prazo de entrega do BEP"
          como.registrar: "Fixado no TR; após a reunião de partida e antes da primeira entrega.  [No TR]"
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_058
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.25"
          bimbr.origem: "RQ-9.07"
          descrição: "treinamento da equipe do órgão: não exigido / exigido, com carga mínima"
          como.registrar: "Exigido automaticamente se o CDE for da fornecedora; caso contrário, o órgão decide.  [No TR ou no BEP]"
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_059
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.26"
          bimbr.origem: "RQ-11.10"
          descrição: "prazo de verificação, em dias úteis"
          como.registrar: "Prazo da parte requerente para verificar cada entrega, em dias úteis. Compatibilizar com o cronograma do TR."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_060
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.27"
          bimbr.origem: "RQ-11.10"
          descrição: "prazo de reapresentação, em dias úteis"
          como.registrar: "Prazo da parte fornecedora líder para reapresentar uma entrega devolvida, em dias úteis."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_061
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.28"
          bimbr.origem: "RQ-11.10"
          descrição: "número máximo de reapresentações"
          como.registrar: "Número máximo de reapresentações da mesma entrega antes de configurar inexecução parcial."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_062
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.29"
          bimbr.origem: "RQ-11.12"
          descrição: "modelo de registro de decisão"
          como.registrar: "Modelo do órgão ou o modelo nacional (Apêndice J)."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_063
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.30"
          bimbr.origem: "RQ-12.04"
          descrição: "marco de atualização do como construído"
          como.registrar: "Marco em que o como construído é atualizado durante a execução; sugestão: a cada medição.  [Antes do edital (obra)]"
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_064
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 2"
          bimbr.código: "A2.31"
          bimbr.origem: "RQ-12.08"
          descrição: "prazo de guarda, conforme tabela de temporalidade do órgão"
          como.registrar: "Prazo de guarda dos modelos e registros conforme a tabela de temporalidade do órgão."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 2 — Caracterização da contratação (eixos de aplicação: objeto, modificadores, fases, usos)."

    - Indivíduo:
        nome: REQNAC_065
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 3"
          bimbr.código: "A3.01"
          bimbr.origem: "RQ-6.01"
          descrição: "esquema IFC (hoje IFC4 ou IFC4X3_ADD2)"
          como.registrar: "Esquema vigente na data do edital (hoje IFC4 ou IFC4X3_ADD2); mudança entre marcos só pelo próprio RQ-6.01."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 3 — Parâmetros técnicos da contratação (valores padrão nacionais quando o órgão não fixar outro)"

    - Indivíduo:
        nome: REQNAC_066
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 3"
          bimbr.código: "A3.02"
          bimbr.origem: "RQ-6.03"
          descrição: "disciplinas e sistemas da contratação"
          como.registrar: "Lista fechada; cada item gera um contêiner IFC."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 3 — Parâmetros técnicos da contratação (valores padrão nacionais quando o órgão não fixar outro)"

    - Indivíduo:
        nome: REQNAC_067
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 3"
          bimbr.código: "A3.03"
          bimbr.origem: "RQ-6.06"
          descrição: "código"
          como.registrar: "Código do empreendimento, gravado em IfcProject.Name. Sem código próprio do órgão, é o número do contrato ou, na falta dele, o do processo."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 3 — Parâmetros técnicos da contratação (valores padrão nacionais quando o órgão não fixar outro)"

    - Indivíduo:
        nome: REQNAC_068
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 3"
          bimbr.código: "A3.04"
          bimbr.origem: "RQ-6.08"
          descrição: "regra de nomenclatura do órgão ou 'conforme BEP'"
          como.registrar: "Regra do órgão ou 'conforme BEP'."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 3 — Parâmetros técnicos da contratação (valores padrão nacionais quando o órgão não fixar outro)"

    - Indivíduo:
        nome: REQNAC_069
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 3"
          bimbr.código: "A3.05"
          bimbr.origem: "RQ-6.10"
          descrição: "convenção de nomes de pavimento"
          como.registrar: "Por exemplo: '00 Térreo', '01 Pavimento 1', '-01 Subsolo'."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 3 — Parâmetros técnicos da contratação (valores padrão nacionais quando o órgão não fixar outro)"

    - Indivíduo:
        nome: REQNAC_070
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 3"
          bimbr.código: "A3.06"
          bimbr.origem: "RQ-6.11"
          descrição: "nome da propriedade de catálogo do órgão; sugestão CodigoAmbiente"
          como.registrar: "Só quando o órgão já mantém o código do tipo de ambiente como propriedade; caso contrário, em branco e o código vai em ObjectType."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 3 — Parâmetros técnicos da contratação (valores padrão nacionais quando o órgão não fixar outro)"

    - Indivíduo:
        nome: REQNAC_071
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 3"
          bimbr.código: "A3.07"
          bimbr.origem: "RQ-6.11"
          descrição: "programa de necessidades e seu catálogo de ambientes"
          como.registrar: "Programa de necessidades anexo ao TR e o catálogo de tipos de ambiente. Vários ambientes podem ter o mesmo código de catálogo; o Name é único por ambiente."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 3 — Parâmetros técnicos da contratação (valores padrão nacionais quando o órgão não fixar outro)"

    - Indivíduo:
        nome: REQNAC_072
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 3"
          bimbr.código: "A3.08"
          bimbr.origem: "RQ-6.12"
          descrição: "sistema de classificação adotado: nome e edição ou versão"
          como.registrar: "Nome do sistema de classificação da informação da construção e edição ou versão adotada. A correspondência IFC → classes é fornecida no Apêndice C (aba de correspondência) ou no Apêndice H."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 3 — Parâmetros técnicos da contratação (valores padrão nacionais quando o órgão não fixar outro)"

    - Indivíduo:
        nome: REQNAC_073
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 3"
          bimbr.código: "A3.09"
          bimbr.origem: "RQ-6.15"
          descrição: "nome do conjunto de propriedades da contratação, por exemplo SIGLA_Contratacao"
          como.registrar: "Nome do conjunto de propriedades da contratação, por exemplo SIGLA_Contratacao. Ativo apenas com uso de quantitativos, orçamento, planejamento ou medição."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 3 — Parâmetros técnicos da contratação (valores padrão nacionais quando o órgão não fixar outro)"

    - Indivíduo:
        nome: REQNAC_074
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 3"
          bimbr.código: "A3.10"
          bimbr.origem: "RQ-6.15"
          descrição: "referência da EAP"
          como.registrar: "Referência da EAP: 'Apêndice F' ou o documento do órgão que a define."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 3 — Parâmetros técnicos da contratação (valores padrão nacionais quando o órgão não fixar outro)"

    - Indivíduo:
        nome: REQNAC_075
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 3"
          bimbr.código: "A3.11"
          bimbr.origem: "RQ-6.17"
          descrição: "metro ou milímetro"
          como.registrar: "Unidade de comprimento dos modelos: metro ou milímetro, a mesma em todos os contêineres."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 3 — Parâmetros técnicos da contratação (valores padrão nacionais quando o órgão não fixar outro)"

    - Indivíduo:
        nome: REQNAC_076
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 3"
          bimbr.código: "A3.12"
          bimbr.origem: "RQ-6.18"
          descrição: "fase"
          como.registrar: "Fase em que a origem comum de projeto é fixada; em geral a primeira fase abrangida."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 3 — Parâmetros técnicos da contratação (valores padrão nacionais quando o órgão não fixar outro)"

    - Indivíduo:
        nome: REQNAC_077
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 3"
          bimbr.código: "A3.13"
          bimbr.origem: "RQ-6.19"
          descrição: "código EPSG da zona UTM"
          como.registrar: "Código EPSG da zona UTM do empreendimento em SIRGAS 2000 (por exemplo, 31982 para a zona 22S)."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 3 — Parâmetros técnicos da contratação (valores padrão nacionais quando o órgão não fixar outro)"

    - Indivíduo:
        nome: REQNAC_078
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 3"
          bimbr.código: "A3.14"
          bimbr.origem: "RQ-10.01"
          descrição: "estrutura do primeiro nível da EAP (referência orientativa: grupos B.2 a B.10 do Anexo B da ABNT NBR 12721)"
          como.registrar: "0"
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 3 — Parâmetros técnicos da contratação (valores padrão nacionais quando o órgão não fixar outro)"

    - Indivíduo:
        nome: REQNAC_079
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 3"
          bimbr.código: "A3.15"
          bimbr.origem: "RQ-10.02"
          descrição: "estrutura do código, por exemplo GG.PP.pp"
          como.registrar: "Estrutura do código, por exemplo GG.PP.pp; o primeiro nível é o declarado no RQ-10.01."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 3 — Parâmetros técnicos da contratação (valores padrão nacionais quando o órgão não fixar outro)"

    - Indivíduo:
        nome: REQNAC_080
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 3"
          bimbr.código: "A3.16"
          bimbr.origem: "RQ-10.04"
          descrição: "fase a partir da qual os quantitativos do modelo são a referência"
          como.registrar: "Em geral, projeto executivo."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 3 — Parâmetros técnicos da contratação (valores padrão nacionais quando o órgão não fixar outro)"

    - Indivíduo:
        nome: REQNAC_081
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 3"
          bimbr.código: "A3.17"
          bimbr.origem: "RQ-10.09"
          descrição: "sistema de referência de custo e data-base"
          como.registrar: "Sistema de custos de referência (SINAPI, SICRO ou sistema do ente) e mês e ano de referência dos preços. Com recursos da União, o sistema segue o Decreto nº 7.983/2013."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 3 — Parâmetros técnicos da contratação (valores padrão nacionais quando o órgão não fixar outro)"

    - Indivíduo:
        nome: REQNAC_082
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 3"
          bimbr.código: "A3.18"
          bimbr.origem: "RQ-10.14"
          descrição: "lista, por exemplo: NaoIniciado, EmExecucao, Concluido, Removido"
          como.registrar: "Lista fechada dos valores de StatusExecucao; sugestão: NaoIniciado, EmExecucao, Concluido, Removido."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 3 — Parâmetros técnicos da contratação (valores padrão nacionais quando o órgão não fixar outro)"

    - Indivíduo:
        nome: REQNAC_083
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 3"
          bimbr.código: "A3.19"
          bimbr.origem: "RQ-10.14"
          descrição: "periodicidade ou marco de atualização"
          como.registrar: "Quando a parte fornecedora líder atualiza StatusExecucao e DataConclusao; sugestão: a cada medição."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 3 — Parâmetros técnicos da contratação (valores padrão nacionais quando o órgão não fixar outro)"

    - Indivíduo:
        nome: REQNAC_084
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 3"
          bimbr.código: "A3.20"
          bimbr.origem: "RQ-10.15"
          descrição: "trilha de medição: quantidade por pacote (preço unitário) ou eventos de pagamento (demais regimes)"
          como.registrar: "Decorre do regime: preço unitário → quantidade por pacote; demais regimes → tabela de eventos de pagamento (art. 46, § 9º). Detalhe no Apêndice F."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 3 — Parâmetros técnicos da contratação (valores padrão nacionais quando o órgão não fixar outro)"

    - Indivíduo:
        nome: REQNAC_085
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 3"
          bimbr.código: "A3.21"
          bimbr.origem: "RQ-10.18"
          descrição: "registros de campo digitais admitidos: fotografias, imagens 360°, vídeo, ortomosaico, nuvem de pontos"
          como.registrar: "Lista dos tipos de registro de campo admitidos como evidência complementar (fotografia, 360°, vídeo, ortomosaico, nuvem de pontos) ou 'não admitidos'. Não substituem o StatusExecucao nem o fiscal."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 3 — Parâmetros técnicos da contratação (valores padrão nacionais quando o órgão não fixar outro)"

    - Indivíduo:
        nome: REQNAC_086
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 3"
          bimbr.código: "A3.22"
          bimbr.origem: "RQ-11.04"
          descrição: "IDS aplicável"
          como.registrar: "Em branco se for o IDS nacional do esquema declarado; preencher só se o órgão usar IDS próprio ampliado."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 3 — Parâmetros técnicos da contratação (valores padrão nacionais quando o órgão não fixar outro)"

    - Indivíduo:
        nome: REQNAC_087
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 3"
          bimbr.código: "A3.23"
          bimbr.origem: "RQ-11.04"
          descrição: "tolerâncias de interferência e posição"
          como.registrar: "Tolerâncias por par de disciplinas; o detalhe vai na matriz de verificação (Apêndice G)."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 3 — Parâmetros técnicos da contratação (valores padrão nacionais quando o órgão não fixar outro)"

    - Indivíduo:
        nome: REQNAC_088
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.a"
          bimbr.ficha.bloco: "Bloco 4"
          bimbr.código: "A4.01"
          bimbr.origem: "RQ-1.05"
          descrição: "condições do financiador: CDE, IDS e pontos de decisão em que atua"
          como.registrar: "Só com o modificador MD-3 (transferência de recursos da União ou de outro ente). Indicar o CDE do financiador, o IDS que ele executa e em que marcos atua."
          bimbr.valor: "Colocar o valor do projeto"
          descrição: "Bloco 4 — Informação para a análise do repasse (só com MD-3)"

    - Indivíduo:
        nome: REQNAC_089
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.b"
          bimbr.coluna: "Uso BIM"
          que.registrar: "Código da lista nacional (U-01 a U-15, seção 5.1) ou uso adicional declarado (RQ-5.03)."
          quem.registra: "null requerente"
          quando.registrar: "null requerente"

    - Indivíduo:
        nome: REQNAC_090
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.b"
          bimbr.coluna: "Decisão apoiada"
          que.registrar: "Uma das decisões do RQ-4.02, com a fase em que ocorre."
          quem.registra: "null requerente"
          quando.registrar: "null requerente"

    - Indivíduo:
        nome: REQNAC_091
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.b"
          bimbr.coluna: "Requisitos"
          que.registrar: "Identificadores RQ deste Anexo que o uso ativa (seção 5.1). Requisitos fixos do cap. 6 são listados uma vez, na linha 'Padrão de informação'."
          quem.registra: "null requerente"
          quando.registrar: "null requerente"

    - Indivíduo:
        nome: REQNAC_092
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.b"
          bimbr.coluna: "Resultado esperado"
          que.registrar: "O que o uso produz, em uma frase verificável (seção 5.1 ou definição do uso adicional)."
          quem.registra: "null requerente"
          quando.registrar: "null requerente"

    - Indivíduo:
        nome: REQNAC_093
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.b"
          bimbr.coluna: "Marco de entrega"
          que.registrar: "Marco do Apêndice D em que o resultado é submetido."
          quem.registra: "null requerente"
          quando.registrar: "null requerente"

    - Indivíduo:
        nome: REQNAC_094
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.b"
          bimbr.coluna: "Verificação"
          que.registrar: "Tipos de verificação (A, G, T) e linha do Apêndice G."
          quem.registra: "null requerente"
          quando.registrar: "null requerente"

    - Indivíduo:
        nome: REQNAC_095
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.b"
          bimbr.coluna: "Evidência"
          que.registrar: "Documento ou registro que prova o atendimento (relatório IDS, relatório de coordenação, planilha com ART, ata de aceite)."
          quem.registra: "null requerente"
          quando.registrar: "null requerente"

    - Indivíduo:
        nome: REQNAC_096
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.b"
          bimbr.coluna: "Responsável"
          que.registrar: "PFL para produzir; PR para aceitar; financiador quando executa a verificação A (RQ-1.05)."
          quem.registra: "null requerente"
          quando.registrar: "null requerente"

    - Indivíduo:
        nome: REQNAC_097
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.d"
          bimbr.coluna: "Marco"
          que.registrar: "Identificador (M1, M2…), nome, fase (F0–F7) e decisão do RQ-4.02. Um marco de aceite por fase abrangida é sempre exigido (RQ-7.01)."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: REQNAC_098
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.d"
          bimbr.coluna: "Data ou evento"
          que.registrar: "Data-limite ou evento ('30 dias após aceite de M2'). Preferir evento quando o cronograma depender de aceites."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: REQNAC_099
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.d"
          bimbr.coluna: "Contêiner"
          que.registrar: "Nome do contêiner (regra do RQ-6.08 ou 'conforme BEP') e tipo: modelo IFC, federado, relatório, documento derivado."
          quem.registra: "Parte requerente; PFL detalha"
          quando.registrar: "Antes do edital; BEP"

    - Indivíduo:
        nome: REQNAC_100
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.d"
          bimbr.coluna: "Disciplina ou sistema"
          que.registrar: "Da lista do RQ-6.03."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: REQNAC_101
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.d"
          bimbr.coluna: "Formato"
          que.registrar: "IFC no esquema declarado, PDF/A, BCF, planilha. Formato complementar só se previsto no TR com justificativa (RQ-6.04), sempre além do IFC."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: REQNAC_102
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.d"
          bimbr.coluna: "Responsável"
          que.registrar: "PFL (produz); PR (aceita); financiador (verificação A), quando houver."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: REQNAC_103
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.d"
          bimbr.coluna: "Estado esperado após aceite"
          que.registrar: "Estado da ABNT PR 1015 esperado após o marco (RQ-8.04); em marco de aceite, 'Publicado'."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: REQNAC_104
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.d"
          bimbr.coluna: "Dependências"
          que.registrar: "Contêineres que precisam estar aceitos antes (por exemplo, arquitetura aceita antes de instalações no mesmo marco)."
          quem.registra: "PFL, no BEP"
          quando.registrar: "BEP"

    - Indivíduo:
        nome: REQNAC_105
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.d"
          bimbr.coluna: "Verificação"
          que.registrar: "Linhas do Apêndice G aplicáveis."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: REQNAC_106
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.e"
          bimbr.coluna: "Seção, título, conteúdo mínimo e requisito"
          que.registrar: "Roteiro do Apêndice E do Anexo. Já preenchidos; não alterar."
          quem.registra: "Padrão nacional"
          quando.registrar: "—"

    - Indivíduo:
        nome: REQNAC_107
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.e"
          bimbr.coluna: "Atende?"
          que.registrar: "S (atende), Parcial ou N (não atende)."
          quem.registra: "Parte requerente"
          quando.registrar: "Ao receber cada revisão do BEP"

    - Indivíduo:
        nome: REQNAC_108
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.e"
          bimbr.coluna: "Observação do órgão"
          que.registrar: "O que falta ou deve ser corrigido, com referência à página ou item do BEP."
          quem.registra: "Parte requerente"
          quando.registrar: "Ao receber cada revisão do BEP"

    - Indivíduo:
        nome: REQNAC_109
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.f"
          bimbr.coluna: "Grupo (1º nível da EAP)"
          que.registrar: "Conforme o RQ-10.01: estrutura definida pelo órgão; referência orientativa: grupos B.2 a B.10 do Anexo B da ABNT NBR 12721."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: REQNAC_110
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.f"
          bimbr.coluna: "CodigoEAP"
          que.registrar: "Código do pacote (RQ-10.02), único no empreendimento; é o valor gravado na propriedade CodigoEAP dos elementos (RQ-6.15)."
          quem.registra: "PR define a estrutura; PFL codifica"
          quando.registrar: "Antes do edital; F3"

    - Indivíduo:
        nome: REQNAC_111
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.f"
          bimbr.coluna: "Seleção dos elementos"
          que.registrar: "Entidade IFC e PredefinedType, propriedade (por exemplo, LoadBearing) e, quando útil, a classe do sistema de classificação adotado."
          quem.registra: "PFL"
          quando.registrar: "F3"

    - Indivíduo:
        nome: REQNAC_112
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.f"
          bimbr.coluna: "Regra de extração"
          que.registrar: "Grandeza do IFC (Qto_), camada do IfcMaterialLayerSet ou propriedade; dedução ou agregação; arredondamento; unidade e, quando diferir da unidade da composição de referência, a regra de conversão (RQ-10.05, RQ-10.06, RQ-10.16)."
          quem.registra: "PFL, conforme cap. 10"
          quando.registrar: "F3"

    - Indivíduo:
        nome: REQNAC_113
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.f"
          bimbr.coluna: "Item da planilha"
          que.registrar: "Preenchido só quando o pacote tiver mais de uma regra de extração: número do item da planilha orçamentária a que a regra se refere. Nos demais casos fica em branco, e a ligação com os itens é a da planilha (RQ-10.09). Item sem representação no modelo é marcado como tal, com remissão à memória de cálculo (RQ-10.07)."
          quem.registra: "PFL"
          quando.registrar: "F3"

    - Indivíduo:
        nome: REQNAC_114
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.f"
          bimbr.coluna: "Medição"
          que.registrar: "Preço unitário: grandeza medida por pacote. Demais regimes: evento(s) de pagamento a que o pacote contribui (tabela de eventos)."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: REQNAC_115
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.g"
          bimbr.coluna: "Requisito"
          que.registrar: "Identificador RQ ou item do Apêndice C."
          quem.registra: "Padrão nacional; o órgão acrescenta linhas"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: REQNAC_116
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.g"
          bimbr.coluna: "Dimensão"
          que.registrar: "Interoperabilidade, referenciamento, estrutura espacial, identificação, classificação, coordenação, alfanumérica, documental, governança da entrega."
          quem.registra: "Padrão nacional"
          quando.registrar: "Fixo"

    - Indivíduo:
        nome: REQNAC_117
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.g"
          bimbr.coluna: "Critério 19650-4"
          que.registrar: "Ambiente comum de dados, conformidade, continuidade, comunicação, consistência ou completude — seção 7 da ABNT NBR ISO 19650-4 (RQ-11.06)."
          quem.registra: "Padrão nacional"
          quando.registrar: "Fixo"

    - Indivíduo:
        nome: REQNAC_118
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.g"
          bimbr.coluna: "Tipo de verificação"
          que.registrar: "A (IDS), G (coordenação), T (técnica)."
          quem.registra: "Padrão nacional"
          quando.registrar: "Fixo"

    - Indivíduo:
        nome: REQNAC_119
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.g"
          bimbr.coluna: "Método"
          que.registrar: "Como se testa."
          quem.registra: "Padrão nacional"
          quando.registrar: "Fixo"

    - Indivíduo:
        nome: REQNAC_120
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.g"
          bimbr.coluna: "Tolerância"
          que.registrar: "Limite aceito; o órgão ajusta."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: REQNAC_121
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.g"
          bimbr.coluna: "Severidade"
          que.registrar: "Bloqueante, maior, menor (RQ-11.08). Falhas do cap. 6 são bloqueantes."
          quem.registra: "Padrão nacional"
          quando.registrar: "Fixo"

    - Indivíduo:
        nome: REQNAC_122
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.g"
          bimbr.coluna: "Evidência e responsável"
          que.registrar: "Relatório IDS, de coordenação, BCF, parecer; PFL autoverifica, PR (ou financiador) verifica."
          quem.registra: "Padrão nacional"
          quando.registrar: "Fixo"

    - Indivíduo:
        nome: REQNAC_123
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.g"
          bimbr.coluna: "Prazo"
          que.registrar: "Prazo de verificação do RQ-11.10, fixado no TR."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: REQNAC_124
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.h"
          bimbr.coluna: "Recurso"
          que.registrar: "Nome e tipo (modelo de referência ou do ativo, levantamento, programa de necessidades, biblioteca, padrão, manual)."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: REQNAC_125
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.h"
          bimbr.coluna: "Identificação e revisão"
          que.registrar: "Código, título, revisão, data; contêiner no CDE."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: REQNAC_126
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.h"
          bimbr.coluna: "Formato e acesso"
          que.registrar: "IFC, PDF/A, planilha, nuvem de pontos etc.; onde se obtém."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: REQNAC_127
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.h"
          bimbr.coluna: "Natureza"
          que.registrar: "Padrão a cumprir · recurso de referência · levantamento · modelo fornecido."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: REQNAC_128
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.h"
          bimbr.coluna: "Confiabilidade"
          que.registrar: "Verificado (o órgão responde); não verificado (a PFL confere); indicativo (só orientação)."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: REQNAC_129
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.h"
          bimbr.coluna: "Restrições"
          que.registrar: "Direitos autorais, sigilo, dados pessoais, validade."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: REQNAC_130
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.h"
          bimbr.coluna: "Limitações encontradas"
          que.registrar: "Inconsistências apontadas pela PFL na mobilização e decisão do órgão."
          quem.registra: "PFL registra; PR decide"
          quando.registrar: "Mobilização"

    - Indivíduo:
        nome: REQNAC_131
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.i"
          bimbr.coluna: "Objeto do ativo"
          que.registrar: "Classe IFC e tipo dos elementos que o órgão mantém; referência ao Apêndice C, fase F7."
          quem.registra: "Parte requerente (manutenção)"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: REQNAC_132
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.i"
          bimbr.coluna: "Informação exigida"
          que.registrar: "Propriedades (Pset_ da ABNT NBR ISO 16739-1 ou do conjunto do órgão): identificação, localização, sistema atendido, fabricante, modelo, série, garantia, data de instalação, condição e estado operacional na entrega, criticidade para o funcionamento do prédio, com a fonte de cada dado (documento, placa do equipamento ou levantamento). Dado indisponível fica vazio (RQ-6.06) e é listado, com o motivo, na entrega para operação."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: REQNAC_133
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.i"
          bimbr.coluna: "Documentos"
          que.registrar: "Manual de uso, operação e manutenção (ABNT NBR 14037), programa de manutenção (ABNT NBR 5674), manuais dos equipamentos, certificados, testes de comissionamento e garantias, associados ao elemento ou à edificação por IfcDocumentInformation; e as instruções de atualização do modelo e dos dados (RQ-12.07)."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: REQNAC_134
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.i"
          bimbr.coluna: "Dados de manutenção e desempenho"
          que.registrar: "Quando a operação os usar: vida útil de projeto e histórico de intervenções, como propriedades do elemento (coluna 'Informação exigida'); consumo de energia e de água referenciado ao identificador do sistema ou do ambiente, sem exigir sensores ou medição automática."
          quem.registra: "Operação/manutenção define"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: REQNAC_135
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.i"
          bimbr.coluna: "Sistema de destino"
          que.registrar: "Sistema de gestão de ativos ou manutenção do órgão e formato de importação (IFC, tabela acordada); exigência de que o como construído seja importável sem recodificação. Quando os dados ficarem nesse sistema, o modelo guarda o identificador de ligação, a fonte oficial e a data da última sincronização."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: REQNAC_136
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.i"
          bimbr.coluna: "Codificação de ativos"
          que.registrar: "Código de patrimônio ou de manutenção do órgão, em propriedade nomeada, ligado ao GlobalId."
          quem.registra: "PR define; PFL grava"
          quando.registrar: "F6"

    - Indivíduo:
        nome: REQNAC_137
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.i"
          bimbr.coluna: "Responsável pela atualização"
          que.registrar: "Quem mantém o modelo do ativo após o recebimento, com que periodicidade ou gatilho. A cada intervenção, o modelo guarda a data e a referência ao registro no sistema de manutenção; a ordem de serviço permanece nesse sistema."
          quem.registra: "Parte requerente"
          quando.registrar: "Antes do edital"

    - Indivíduo:
        nome: REQNAC_138
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.j"
          bimbr.coluna: "Identificador"
          que.registrar: "RD-nnn, sequencial no contrato."
          quem.registra: "Parte requerente"
          quando.registrar: "Na decisão"

    - Indivíduo:
        nome: REQNAC_139
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.j"
          bimbr.coluna: "Data e responsável"
          que.registrar: "Data; fiscal técnico ou gestor do contrato que decide."
          quem.registra: "Parte requerente"
          quando.registrar: "Na decisão"

    - Indivíduo:
        nome: REQNAC_140
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.j"
          bimbr.coluna: "Requisito afetado"
          que.registrar: "Identificador RQ ou item dos Apêndices C, D, G, com o trecho afetado."
          quem.registra: "Parte requerente"
          quando.registrar: "Na decisão"

    - Indivíduo:
        nome: REQNAC_141
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.j"
          bimbr.coluna: "Decisão"
          que.registrar: "O que muda, em uma frase; contêineres e marcos atingidos."
          quem.registra: "Parte requerente"
          quando.registrar: "Na decisão"

    - Indivíduo:
        nome: REQNAC_142
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.j"
          bimbr.coluna: "Motivo"
          que.registrar: "Fato de origem; referência à ocorrência (BCF, relatório de verificação, ata)."
          quem.registra: "Parte requerente"
          quando.registrar: "Na decisão"

    - Indivíduo:
        nome: REQNAC_143
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.j"
          bimbr.coluna: "Vigência"
          que.registrar: "Marco(s) para os quais vale; se permanente, dizê-lo."
          quem.registra: "Parte requerente"
          quando.registrar: "Na decisão"

    - Indivíduo:
        nome: REQNAC_144
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.j"
          bimbr.coluna: "Risco e medida compensatória"
          que.registrar: "Efeito sobre a informação e mitigação (obrigatório em desvio de requisito)."
          quem.registra: "Parte requerente"
          quando.registrar: "Na decisão"

    - Indivíduo:
        nome: REQNAC_145
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.j"
          bimbr.coluna: "Efeito sobre prazo, preço e apêndices"
          que.registrar: "Se altera cronograma ou valor; quais apêndices são revisados e em que revisão."
          quem.registra: "Parte requerente"
          quando.registrar: "Na decisão"

    - Indivíduo:
        nome: REQNAC_146
        classe: Requer.BIM.BR
        Fatos:
          bimbr.apêndice: "apêndice.j"
          bimbr.coluna: "Aprovação"
          que.registrar: "Autoridade que aprova, quando diferente de quem decide."
          quem.registra: "Parte requerente"
          quando.registrar: "Na decisão"

    - Indivíduo:
        nome: REQNAC_147
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-1.01"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "null"
          quando.aplica: "Sempre; valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Este Anexo integra o Termo de Referência [A1.01 identificação do TR e do processo] e aplica-se à contratação de [A1.02 objeto: projeto, obra, projeto e obra, fiscalização, outro] do empreendimento [A1.03 nome e código do empreendimento]."

    - Indivíduo:
        nome: REQNAC_148
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-1.02"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "null"
          quando.aplica: "Sempre; valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O Anexo regula a produção, a troca, a gestão, a verificação, o aceite e a preservação da informação do empreendimento em BIM, nas fases [A2.01 fases abrangidas]. Não regula a solução técnica de projeto nem a execução física da obra, que seguem o Termo de Referência e as normas técnicas aplicáveis."

    - Indivíduo:
        nome: REQNAC_149
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-1.03"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Em caso de divergência, prevalecem, nesta ordem: o Termo de Referência; este Anexo; os apêndices preenchidos pela parte requerente (Apêndices A a J); o Plano de Execução BIM da parte fornecedora líder, que não pode reduzir requisito deste Anexo. Requisitos de natureza F não são alterados pela parte requerente; os de natureza P são completados na ficha de aplicabilidade; os de natureza C só se aplicam quando a ficha ativa a condição correspondente. Desvio de requisito F só é admitido com justificativa técnica registrada na ficha e publicada com o edital."

    - Indivíduo:
        nome: REQNAC_150
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-1.04"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte fornecedora líder deve ler o Anexo integralmente e declarar, na proposta ou no Plano de Execução BIM pré-contratual quando exigido, que tem capacidade de cumpri-lo, indicando eventuais pontos que dependam de informação a ser fornecida pela parte requerente."

    - Indivíduo:
        nome: REQNAC_151
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-1.05"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : GP ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Recursos de transferência (MD-3)."
          bimbr.ativo: "Não"
          bimbr.requisito: "Quando a obra ou o serviço for financiado por transferência de recursos da União, o instrumento de repasse condiciona a transferência à aplicação deste Anexo, nos termos do art. 5º, § 1º, do Decreto nº 10.306/2020. Nesse caso, o ente financiador define os requisitos de informação de seu interesse (capítulo 4) e pode executar a verificação automatizada (A) e receber as entregas no seu CDE [A4.01 condições do financiador: CDE, IDS e pontos de decisão em que atua], sem afastar as responsabilidades da parte requerente perante a parte fornecedora líder."

    - Indivíduo:
        nome: REQNAC_152
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-10.01"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Usos U-06, U-08, U-09 ou U-10 selecionados."
          bimbr.ativo: "Não"
          bimbr.requisito: "Quando a ficha de aplicabilidade ativar quantitativos, orçamento, planejamento ou acompanhamento da execução, a parte requerente define a EAP no Apêndice F antes da publicação do edital, com o primeiro nível [A3.14 estrutura do primeiro nível da EAP (referência orientativa: grupos B.2 a B.10 do Anexo B da ABNT NBR 12721)]."

    - Indivíduo:
        nome: REQNAC_153
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-10.02"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Usos U-06, U-08, U-09 ou U-10 selecionados."
          bimbr.ativo: "Não"
          bimbr.requisito: "Os níveis seguintes da EAP são definidos pela parte requerente, conforme a ABNT NBR ISO 21511 (decomposição completa, sem sobreposição, regra dos 100 %), até o nível do pacote de trabalho, que é a unidade de medição e de acompanhamento. Cada pacote tem um código único (CodigoEAP), estável durante toda a contratação, com a estrutura [A3.15 estrutura do código, por exemplo GG.PP.pp]."

    - Indivíduo:
        nome: REQNAC_154
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-10.03"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ A : T ]"
          quando.aplica: "Usos U-06, U-08, U-09 ou U-10 selecionados."
          bimbr.ativo: "Não"
          bimbr.requisito: "Cada elemento do modelo pertence a um único pacote da EAP (RQ-6.15); cada pacote pertence a um único grupo do primeiro nível. Um item da planilha orçamentária pode abranger mais de um pacote; nesse caso, a quantidade do item é a soma das quantidades por pacote do relatório de quantitativos (RQ-10.08), e a quantidade atribuída a cada pacote consta de coluna ou tabela anexa à planilha (item × pacote × quantidade), elaborada a partir do relatório de quantitativos, que é a base do valor previsto de cada pacote (RQ-10.13); para item sem representação no modelo, a repartição vem da memória de cálculo (RQ-10.07). Pacote não se confunde com composição de custo: um pacote reúne os itens (composições) necessários a uma parte identificável da obra, e um mesmo elemento pode alimentar vários itens do seu pacote e, quando o Apêndice F assim declarar, itens de outros pacotes (por exemplo, a camada de reboco da parede alimenta o pacote de revestimentos), sem receber mais de um CodigoEAP. A mesma EAP, com os mesmos códigos, é usada no modelo, na planilha orçamentária, no cronograma físico-financeiro e nos boletins de medição; alteração da EAP depois da assinatura só por registro de decisão (Apêndice J) e, quando afetar preço ou prazo, por aditivo."

    - Indivíduo:
        nome: REQNAC_155
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-10.04"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          quando.aplica: "Uso U-06 selecionado; Apêndice F preenchido."
          bimbr.ativo: "Não"
          bimbr.requisito: "Os quantitativos dos serviços indicados no Apêndice F como extraíveis do modelo são obtidos do modelo IFC, por pacote (CodigoEAP) e por elemento (GlobalId), a partir das grandezas e propriedades declaradas no Apêndice F, na fase [A3.16 fase a partir da qual os quantitativos do modelo são a referência]. A classificação pelo sistema adotado serve para localizar e agrupar os elementos; a correspondência com a composição de custo é declarada no Apêndice F e não depende de tabela de correspondência entre a norma e o sistema de custos."

    - Indivíduo:
        nome: REQNAC_156
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-10.05"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Uso U-06 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "Para cada serviço extraível, o Apêndice F declara, antes da extração e com aprovação da parte requerente: a grandeza do IFC usada (contagem, comprimento, área, volume, ou propriedade específica); a unidade; as inclusões e exclusões; as deduções (por exemplo, vãos); e o arredondamento. Regra não declarada não pode ser exigida nem invocada."

    - Indivíduo:
        nome: REQNAC_157
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-10.06"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Uso U-06 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "O critério de medição do modelo deve ser o mesmo da composição de custo de referência do sistema declarado na ficha (RQ-10.09). Quando divergirem, o Apêndice F declara a regra de conversão entre a quantidade do modelo e a quantidade orçada."

    - Indivíduo:
        nome: REQNAC_158
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-10.07"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Uso U-06 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "Quantitativos que não possam ser extraídos do modelo (serviços iniciais, administração da obra, itens sem representação geométrica, ajustes por regra externa) são acompanhados de memória de cálculo que indique a origem e o método, e são identificados no Apêndice F como sem representação no modelo."

    - Indivíduo:
        nome: REQNAC_159
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-10.08"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Uso U-06 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "Cada extração gera um relatório de quantitativos: planilha ou arquivo de dados exportado da ferramenta de extração, com o contêiner e a revisão do modelo de origem, a data, a ferramenta e, para cada pacote (CodigoEAP), as quantidades por grandeza e a lista dos elementos (GlobalId) de que vieram. O relatório é publicado no CDE junto com o contêiner. A cada nova revisão do modelo, um relatório de divergência lista as quantidades que mudaram e por quê."

    - Indivíduo:
        nome: REQNAC_160
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-10.09"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Uso U-08 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "A planilha orçamentária traz, para cada item, o CodigoEAP do pacote ou dos pacotes que abrange e o código da composição de referência. O sistema de referência de custo e a data-base dos preços são [A3.17 sistema de referência de custo e data-base]; com recursos da União, a referência segue o Decreto nº 7.983/2013: SINAPI para edificações, SICRO para infraestrutura de transportes, ou sistema justificado nos termos do decreto."

    - Indivíduo:
        nome: REQNAC_161
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-10.10"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ A : T ]"
          quando.aplica: "Uso U-08 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "A correspondência entre item de orçamento, pacote e elementos do modelo é conferida cruzando a planilha orçamentária (RQ-10.09), que traz o CodigoEAP de cada item, com o Apêndice F, que registra, para cada pacote e, quando o pacote tiver mais de uma regra de extração, para cada item, a grandeza do modelo que o quantifica e o critério de seleção dos elementos (entidade, tipo, propriedade ou classificação). Todo item é rastreável a pelo menos um pacote; todo elemento do modelo é rastreável a pelo menos um item, salvo elementos declarados como de referência ou sem custo direto."

    - Indivíduo:
        nome: REQNAC_162
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-10.11"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Uso U-08 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "A planilha orçamentária e a memória de cálculo dos quantitativos têm anotação ou registro de responsabilidade técnica (ART ou RRT), conforme o art. 10 do Decreto nº 7.983/2013, e integram o projeto que acompanha o edital."

    - Indivíduo:
        nome: REQNAC_163
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-10.12"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Uso U-08 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "A revisão do orçamento acompanha a revisão do modelo: quando o relatório de divergência (RQ-10.08) altera quantidade de um item, a planilha é revisada e a revisão é referenciada ao contêiner e à revisão do modelo que a originou."

    - Indivíduo:
        nome: REQNAC_164
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-10.13"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Usos U-08 ou U-09 selecionados."
          bimbr.ativo: "Não"
          bimbr.requisito: "O cronograma físico-financeiro, exigido na minuta de contrato pelo art. 12 do Decreto nº 7.983/2013 com a especificação física completa das etapas, é estruturado por pacote da EAP: um pacote pode ter mais de uma atividade, uma atividade pertence a um único pacote e cada atividade traz o CodigoEAP. O valor previsto de cada pacote é a soma, item a item, da quantidade atribuída ao pacote multiplicada pelo preço unitário do item, e a soma dos pacotes é igual ao valor do contrato. Sem o uso U-06, a parte requerente fornece a planilha orçamentária e a tabela item × pacote (RQ-10.03), listadas no Apêndice H."

    - Indivíduo:
        nome: REQNAC_165
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-10.14"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          quando.aplica: "Uso U-10 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "Quando a ficha de aplicabilidade ativar o acompanhamento da execução, cada elemento do modelo recebe, no conjunto de propriedades da contratação (RQ-6.15), as propriedades StatusExecucao, com valor da lista fechada [A3.18 lista, por exemplo: NaoIniciado, EmExecucao, Concluido, Removido], e DataConclusao (data). As propriedades são atualizadas pela parte fornecedora líder a cada marco [A3.19 periodicidade ou marco de atualização] e verificadas pela fiscalização."

    - Indivíduo:
        nome: REQNAC_166
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-10.15"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Uso U-10 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "A sistemática de medição decorre do regime de execução declarado na ficha (RQ-4.01) e é registrada no Apêndice F antes do edital, em uma de duas trilhas. Na empreitada por preço unitário, mede-se a quantidade executada de cada pacote (unidades, comprimento, área ou volume dos elementos executados), extraída do modelo pela regra do Apêndice F. Nos regimes por preço global, empreitada integral, tarefa, contratação integrada e semi-integrada, a medição é por etapas do cronograma físico-financeiro vinculadas a metas de resultado (Lei nº 14.133/2021, art. 46, § 9º): o Apêndice F traz a tabela de eventos de pagamento, com a etapa ou o resultado, o critério de conclusão, a evidência e o valor ou percentual de cada evento, e o modelo com StatusExecucao atualizado é a evidência de que a etapa se concluiu — não a origem de uma quantidade a pagar. Cada evento indica os pacotes (CodigoEAP) ou a parte de pacote (lista de elementos) a que se refere; um evento pode reunir vários pacotes, e um pacote pode ser pago em mais de um evento. A trilha aplicável é [A3.20 trilha de medição: quantidade por pacote (preço unitário) ou eventos de pagamento (demais regimes)]."

    - Indivíduo:
        nome: REQNAC_167
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-10.16"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Usos U-06 ou U-10 selecionados."
          bimbr.ativo: "Não"
          bimbr.requisito: "Serviço que não corresponde a um elemento próprio do modelo — camada de material (chapisco, emboço, reboco, pintura em parede multicamada), insumo ou serviço auxiliar de uma composição (argamassa de assentamento, formas, escoramento, andaimes) — não exige elemento adicional. Camada de material tem quantidade extraída do IfcMaterialLayerSet do elemento que a contém (espessura da camada e área da face, com as deduções declaradas), e sua execução é registrada na medição pela lista dos elementos em que foi executada (GlobalId), sem propriedade adicional no modelo. Insumo ou serviço auxiliar é medido com o pacote do elemento que o contém, pela composição de referência. A camada pode pertencer a pacote diferente do elemento que a contém; o vínculo é declarado no Apêndice F pelo material da camada, e o StatusExecucao do elemento refere-se ao seu próprio pacote. Quando o órgão quiser acompanhar a execução do revestimento no próprio modelo, exige no Apêndice C que ele seja modelado como elemento próprio (IfcCovering) ou exportado como parte da parede (IfcBuildingElementPart agregada ao IfcWall), com CodigoEAP e StatusExecucao; nesse caso, o Apêndice F indica se a quantidade vem da parede ou das partes, para que nada seja contado duas vezes. A exportação das camadas com espessura, ou dos revestimentos como elemento próprio ou parte, quando exigidos, é conferida no teste de interoperabilidade (RQ-9.09)."

    - Indivíduo:
        nome: REQNAC_168
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-10.17"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Uso U-10 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "O boletim de medição lista, por CodigoEAP, os pacotes medidos e, em cada um, os itens da planilha correspondentes (preço unitário) ou os eventos de pagamento concluídos (demais regimes), com a quantidade ou o evento, o valor, a referência ao contêiner e à revisão do modelo em que o StatusExecucao foi atualizado e, para serviços de camada ou eventos parciais, a lista dos elementos (GlobalId) a que a medição se refere. A medição da execução física não aguarda aceite; a divergência entre o boletim e o modelo é tratada no RQ-12.02. A partir desses dados, a parte requerente pode apurar, por pacote e por grupo, o avanço físico e o valor previsto, medido e pago em cada data, em qualquer regime; o Anexo não impõe indicadores, impõe que os dados que os permitem existam e sejam consistentes."

    - Indivíduo:
        nome: REQNAC_169
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-10.18"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL : PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Ficha admite registros de campo georreferenciados."
          bimbr.ativo: "Ver ficha"
          bimbr.requisito: "Quando a ficha de aplicabilidade o admitir [A3.21 registros de campo digitais admitidos: fotografias, imagens 360°, vídeo, ortomosaico, nuvem de pontos], registros de campo georreferenciados podem integrar a evidência de execução e de medição, desde que carreguem data, autoria, localização, contrato, revisão do modelo de referência e vínculo ao elemento, ao pacote (CodigoEAP) ou ao marco a que se referem, e sejam publicados no CDE. Os registros complementam e não substituem a atualização do StatusExecucao nem a responsabilidade do fiscal que atesta o avanço físico; a vistoria remota, quando a fonte de recursos e o Termo de Referência a admitirem, apoia-se neles."

    - Indivíduo:
        nome: REQNAC_170
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-11.01"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente designa, por ato próprio e antes da primeira entrega: o gestor do contrato; o fiscal técnico; e o responsável pela gestão da informação, que pode ser o próprio fiscal. Os nomes constam do ato de designação, não deste Anexo."

    - Indivíduo:
        nome: REQNAC_171
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-11.02"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Sempre que houver Plano de Execução BIM (RQ-9.02), a parte fornecedora líder designa nele: o responsável técnico pela informação de cada disciplina ou frente, com ART ou RRT; e o coordenador BIM, responsável pela federação, pela compatibilização, pelo controle de qualidade e autoverificação e pela comunicação com a parte requerente, com ART ou RRT que inclua essa atividade. A função pode ser acumulada com a de responsável técnico de uma disciplina quando a carga e a qualificação o permitirem."

    - Indivíduo:
        nome: REQNAC_172
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-11.03"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "null"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A responsabilidade pelo conteúdo da informação é da parte fornecedora líder até o aceite e permanece quanto a vícios ocultos nos termos do contrato. A verificação pela parte requerente não transfere essa responsabilidade."

    - Indivíduo:
        nome: REQNAC_173
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-11.04"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ A : G : T ]"
          quando.aplica: "Sempre; valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Toda entrega formal passa por três tipos de verificação: A, verificação automatizada de esquema e de requisitos pelo IDS nacional do esquema declarado e das fases abrangidas ou, se o órgão adotar outro, pelo [A3.22 IDS aplicável]; G, verificação geométrica e de coordenação conforme a matriz de verificação (Apêndice G), com tolerâncias [A3.23 tolerâncias de interferência e posição]; T, análise técnica e documental pela equipe da parte requerente."

    - Indivíduo:
        nome: REQNAC_174
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-11.05"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte fornecedora líder executa a verificação A antes de submeter e, quando a entrega envolver mais de uma disciplina, também a verificação G, anexando os relatórios correspondentes (relatório IDS, relatório de coordenação, ocorrências BCF abertas e fechadas). A parte requerente faz triagem antes da análise técnica: identificação conforme o capítulo 6, arquivos legíveis, relatórios de autoverificação presentes, vínculo ao plano de entregas (Apêndice D) e estado correto no CDE. Pacote que falhe na triagem é devolvido sem análise, e o prazo de verificação não se inicia."

    - Indivíduo:
        nome: REQNAC_175
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-11.06"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente repete a verificação A com o mesmo IDS, diretamente ou por quem o Apêndice G indicar (apoio técnico ou, com MD-3, o financiador), pode amostrar a verificação G e realiza a verificação T, aplicando os critérios da seção 7 da ABNT NBR ISO 19650-4 (ambiente comum de dados, conformidade, continuidade, comunicação, consistência, completude). Resultado conforme na verificação A não comprova adequação técnica, normativa ou funcional; o aceite exige a verificação T. O resultado dos três tipos de verificação é registrado em relatório de verificação único por entrega, com identificação do contêiner e da revisão, data de submissão, resultado de cada tipo de verificação, não conformidades com o RQ violado, resultado final, prazo de reapresentação, se houver, responsável e data."

    - Indivíduo:
        nome: REQNAC_176
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-11.07"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Os critérios de aceite de cada entrega constam da matriz de verificação (Apêndice G), preenchida antes do início da produção. Nenhuma geometria, propriedade, classificação, documento, formato ou evidência constitui causa autônoma de rejeição se não decorrer de requisito identificável neste Anexo, nos apêndices preenchidos, no edital ou no contrato. Requisito novo ou alterado durante a execução é formalizado por registro de decisão e avaliado quanto a escopo, prazo, custo e aceite antes de ser exigido; quando afetar preço ou prazo, depende de aditivo."

    - Indivíduo:
        nome: REQNAC_177
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-11.08"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O resultado da verificação é um de três: Conforme; Conforme com ressalvas, quando as não conformidades não impedem o uso da informação para a decisão daquele ponto, com lista de correções e prazo; Não conforme, com devolução. Cada não conformidade é classificada por severidade: bloqueante (impede o uso pretendido, a decisão, a medição ou o recebimento), maior (compromete requisito relevante, corrigível sem invalidar o pacote), menor (baixo impacto) ou observação (recomendação, sem caráter de não conformidade). Uma não conformidade bloqueante determina o resultado Não conforme; maiores e menores admitem Conforme com ressalvas. Cada ressalva tem identificação, responsável, prazo e comprovação da correção, registrados no CDE; ressalva não corrigida no prazo é não conformidade na entrega seguinte e não pode ser reaberta como nova ressalva; nenhuma ressalva relativa à informação exigida permanece aberta no recebimento definitivo. Os requisitos do capítulo 6 só admitem Conforme ou Não conforme."

    - Indivíduo:
        nome: REQNAC_178
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-11.09"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "As evidências da verificação (relatórios IDS, relatórios de coordenação, arquivos BCF, pareceres e listas de verificação) são registradas no CDE, vinculadas ao contêiner e à revisão verificados, e integram o processo administrativo."

    - Indivíduo:
        nome: REQNAC_179
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-11.10"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre; valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente verifica em até [A2.26 prazo de verificação, em dias úteis] da submissão. A parte fornecedora líder reapresenta em até [A2.27 prazo de reapresentação, em dias úteis] da devolução. Reapresentações além de [A2.28 número máximo de reapresentações] por entrega configuram inexecução parcial, nos termos do Termo de Referência."

    - Indivíduo:
        nome: REQNAC_180
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-11.11"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O aceite é ato formal do fiscal técnico, identificando contêiner, revisão e resultado, registrado no CDE e no processo administrativo. O aceite muda o estado do contêiner para Publicado (ABNT NBR ISO 19650-1) e é condição para a medição correspondente."

    - Indivíduo:
        nome: REQNAC_181
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-11.12"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre; valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Decisões da parte requerente que alterem prazo, escopo ou conteúdo da informação (por exemplo, dispensa justificada de um item da matriz, mudança de fase, aceite com ressalvas) são registradas em registro de decisão, no modelo [A2.29 modelo de registro de decisão], publicado no CDE e referenciando o requisito afetado pelo seu identificador."

    - Indivíduo:
        nome: REQNAC_182
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-12.01"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sem o modificador MD-4."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A medição das parcelas que correspondem a entregas de informação (projeto, modelo de execução, como construído) depende do aceite (RQ-11.11) dos contêineres previstos para o ponto de decisão correspondente no Apêndice D. Submeter uma entrega não gera direito a medição, e o início da etapa seguinte pressupõe a conclusão e a aprovação da anterior (Lei nº 14.133/2021, art. 46, § 6º); não há aceite tácito, salvo disposição expressa do contrato."

    - Indivíduo:
        nome: REQNAC_183
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-12.02"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ A : T ]"
          quando.aplica: "Uso U-10 selecionado, sem o modificador MD-4."
          bimbr.ativo: "Não"
          bimbr.requisito: "Quando o acompanhamento da execução estiver ativado, a medição física segue a trilha do RQ-10.15 e o boletim do RQ-10.17. Divergência entre o boletim e o StatusExecucao dos elementos do pacote suspende a medição do pacote ou do evento até a correção; para camadas de material, a conferência é feita pela lista de elementos do boletim (RQ-10.16)."

    - Indivíduo:
        nome: REQNAC_184
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-12.03"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sem o modificador MD-4."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Entregas aceitas com ressalvas (RQ-11.08) são medidas; a lista de correções e o prazo constam do relatório de verificação, e o não atendimento no prazo é tratado como não conformidade na medição seguinte."

    - Indivíduo:
        nome: REQNAC_185
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-12.04"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : G : T ]"
          quando.aplica: "Fases F5–F6 abrangidas (uso U-11)."
          bimbr.ativo: "Não"
          bimbr.requisito: "Quando a fase de execução estiver abrangida e o uso U-11 for selecionado, o modelo é atualizado progressivamente durante a obra para refletir o executado, a cada marco [A2.30 marco de atualização do como construído], com StatusExecucao e DataConclusao, quando o acompanhamento da execução estiver ativado (RQ-10.14), e com a geometria e as propriedades alteradas em relação ao projeto."

    - Indivíduo:
        nome: REQNAC_186
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-12.05"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Fases F5–F6 abrangidas (uso U-11)."
          bimbr.ativo: "Não"
          bimbr.requisito: "A revisão final do como construído é entregue antes do recebimento definitivo, acompanhada de relatório de diferenças entre projeto e executado, por disciplina ou, quando houver EAP, por pacote, com referência às ocorrências BCF e aos registros de decisão que motivaram cada alteração."

    - Indivíduo:
        nome: REQNAC_187
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-12.06"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sem o modificador MD-4."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O recebimento provisório do objeto, ou de etapa, pressupõe que todos os contêineres previstos no Apêndice D para aquele ponto estejam no estado Publicado no CDE. O recebimento definitivo pressupõe a entrega final do RQ-12.07 e, quando aplicável, o como construído do RQ-12.05 e a informação para operação do Apêndice I, verificada por amostragem conforme o Apêndice G e aceita com a participação da área que vai operar o ativo. Prazos e efeitos dos recebimentos são os do art. 140 da Lei nº 14.133/2021 e do Termo de Referência ou, na concessão e na parceria público-privada (OB-8), os do contrato de concessão."

    - Indivíduo:
        nome: REQNAC_188
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-12.07"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL : PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A entrega final consolida, no CDE: todos os contêineres publicados, na última revisão (os IFC, quando houver); os documentos derivados; os arquivos de autoria, quando exigidos (RQ-6.04); os relatórios de extração (quando houver), de verificação e de aceite; os registros de decisão; a exportação do acervo do RQ-8.13, que já contém as ocorrências BCF e a trilha de auditoria; e, quando ativada a informação para operação, as instruções de atualização do modelo e dos dados (Apêndice I, linha Documentos). Antes do recebimento definitivo, a parte requerente confirma a abertura e a leitura do acervo exportado em visualizador de IFC independente do software de autoria e do CDE da contratação. Com o modificador MD-3, a entrega final é a evidência técnica da prestação de contas do instrumento de repasse, e o gestor do programa indica no Apêndice D quais contêineres a instruem."

    - Indivíduo:
        nome: REQNAC_189
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-12.08"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre; valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente preserva o acervo da entrega final em formatos abertos, com os metadados do RQ-8.06, pelo prazo [A2.31 prazo de guarda, conforme tabela de temporalidade do órgão], em repositório institucional de sua responsabilidade."

    - Indivíduo:
        nome: REQNAC_190
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-12.09"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sem o modificador MD-4."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Os direitos autorais patrimoniais disponíveis sobre projetos, modelos e demais contêineres entregues são cedidos à parte requerente, sem limitação, no ato da contratação, conforme o art. 6º, IX, do Decreto nº 10.306/2020, mediante declaração da parte fornecedora líder. Órgãos não abrangidos pelo decreto definem a cessão ou a licença no Termo de Referência, assegurando no mínimo o uso, a reprodução e a atualização da informação para operação, manutenção e novas contratações sobre o mesmo ativo. Sigilo conforme o Termo de Referência e a legislação."

    - Indivíduo:
        nome: REQNAC_191
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-12.10"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Casos omissos e dúvidas de interpretação deste Anexo são resolvidos pela parte requerente por registro de decisão (Apêndice J), respeitando a ordem de prevalência do RQ-1.03 e sem criar requisito novo fora das hipóteses de aditivo. Nova versão do Anexo Nacional BIM não altera contratos em curso; a adoção em contrato vigente depende de aditivo e de registro de decisão."

    - Indivíduo:
        nome: REQNAC_192
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-4.01"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre; valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente declara na ficha de aplicabilidade o objeto da contratação [A2.02 OB-1 a OB-9], os modificadores aplicáveis [A2.03 MD-1 a MD-4, se houver] e o regime de execução [A2.04 regime do art. 46 da Lei nº 14.133/2021]. Os requisitos condicionais deste Anexo são ativados conforme o declarado; objeto não declarado impede a publicação do edital com este Anexo."

    - Indivíduo:
        nome: REQNAC_193
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-4.02"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre; valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente identifica as decisões administrativas que a informação deve apoiar, entre: aprovação de cada fase abrangida; aprovação do orçamento de referência; medição; recebimento provisório e definitivo; transição para a operação; aceite de intervenção na operação; reversão ao poder concedente; e [A2.05 outras decisões do órgão, se houver]. Cada decisão é associada a um marco do plano de entregas (Apêndice D)."

    - Indivíduo:
        nome: REQNAC_194
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-4.03"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Todo requisito de troca de informação exigido da parte fornecedora líder deve rastrear-se, na matriz de requisitos (Apêndice B), a uma decisão do RQ-4.02 e a um uso BIM selecionado no capítulo 5. Requisito sem essa ligação não é exigível."

    - Indivíduo:
        nome: REQNAC_195
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-4.04"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente declara no inventário (Apêndice H), antes do edital, os recursos que fornece à parte fornecedora líder: modelos de referência ou do ativo, levantamentos, programa de necessidades, bibliotecas de objetos, padrões e modelos de documento, com versão e grau de confiabilidade (verificado, não verificado, indicativo). A parte fornecedora líder pode confiar no que é declarado verificado e deve conferir o restante."

    - Indivíduo:
        nome: REQNAC_196
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-4.05"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : GP : MA ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Modificador MD-3."
          bimbr.ativo: "Não"
          bimbr.requisito: "Com o modificador MD-3, a ficha de aplicabilidade identifica o gestor do programa, a mandatária ou agente financeiro, quando houver, e o ente executor, e declara o que cada um faz com a informação: definir requisitos, verificar por IDS (verificação A, por amostragem ou integral), receber entregas no próprio CDE, ou apenas ser informado. Os requisitos de interesse desses atores constam da ficha como requisitos da parte requerente, sem duplicidade de exigência à parte fornecedora líder (RQ-1.05). A verificação pela mandatária não transfere a ela a responsabilidade técnica pelo projeto, pelo orçamento ou pela execução."

    - Indivíduo:
        nome: REQNAC_197
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-4.06"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ A : T ]"
          quando.aplica: "Objetos OB-3 e OB-4 (modelos fornecidos)."
          bimbr.ativo: "Não"
          bimbr.requisito: "Nos objetos OB-3 e OB-4, os modelos que a parte requerente fornece devem cumprir o capítulo 6 e estar no estado Publicado no CDE antes da publicação do edital, com relatório de verificação automatizada anexo. Adaptações e atualizações feitas pela parte fornecedora líder são revisões próprias, com registro de decisão, sem alterar o contêiner fornecido."

    - Indivíduo:
        nome: REQNAC_198
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-4.07"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Modificador MD-1."
          bimbr.ativo: "Não"
          bimbr.requisito: "Com o modificador MD-1, a parte requerente declara na ficha se fornece levantamento das condições existentes (fase F0), com método, data, precisão e cobertura, ou se o levantamento faz parte do objeto contratado. Sem levantamento declarado, a parte fornecedora líder não responde por divergência entre o existente e o modelado."

    - Indivíduo:
        nome: REQNAC_199
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-4.08"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Objeto OB-6."
          bimbr.ativo: "Não"
          bimbr.requisito: "No objeto OB-6, a ficha de aplicabilidade e os Apêndices A a D, G e H estão completos no anteprojeto (contratação integrada) ou no projeto básico (contratação semi-integrada) que integra o edital, porque a parte fornecedora líder os usa para precificar o projeto que ainda vai elaborar. Alteração posterior desses apêndices é alteração do objeto."

    - Indivíduo:
        nome: REQNAC_200
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-4.09"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ G : T ]"
          quando.aplica: "Objeto OB-1 ou levantamento incluído em outro objeto."
          bimbr.ativo: "Não"
          bimbr.requisito: "No objeto OB-1, ou quando o levantamento integrar outro objeto, a ficha declara a precisão exigida [A2.06 precisão posicional e dimensional], a cobertura [A2.07 o que se levanta: envoltória, interiores, redes, terreno] e o método admitido [A2.08 topografia, varredura a laser, fotogrametria, cadastro]. O produto é o modelo do existente conforme o capítulo 6 e o Apêndice C (fase F0), acompanhado de relatório de precisão e de proveniência; elementos não levantados são declarados como tal, e não inferidos."

    - Indivíduo:
        nome: REQNAC_201
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-4.10"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Objeto OB-3."
          bimbr.ativo: "Não"
          bimbr.requisito: "No objeto OB-3, a parte requerente declara os limites de alteração do projeto de referência [A2.09 o que pode e o que não pode ser alterado na adaptação]. A parte fornecedora líder registra toda alteração como revisão própria, com memorial de adaptação e registro de decisão, e responde pelo que alterou; o autor do projeto de referência permanece responsável pelo que não foi alterado. Elementos alterados recebem marcação declarada no Apêndice C do órgão. O modelo adaptado, em IFC e com o histórico das alterações, é devolvido a quem forneceu o projeto de referência e, quando houver, à mandatária, nos marcos do Apêndice D, para que a informação não se perca entre a referência, a adaptação, a execução e a análise."

    - Indivíduo:
        nome: REQNAC_202
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-4.11"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : G : T ]"
          quando.aplica: "Objeto OB-5."
          bimbr.ativo: "Não"
          bimbr.requisito: "No objeto OB-5, a parte fornecedora líder produz, antes da execução de cada frente e como primeiro marco do Apêndice D, o modelo de execução em IFC a partir do projeto licitado, conforme o capítulo 6 e o Apêndice C na fase F4. A parte fornecedora líder responde pela fidelidade do modelo ao projeto licitado; divergência encontrada é ocorrência (BCF) resolvida pela parte requerente antes da execução, e não decisão da parte fornecedora líder. O modelo de execução aceito é a base do como construído (capítulo 12)."

    - Indivíduo:
        nome: REQNAC_203
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-4.12"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          quando.aplica: "Objeto OB-7."
          bimbr.ativo: "Não"
          bimbr.requisito: "No objeto OB-7, o modelo do ativo fornecido (Apêndice H) ou produzido no início do contrato é a referência da operação. Cada intervenção que altere elemento, sistema ou espaço gera atualização do modelo e dos dados do Apêndice I, entregue no marco definido [A2.10 periodicidade ou evento de atualização] e aceita conforme o capítulo 11. No mesmo marco, a parte fornecedora líder confere por amostragem a correspondência entre o modelo, o sistema de manutenção do órgão e o ativo físico e corrige as divergências. A ABNT NBR ISO 19650-3 orienta o processo; a informação permanece do órgão e é entregue íntegra ao fim do contrato (RQ-12.07 e RQ-12.09)."

    - Indivíduo:
        nome: REQNAC_204
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-4.13"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          quando.aplica: "Objeto OB-8."
          bimbr.ativo: "Não"
          bimbr.requisito: "No objeto OB-8, o poder concedente é a parte requerente. A informação de projeto, obra e operação é mantida durante todo o prazo conforme este Anexo, com auditoria da informação [A2.11 periodicidade da auditoria] e reversão, ao fim do contrato ou nos marcos previstos, de todos os contêineres em formato aberto, com o modelo do ativo atualizado e legível sem software da concessionária. A reversão da informação é condição do encerramento."

    - Indivíduo:
        nome: REQNAC_205
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-4.14"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Modificador MD-1."
          bimbr.ativo: "Não"
          bimbr.requisito: "Com o modificador MD-1, elementos existentes mantidos, existentes a demolir e novos são distinguidos por propriedade declarada no Apêndice C do órgão [A2.12 propriedade e valores, por exemplo: Existente, Demolir, Novo], e o modelo do existente não é alterado além do levantado."

    - Indivíduo:
        nome: REQNAC_206
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-4.15"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ G : T ]"
          quando.aplica: "Modificador MD-2."
          bimbr.ativo: "Não"
          bimbr.requisito: "Com o modificador MD-2, a ficha designa quem federa os modelos dos lotes e mantém a origem comum [A2.13 parte requerente, gerenciadora (OB-9) ou lote líder]. Cada lote entrega conforme este Anexo e responde pelas interferências internas; interferências entre lotes são registradas como ocorrências do órgão e resolvidas por registro de decisão."

    - Indivíduo:
        nome: REQNAC_207
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-4.16"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Modificador MD-4."
          bimbr.ativo: "Não"
          bimbr.requisito: "Com o modificador MD-4, a equipe própria do órgão assume as obrigações da parte fornecedora líder, inclusive o Plano de Execução BIM; a verificação e o aceite cabem a setor distinto do que produz. O Anexo é adotado por ato do órgão e vale como padrão interno. Não há medição para pagamento, recebimento contratual nem cessão de direitos: o aceite interno de cada fase e a entrega final (RQ-12.07) encerram a produção."

    - Indivíduo:
        nome: REQNAC_208
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-4.17"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Antes de publicar o edital, a parte requerente declara na ficha de aplicabilidade as providências prévias que a habilitam a receber e verificar a informação: CDE operacional (RQ-8.01); equipe própria, financiador ou apoio contratado (OB-9) para as verificações A, G e T; procedimento de verificação definido e, convém, testado em modelo de exemplo; e capacitação da equipe de fiscalização na leitura de modelos e relatórios. Providência não atendida é registrada com prazo e responsável; a ausência de CDE operacional impede o recebimento da primeira entrega."

    - Indivíduo:
        nome: REQNAC_209
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-5.01"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre; valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente seleciona na ficha de aplicabilidade os usos da lista nacional que se aplicam à contratação: [A2.14 usos selecionados U-01 a U-15]. Sempre que a contratação incluir produção de projeto, os usos U-03 a U-07 são obrigatórios nas fases abrangidas que correspondem ao momento de cada uso (seção 5.1). Essa regra é do próprio Anexo e está alinhada ao art. 4º do Decreto nº 10.306/2020."

    - Indivíduo:
        nome: REQNAC_210
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-5.02"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "null"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Uso não selecionado não gera requisito, não é avaliado e não pode fundamentar rejeição. Os requisitos do capítulo 6 aplicam-se independentemente dos usos selecionados."

    - Indivíduo:
        nome: REQNAC_211
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-5.03"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre; valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente pode declarar usos adicionais [A2.15 usos adicionais do órgão, se houver], cada um com: nome; definição em uma frase; fases em que se aplica; resultado esperado; evidência de verificação; requisitos de informação que ativa no Apêndice C. Uso adicional sem esses seis itens não é exigível."

    - Indivíduo:
        nome: REQNAC_212
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-5.04"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Cada uso selecionado tem, na matriz de requisitos (Apêndice B), a decisão que apoia (RQ-4.02), o resultado esperado, o marco em que o resultado é entregue e a evidência de verificação (Apêndice G). O resultado é o critério de aceite do uso; a ferramenta que o produz é escolha da parte fornecedora líder (seção 3.2)."

    - Indivíduo:
        nome: REQNAC_213
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-5.05"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A inclusão de uso após a publicação do edital só é admitida por aditivo, com revisão dos Apêndices B, C, D e G e do preço, quando couber."

    - Indivíduo:
        nome: REQNAC_214
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-6.01"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A ]"
          quando.aplica: "Sempre; valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Os modelos devem ser entregues no formato IFC, conforme a ABNT NBR ISO 16739-1, no [A3.01 esquema IFC (hoje IFC4 ou IFC4X3_ADD2)] declarado na ficha de aplicabilidade, na versão vigente na data de publicação do edital, e confirmado no Plano de Execução BIM. O esquema declarado vale para toda a contratação; a mudança de esquema entre marcos é admitida quando prevista na ficha ou aprovada por registro de decisão (Apêndice J), com atualização do Plano de Execução BIM, do plano de entregas e do IDS aplicável, preservação das revisões anteriores e teste de que identificadores, propriedades e relações exigidos permanecem íntegros após a conversão."

    - Indivíduo:
        nome: REQNAC_215
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-6.02"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Cada arquivo IFC deve ser válido contra o esquema declarado (sem erros de sintaxe nem de estrutura) antes de ser submetido. Pode ser usado qualquer validador de esquema IFC — por exemplo, o serviço de validação da buildingSMART ou verificador equivalente — e o relatório acompanha a entrega."

    - Indivíduo:
        nome: REQNAC_216
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-6.03"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre; valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Os modelos são entregues em um contêiner IFC por disciplina ou sistema, conforme a lista [A3.02 disciplinas e sistemas da contratação], contendo cada um apenas os elementos da sua disciplina. Subdivisão adicional (por edificação, bloco, zona ou fase) é admitida quando justificada no Plano de Execução BIM, mantidas a identificação do RQ-6.06, a origem comum, a ausência de duplicidade e a possibilidade de reunir e verificar os contêineres em conjunto."

    - Indivíduo:
        nome: REQNAC_217
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-6.04"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Este Anexo não exige arquivos de autoria em formato nativo de software. Quando a parte requerente os requerer, o faz por requisito próprio do Termo de Referência, com justificativa formal (seção 3.2), sempre como complemento ao IFC e nunca em sua substituição; nesse caso, a versão do software acompanha o arquivo. A ausência de arquivo de autoria não afeta a verificação nem o aceite da informação, que se dão sobre o IFC."

    - Indivíduo:
        nome: REQNAC_218
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-6.05"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Os arquivos devem ser entregues sem senha, sem compactação proprietária e sem vínculo a arquivos externos não entregues. Os relatórios de verificação, coordenação e extração são entregues em formato legível sem software específico (PDF/A) e, quando registrarem ocorrências, também em BCF."

    - Indivíduo:
        nome: REQNAC_219
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-6.06"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          quando.aplica: "Sempre; valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Conjunto mínimo de identificação, em cada contêiner IFC: na entidade IfcProject, o código do empreendimento em Name ([A3.03 código]), o nome em LongName e a fase em Phase, com o nome legível da fase abrangida (F0 a F7, por exemplo Projeto básico), sem concatenação de códigos; na entidade IfcSite, o endereço do empreendimento (país, UF, município, CEP, logradouro), no atributo SiteAddress (IfcPostalAddress) quando o esquema for IFC4 e no conjunto Pset_Address quando for IFC4X3_ADD2; na entidade IfcBuilding, o nome da edificação em LongName e o uso em Pset_BuildingCommon.OccupancyType; no esquema IFC4X3_ADD2, o tipo de intervenção em Pset_ProjectCommon.ProjectType (NEWBUILD, RENOVATION, MODIFICATION, REPAIR, OPERATIONMAINTENANCE); as partes requerente e fornecedora líder como atores (IfcActor com IfcOrganization, Identification = CNPJ), e, quando designados, o gestor e o fiscal do contrato e o responsável técnico de cada disciplina (IfcActor com IfcPerson, Identification = matrícula ou registro profissional, nunca CPF); o instrumento contratual (tipo e número) e o documento de responsabilidade técnica (ART ou RRT, com número) como IfcDocumentInformation associados ao IfcProject. A substituição do gestor ou do fiscal do contrato vale a partir da revisão seguinte de cada contêiner e não obriga a reemitir os já publicados. Sem código próprio do órgão, o código do empreendimento é o número do contrato ou, na falta dele, o do processo. Campo que não se aplica ao empreendimento fica vazio, sem N/A ou equivalente."

    - Indivíduo:
        nome: REQNAC_220
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-6.07"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "As informações de identificação do empreendimento devem ser idênticas em todos os contêineres do mesmo empreendimento e iguais às do modelo de referência fornecido pela parte requerente, quando houver. Quando o empreendimento tiver identificador no Cadastro Integrado de Projetos de Investimento (CIPI, ObrasGov), esse identificador é registrado no IfcProject, na propriedade IdentificadorCIPI do conjunto de propriedades da contratação, e como metadado do empreendimento no CDE (RQ-8.06); ele não substitui o código do empreendimento nem identifica contêineres."

    - Indivíduo:
        nome: REQNAC_221
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-6.08"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre; valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A identificação vive dentro do modelo. O nome do arquivo segue a regra de nomenclatura [A3.04 regra de nomenclatura do órgão ou conforme BEP] e não substitui os campos do RQ-6.06."

    - Indivíduo:
        nome: REQNAC_222
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-6.09"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Todo contêiner deve ter a hierarquia espacial IfcProject → IfcSite → IfcBuilding → IfcBuildingStorey, com um IfcSite por terreno e ao menos um IfcBuilding. Empreendimento com mais de uma edificação ou bloco pode usar um IfcBuilding para cada um ou um único IfcBuilding para o conjunto; a opção é declarada no Plano de Execução BIM e vale para todas as disciplinas. No segundo caso, o plano diz como cada bloco é identificado. Todo elemento físico deve estar contido em um pavimento (IfcBuildingStorey); elementos que atravessam pavimentos são contidos no pavimento em que se iniciam, e não são admitidos elementos fora da estrutura espacial."

    - Indivíduo:
        nome: REQNAC_223
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-6.10"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          quando.aplica: "Sempre; valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Os pavimentos devem ter Name conforme a convenção [A3.05 convenção de nomes de pavimento], idêntico em todas as disciplinas, e Elevation com a cota real do pavimento."

    - Indivíduo:
        nome: REQNAC_224
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-6.11"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          quando.aplica: "Sempre; valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Os ambientes devem ser modelados como IfcSpace, com: Name igual ao identificador único do ambiente no empreendimento (o número da planta); LongName igual à denominação; e o código de catálogo do tipo de ambiente do programa de necessidades registrado em ObjectType (local previsto pela ABNT NBR ISO 16739-1 para a categoria funcional do espaço) ou, quando o órgão já o mantiver como propriedade, na propriedade [A3.06 nome da propriedade de catálogo do órgão; sugestão CodigoAmbiente] do conjunto de propriedades da contratação, declarada na ficha de aplicabilidade. Referência: [A3.07 programa de necessidades e seu catálogo de ambientes]. Obrigatório nas fases indicadas no Apêndice C. Todo IfcSpace está contido em um pavimento e tem área e volume calculáveis a partir da geometria."

    - Indivíduo:
        nome: REQNAC_225
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-6.12"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          quando.aplica: "Sempre; valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Todo elemento físico, todo IfcSpace e cada IfcBuilding recebem classificação pelo sistema de classificação da informação da construção declarado na ficha [A3.08 sistema de classificação adotado: nome e edição ou versão], nas tabelas que esse sistema destina, respectivamente, aos elementos da construção, aos espaços e aos tipos de edificação. A classificação é registrada como IfcClassificationReference (Identification = código; Name = termo) associada a IfcClassification com o nome e a edição do sistema, nas fases indicadas no Apêndice C. A correspondência entre entidade IFC, PredefinedType e classe do sistema adotado é fornecida pela parte requerente (Apêndice C, aba de correspondência, ou Apêndice H); código em propriedade de texto livre não vale como classificação."

    - Indivíduo:
        nome: REQNAC_226
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-6.13"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O código de classificação de cada elemento é o da tabela de correspondência fornecida pela parte requerente (RQ-6.12). Quando o sistema não detalhar o elemento, admite-se o código do nível superior disponível, registrado no Plano de Execução BIM; a lacuna do sistema não é não conformidade da parte fornecedora líder."

    - Indivíduo:
        nome: REQNAC_227
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-6.14"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O identificador global (GlobalId) de cada objeto deve permanecer o mesmo entre revisões do modelo enquanto o objeto for o mesmo. Um GlobalId novo só é admitido quando o objeto é de fato outro (substituído, dividido ou recriado), e a mudança consta do registro de revisão."

    - Indivíduo:
        nome: REQNAC_228
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-6.15"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A ]"
          quando.aplica: "Usos U-06, U-08, U-09 ou U-10 selecionados."
          bimbr.ativo: "Não"
          bimbr.requisito: "Quando a ficha de aplicabilidade ativar quantitativos, orçamento, planejamento ou medição, cada elemento físico deve ter o conjunto de propriedades [A3.09 nome do conjunto de propriedades da contratação, por exemplo SIGLA_Contratacao] — nome próprio do órgão, sem o prefixo Pset_, reservado pela ABNT NBR ISO 16739-1 aos conjuntos do esquema — com a propriedade CodigoEAP (texto), contendo o código do pacote da estrutura analítica [A3.10 referência da EAP] a que o elemento pertence. Um elemento pertence a um único pacote."

    - Indivíduo:
        nome: REQNAC_229
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-6.16"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Propriedades exigidas pela parte requerente além do RQ-6.15 devem estar listadas na matriz de nível de informação necessária (Apêndice C), com nome, tipo de dado, unidade e fase. Propriedade não listada não é exigível. Propriedade que já exista na ABNT NBR ISO 16739-1 é exigida no seu conjunto de origem (Pset_ ou Qto_), com o nome exato da norma; propriedade própria da parte requerente vai a conjunto com nome próprio, sem os prefixos Pset_ e Qto_, reservados aos conjuntos do esquema, nem prefixo reservado a normas brasileiras, e com nome sem espaços, acentos ou caracteres especiais."

    - Indivíduo:
        nome: REQNAC_230
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-6.17"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre; valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "As unidades do projeto devem ser as do Sistema Internacional: comprimento em [A3.11 metro ou milímetro], área em metro quadrado, volume em metro cúbico, declaradas em IfcUnitAssignment e iguais em todos os contêineres."

    - Indivíduo:
        nome: REQNAC_231
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-6.18"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ G ]"
          quando.aplica: "Sempre; valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Todos os contêineres do empreendimento compartilham a mesma origem e orientação de projeto. A parte requerente as define no inventário de recursos fornecidos (Apêndice H), por modelo de referência, levantamento topográfico, desenho ou texto que indique o ponto de origem, a cota de referência e a direção do norte. Na falta dessa definição, a parte fornecedora líder as fixa até a fase [A3.12 fase]. Em qualquer caso, ficam registradas no Plano de Execução BIM. A federação dos modelos não pode exigir deslocamento ou rotação."

    - Indivíduo:
        nome: REQNAC_232
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-6.19"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          quando.aplica: "Sempre; valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O IfcSite deve conter as coordenadas geográficas do ponto de referência do terreno (RefLatitude, RefLongitude, RefElevation) no sistema geodésico SIRGAS 2000. Quando o esquema permitir, a correspondência entre a origem de projeto e o sistema de coordenadas projetadas deve ser registrada em IfcMapConversion e IfcProjectedCRS, com o código EPSG [A3.13 código EPSG da zona UTM]."

    - Indivíduo:
        nome: REQNAC_233
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-6.20"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ G : T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Cada elemento usa a entidade IFC e, quando o esquema prevê, o tipo predefinido (PredefinedType) correspondentes à sua função: uma parede não é modelada como laje, uma porta não é modelada como mobiliário. Não são admitidos elementos duplicados (mesma geometria e posição em um mesmo contêiner ou entre contêineres de disciplinas diferentes), salvo elementos de referência declarados no Plano de Execução BIM."

    - Indivíduo:
        nome: REQNAC_234
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-6.21"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Elementos genéricos (IfcBuildingElementProxy e, no IFC4X3_ADD2, também IfcBuiltElement usado sem subtipo) só são admitidos quando o esquema não oferecer entidade adequada ao elemento. Cada uso é justificado e listado no Plano de Execução BIM, com a identificação dos elementos e a classificação, pelo sistema adotado, que supre a semântica ausente. O IDS lista os elementos genéricos do modelo; a parte requerente confere essa lista com o Plano de Execução BIM, e elemento genérico não listado é não conformidade."

    - Indivíduo:
        nome: REQNAC_235
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-7.01"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre; valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Cada fase abrangida pela contratação (RQ-1.02) tem um marco de aceite de fase, no qual a totalidade da informação daquela fase é submetida para a decisão correspondente do RQ-4.02. A parte requerente pode fixar marcos intermediários [A2.16 marcos intermediários, se houver], declarados no plano de entregas (Apêndice D) antes do edital."

    - Indivíduo:
        nome: REQNAC_236
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-7.02"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O plano de entregas (Apêndice D) lista, para cada marco: os contêineres a entregar; a disciplina ou sistema; o formato (RQ-6.01); a fase (RQ-6.06); a parte responsável; o estado esperado no CDE após o aceite; as dependências entre contêineres; e a referência aos critérios de verificação (Apêndice G). O plano é preenchido pela parte requerente antes do edital e detalhado pela parte fornecedora líder no Plano de Execução BIM sem alterar marcos nem conteúdo."

    - Indivíduo:
        nome: REQNAC_237
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-7.03"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A entrega em cada marco é um pacote fechado: todos os contêineres listados para o marco, submetidos juntos no CDE, acompanhados dos relatórios de autoverificação (RQ-11.05) e de uma lista de conteúdo. Pacote com contêiner faltante ou relatório ausente não é recebido para verificação e o prazo de análise não se inicia."

    - Indivíduo:
        nome: REQNAC_238
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-7.04"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : G : T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O pacote de um marco de projeto contém, no mínimo: um contêiner IFC por disciplina (RQ-6.03); o modelo federado ou a instrução de federação (origem comum, RQ-6.18); o relatório de verificação IDS; o relatório de coordenação com as ocorrências BCF quando houver mais de uma disciplina; e os documentos derivados listados no Apêndice D para a fase (memoriais, quantitativos, orçamento, cronograma, conforme os usos selecionados)."

    - Indivíduo:
        nome: REQNAC_239
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-7.05"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente estabelece no Termo de Referência o prazo de análise de cada pacote e o prazo de reapresentação (RQ-11.10), por marco e proporcionais ao tamanho do pacote. Alteração de marco, de conteúdo de pacote ou de prazo após a assinatura é registrada em registro de decisão (RQ-11.12) e refletida no Apêndice D e no Plano de Execução BIM, com nova revisão publicada no CDE."

    - Indivíduo:
        nome: REQNAC_240
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-7.06"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre; valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A matriz de nível de informação necessária (Apêndice C) é a única fonte do que cada objeto deve conter em cada fase, em informação geométrica, alfanumérica e documentação, conforme a ISO 7817-1. A parte requerente adota a tabela nacional mínima e a amplia em [A2.17 ampliações do órgão ao Apêndice C, se houver]; não pode reduzi-la. A única exceção é a dispensa de um item para um marco específico, quando a fase não permitir produzi-lo (por exemplo, dado de fabricante antes da especificação do produto), por registro de decisão (RQ-11.12) que identifique o item e o marco."

    - Indivíduo:
        nome: REQNAC_241
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-7.07"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "null"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Informação não exigida no Apêndice C para a fase não é avaliada e sua ausência não constitui não conformidade. Informação além da exigida é admitida, mas não pode contradizer a exigida nem comprometer a legibilidade do contêiner."

    - Indivíduo:
        nome: REQNAC_242
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-7.08"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A informação exigida em uma fase é mantida e atualizada nas fases seguintes: o pacote de uma fase contém a informação das fases anteriores abrangidas, na versão vigente, de modo que o modelo de cada fase seja completo por si. Isso não significa copiar todo o acervo para a operação: o que passa à fase F7 é o que o Apêndice I seleciona, com rastreabilidade ao acervo preservado (RQ-12.08)."

    - Indivíduo:
        nome: REQNAC_243
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-7.09"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Os documentos derivados (desenhos, memoriais, planilhas, relatórios, imagens e vistas) são contêineres do plano de entregas, com a mesma fase e revisão do modelo de que derivam. Os desenhos seguem as normas brasileiras de representação da disciplina (para arquitetura, ABNT NBR 6492). Divergência entre documento derivado e modelo é não conformidade do critério de consistência (RQ-11.06)."

    - Indivíduo:
        nome: REQNAC_244
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-7.10"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Uso U-14 selecionado."
          bimbr.ativo: "Não"
          bimbr.requisito: "Quando o uso U-14 for selecionado, a parte fornecedora líder entrega, junto com o modelo de cada fase abrangida, um registro dos riscos à saúde e à segurança que permanecem para a execução, a operação e a manutenção, estruturado conforme a ABNT NBR ISO 19650-6. Cada risco é vinculado ao elemento ou ao espaço do modelo (GlobalId), e o registro é atualizado no como construído e entregue a quem opera (Apêndice I)."

    - Indivíduo:
        nome: REQNAC_245
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-8.01"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre; valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O CDE da contratação é fornecido e administrado por [A2.18 parte requerente (padrão) ou parte fornecedora líder, com as condições de acesso e de entrega do acervo]. A administração inclui a criação de credenciais, a definição de permissões e a guarda da trilha de auditoria. A verificação e o aceite ocorrem exclusivamente no CDE da contratação; o CDE interno da parte fornecedora líder, quando existir, serve à produção e não é usado pela parte requerente para fiscalizar. Quando o CDE da contratação for fornecido pela parte fornecedora líder, a mudança de estado para Publicado e Arquivado cabe à parte requerente, a trilha de auditoria e a exportação do acervo (RQ-8.07, RQ-8.13) são conferidas pela parte requerente a cada marco, e o acesso do órgão não cessa com o contrato antes da entrega final."

    - Indivíduo:
        nome: REQNAC_246
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-8.02"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A solução adotada deve ser proporcional ao porte da contratação. Plataforma dedicada ou repositório controlado são admitidos, desde que garantam: estados da informação (RQ-8.04), permissões por papel (RQ-8.07), preservação de revisões (RQ-8.08) e trilha de auditoria (RQ-8.07). A solução é declarada na ficha de aplicabilidade e confirmada no Plano de Execução BIM."

    - Indivíduo:
        nome: REQNAC_247
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-8.03"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Toda entrega formal de contêiner de informação ocorre no CDE. Contêiner enviado por outro meio (correio eletrônico, mídia física, link avulso) não é considerado entregue para fins de prazo, verificação, aceite ou medição."

    - Indivíduo:
        nome: REQNAC_248
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-8.04"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre; valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O CDE da contratação opera com os quatro estados da informação da ABNT NBR ISO 19650-1 e da ABNT PR 1015: Em andamento (E), Compartilhado (C), Publicado (P) e Arquivado (A). Quando a plataforma usar rótulos próprios, a parte requerente declara na ficha de aplicabilidade a correspondência de cada rótulo com esses quatro estados [A2.19 correspondência dos rótulos da plataforma; estações internas de verificação, se houver]. Estações internas de verificação, se existirem, são subdivisões do estado Compartilhado e não criam estado novo. Cada contêiner tem, a qualquer momento, um único estado."

    - Indivíduo:
        nome: REQNAC_249
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-8.05"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Transições: de Em andamento para Compartilhado, pela parte fornecedora líder, após a autoverificação e a autorização da submissão do RQ-11.05 (ABNT NBR ISO 19650-2, 5.7.2 e 5.7.3); de Compartilhado para Publicado, apenas pela parte requerente, no ato de aceite do RQ-11.11; para Arquivado, quando uma revisão posterior do mesmo contêiner for publicada ou ao encerramento (capítulo 12). Contêiner devolvido como não conforme retorna a Em andamento, com o resultado da verificação registrado no CDE, e é reapresentado como nova revisão (ABNT NBR ISO 19650-2, 5.7.4). O estado é um metadado do contêiner no CDE; quando a plataforma não tiver esse recurso, admite-se indicar o estado pela pasta, desde que o histórico da plataforma registre cada mudança (quem, quando e de qual estado para qual)."

    - Indivíduo:
        nome: REQNAC_250
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-8.06"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre; valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Cada contêiner no CDE carrega, no mínimo, os metadados: estado; finalidade da emissão, que corresponde ao código de estado da ABNT NBR ISO 19650-1 (para informação, para coordenação, para aprovação, para execução, como construído); revisão; fase (mesma lista da seção 4.4); disciplina ou sistema (mesma lista do RQ-6.03); autor; data de submissão; e, quando aceito, data e responsável pelo aceite. O empreendimento carrega, como metadados de nível superior, o código do empreendimento, o tipo e o número do instrumento contratual e, quando houver, o identificador CIPI (RQ-6.07). A regra de nomenclatura de arquivos [A2.20 regra de nomenclatura de arquivos: a mesma do A3.04] é complementar e não dispensa os metadados; o nome do contêiner é estável ao longo da contratação, e a revisão é registrada como metadado, não no nome. Quando a plataforma não tiver campos de metadados, eles são registrados em lista de entregas mantida no próprio CDE, e a revisão pode constar do nome do arquivo."

    - Indivíduo:
        nome: REQNAC_251
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-8.07"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O acesso ao CDE é concedido por papel (seção 4.1; RQ-11.01 e RQ-11.02), com credencial nominal por pessoa; credenciais compartilhadas não são admitidas, e a relação de papéis e permissões consta do Plano de Execução BIM. Órgãos de controle interno e externo recebem, a pedido e sem ônus, perfil de leitura sobre todo o acervo e a trilha de auditoria, inclusive quando o CDE não for da parte requerente. O CDE mantém trilha de auditoria de todas as ações sobre contêineres (envio, mudança de estado, download, exclusão lógica), com identificação de quem, o quê e quando, exportável em formato aberto a pedido de qualquer das partes."

    - Indivíduo:
        nome: REQNAC_252
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-8.08"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Qualquer alteração em contêiner Compartilhado ou Publicado gera nova revisão. As revisões anteriores são preservadas, sem sobrescrita nem exclusão, e a sequência de revisões fica visível no CDE."

    - Indivíduo:
        nome: REQNAC_253
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-8.09"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Ocorrências sobre os modelos (interferências, dúvidas, pendências, não conformidades da verificação automatizada (A) ou geométrica (G)) são registradas em formato BCF, referenciando o GlobalId dos elementos envolvidos, o contêiner e a revisão. O modelo não é retransmitido a cada ocorrência."

    - Indivíduo:
        nome: REQNAC_254
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-8.10"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Comunicações formais que produzam efeito contratual (aprovação, devolução, aceite, alteração de prazo ou escopo) são registradas no CDE e no processo administrativo, com referência cruzada entre os dois registros."

    - Indivíduo:
        nome: REQNAC_255
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-8.11"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Cada ocorrência BCF tem um responsável, um prazo e um estado (aberta, em tratamento, resolvida, fechada). O fechamento é ato de quem abriu a ocorrência ou da parte requerente."

    - Indivíduo:
        nome: REQNAC_256
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-8.12"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre; valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O administrador do CDE mantém cópia de segurança do acervo com periodicidade [A2.21 periodicidade] e plano de continuidade em caso de indisponibilidade da plataforma, e declara na ficha [A2.22 localização da hospedagem dos dados e regime de transferência internacional, conforme a Lei nº 13.709/2018]. A parte requerente avalia, de forma proporcional e conforme a ABNT NBR ISO 19650-5, se o empreendimento contém informação sensível (segurança pública, instalações críticas) e, em caso positivo, declara na ficha de aplicabilidade as restrições de acesso e de compartilhamento. Dados pessoais são tratados conforme a Lei nº 13.709/2018 (LGPD)."

    - Indivíduo:
        nome: REQNAC_257
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-8.13"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR : PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Ao encerramento do contrato, ou quando a parte requerente solicitar, o acervo completo do CDE é exportado em formatos abertos — contêineres em todas as revisões, metadados, ocorrências BCF e trilha de auditoria — e migrado para o repositório institucional da parte requerente preservando os metadados do RQ-8.06 e a relação entre revisões. A exportação integra a entrega final (RQ-12.07)."

    - Indivíduo:
        nome: REQNAC_258
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-9.01"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Ficha exige BEP pré-contratual."
          bimbr.ativo: "Ver ficha"
          bimbr.requisito: "Quando a ficha de aplicabilidade o exigir [A2.23 BEP pré-contratual exigido na proposta: sim / não], a proponente apresenta com a proposta o Plano de Execução BIM pré-contratual, com: abordagem para atender ao Anexo; equipe proposta e funções; capacidade e experiência em BIM; plano de mobilização; riscos identificados para a entrega da informação. Serve à análise de capacidade e ao entendimento dos requisitos (ABNT NBR ISO 19650-2, 5.3.2); só é pontuado se o edital assim dispuser, nos limites da Lei nº 14.133/2021."

    - Indivíduo:
        nome: REQNAC_259
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-9.02"
          bimbr.natureza: "P"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre; valor na ficha (Apêndice A)."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Sempre que a contratação incluir produção de informação em BIM, a parte fornecedora líder entrega o Plano de Execução BIM pós-contratual no prazo fixado no Termo de Referência [A2.24 prazo de entrega do BEP], após a reunião de partida e antes da primeira entrega. O plano é aprovado pela parte requerente antes da primeira submissão; entrega feita sem BEP aprovado não é recebida."

    - Indivíduo:
        nome: REQNAC_260
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-9.03"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Conteúdo mínimo do BEP pós-contratual (modelo no Apêndice E): identificação do contrato e do empreendimento (RQ-6.06); usos selecionados e resultados (cap. 5); equipe, com o responsável técnico de cada disciplina e o coordenador BIM (RQ-11.02); matriz de responsabilidades por contêiner; softwares e versões que a equipe usará e esquema IFC declarado (RQ-6.01), como informação, sem gerar requisito; origem de projeto e georreferenciamento (RQ-6.18, 6.19); plano de entregas detalhado por equipe, coerente com o Apêndice D; rotina de coordenação, federação e autoverificação (RQ-11.05); uso do CDE (cap. 8) e nomenclatura (RQ-6.08); riscos para a entrega da informação e respostas (ABNT NBR ISO 19650-2, 5.3.6); gestão de mudanças do próprio plano; treinamento previsto. A parte fornecedora líder declara no BEP os objetos, bibliotecas e componentes de terceiros com restrição de licença ou de uso; a entrega em IFC não pode depender deles para ser lida, verificada ou atualizada."

    - Indivíduo:
        nome: REQNAC_261
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-9.04"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O BEP não altera, reduz nem condiciona requisito deste Anexo ou dos apêndices preenchidos. Onde o BEP divergir, prevalece o Anexo (RQ-1.03). A aprovação do BEP pela parte requerente não convalida divergência."

    - Indivíduo:
        nome: REQNAC_262
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-9.05"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "O BEP é atualizado sempre que mudar equipe, ferramenta, marco ou método relevante, com nova revisão publicada no CDE e comunicada à parte requerente. Mudança que afete marco ou conteúdo de pacote exige registro de decisão (RQ-11.12)."

    - Indivíduo:
        nome: REQNAC_263
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-9.06"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A equipe da parte fornecedora líder inclui profissionais habilitados nas disciplinas do objeto, com ART ou RRT, e experiência em produção de informação em BIM demonstrada no BEP (Decreto nº 10.306/2020, art. 6º, VII e § 2º). A qualificação técnica exigível na licitação é a do edital, nos termos do art. 67 da Lei nº 14.133/2021; o BEP não a substitui nem a amplia."

    - Indivíduo:
        nome: REQNAC_264
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-9.07"
          bimbr.natureza: "C"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "CDE fornecido pela parte fornecedora líder ou treinamento exigido na ficha."
          bimbr.ativo: "Ver ficha"
          bimbr.requisito: "Quando o CDE da contratação for fornecido pela parte fornecedora líder (RQ-8.01), ou quando a ficha o exigir [A2.25 treinamento da equipe do órgão: não exigido / exigido, com carga mínima], a parte fornecedora líder treina a equipe da parte requerente, sem ônus, no acesso ao CDE, na leitura dos modelos em visualizador de IFC e na leitura dos relatórios de verificação, com carga e momento definidos no BEP. O treinamento não inclui software de autoria."

    - Indivíduo:
        nome: REQNAC_265
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-9.08"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "A parte requerente realiza reunião de partida com a parte fornecedora líder após a assinatura, com pauta mínima: leitura conjunta da ficha de aplicabilidade e dos apêndices preenchidos; entrega dos recursos do Apêndice H; acesso ao CDE; calendário de marcos; prazo e conteúdo do BEP. A ata é o primeiro registro publicado no CDE."

    - Indivíduo:
        nome: REQNAC_266
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-9.09"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL ]"
          bimbr.verificar: "[ A : T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Antes da primeira entrega, a parte fornecedora líder executa teste de interoperabilidade: exporta amostra de cada disciplina em IFC no esquema declarado, com classificação, espaços e propriedades da contratação; executa o IDS do Anexo; submete no CDE com os metadados do RQ-8.06. O relatório do teste integra o BEP aprovado. Quando uma informação exigida não passar ao IFC, o relatório indica a causa (limitação da ferramenta, erro de configuração da exportação ou falta de classe adequada no esquema) e o tratamento adotado. Falha no teste é corrigida antes da primeira entrega, sem prorrogar marco."

    - Indivíduo:
        nome: REQNAC_267
        classe: Requer.BIM.BR
        Fatos:
          bimbr.código: "RQ-9.10"
          bimbr.natureza: "F"
          bimbr.responsável: "[ PFL : PR ]"
          bimbr.verificar: "[ T ]"
          quando.aplica: "Sempre."
          bimbr.ativo: "Sim"
          bimbr.requisito: "Os recursos fornecidos pela parte requerente e declarados verificados no Apêndice H (modelo de referência, bibliotecas com classificação e propriedades da contratação, modelos de documento) devem ser usados como fornecidos. A parte fornecedora líder comunica, na mobilização, inconsistência encontrada neles; a correção é da parte requerente e registrada em registro de decisão."

    - Indivíduo:
        nome: NBR15965
        classe: Normativos
        Fatos:
          norma: "NBR 15.965"
          tema: "Normas"
          subtema: "Classificação de Projeto e Construção"
          descrição: "Norma Brasileira para a classificação de objetos da construção"

    - Indivíduo:
        nome: 4U.Parte6
        classe: NBR.Parte
        Fatos:
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Normas"
          subtema: "Parte 6 da NBR 15.965"
          descrição: "Parte 6 - Publicada em 2022"

    - Indivíduo:
        nome: 4U
        classe: NBR.4U
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Normas"
          subtema: "Unidades Espaciais"
          descrição: "Tema 4U - Espacial - Unidades - Derivada de Omniclass Tabela 14"

    - Indivíduo:
        nome: 4U.02
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Unidades fundiárias e para planejamento territorial"

    - Indivíduo:
        nome: 4U.02.02
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Terrenos"
          categoria.revit: "[ OST_Topography : OST_Toposolid : OST_SiteProperty ]"
          classe.ifc: "[ IfcSite ]"

    - Indivíduo:
        nome: 4U.02.02.02
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Terreno público"
          categoria.revit: "[ OST_Topography : OST_Toposolid : OST_SiteProperty ]"
          classe.ifc: "[ IfcSite ]"

    - Indivíduo:
        nome: 4U.02.02.06
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Terreno privado"
          categoria.revit: "[ OST_Topography : OST_Toposolid : OST_SiteProperty ]"
          classe.ifc: "[ IfcSite ]"

    - Indivíduo:
        nome: 4U.02.02.10
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Terreno estrangeiro"

    - Indivíduo:
        nome: 4U.02.06
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Unidades de proteção integral"

    - Indivíduo:
        nome: 4U.02.06.02
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Reserva biológica"

    - Indivíduo:
        nome: 4U.02.06.06
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Parque nacional"

    - Indivíduo:
        nome: 4U.02.06.10
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Refúgio de vida silvestre"

    - Indivíduo:
        nome: 4U.02.06.14
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Monumento natural"

    - Indivíduo:
        nome: 4U.02.10
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Unidades de uso sustentável"

    - Indivíduo:
        nome: 4U.02.10.02
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Área de proteção ambiental"

    - Indivíduo:
        nome: 4U.02.10.06
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Área de relevante interesse ecológico"

    - Indivíduo:
        nome: 4U.02.10.10
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Floresta nacional"

    - Indivíduo:
        nome: 4U.02.10.14
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Reserva extrativista"

    - Indivíduo:
        nome: 4U.02.10.18
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Reserva de fauna"

    - Indivíduo:
        nome: 4U.02.10.22
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Reserva de desenvolvimento sustentável"

    - Indivíduo:
        nome: 4U.02.10.26
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Reserva particular do patrimônio natural"

    - Indivíduo:
        nome: 4U.02.14
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Lotes"
          categoria.revit: "[ OST_SiteProperty ]"
          classe.ifc: "[ IfcSite ]"

    - Indivíduo:
        nome: 4U.02.14.02
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Lote industrial"
          categoria.revit: "[ OST_SiteProperty ]"
          classe.ifc: "[ IfcSite ]"

    - Indivíduo:
        nome: 4U.02.14.06
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Lote comercial"
          categoria.revit: "[ OST_SiteProperty ]"
          classe.ifc: "[ IfcSite ]"

    - Indivíduo:
        nome: 4U.02.14.10
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Lote residencial"
          categoria.revit: "[ OST_SiteProperty ]"
          classe.ifc: "[ IfcSite ]"

    - Indivíduo:
        nome: 4U.02.14.14
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Lote institucional"
          categoria.revit: "[ OST_SiteProperty ]"
          classe.ifc: "[ IfcSite ]"

    - Indivíduo:
        nome: 4U.02.18
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Áreas relacionada à água"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.18.02
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Costa"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.18.06
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Ilha"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.18.10
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Zona de enchentes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.18.14
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Pantanal/pântano"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.22
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Áreas selvagens"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.26
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Áreas rurais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.30
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Áreas urbanas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.30.02
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Área industrial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.30.06
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Área comercial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.30.10
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Área residencial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.30.14
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Área institucional"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.34
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Áreas com direitos compartilhados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.34.02
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Área com direitos compartilhados para conservação / preservação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.34.06
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Área com direitos compartilhados com o governo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.34.10
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Área com direito de passagem"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.38
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Unidades para planejamento territorial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.38.02
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Metrópole"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.38.06
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Capital regional"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.38.10
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Centro sub-regional"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.38.14
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Centro de zona"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.02.38.18
        classe: NBR.U.Fundiária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Fundiária e Territorial"
          descrição: "Centro local"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidades agropecuárias - produção florestal - pesca e aquicultura"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidades da indústria agrícola"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.02
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de culturas não perenes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.02.02
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de cereais (exceto arroz) - leguminosas e sementes oleaginosas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.02.06
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de arroz"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.02.10
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de vegetais e melões - raízes e tubérculos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.02.14
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de cana-de-açúcar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.02.18
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de tabaco"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.02.22
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de safras de fibra"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.06
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de safras perenes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.06.02
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de uvas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.06.06
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de frutas tropicais e subtropicais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.06.10
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de frutas cítricas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.06.14
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de pomóideas e frutas de caroço"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.06.18
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de outras frutas e nozes de árvores e arbustos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.06.22
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de frutas oleaginosas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.06.26
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de safras de bebidas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.06.30
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de especiarias - culturas aromáticas - medicamentosas e farmacêuticas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.10
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de sementes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.14
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de plantas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.14.02
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de plantas ornamentais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.18
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de apoio à produção agrícola"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.18.02
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de colheita e pós-colheita"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.02.18.06
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de processamento de sementes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.06
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidades da indústria pecuária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.06.02
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de criação animal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.06.02.02
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de criação de gado e búfalos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.06.02.06
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de criação de cavalos e outros equinos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.06.02.10
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de criação de camelos e camelídeos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.06.02.14
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de criação de caprinos e ovinos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.06.02.18
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de criação de suínos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.06.02.22
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de criação de aves"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.06.02.26
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de criação de abelhas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.06.06
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de apoio á produção animal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.06.06.02
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Centro de operações de alimentação de animais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.06.06.06
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Engorda de animais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.06.10
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de processamento da produção animal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.06.10.02
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Matadouro e centro de processamento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.10
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidades de agropecuária mista"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.14
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidades de caça e captura"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.14.02
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de caça"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.14.06
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de captura"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.18
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidades de comércio e leilões agropecuários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.22
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidades da indústria florestal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.22.02
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de cultivo de florestas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.22.06
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de apoio à silvicultura"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.22.10
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de exploração madeireira"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.22.14
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de recolha de produtos florestais não lenhosos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.22.18
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Estufa"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.26
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidades das indústrias de pesca e aquicultura"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.26.02
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de pesca"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.26.02.02
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de pesca marinha"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.26.02.06
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de pesca de água-doce"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.26.02.x
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de aquicultura"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.26.02.02.x
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de aquicultura marinha"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.06.26.02.06.x
        classe: NBR.U.Agroindustrial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Agroindustrial"
          descrição: "Unidade de aquicultura de água doce"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de indústrias extrativas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.02
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de mineração de carvão e linhito"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.02.02
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de produtos de carvão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.02.06
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de produtos de linhito"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.06
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de petróleo cru e gás natural"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.06.02
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de petróleo cru"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.06.06
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de gás natural"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidades de extração de minerais metálicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.02
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de bauxita"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.06
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de chumbo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.10
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de cobalto"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.14
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de cobre"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.18
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de cromo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.22
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de estanho"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.26
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de minério de ferro"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.30
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de manganês"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.34
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de nióbio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.38
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de níquel"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.42
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de ouro"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.46
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de titánio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.50
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de zinco"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.54
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de zircônio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.58
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de cobre"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.10.62
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de chumbo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de indústria de extração de minerais não-metálicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.02
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de água mineral"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.06
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de amianto"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.10
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de barita"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.14
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de bentonita"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.18
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de cal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.22
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de caulim"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.26
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de cimento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.30
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de diatomito"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.34
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de enxofre"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.38
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de feldspato"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.42
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de fosfato"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.46
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de fluorita"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.50
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de gipsita"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.54
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de grafita"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.58
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de magnesita"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.62
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de mica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.66
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de sais de potássio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.70
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de quartzo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.74
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de rochas ornamentais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.78
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de sal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.82
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de talco"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.14.86
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidade de extração de vermiculita"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.10.18
        classe: NBR.U.Extractivista
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial Extractiva"
          descrição: "Unidades de apoio às indústrias de mineração e extração"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades das indústrias de transformação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de processamento e fabricação de alimentos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.02.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de processamento e preservação de carne"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.02.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de processamento e preservação de peixes - crustáceos e moluscos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.02.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de processamento e preservação de frutas e vegetais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.02.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de óleos e gorduras vegetais e animais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.02.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de laticínios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.02.22
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de produtos de moagem de grãos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.02.26
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de amidos e produtos de amido"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.02.30
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de produtos de panificação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.02.34
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de açúcar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.02.38
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de cacau - chocolate e confeitaria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.02.42
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de macarrão - cuscuz ou produtos farináceos semelhantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.02.46
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de pratos e refeições preparadas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.02.54
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de rações preparadas para animais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de bebidas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de refrigerantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de isotônicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de bebidas energéticas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de xarope para elaboração de bebidas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de malte - cervejas e chope"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.22
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de aguardente de cana-de-açúcar - rum ou tafiá"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.26
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de aguardente de frutas - gim ou genebra"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.30
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de uísques"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.34
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de vodcas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.38
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de aguardente de vinho ou bagaço de uva (conhaque - brande)"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.42
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de vinhos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.46
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de champanha"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.50
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de sidra"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.54
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de vermute"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.58
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de águas minerais naturais sem adoçantes ou aromatizantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.62
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de águas minerais naturais gaseificadas sem adoçantes ou aromatizantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.66
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de águas minerais com adoçantes ou aromatizantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.70
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de águas minerais gaseificadas com adoçantes ou aromatizantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.74
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de água purificada adicionada de sais e sem adoçantes ou aromatizantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.06.78
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de água purificada gaseificada adicionada de sais e sem adoçantes ou aromatizantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de produtos de tabaco"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de produtos de tabaco combustível"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.02.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de cigarros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.02.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de charutos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.02.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de cigarrilha"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.02.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de fumo desfiado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.02.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de fumo de rola"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.02.22
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de cachimbo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.02.26
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de cigarro kretek"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.02.30
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de cigarro de palha"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.02.34
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de cigarro bidi"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.02.38
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de cigarro blunt"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de produtos de tabacos não geradores de fumaça"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.06.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de tabaco inalável"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.06.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de snus"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.06.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de fumo para mascar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de produtos de tabaco aquecido"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.10.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de fumo para narguilé"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.10.10.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de dispositivos eletrônicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de produtos têxteis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de preparação e fiação de fibras têxteis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.02.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de preparação e fiação de fibras de algodão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.02.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de preparação e fiação de fibras têxteis naturais - exceto algodão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.02.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Fiação de fibras artificiais e sintéticas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.02.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de linhas para costurar e bordar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Tecelagem"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.06.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Tecelagem de fios de algodão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.06.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Tecelagem de fios de fibras têxteis naturais - exceto algodão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.06.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Tecelagem de fios de fibras artificiais e sintéticas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de tecidos de malha"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de acabamentos em fios - tecidos e artefatos têxteis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de artefatos têxteis - exceto vestuário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.18.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de artefatos têxteis para uso doméstico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.18.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de artefatos de tapeçaria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.18.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de artefatos de cordoaria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.14.18.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de tecidos especiais - inclusive artefatos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de artigos do vestuário e acessórios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.18.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Confecção de roupas intimas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.18.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Confecção de peças do vestuário - exceto roupas íntimas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.18.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Confecção de roupas profissionais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.18.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de acessórios do vestuário - exceto para segurança e proteção"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.18.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de meias"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.18.22
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de artigos do vestuário - produzidos em malharias e tricotagens - exceto meias"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.22
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de couro e produtos relacionados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.22.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de curtimento e outras preparações de couro"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.22.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de artigos para viagem e de artefatos diversos de couro"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.22.06.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de artigos para viagem - bolsas e semelhantes de qualquer material"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.22.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de calçados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.22.10.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de calçados de couro"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.22.10.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de tênis de qualquer material"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.22.10.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de calçados de material sintético"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.22.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de partes para calçados - de qualquer material"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.26
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de madeira e de suas obras e cortiça - exceto móveis unidade de fabricação de artigos de espadaria e cestaria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.26.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para desdobramento de madeira"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.26.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de madeira laminada ou de chapas de madeira compensada - prensada e aglomerada"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.26.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de estruturas de madeira e de artigos de carpintaria para construção"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.26.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de artefatos de tanoaria e de embalagens de madeira"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.26.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de artefatos de madeira - palha - cortiça - vime e material trançado - exceto móveis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.30
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de papel e produtos de papel"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.30.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de celulose e outras pastas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.30.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de papel - cartolina e papel-cartão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.30.06.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de papel"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.30.06.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de cartolina e papel-cartão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.30.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de embalagens de papel - cartolina - papel-cartão e papelão ondulado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.30.10.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de embalagens de papel"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.30.10.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de embalagens de cartolina e papel-cartão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.30.10.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de chapas e de embalagens de papelão ondulado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.30.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de produtos diversos de papel - cartolina - papel-cartão e papelão ondulado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.30.14.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de produtos de papel - cartolina - papel-cartão e papelão ondulado para uso comercial e de escritório"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.30.14.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de produtos de papel para usos doméstico e higiênico-sanitário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.34
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de impressão e prensagem de mídia gravada"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.34.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de impressão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.34.02.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de impressão de jornais - livros - revistas ou outras publicações periódicas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.34.02.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de impressão de material de segurança"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.34.02.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de impressão de material para uso publicitário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.34.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de serviços de pré-impressão e acabamentos gráficos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.34.06.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de serviços de pré-impressão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.34.06.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de serviços de encadernação e plastificação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.34.06.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de serviços de acabamentos gráficos - exceto encadernação e plastificação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.34.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de reprodução de materiais gravados em qualquer suporte"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.34.10.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de prensagem de mídia sonora"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.34.10.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de prensagem de mídia audiovisual"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.34.10.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de prensagem de mídia para distribuição de software"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.38
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de produção de coque e de produtos petrolíferos refinados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.38.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de coque"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.38.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de derivados do petróleo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.38.06.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de refino de petróleo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.38.06.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de derivados do petróleo - exceto produtos do refino"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.38.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de biocombustíveis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.38.10.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de álcool"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.38.10.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de biocombustíveis - exceto álcool"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de produção de elementos e produtos químicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de produtos químicos inorgânicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.02.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de cloro e álcalis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.02.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de intermediários para fertilizantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.02.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de adubos e fertilizantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.02.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de gases industriais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de produtos químicos orgânicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.06.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de produtos petroquímicos básicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.06.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de intermediários para plastificantes - resinas e fibras"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de resinas e elastômeros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.10.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de resinas termoplásticas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.10.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de resinas termofixas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.10.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de elastômeros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de fibras artificiais e sintéticas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de defensivos agrícolas e desinfestantes domissanitários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.18.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de defensivos agrícolas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.18.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de desinfestantes domissanitários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.22
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de sabões - detergentes - produtos de limpeza - cosméticos - produtos de perfumaria e de higiene pessoal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.22.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de sabões e detergentes sintéticos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.22.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de produtos de limpeza e polimento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.22.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de cosméticos - produtos de perfumaria e de higiene pessoal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.26
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de tintas - vernizes - esmaltes - lacas e produtos afins"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.26.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de tintas - vernizes - esmaltes e lacas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.26.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de tintas de impressão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.26.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de impermeabilizantes - solventes e produtos afins"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.30
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de produtos e preparados químicos diversos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.30.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de adesivos e selantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.30.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de explosivos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.30.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de aditivos de uso industrial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.42.30.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de catalisadores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.46
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de produção de farmacoquímicos e farmacêuticos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.46.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de farmacoquímicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.46.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de medicamentos para uso humano"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.46.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de medicamentos para uso veterinário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.46.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de preparações farmacêuticas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.50
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de produtos de borracha e material plástico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.50.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de pneumáticos e de câmaras-de-ar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.50.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de reforma de pneumáticos usados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.50.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de laminados planos e tubulares de material plástico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.50.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de embalagens de material plástico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.50.22
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de tubos e acessórios de material plástico para uso na construção"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.54
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de produtos minerais não metálicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.54.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de vidro e de produtos do vidro"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.54.02.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de vidro plano e de segurança"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.54.02.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de embalagens de vidro"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.54.02.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de artigos de vidro"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.54.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de cimento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.54.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de artefatos de concreto - cimento - fibrocimento - gesso ou materiais semelhantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.54.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de produtos cerâmicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.54.14.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de produtos cerâmicos refratários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.54.14.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de produtos cerâmicos não refratários para uso estrutural na construção"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.54.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para aparelhamento de pedras e fabricação de outros produtos de minerais não metálicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.54.18.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para aparelhamento e outros trabalhos em pedras"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.54.18.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de cal e gesso"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de produção metalúrgica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de ferro-gusa e de ferroligas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.02.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de ferro-gusa"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.02.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de ferroligas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção siderúrgica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.06.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de semiacabados de aço"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.06.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de laminados planos de aço"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.06.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de laminados longos de aço"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.06.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de relaminados - trefilados e perfilados de aço"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de tubos de aço - exceto tubos com costura"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de tubos de aço com costura"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de metais não ferrosos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.18.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de alumínio ou suas ligas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.18.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de metais preciosos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.18.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de cobre"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.18.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de metais não ferrosos ou suas ligas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.22
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fundição"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.22.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fundição de ferro e aço"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.58.22.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fundição de metais não ferrosos ou suas ligas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de produtos de metal - exceto máquinas e equipamentos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de estruturas metálicas e obras de caldeiraria pesada"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.02.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de estruturas metálicas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.02.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de esquadrias de metal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.02.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de obras de caldeiraria pesada"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de tanques - reservatórios metálicos e caldeiras"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.06.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de tanques - reservatórios metálicos e caldeiras para aquecimento central"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.06.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de caldeiras geradoras de vapor - exceto para aquecimento central e para veículos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para forjaria - estamparia - metalurgia do pó e serviços de tratamento de metais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.10.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de forjados de aço e de metais não ferrosos e suas ligas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.10.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de produção de artefatos estampados de metal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.10.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para realização de serviços de usinagem - solda - tratamento ou revestimento em metais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de artigos de cutelaria - de serralheria e ferramentas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.14.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de artigos de cutelaria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.14.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de artigos de serralheria - exceto esquadrias"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.14.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de ferramentas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.62.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de equipamento bélico pesado - armas e munições"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.66
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de equipamentos de informática - eletrônicos e ópticos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.66.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de componentes eletrônicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.66.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de equipamentos de informática e periféricos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.66.06.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de equipamentos de informática"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.66.06.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de periféricos para equipamentos de informática"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.66.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de equipamentos de comunicação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.66.10.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de equipamentos transmissores de comunicação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.66.10.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de aparelhos telefônicos e de outros equipamentos de comunicação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.66.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de aparelhos de recepção - reprodução - gravação e amplificação de áudio e vídeo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.66.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de aparelhos e instrumentos de medida - teste e controle"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.66.18.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de aparelhos e equipamentos de medida - teste e controle"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.66.18.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de cronômetros e relógios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.66.22
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de aparelhos eletromédicos e eletroterapêuticos e equipamentos de irradiação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.66.26
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de equipamentos e instrumentos ópticos - fotográficos e cinematográficos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.66.30
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de mídias virgens - magnéticas e ópticas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.70
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de máquinas - aparelhos ou materiais elétricos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.70.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de geradores - transformadores ou motores elétricos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.70.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de pilhas - baterias e acumuladores elétricos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.70.06.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de pilhas - baterias e acumuladores elétricos - exceto para veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.70.06.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de baterias e acumuladores para veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.70.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de equipamentos para distribuição e controle de energia elétrica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.70.10.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de aparelhos e equipamentos para distribuição e controle de energia elétrica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.70.10.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de material elétrico para instalações em circuito de consumo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.70.10.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de fios - cabos e condutores elétricos isolados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.70.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de lâmpadas e outros equipamentos de iluminação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.70.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de eletrodomésticos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.70.18.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de fogões - refrigeradores e máquinas de lavar e secar para uso doméstico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de máquinas e equipamentos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de motores - bombas - compressores e equipamentos de transmissão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.02.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de motores e turbinas - exceto para aviões e veículos rodoviários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.02.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de equipamentos hidráulicos e pneumáticos - exceto válvulas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.02.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de válvulas - registros e dispositivos semelhantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.02.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de compressores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.02.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de equipamentos de transmissão para fins industriais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas e equipamentos de uso geral"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.06.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de aparelhos e equipamentos para instalações térmicas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.06.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas - equipamentos e aparelhos para transporte e elevação de cargas e pessoas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.06.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas e aparelhos de refrigeração e ventilação para uso industrial e comercial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.06.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de aparelhos e equipamentos de ar-condicionado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.06.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas e equipamentos para saneamento básico e ambiental"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de tratores e de máquinas e equipamentos para a agricultura e pecuária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.10.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de tratores agrícolas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.10.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de equipamentos para irrigação agrícola"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.10.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas e equipamentos para a agricultura e pecuária - exceto para irrigação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas-ferramenta"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas e equipamentos de uso na extração mineral e na construção"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.18.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas e equipamentos para a prospecção e extração de petróleo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.18.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de outras máquinas e equipamentos para uso na extração mineral - exceto na extração de petróleo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.18.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de tratares - exceto agrícolas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.18.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas e equipamentos para terraplanagem - pavimentação e construção - exceto tratores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.22
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas e equipamentos de uso industrial específico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.22.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas para a indústria metalúrgica - exceto máquinas-ferramenta"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.22.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas e equipamentos para as indústrias de alimentos - bebidas e fumo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.22.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas e equipamentos para a indústria têxtil"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.22.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas e equipamentos para as indústrias do vestuário - do couro e de calçados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.22.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas e equipamentos para as indústrias de celulose - papel e papelão e artefatos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.74.22.22
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de máquinas e equipamentos para a indústria do plástico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.78
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de veículos motorizados - reboques e carrocerias"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.78.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de automóveis - camionetas e utilitários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.78.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de caminhões e ônibus"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.78.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de cabines - carrocerias e reboques para veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.78.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de peças e acessórios para veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.78.14.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de peças e acessórios para o sistema motor de veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.78.14.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de peças e acessórios para os sistemas de marcha e transmissão de veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.78.14.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de peças e acessórios para o sistema de freios de veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.78.14.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de peças e acessórios para o sistema de direção e suspensão de veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.78.14.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de material elétrico e eletrônico para veículos automotores - exceto baterias"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.78.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de recondicionamento e recuperação de motores para veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.82
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de outros equipamentos de transporte - exceto veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.82.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de embarcações ou estruturas flutuantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.82.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de veículos ferroviários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.82.06.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de locomotivas - vagões e outros materiais rodantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.82.06.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de peças e acessórios para veículos ferroviários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.82.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de aeronaves e peças"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.82.10.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de aeronaves"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.82.10.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de turbinas - motores e outros componentes e peças para aeronaves"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.82.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de veículos militares de combate"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.82.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de motocicletas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.82.22
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de bicicletas e triciclos não motorizados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.86
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de móveis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.86.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de móveis com predominância de madeira"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.86.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de móveis com predominância de metal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.86.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de móveis de outros materiais - exceto madeira e metal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.86.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de colchões"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.90
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades de fabricação de produtos diversos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.90.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para a lapidação de gemas e unidade de fabricação de artefatos de ourivesaria e joalheria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.90.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de bijuterias e artefatos semelhantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.90.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de instrumentos musicais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.90.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de artefatos para pesca e esporte"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.90.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de brinquedos e jogos recreativos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.90.22
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de instrumentos e materiais para uso médico e odontológico e de artigos ópticos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.90.26
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de escovas - pincéis e vassouras"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.90.30
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade de fabricação de equipamentos e acessórios para segurança e proteção pessoal e profissional"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.94
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidades para manutenção - reparação de máquinas e equipamentos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.94.02
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para manutenção e reparação de tanques - reservatórios metálicos e caldeiras - exceto para veículos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.94.06
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para manutenção e reparação de equipamentos eletrônicos e ópticos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.94.10
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para manutenção e reparação de máquinas e equipamentos elétricos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.94.14
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para manutenção e reparação de máquinas e equipamentos da indústria mecânica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.94.18
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para manutenção e reparação de veículos ferroviários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.94.22
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para manutenção e reparação de aeronaves"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.94.26
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para manutenção e reparação de embarcações"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.94.30
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para manutenção e reparação de equipamentos e produtos não especificados anteriormente"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.94.34
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para manutenção e reparação de máquinas e equipamentos industriais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.94.38
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para manutenção e reparação de móveis de qualquer material"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.14.94.42
        classe: NBR.U.Industria.de.Transformação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Industrial de Transformação"
          descrição: "Unidade para manutenção e reparação de equipamentos não especificados anteriormente"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Unidades para saneamento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.02
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Estações de tratamento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.02.02
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Estação de coleta de rejeitos e reciclagem"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.02.06
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Estação de tratamento de esgoto"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.02.10
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Estação de coleta de rejeites e reciclagem"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.02.14
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Estação de tratamento de resíduos industriais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.02.18
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Estação de separação de água"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.02.22
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Estações de bombeamento de esgoto"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.02.26
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Estação de coleta e armazenagem de resíduos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.06
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Aterros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.06.02
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Aterro de resíduos perigosos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.06.06
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Aterro sanitário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.06.10
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Centro de processamento de recicláveis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.10
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Unidades de apoio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.10.02
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Fossa séptica e campo de drenagem"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.10.06
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Lagoa séptica e bacia de ajuste"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.10.10
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Unidade para a armazenagem de resíduos especiais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.10.14
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Unidade para o manuseio de resíduos animais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.10.18
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Unidade para o processamento de resíduos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.10.22
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Unidade para a recuperação de resíduos especiais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.18.10.26
        classe: NBR.U.Saneamento
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saneamento"
          descrição: "Unidade incineradora"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Unidades para produção - armazenamento e distribuição de eletricidade e gás"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.02
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Usinas de produção de energia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.02.02
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Usina de geração de energia nuclear"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.02.06
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Usina de geração de energia eólica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.02.10
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Usina de geração de energia solar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.02.14
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Usina hidrelétrica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.02.18
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Usina de geração geotérmica de energia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.02.22
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Usina de geração de energia via gás"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.02.26
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Usina de geração de energia via carvão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.02.30
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Usina de geração de energia via óleo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.02.34
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Usina termelétrica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.02.38
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Unidade de reserva de energia de emergência"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.06
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Unidades da malha de distribuição de energia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.06.02
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Subestação elétrica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.06.06
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Estação de comutação elétrica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.06.10
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Transformador elétrico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.06.14
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Estação de bombeamento de gás natural"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.06.18
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Estação de bombeamento genérica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.10
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Instalações de armazenamento de energia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.10.02
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Depósito de combustível líquido"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.10.06
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Depósito de combustível sólido"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.10.10
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Depósito de gás combustível"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.10.14
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Depósito de eletricidade"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.10.18
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Tanque de armazenamento de líquidos diversos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.14
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Unidades de distribuição de energia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.14.02
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Túnel de energia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.14.06
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Duto de energia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.14.10
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Linha de tubulação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.14.14
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Linha de energia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.14.18
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Túnel de vapor"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.14.22
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Gasoduto"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.18
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Unidades de produção de gases para aquecimento e refrigeração"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.18.02
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Unidade de produção de gás para aquecimento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.18.06
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Unidade de armazenamento de gás para aquecimento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.18.10
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Unidade de produção de gases para refrigeração e ar condicionado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.22.18.14
        classe: NBR.U.Setor.Elétrico
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Setor Elétrico"
          descrição: "Unidade de armazenamento gases para refrigeração e ar-condicionado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Unidades para habitação - escritórios e comércio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.02
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Residências unifamiliares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.02.02
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Casa isolada"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.02.06
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Casa geminada"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.02.10
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Sobrado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.02.14
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Bangaló"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.02.18
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edícula"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.02.22
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Loft"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.02.26
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Mansão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.02.30
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Quitinete"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.02.34
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Estúdio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.02.38
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Ffat"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.02.42
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Apartamento-padrão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.02.46
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Apartamento dúpiex"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.02.50
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Apartamento tríplex"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.06
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Residências multifamiliares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.06.02
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Residência multifamiliar simples"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.06.06
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Residência multifamiliar complexa"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.10
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifícios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.10.02
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício residencial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.10.06
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício comercial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.14
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edificações para escritórios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.14.02
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício aaa"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.14.06
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício aa"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.14.10
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício a"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.14.14
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício bbb"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.14.18
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício bb"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.14.22
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício b"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.14.26
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício c"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.18
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifícios de uso misto"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.18.02
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício de uso residencial e comercial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.18.06
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício de uso residencial e de serviços"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.18.10
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício de uso residencial - comercial e de serviços"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.18.14
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício de uso comercial e de serviços"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.18.18
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício de uso industrial e comercial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.18.22
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício de uso industrial e de serviços"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.18.26
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edifício de uso industrial - comercial e de serviços"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.22
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Edificações de uso comerciai misto"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.22.02
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Shopping center"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.22.10
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Centro comercial anexo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.22.14
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Comércio de rua"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.22.18
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Centro comercial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.26
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Condomínios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.26.02
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Condomínio residencial horizontal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.26.06
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Condomínio residencial vertical"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.26.26.10
        classe: NBR.U.Habitação.e.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Habitação e Comercial"
          descrição: "Condomínio industrial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Unidades para infraestrutura"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.02
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Unidades para circulação de pedestres"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.02.02
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Acesso para pedestres"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.02.06
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Calçada"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.02.10
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Calçadão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.02.14
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Praça"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.02.18
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Largo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.06
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Unidades para o assentamento de construções"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.06.02
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Quarteirão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Unidades da infraestrutura rodoviária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Unidade de movimentação rodoviária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.02
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Acesso para veículos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.06
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Viela"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.10
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Beco"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.14
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Cul-de-sac"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.18
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Ciclovia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.22
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Via compartilhada"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.26
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Via local"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.30
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Via coletora"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.34
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Via arterial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.38
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Via de trânsito rápido"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.42
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Estrada"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.46
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Rodovia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.50
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Acesso"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.54
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Marginal viária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.58
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Interligação viária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.02.62
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Dispositivo viário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.06
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Unidade de controle de tráfego rodoviário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.06.02
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Praça de pedágio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.06.06
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Posto de pesagem para veículos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.06.10
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Posto policial rodoviário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.06.14
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Posto de controle fiscal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.06.18
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Posto de controle sanitário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.06.22
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Posto de apoio ao usuário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.06.26
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Centro de controle operacional - CCO"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.10
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Passagem e travessia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.10.02
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Passagem para pedestres"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.10.06
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Passagem para bicicletas e outros veículos não motorizados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.10.10
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Passagem para pedestres - bicicletas e outros veículos não motorizados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.10.14
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Travessia de fauna"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.10.10.18
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Travessia de gado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.14
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Unidades da infraestrutura ferroviária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.14.02
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Via de carga pesada"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.14.06
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Via de carga leve"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.14.10
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Via para alta velocidade"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.14.14
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Via para monotrilho"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.14.18
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Via para levitação magnética"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.18
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Obras-de-arte"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.18.02
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Obras-de-arte especiais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.18.02.02
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Ponte"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.18.02.06
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Viaduto"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.18.02.10
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Túnel"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.18.02.14
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Contenção"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.18.02.18
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Aterro estaqueado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.18.02.22
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Passarela"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.18.06
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Obras de arte correntes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.18.06.02
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Bueiro"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.18.06.06
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Galeria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.22
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Obras de terraplanagem"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.22.02
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Corte para infraestrutura viária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.30.22.06
        classe: NBR.U.Infraestrutura
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Infraestrutura"
          descrição: "Aterro para infraestrutura viária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidades comerciais - de varejo e serviços"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidades para o comércio e reparação de veículos automotores e motocicletas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio de veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.02.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio a varejo de automóveis - camionetas e utilitários novos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.02.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio a varejo de automóveis - camionetas e utilitários usados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.02.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio por atacado de automóveis - camionetas e utilitários novos e usados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.02.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio por atacado de caminhões novos e usados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.02.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio por atacado de reboques e semirreboques novos e usados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.02.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio por atacado de ônibus e microônibus novos e usados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.02.26
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio sob consignação de veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para a manutenção e reparação de veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.06.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade de manutenção e reparação rnecânlca de veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.06.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade de lanternagem ou funilaria e pintura de veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.06.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade de manutenção e reparação elétrica de veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.06.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade de alinhamento e balanceamento de veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.06.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade de lavagem - lubrificação e polimento de veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.06.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade de borracharia para veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.06.26
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade de instalação - manutenção e reparação de acessórios para veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.06.30
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade de capotaria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio de peças e acessórios para veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.10.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio por atacado de peças e acessórios novos para veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.10.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio por atacado de pneumáticos e câmaras de ar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.10.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio a varejo de peças e acessórios novos para veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.10.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio a varejo de peças e acessórios usados para veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.10.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio a varejo de pneumáticos e câmaras de ar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio - manutenção e reparação de motocicletas - peças e acessórios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.14.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio por atacado de motocicletas e motonetas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.14.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio por atacado de peças e acessórios para motocicletas e motonetas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.14.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio a varejo de motocicletas e motonetas novas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.14.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio a varejo de motocicletas e motonetas usadas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.14.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio a varejo de peças e acessórios novos para motocicletas e motonetas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.14.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio sob consignação de motocicletas e motonetas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.02.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para a manutenção e reparação de motocicletas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidades para o comércio por atacado - exceto veículos automotores e motocicletas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio atacadista de matérias-primas agrícolas e animais vivos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.02.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de café em grão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.02.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de soja"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.02.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de animais vivos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.02.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de couros - lãs - peles e outros subprodutos não comestíveis de origem animal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.02.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de algodão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.02.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de fumo em folha não beneficiado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.02.26
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de cacau"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.02.30
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de sementes - flores - plantas e gramas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.02.34
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de sisal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.02.38
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de matérias-primas agrícolas com atividade de fracionamento e acondicionamento associada"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.02.42
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de alimentos para animais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio atacadista especializado em produtos alimentícios - bebidas e fumo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.06.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de leite e laticínios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.06.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de cereais e leguminosas beneficiados - farinhas - amidos e féculas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.06.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de hortifrutigranjeiros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.06.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de carnes - produtos da carne e pescado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.06.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de bebidas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.06.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de produtos do fumo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.06.26
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de produtos alimentícios em geral"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio atacadista de produtos de consumo não alimentar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de tecidos - artefatos de tecidos e de armarinho"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de artigos do vestuário e acessórios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de calçados e artigos de viagem"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de produtos farmacêuticos para uso humano e veterinário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de instrumentos e materiais para uso médico - cirúrgico - ortopédico e odontológico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de cosméticos - produtos de perfumaria e de higiene pessoal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.26
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de artigos de escritório e de papelaria; livros - jornais e outras publicações"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.30
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de equipamentos elétricos de uso pessoal e doméstico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.34
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de aparelhos eletrônicos de uso pessoal e doméstico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.38
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de bicicletas - triciclos e outros veículos recreativos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.42
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de móveis e artigos de colchoaria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.46
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de artigos de tapeçaria; persianas e cortinas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.50
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de lustres - luminárias e abajures"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.54
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de filmes - cds - dvds - fitas e discos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.58
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de produtos de higiene - limpeza e conservação domiciliar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.10.62
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de joias - relógios e bijuterias - inclusive pedras preciosas e semipreciosas lapidadas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio atacadista de equipamentos e produtos de tecnologias de informação e comunicação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.14.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de computadores - periféricos e suprimentos de informática"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.14.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de componentes eletrônicos e equipamentos de telefonia e comunicação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio atacadista de máquinas - aparelhos e equipamentos - exceto de tecnologias de informação e comunicação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.18.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de máquinas - aparelhos e equipamentos para uso agropecuário; partes e peças"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.18.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de máquinas - equipamentos para terraplanagem - mineração e construção; partes e peças"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.18.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de máquinas e equipamentos para uso industrial; partes e peças"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.18.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de máquinas - aparelhos e equipamentos para uso odonto-médico-hospitalar; partes e peças"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.18.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de máquinas e equipamentos para uso comercial; partes e peças"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.18.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de máquinas - aparelhos e equipamentos não especificados anteriormente; partes e peças"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio atacadista de madeira - ferragens - ferramentas - material elétrico e material de construção"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.22.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de madeira e produtos derivados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.22.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de ferragens e ferramentas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.22.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de material elétrico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.22.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de cimento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.22.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de tintas - vernizes e similares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.22.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de mármores e granitos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.22.26
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de vidros - espelhos e vitrais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.22.30
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista especializado de materiais de construção não especificados anteriormente"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.22.34
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de materiais de construção em geral"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.26
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio atacadista especializado em outros produtos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.26.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de combustíveis sólidos - líquidos e gasosos - exceto gás natural e glp"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.26.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de gás liquefeito de petróleo (glp)"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.26.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de defensivos agrícolas - adubos - fertilizantes e corretivos do solo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.26.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de produtos químicos e petroquímicos - exceto agroquímicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.26.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de produtos siderúrgicos e metalúrgicos - exceto para construção"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.26.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de papel e papelão em bruto e de embalagens"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.26.26
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de resíduos e sucatas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.26.30
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de produtos da extração mineral - exceto combustíveis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.26.34
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de fios e fibras beneficiados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.26.x
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio atacadista não especializado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.26.02.x
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comercio atacadista de mercadorias em geral - com predominância de produtos alimentícios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.26.06.x
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de mercadorias em geral - com predominância de insuetos agropecuários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.06.26.10.x
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio atacadista de mercadorias em geral - sem predominância de alimentos ou de insumos agropecuários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidades para o comércio varejista"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio varejista não especializado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.02.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Hipermercado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.02.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Supermercado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.02.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Minimercado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.02.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Mercearia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.02.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Armazém"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.02.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Lojas de variedades - exceto lojas de departamentos ou magazines"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.02.26
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Lojas de departamentos ou magazines"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.02.30
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Lojas francas (duty free)"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio varejista de produtos alimentícios - bebidas e fumo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.06.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de produtos de padaria - Laticínio - doces - balas e semelhantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.06.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Açougue"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.06.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Peixaria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.06.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de bebidas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.06.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de hortifrutigranjeiros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.06.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Tabacaria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.06.26
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de mercadorias em lojas de conveniência"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de combustíveis para veículos automotores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de lubrificantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de material de construção"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.18.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de tintas e materiais para pintura"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.18.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de material elétrico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.18.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de vidros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.18.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de ferragens - madeira e materiais de construção"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio varejista de equipamentos de informática e comunicação; equipamentos e artigos de uso doméstico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.22.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista especializado de equipamentos e suprimentos de informática"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.22.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista especializado de equipamentos de telefonia e comunicação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.22.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista especializado de eletrodomésticos e equipamentos de audio e vídeo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.22.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista especializado de móveis - colchoaria e artigos de iluminação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.22.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista especializado de tecidos e artigos de cama - mesa e banho"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.22.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista especializado de instrumentos musicais e acessórios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.22.26
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de artigos de tapeçaria - cortinas e persianas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.26
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio varejista de artigos culturais - recreativos e esportivos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.26.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de livros - jornais - revistas e papelaria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.26.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de discos - cds - dvds e fitas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.26.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de artigos recreativos e esportivos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.30
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para o comércio varejista de produtos farmacêuticos - perfumaria e cosméticos e artigos médicos - ópticos e ortopédicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.30.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de produtos farmacêuticos - sem manipulação de fórmulas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.30.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de produtos farmacêuticos - com manipulação de fórmulas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.30.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de produtos farmacêuticos homeopáticos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.30.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de medicamentos veterinários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.30.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de cosméticos - produtos de perfumaria e de higiene pessoal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.30.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de artigos médicos e ortopédicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.30.26
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de artigos de óptica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Unidade para ❑ comércio varejista de produtos novos não especificados anteriormente e de produtos usados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.02
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de artigos do vestuário e acessórios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.06
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de calçados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.10
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de artigos de viagem"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.14
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de artigos de joalheria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.18
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de artigos de relojoaria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.22
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de gás liquefeito de petróleo (GLP)"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.26
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de antiguidades"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.30
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de outros artigos usados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.34
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de outros produtos novos não especificados anteriormente"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.38
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de suvenires - bijuterias e artesanatos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.42
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de plantas e flores naturais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.46
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de objetos de arte"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.50
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de animais vivos e de artigos e alimentos para animais de estimação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.54
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de produtos saneantes domissanitários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.58
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de fogos de artifício e artigos pirotécnicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.62
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de equipamentos para escritório"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.66
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de artigos fotográficos e para filmagem"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.34.10.34.70
        classe: NBR.U.Comercial
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comercial"
          descrição: "Comércio varejista de armas e munições"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidades para transportes - armazenagem e correio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidades para o transporte terrestre"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal ferroviário e metroferroviário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.02.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal ferroviário de carga"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.02.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal metroferroviário de passageiros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal rodoviário de passageiros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.06.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal rodoviário coletivo de passageiros - com itinerário fixo - municipal e em região metropolitana"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.06.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal rodoviário coletivo de passageiros - com itinerário fixo - intermunicipal - interestadual e internacional"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.06.10
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Abrigo de transporte coletivo de passageiros - com itinerário fixo - municipal e em região metropolitana"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.06.22
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal rodoviário coletivo de passageiros - sob regime de fretamento - e outros transportes rodoviários não especificados anteriormente"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.10
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal rodoviário de carga"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.10.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal rodoviário de carga - exceto produtos perigosos e mudanças - municipal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.10.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal rodoviário de carga - exceto produtos perigosos e mudanças - intermunicipal - interestadual e internacional"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.10.10
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal rodoviário de produtos perigosos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.14
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Transporte dutoviário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.14.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade de transporte por tubulações"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.14.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade de bombeamento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.02.18
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal de trens turísticos - teleféricos e similares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidades para o transporte aquaviário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.06.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal marítimo de cabotagem"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.06.02.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal marítimo de cabotagem - carga"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.06.02.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal marítimo de cabotagem - passageiros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.06.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal marítimo de longo curso"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.06.06.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal marítimo de longo curso - carga"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.06.06.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal marítimo de longo curso - passageiros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.06.10
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal para navegação interior"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.06.10.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal para navegação interior de carga"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.06.10.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal para navegação interior de passageiros em linhas regulares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.06.14
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal para navegação de apoio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.06.18
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal para navegação de travessia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.06.22
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal aquaviário para passeios turísticos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.10
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidades para o transporte aéreo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.10.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal para transporte aéreo de passageiros regular"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.10.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal para transporte aéreo de passageiros não regular"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.10.10
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal para transporte aéreo de carga"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.10.14
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Terminal para transporte espacial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.10.18
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Pista de pouso"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.10.22
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Pista de taxiamento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.10.26
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Pátio de aeronaves"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidades para armazenamento e atividades auxiliares dos transportes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade para armazenamento - carga e descarga"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.02.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade para armazenamento de alimentos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.02.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade para armazenamento de produtos agrícolas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.02.10
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Silo graneleiro"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.02.14
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Elevador de grãos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.02.18
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade para armazenamento de produtos de consumo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.02.22
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade para armazenamento de peças"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.02.26
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade para armazenamento de equipamentos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.02.30
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade para armazenamento de matéria prima"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.02.34
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Guarda-móveis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade auxiliares dos transportes terrestres"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.06.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Estacionamento de motocicletas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.06.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Estacionamento de automóveis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.06.10
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Estacionamento de caminhões"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.06.14
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Estacionamento de bicicletas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.06.18
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Estacionamento de veículos movidos à tração animal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.10
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade auxiliares dos transportes aquaviários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.10.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Sede da administração da infraestrutura portuária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.10.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Sede da administração de terminais aquaviários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.10.10
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade de agenciamento marítimo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.14
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade de auxiliares dos transportes aéreos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.14.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade de operação dos aeroportos e campos de aterrissagem"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.18
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidades relacionadas à organização do transporte de carga"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.18.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade de comissaria de despachos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.18.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade de despachantes aduaneiros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.18.10
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade de agenciamento de cargas - exceto para o transporte marítimo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.18.14
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade de organização logística do transporte de carga"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.14.18.18
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade de operação de transporte multimodal - otm"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.18
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidades para correio e outras atividades de entrega"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.18.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Agência de correio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.18.02.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Agência do correio nacional"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.18.02.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Agência de franqueadas e permissionárias do correio nacional"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.18.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade de serviço de malote e de entrega"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.18.06.02
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade de serviços de malote não realizados pelo correio nacional"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.38.18.06.06
        classe: NBR.U.Logística.Transporte.Corréio
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Logística de Transporte ou Corréio"
          descrição: "Unidade de serviços de entrega rápida"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Unidades para alojamento e alimentação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.02
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Unidades para alojamento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.02.02
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Hotel"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.02.06
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Pousada"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.02.10
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Apart-hotel"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.02.14
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Motel"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.02.18
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Albergues - exceto assistenciais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.02.22
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Campings"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.02.26
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Pensões (alojamento)"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Unidades para alimentação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.02
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Restaurante e similares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.02.02
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Cantina - serviço de alimentação privativo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.06
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Bar e outros estabelecimentos especializados em servir bebidas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.06.02
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Bar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.06.06
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Taverna"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.06.10
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Microcervejaria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.10
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Lanchonete - casa de chá - de sucos e similares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.10.02
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Lanchonete"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.10.06
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Fast-food"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.10.10
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Pastelaria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.10.14
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Sorveteria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.10.18
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Casa de chá"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.10.22
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Casa de suco"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.14
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Serviços de catering - bufê e outros serviços de comida preparada"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.14.02
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Unidade de produção de alimentos preparados preponderantemente para empresas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.14.06
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Unidade de alimentos preparados preponderantemente para consumo domiciliar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.42.06.14.10
        classe: NBR.U.Turismo.Lazer
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Turismo e Lazer"
          descrição: "Bufê para eventos e recepções"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidades para serviços de informação e comunicação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.02
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Editoras e estúdios de design gráfico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.02.02
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Editora de livros - jornais - revistas e outras atividades de edição"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.02.02.02
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Editora de livros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.02.02.06
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Editora de jornais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.02.02.10
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Editora de revistas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.02.02.14
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Editora de cadastros - listas e outros produtos gráficos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.02.06
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Estúdio de design gráfico para a produção e edição de livros - jornais - revistas e outras publicações"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.02.06.02
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Estúdio de design gráfico para a produção e edição de livros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.02.06.06
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Estúdio de design gráfico para a produção e edição de jornais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.02.06.10
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Estúdio de design gráfico para a produção e edição de revistas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.02.06.14
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Estúdio de design gráfico para a produção e edição de cadastros - listas e outros produtos gráficos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.06
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidades cinematográficas - produção de vídeos e de programas de televisão; gravação de som e edição de música"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.06.02
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade cinematográficas - produção de vídeos e de programas de televisão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.06.02.02
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Estúdio cinematográficos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.06.02.06
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Estúdio de filmes para publicidade"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.06.06
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade de pós-produção cinematográfica - de vídeos e de programas de televisão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.06.06.02
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Estúdio de dublagem"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.06.06.06
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Estúdio de mixagem sonora em produção audiovisual"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.06.10
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade de distribuição cinematográfica - de vídeo e de programas de televisão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.06.14
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade de exibição cinematográfica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.06.18
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Estúdio de gravação de som e de edição de música"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.10
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidades para rádio e de televisão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.10.02
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Estúdio de rádio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.10.06
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Estúdio de televisão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.14
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidades para telecomunicações"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.14.02
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade para transmissão de telecomunicações por fio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.14.06
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade para transmissão de telecomunicações sem fio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.14.10
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade para transmissão de telecomunicações por satélite"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.14.14
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade para transmissão de operadoras de televisão por assinatura"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.14.18
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade para provedores de acesso às redes de comunicações"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.14.22
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade para provedores de voz sobre protocolo Internet - voip"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.18
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidades de prestação de serviços de tecnologia da informação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.18.02
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade para desenvolvimento de programas de computador sob encomenda"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.18.06
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade para desenvolvimento de web design"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.18.10
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade para desenvolvimento e licenciamento de programas de computador customizáveis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.18.14
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade para consultoria em tecnologia da informação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.18.18
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade para suporte técnico - manutenção e outros serviços em tecnologia da informação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.22
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidades de prestação de serviços de gestão e hospedagem de informações"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.22.02
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Unidade de tratamento de dados - provedores de serviços de aplicação e serviços de hospedagem na Internet"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.22.06
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Portal - provedor de conteúdo e outros serviços de informação na intemet"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.46.22.10
        classe: NBR.U.Comunicação
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Comunicação"
          descrição: "Agência de notícias"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Unidades financeiras - de seguros e serviços relacionados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Unidades para serviços financeiros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.02
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Banco comercial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.06
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Banco múltiplo - com carteira comercial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.10
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Caixa econômica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.14
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Crédito cooperativo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.14.02
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Banco cooperativo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.14.06
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Cooperativa central de crédito"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.14.10
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Cooperativa de crédito mútuo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.14.14
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Cooperativa de crédito rural"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.18
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Banco múltiplo - sem carteira comercial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.22
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Banco de investimento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.26
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Banco de desenvolvimento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.30
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Agência de fomento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.34
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Empresa de crédito imobiliário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.34.02
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Sociedade de crédito imobiliário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.34.06
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Associação de poupança e empréstimo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.34.10
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Companhia hipotecária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.38
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Financeira de crédito - financiamento e investimento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.42
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Financeira de crédito ao microempreendedor"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.46
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Banco de câmbio e outras instituições de intermediação não monetária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.50
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Empresa de arrendamento mercantil"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.54
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Sociedade de capitalização"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.58
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Empresa de sociedade de participação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.58.02
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Holding de instituições financeiras"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.58.06
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Holding de instituições não financeiras"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.58.10
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Sociedade de participação - exceto holdings"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.62
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Fundo de investimento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.66
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Sociedade de fomento mercantil - factoring"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.70
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Seguradora de créditos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.02.74
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Administradora de consórcios para aquisição de bens e direitos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.06
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Unidades de seguros - resseguros - previdência complementar e planos de saúde"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.06.02
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Companhia de seguros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.06.14
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Companhia de resseguros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.06.18
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Empresa de previdência complementar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.06.22
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Companhia de planos de saúde"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Unidades auxiliares dos serviços financeiros - seguros - previdência complementar e planos de saúde"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.02
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Administradora de bolsas e mercados de balcão organizados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.02.02
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Bolsa de valores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.02.06
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Bolsa de mercadorias"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.02.10
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Bolsa de mercadorias e futuros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.02.14
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Administradora de mercados de balcão organizados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.06
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Corretora de títulos - valores mobiliários e mercadorias"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.06.02
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Corretora de títulos e valores mobiliários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.06.06
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Distribuidora de títulos e valores mobiliários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.06.10
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Corretora de câmbio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.06.14
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Corretora de contratos de mercadorias"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.06.18
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Agência de investimentos em aplicações financeiras"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.10
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Administradora de cartões de crédito"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.14
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Unidade auxiliar dos serviços financeiros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.14.02
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Empresa de liquidação e custódia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.14.06
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Correspondente de instituições financeiras"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.14.10
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Escritório de representações de bancos estrangeiros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.14.18
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Operadora de cartões de débito"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.18
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Unidade auxiliar dos seguros - da previdência complementar e dos planos de saúde"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.18.02
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Escritório de peritos e avaliadores de seguros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.18.06
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Escritório de auditoria e consultoria atuarial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.22
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Corretora e agência de seguros - de planos de previdência complementar e de saúde"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.50.10.26
        classe: NBR.U.Atividade.Financeira
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Financeira"
          descrição: "Administradora de fundos por contrato ou comissão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.54
        classe: NBR.U.Atividade.Imobiliária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Imobiliária"
          descrição: "Unidades para atividades imobiliárias"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.54.02
        classe: NBR.U.Atividade.Imobiliária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Imobiliária"
          descrição: "Unidades para atividades imobiliárias por contrato ou comissão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.54.02.02
        classe: NBR.U.Atividade.Imobiliária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Imobiliária"
          descrição: "Imobiliária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.54.02.06
        classe: NBR.U.Atividade.Imobiliária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Imobiliária"
          descrição: "Loteadora"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.54.02.10
        classe: NBR.U.Atividade.Imobiliária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Imobiliária"
          descrição: "Urbanizadora"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.54.06
        classe: NBR.U.Atividade.Imobiliária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Imobiliária"
          descrição: "Unidades para gestão e administração da propriedade imobiliária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.54.06.02
        classe: NBR.U.Atividade.Imobiliária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Imobiliária"
          descrição: "Escritório de gestão da propriedade imobiliária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.54.06.06
        classe: NBR.U.Atividade.Imobiliária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Imobiliária"
          descrição: "Escritório de administração da propriedade imobiliária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.54.06.10
        classe: NBR.U.Atividade.Imobiliária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Imobiliária"
          descrição: "Escritório de gestão de condomínios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.54.06.14
        classe: NBR.U.Atividade.Imobiliária
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Imobiliária"
          descrição: "Escritório de administração de condomínios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidades para atividades profissionais - científicas e técnicas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.02
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Instalações jurídicas e contábeis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.02.02
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de advocacia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.02.06
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de contabilidade"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.02.10
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de auditoria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.02.14
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de consultoria tributária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.02.18
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de agência de propriedade industrial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.02.22
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Cartório"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.02.22.02
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Registro de imóveis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.02.22.06
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Registro natural de pessoas físicas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.06
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidades matrizes; unidade de consultoria de gestão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.06.02
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade-sede para administração"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.06.06
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade local para administração"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.06.10
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de consultoria de gestão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.10
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidades de arquitetura e engenharia; teste e análise técnica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.10.02
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de arquitetura"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.10.06
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de engenharia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.10.10
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de cartografia - topografia e geodésica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.10.14
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de estudos geológicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.10.18
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de desenho técnico para arquitetura e engenharia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.10.22
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de perícia técnica relacionado à segurança do trabalho"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.10.26
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de testes e análise técnica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidades para desenvolvimento científico e tecnológico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento experimental em ciências físicas e naturais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02.02
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de física"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02.06
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa de química"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02.10
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de engenharia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02.14
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa de computação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02.18
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa em nanotecnologia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02.22
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa de eletrônica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02.26
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa de engenharia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02.30
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa nuclear"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02.34
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa das ciências da vida"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02.38
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa biomédica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02.42
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa biométrica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02.46
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento agrário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02.50
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa de perícia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02.54
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa de materiais tóxicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.02.58
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa de contenção de resíduos tóxicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.06
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento experimental em ciências sociais e humanas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento da indústria de manufatura"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.02
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes e serviço técnico de avaliação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.06
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de fábrica de alimentos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.10
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de fábrica de bebidas e tabaco"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.14
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de fábrica de produtos têxteis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.18
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de fábrica de alimentos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.22
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de fábrica de produtos de madeira"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.26
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de fábrica de papel - celulose e papelão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.30
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de fábrica de produtos de petróleo e carvão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.34
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de fábrica de produtos químicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.38
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de fábrica de plástico e borracha"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.42
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de fábrica de produtos minerais não metálicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.46
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de metalurgia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.50
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de metal transformado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.54
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de armamentos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.58
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de explosivos - munições e tóxicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.62
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de fábrica de máquinas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.66
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de fábrica de componentes de propulsão (ou motores - turbinas e transmissão de energia)"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.70
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de fábrica de produtos eletrônicos e computacionais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.74
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de fábrica de eletrodomésticos - equipamentos eletrônicos e componentes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.78
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de fábrica de equipamentos de transporte"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.82
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de aeronaves"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.86
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes espaciais e de mísseis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.90
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de embarcações marinhas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.94
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de automóveis e tanques"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.14.10.98
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Unidade de pesquisa e desenvolvimento de testes de equipamentos submarinos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.18
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Agências de publicidade - vendas e pesquisa de mercado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.18.02
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Agência de publicidade"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.18.06
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Agência de espaços para publicidade externa"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.18.10
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Agência de criação de estandes para feiras e exposições"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.18.14
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Promotora de vendas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.18.18
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Agência de marketing direto"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.18.22
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Consultoria em publicidade"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.18.26
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Agência de pesquisa de mercado e pesquisas de opinião pública"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.22
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Outras unidades profissionais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.22.02
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de design de interiores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.22.06
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de design de produto"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.22.14
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de fotografia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.22.18
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Laboratório fotográfico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.22.22
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de serviços de filmagens de festas e eventos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.22.26
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de serviços de microfilmagem"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.22.30
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de serviços de tradução - interpretação e similares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.22.34
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Agência de escafandria e mergulho"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.22.38
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de serviços de agronomia e de consultoria às atividades agrícolas e pecuárias"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.22.42
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de intermediação e agenciamento de serviços e negócios em geral - exceto imobiliários"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.58.22.46
        classe: NBR.U.Atividade.Técnica.Científica
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Técnica ou Científica"
          descrição: "Escritório de agenciamento de profissionais para atividades esportivas - culturais e artísticas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Unidades para atividades administrativas e serviços complementares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Unidades para locação de ativas não imobiliários e gestão de ativos intangíveis não financeiros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.02
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locação de meios de transporte sem condutor"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.02.02
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de automóveis sem condutor"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.02.06
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de embarcações sem tripulação - exceto para fins recreativos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.02.10
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de aeronaves sem tripulação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.06
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locação de objetos pessoais e domésticos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.06.02
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de equipamentos recreativos e esportivos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.06.06
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de fitas de vídeo - dvds e similares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.06.10
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de objetos do vestuário - jóias e acessórios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.06.14
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de aparelhos de jogos eletrônicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.06.18
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de móveis - utensílios e aparelhos de uso doméstico e pessoal; instrumentos musicais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.06.22
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de material médico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.10
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locação de máquinas e equipamentos sem operador"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.10.02
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de máquinas e equipamentos agrícolas sem operador"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.10.06
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de máquinas e equipamentos para construção sem operador"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.10.10
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de andaimes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.10.14
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de máquinas e equipamentos para escritório"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.10.18
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de máquinas e equipamentos para extração de minérios e petróleo - sem operador"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.10.22
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de equipamentos científicos - médicos e hospitalares - sem operador"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.10.26
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Locadora de palcos - coberturas e outras estruturas de uso temporário - exceto andaimes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.02.14
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Escritório de gestão de ativos intangíveis não financeiros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.06
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Unidades de seleção - agenciamento e locação de mão de obra"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.06.02
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de seleção e agenciamento de mão de obra"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.06.06
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de locação de mão de obra temporária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.06.10
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de fornecimento e gestão de recursos humanos para terceiros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.10
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Agências de viagens - operador turístico - serviço de reservas e atividades relacionadas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.10.02
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Agência de viagens"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.10.06
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Operador turístico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.10.10
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Serviços de reservas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.14
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Unidades de segurança e investigação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.14.02
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de segurança pessoal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.14.06
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de segurança patrimonial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.14.10
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Escritório de investigação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.18
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Serviços para edifícios e atividades paisagísticas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.18.02
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Agência de limpeza de edifícios residenciais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.18.06
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Agência de limpeza de escritórios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.18.10
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de imunização e controle de pragas urbanas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.18.14
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de manutenção de parques e jardins"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.22
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresas de serviços de escritório - de apoio administrativo e outros serviços prestados principalmente às empresas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.22.02
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de serviços de escritório e apoio administrativo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.22.02.02
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de serviços combinados de escritório e apoio administrativo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.22.02.06
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Fotocópia - preparação de documentos e outros serviços especializados de apoio administrativo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.22.06
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de teleatendimento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.22.10
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de organização de eventos - exceto culturais e esportivos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.22.14
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de cobrança e informações cadastrais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.22.18
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de envasamento e empacotamento sob contrato"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.22.18.02
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de medição de consumo de energia elétrica - gás e água"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.22.18.8
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de emissão de vales-alimentação - vales-transporte e similares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.22.18.10
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de gravação de carimbos - exceto confecção"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.22.18.14
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Leiloeiro independente"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.22.18.18
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Empresa de levantamento de fundos sob contrato"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.22.18.22
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Casa lotérica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.62.22.18.26
        classe: NBR.U.Serviço.Complementar
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Serviços Complementares"
          descrição: "Sala de acesso à intemet"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidades da administração pública - defesa e seguridade social"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.02
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidades da administração do estado e da política econômica e social"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.02.02
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidade da administração pública em geral"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.02.06
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidade de agência reguladora de atividades de saúde - educação - serviços culturais ou outros serviços sociais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.02.10
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidade de agência reguladora de atividades econômicas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.06
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidades de serviços coletivos prestados pela administração pública"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.10
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidades de relações exteriores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.14
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidades do legislativo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.14.02
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Câmara de deputados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.14.06
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Câmara municipal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.18
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidades de justiça"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.18.02
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Tribunal de justiça"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.18.06
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Tribunal de contas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.18.10
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Fórum de justiça"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.22
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidades de segurança e ordem pública"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.22.02
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Corpo de bombeiros"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.22.06
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Delegacia de polícia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.22.10
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de encaminhamento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.22.14
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de detenção"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.22.18
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de detenção provisória"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.22.22
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de detenção de imigrantes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.22.26
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de detenção juvenil"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.22.30
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Prisão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.22.34
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Presídio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.26
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidades da defesa civil"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.30
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidades da seguridade social obrigatória"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.30.02
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Abrigo público para pessoas em situação de rua"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.30.02.02
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Dormitório masculino ou feminino"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.30.02.06
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Dormitório misto"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.30.06
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidade de apoio a desabrigados em desastres"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.30.10
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Banheiro público/ducha"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.30.14
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de jovens"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.30.18
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Orfanato"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.30.22
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Lar adotivo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.30.26
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Apartamento de estudante"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.30.30
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Casa de fraternidade"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidades de defesa"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.02
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de forças armadas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.06
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de comando militar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.06.02
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Escritório de comando militar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.10
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidade de bases militares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.10.02
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Campo militar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.10.06
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Instalação para apoio operacional militar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.10.10
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Vestiário militar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.10.14
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Prédio-apoio do comércio militar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.10.18
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Armazém do comércio militar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.14
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Unidade de centro de treinamento militar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.14.02
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de apoio para treinamento militar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.14.06
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Instalação para simulações"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.14.10
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Área de impacto - manobra e treinamento"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.14.14
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Estande de tiro"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.14.18
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Estande de tiro para armas pequenas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.14.22
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Estande de equipes e batalhões"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.14.26
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Estande de explosivos e chamas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.14.30
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Casamata"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.18
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de administração militar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.22
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de pesquisas militares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.26
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de entregas militares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.30
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de manutenção militar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.30.02
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de manutenção de armas e sobressalentes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.30.06
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de manutenção de mísseis guiados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.30.10
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de manutenção de munição - explosivos e tóxicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.30.14
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de manutenção de equipamentos e outros itens"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.66.34.30.18
        classe: NBR.U.Administração.Pública
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Administração Pública"
          descrição: "Centro de manutenção das instalações militares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Unidades educacionais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.02
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Unidades de educação infantil e ensino fundamental"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.02.02
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Escola de educação infantil - creche - jardim de infância e pré-escola"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.02.06
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Escola de ensino fundamental"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.06
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Unidades de ensino médio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.06.02
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Escola de ensino médio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.10
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Unidades de ensino superior"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.10.02
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Faculdade"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.10.06
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Faculdades integradas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.10.10
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Centro universitário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.10.14
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Universidade"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.14
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Unidades de ensino profissionalizante de nível técnico e tecnológico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.14.02
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Escola profissionalizante de nível técnico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.14.06
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Escola profissionalizante de nível tecnológico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.18
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Unidades de ensino complementar e continuado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.18.02
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Escola de esportes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.18.06
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Escola de dança"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.18.10
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Escola de artes cênicas - exceto dança"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.18.14
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Escola de música"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.18.18
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Escola de idiomas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.18.22
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Escola de formação de condutores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.18.26
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Escola de pilotagem"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.18.30
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Escola de informática"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.18.34
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Escola de desenvolvimento profissional e gerencial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.70.18.38
        classe: NBR.U.Educacional
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Educacional"
          descrição: "Escola preparatória para concursos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidades de saúde e serviços sociais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.02
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidades de atendimento hospitalar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.02.02
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Hospital para emergências gerais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.02.06
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Hospital pequeno de tratamento básico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.02.10
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade independente para casos críticos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.02.14
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade independente para tratamento urgente"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.02.18
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Hospital livre para tratamento de câncer"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.02.22
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Hospital de reabilitação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.02.26
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Maternidade"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.02.30
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Pronto-socorro gerai"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.02.34
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Pronto-socorro ortopédico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.02.38
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Pronto-socorro oftalmológico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.06
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidades de atenção ambulatorial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.06.02
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade médica ambulatorial com recursos para realização de procedimentos cirúrgicos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.06.06
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade médica ambulatorial com recursos para realização de exames complementares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.06.10
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade médica ambulatorial restrita a consultas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.06.14
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade odontológica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.06.18
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de vacinação e imunização humana"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.06.22
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de reprodução humana assistida"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.06.26
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidades de serviços de complementação diagnóstica e terapêutica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.10
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Laboratórios de anatomia patológica e citológica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.10.02
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Laboratório clínico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.10.06
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de diálise e nefrologia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.10.10
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de tomografia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.10.14
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de diagnóstico por imagem com uso de radiação ionizante - exceto tomografia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.10.18
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de ressonância magnética"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.10.22
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de diagnóstico por imagem sem uso de radiação ionizante - exceto ressonância magnética"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.10.26
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de diagnóstico por registro gráfico - ecg - eeg e outros exames análogos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.10.30
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de diagnóstico por métodos ópticos - endoscopia e outros exames análogos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.10.34
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de quimioterapia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.10.38
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de radioterapia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.10.42
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de hemoterapia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.10.46
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de litotripsia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.10.50
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de bancos de células e tecidos humanos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.14
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Consultórios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.14.02
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Consultório médico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.14.06
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Consultório de profissionais da nutrição"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.14.10
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Consultório de psicologia e psicanálise"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.14.14
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Consultório de fisioterapia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.14.18
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Consultório de terapia ocupacional"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.14.22
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Consultório de fonoaudiologia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.14.26
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Consultório de terapia de nutrição enteral e parenteral"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.14.30
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Consultório de acupuntura"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.14.34
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Consultório de podologia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.18
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidades de atenção à saúde humana não especificadas anteriormente"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.18.02
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de práticas integrativas e complementares em saúde humana"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.18.06
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Banco de leite humano"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.22
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidades de assistência a idosos - deficientes físicos - imunodeprimidos e convalescentes prestadas em residências coletivas e particulares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.22.02
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Clínica e residência geriátrica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.22.06
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Instituição de longa permanência para idosos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.22.10
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de assistência a deficientes físicos - imunodeprimidos e convalescentes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.22.14
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Centro de apoio a pacientes com câncer e com aids"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.26
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidades de assistência psicossocial e social"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.26.02
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Unidade de assistência psicossocial e à saúde a portadores de distúrbios psíquicos - deficiência mental e dependência química"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.26.06
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Orfanato"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.26.10
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Albergue assistencial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.74.26.14
        classe: NBR.U.Saúde.e.Serviço.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Saúde e Serviço Social"
          descrição: "Centro de assistência social"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Unidades para atividades artísticas - culturais - esportivas e recreativas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.02
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Escritórios e ateliês de artes cênicas - espetáculos e atividades complementares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.02.02
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Escritório para a gestão de espaços para artes cênicas - espetáculos e outras atividades artísticas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.02.06
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Escritório de produção teatral"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.02.10
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Escritório de produção musical"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.02.14
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Escritório de produção de espetáculos de dança"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.02.18
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Escritório produção de espetáculos circenses - de marionetes e similares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.02.22
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Escritório de produção de espetáculos de rodeios - vaquejadas e similares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.02.26
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Escritório de produção de sonorização e de iluminação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.02.30
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Escritório de produção de sonorização e de iluminação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.02.34
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Ateliê de artistas plásticos - jornalistas independentes ou escritores"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.02.38
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Ateliê de restauração de obras de arte"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.06
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Espaços de exibição da produção de artes cênicas - espetáculos e atividades complementares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.06.02
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Auditório"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.06.06
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Teatro"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.06.10
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Cinema"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.06.14
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Concha acústica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.06.18
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Circo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.06.22
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Arena para rodeio - vaquejada ou similar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.06.26
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Galeria de arte"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.10
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Bibliotecas e arquivos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.10.02
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Biblioteca geral"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.10.06
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Biblioteca infantil"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.10.10
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Biblioteca audiovisual"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.10.14
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Biblioteca acadêmica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.10.18
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Arquivo histórico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.14
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Museus e centros de ciências"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.14.02
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Museu de arte"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.14.06
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Museu de história"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.14.10
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Museu de ciência e tecnologia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.14.14
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Museu para crianças"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.14.18
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Centro de ciências"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.14.22
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Planetário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.14.26
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Observatório"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.18
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Unidades de observação da natureza"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.18.02
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Parque ecológico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.18.06
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Jardim botânico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.18.10
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Horto florestal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.18.14
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Parque zoológico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.22
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Monumentos e memoriais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.22.02
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Histórico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.22.06
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Religioso"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.22.10
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Arquitetônico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.26
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Casas de apostas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.26.02
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Bingo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.26.06
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Corrida da cavalos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Unidades para atividades esportivas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.02
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Ginásio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.02.02
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Ginásio de tênis"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.02.06
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Ginásio de squash"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.02.10
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Ginásio de raquetebol"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.02.14
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Ginásio de basquete"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.02.18
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Ginásio de futebol americano"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.02.22
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Ginásio de futebol de salão"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.02.26
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Ginásio de beisebol ou softbol"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.02.30
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Ginásio de vôlei"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.02.34
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Ginásio poliesporkivo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.06
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Campo e estádio"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.06.02
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Campo de golfe"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.06.06
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Campo pitch and putt"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.06.22
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Campo de minigolfe"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.06.10
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Estádio de futebol americano"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.06.14
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Estádio de futebol"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.06.18
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Estádio de beisebol ou softbol"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.10
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Centro - salão e clube"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.10.02
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Centro de recreação aquática"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.10.06
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Centro de treinamento esportivo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.10.10
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Centro de recreação atlética"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.10.14
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Centro de recreação não atlética"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.10.18
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Centro de recreação multiuso"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.10.22
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Centro de mergulho"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.10.26
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Salão de bilhar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.10.30
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Salão de jogos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.10.34
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Clube de oficiais militares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.10.38
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Clube e centro de convivência militar"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.10.42
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Clube de recreação esporte e lazer"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.10.46
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Clube de tiro ao alvo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.10.50
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Clube de golfe"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.14
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Academia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.14.02
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Academia de musculação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.14.06
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Academia de artes marciais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.14.10
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Academia de boxe"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.14.14
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Academia de ginástica"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.18
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Unidade de produção e promoção de eventos esportivos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.18.02
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Escritório de produção de eventos esportivos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.18.06
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Escritório de promoção de eventos esportivos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.22
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Unidade de recreação e lazer"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.22.02
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Área de recreação infantil"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.22.06
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Área de recreação multiuso"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.22.10
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Parque de diversões e parque temático"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.22.14
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Discoteca - danceteria - salão de dança e similares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.22.18
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Salão de boliche"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.22.22
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Salão de jogos de sinuca - bilhar e similares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.78.30.22.26
        classe: NBR.U.Arte.Cultura.e.Esportes
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Arte, Cultura e Esportes"
          descrição: "Salão de jogos eletrônicos recreativos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Unidades de organizações associativas - prestação de serviços - manutenção e cuidados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.02
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Sindicatos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.02.02
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Sede do sindicato"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.06
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Associações"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.06.02
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Sede da associação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.10
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Conselhos de classe"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.10.02
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Sede do conselho de classe"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.14
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Unidades de agremiações políticas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.14.02
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Sede de partido político"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.18
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Unidades religiosas e espirituais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.18.02
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Centro religioso"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.18.06
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Centro de educação religiosa"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.18.10
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Monumento ou ícone religioso"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.18.14
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Local de peregrinação religiosa"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.18.18
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Retiro religioso"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.18.22
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Retiro espiritual"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.22
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Oficinas para reparação e manutenção de equipamentos de informática e comunicação e de objetos pessoais e domésticos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.22.02
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Oficina de reparação e manutenção de computadores e de equipamentos periféricos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.22.06
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Oficina de reparação e manutenção de equipamentos de comunicação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.22.10
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Oficina de reparação e manutenção de objetos e equipamentos pessoais e domésticos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.22.14
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Oficina de reparação e manutenção de equipamentos eletroeletrônicos de uso pessoal e doméstico"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.22.18
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Oficina de reparação de calçados - bolsas e artigos de viagem"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.22.22
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Chaveiro"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.22.26
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Oficina de reparação de relógios"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.22.30
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Oficina de reparação de bicicletas - triciclos e outros veículos não motorizados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.22.34
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Oficina de reparação de artigos do mobiliário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.26
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Unidades de atenção e cuidados pessoais"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.26.02
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Lavanderia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.26.06
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Tinturaria"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.26.10
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Toalheiro"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.26.14
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Salão de cabeleireiro - manicure e pedicure"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.26.18
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Estúdio de tatuagem e colocação de piercing"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.26.22
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Sauna e banhos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.26.26
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Unidade de exploração de máquinas de serviços pessoais acionadas por moeda"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.26.30
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Agência matrimonial"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.30
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Unidades de atenção e cuidados a animais domésticos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.30.02
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Alojamento de animais domésticos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.30.06
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Higiene e embelezamento de animais domésticos"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.34
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Unidades funerárias e serviços relacionados"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.34.02
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Necropsia"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.34.06
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Unidade de somatoconservaçáo"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.34.10
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Funerária"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.34.14
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Velório"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.34.18
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Crematório"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.34.22
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Cemitério"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.34.22.02
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Cemitério horizontal"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.82.34.22.06
        classe: NBR.U.Organização.Social
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Organização Social"
          descrição: "Cemitério vertical"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.86
        classe: NBR.U.Atividade.Diplomática
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Diplomática"
          descrição: "Unidades para representações diplomáticas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.86.02
        classe: NBR.U.Atividade.Diplomática
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Diplomática"
          descrição: "Missões diplomáticas permanentes"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.86.02.02
        classe: NBR.U.Atividade.Diplomática
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Diplomática"
          descrição: "Embaixadas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.86.06
        classe: NBR.U.Atividade.Diplomática
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Diplomática"
          descrição: "Repartições consulares"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.86.06.02
        classe: NBR.U.Atividade.Diplomática
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Diplomática"
          descrição: "Consulado geral"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.86.06.06
        classe: NBR.U.Atividade.Diplomática
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Diplomática"
          descrição: "Consulado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.86.06.10
        classe: NBR.U.Atividade.Diplomática
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Diplomática"
          descrição: "Vice-consulado"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.86.06.14
        classe: NBR.U.Atividade.Diplomática
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Diplomática"
          descrição: "Consulado honorário"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.86.10
        classe: NBR.U.Atividade.Diplomática
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Diplomática"
          descrição: "Unidade específicas"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.86.10.02
        classe: NBR.U.Atividade.Diplomática
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Diplomática"
          descrição: "Escritório de representação"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: 4U.86.10.06
        classe: NBR.U.Atividade.Diplomática
        Fatos:
          é.pertencente.a: "4U.Parte6"
          norma: "NBR 15.965"
          parte: "Parte 6"
          tema: "Tipologia predial"
          subtema: "Atividade Diplomática"
          descrição: "Escritório financeiro"
          categoria.revit: "[ OST_Areas ]"
          tipo.revit: "[ tipo-tag-usado ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

---
