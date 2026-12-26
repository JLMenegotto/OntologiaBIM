---
type: IDS_BR_ARQ
título: Arquivo de consulta do tema IDS_BR_ARQ
autor: Prof. José Luis Menegotto (UFRJ/POLI/DEG)
data: 26/12/2026 12:33:13
---
```yaml

Ontologia:
  Informação:
          DataHora: "26/12/2026 12:30:43"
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
        Niv2: IDS
        Niv3: Especificações
        Niv4: Raizes
      Definição:
        pt: "Declara a Raiz do arquivo IDS."
        es: "Declara la raíz del archivo IDS."
        en: "Declare the Root of the IDS file."

    - Classe: Meta.Título
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Metadados
      Definição:
        pt: "Declara um metadado para titular o IDS."
        es: "Declara un metadato para titular el IDS."
        en: "Declare a metadata to title the IDS."

    - Classe: Meta.Versão
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Metadados
      Definição:
        pt: "Declara um metadado para versionar o IDS."
        es: "Declara un metadato para versionar el IDS."
        en: "Declare a metadata to version the IDS."

    - Classe: Meta.Autor
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Metadados
      Definição:
        pt: "Declara um metadado para identificar o autor do IDS."
        es: "Declara un metadato para identificar al autor del IDS."
        en: "Declare a metadata to identify the author of the IDS."

    - Classe: Meta.Data
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Metadados
      Definição:
        pt: "Declara um metadado para identificar a data de criação do IDS."
        es: "Declara un metadato para identificar la fecha de creación del IDS."
        en: "Declare a metadata to identify the date of creation of the IDS."

    - Classe: Meta.Descrição
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Metadados
      Definição:
        pt: "Declara um metadado para descrever o conteúdo do IDS."
        es: "Declara metadatos para describir el contenido del IDS."
        en: "Declare metadata to describe the contents of the IDS."

    - Classe: Especificações
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Especificadores
      Definição:
        pt: "Declara a abertura da seção principal com todas as especificações."
        es: "Declara la apertura de la sección principal con todas las especificaciones."
        en: "Declare the opening of the main section with all the specifications."

    - Classe: Específica
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Especificadores
      Definição:
        pt: "Declara a abertura de uma seção de especificação individualizada. "
        es: "Declara la apertura de una sección de especificaciones individualizada."
        en: "Declare the opening of an individualized specification section."

    - Classe: Específico.Ifc.Versão
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Especificadores
      Definição:
        pt: "Declara a versão Ifc do objeto específico."
        es: "Declara la versión IFC del objeto específico."
        en: "Declare the Ifc version of the specific object."

    - Classe: Específico.Descrição
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Especificadores
      Definição:
        pt: "Declara a versão Ifc do objeto específico."
        es: "Declara la versión IFC del objeto específico."
        en: "Declare the Ifc version of the specific object."

    - Classe: Específico.Id
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Especificadores
      Definição:
        pt: "Declara a identificação individual do objeto específico."
        es: "Declara la identificación individual del objeto específico."
        en: "Declare the individual identification of the specific object."

    - Classe: Específico.Máximo
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Especificadores
      Definição:
        pt: "Declara um valor de máximo do requisito."
        es: "Declara un valor máximo del requisito."
        en: "Declare a maximum value of the requirement."

    - Classe: Específico.Mínimo
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Especificadores
      Definição:
        pt: "Declara um valor de mínimo aceitável do requisito."
        es: "Declara un valor mínimo aceptable del requisito."
        en: "Declare a minimum acceptable value of the requirement."

    - Classe: IDS.Faceta.Atributo
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Aplicabilidade
      Definição:
        pt: "Declara uma faceta de filtragem por atributos nativos do IFC (ex.: Name, Description, Tag)."
        es: "Declara una faceta de filtrado por atributos nativos del IFC (por ejemplo, Nombre, Descripción, Etiqueta)."
        en: "Declare a filtering facet by native IFC attributes (e.g., Name, Description, Tag)."

    - Classe: IDS.Faceta.Classificação
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Aplicabilidade
      Definição:
        pt: "Declara uma faceta de filtragem por código de classificação atribuído (ex.: UniClass, OmniClass)."
        es: "Declara una faceta de filtrado mediante código de ordenación asignado (por ejemplo, UniClass, OmniClass)."
        en: "Declare a filtering facet by assigned sort code (e.g., UniClass, OmniClass)."

    - Classe: IDS.Faceta.Entidade
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Aplicabilidade
      Definição:
        pt: "Declara uma faceta de filtragem por classe IFC e tipo predefinido (ex.: IfcWall, IfcDoor, IfcPipeSegment)."
        es: "Declara una faceta de filtrado por clase IFC y tipo predeterminado (por ejemplo, IfcWall, IfcDoor, IfcPipeSegment)."
        en: "Declare a filtering facet by IFC class and default type (e.g., IfcWall, IfcDoor, IfcPipeSegment)."

    - Classe: IDS.Faceta.Material
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Aplicabilidade
      Definição:
        pt: "Declara uma faceta de filtragem por elementos associados a um determinado material."
        es: "Declara una faceta de filtro por elementos asociados a un material particular."
        en: "Declare a filter facet by elements associated with a particular material."

    - Classe: IDS.Faceta.Parte.de
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Aplicabilidade
      Definição:
        pt: "Declara uma faceta de filtragem por elementos agregados ou localização (ex.: elementos contidos num determinado piso IfcBuildingStorey)."
        es: "Declara una faceta de filtrado por elementos agregados o ubicación (por ejemplo, elementos contenidos en un piso IfcBuildingStorey dado)."
        en: "Declare a filtering facet by aggregated elements or location (e.g., elements contained in a given IfcBuildingStorey floor)."

    - Classe: IDS.Faceta.Propriedade
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Aplicabilidade
      Definição:
        pt: "Declara uma faceta de filtragem por elementos que possuam uma propriedade ou valor específico."
        es: "Declara una faceta de filtrado por elementos que tienen una propiedad o valor específico."
        en: "Declare a filtering facet by elements that have a specific property or value."

    - Classe: IDS.Necessário
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Requisitos
      Definição:
        pt: "Declara a necessidade do requisito (obrigatório, opcional ou proibido)."
        es: "Declara la necesidad del requisito (obligatorio, opcional o prohibido)."
        en: "Declare the need for the requirement (mandatory, optional, or prohibited)."

    - Classe: IDS.Válido
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Requisitos
      Definição:
        pt: "Declara o requisito que pode ser válidado."
        es: "Declara el requisito que puede ser validado como correcto."
        en: "Declare the requirement that can be validated as correct."

    - Classe: IDS.Propriedade.Set
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Requisitos
      Definição:
        pt: "Declara o conjunto Pset ao qual a propriedades pertence."
        es: "Declara el conjunto Pset al que pertenece la propiedad."
        en: "Declare the Pset set to which the property belongs."

    - Classe: IDS.Propriedade.Dado
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Requisitos
      Definição:
        pt: "Declara tipo de dado da propriedade (Inteiro, Booleano, Real, Ângulo, etc)."
        es: "Declara el tipo de dato de la propiedad (Entero, Booleano, Real, Ángulo, etc.)."
        en: "Declare the property's data type (Integer, Boolean, Real, Angle, etc)."

    - Classe: IDS.Propriedade.Valor
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Requisitos
      Definição:
        pt: "Declara o valor concreto da propriedade."
        es: "Declara el valor concreto de la propiedad."
        en: "Declare the concrete value of the property."

    - Classe: Pset
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Propriedades
      Definição:
        pt: "Declara um conjunto de propriedades Pset de IFC."
        es: "Declara un conjunto de propiedades IFC Pset."
        en: "Declare a set of IFC Pset properties."

    - Classe: CPset
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Propriedades
      Definição:
        pt: "Declara um conjunto customizado de propriedades CPset de IFC."
        es: "Declara un conjunto personalizado de propiedades IFC CPset."
        en: "Declare a custom set of IFC CPset properties."

    - Classe: Propriedade
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Propriedades
      Definição:
        pt: "Declara uma propriedade de IFC."
        es: "Declara una propiedad IFC."
        en: "Declare an IFC property."

    - Classe: GlobalId
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC GlobalId."
        es: "Declara el atributo nativo del IFC GlobalId."
        en: "Declare the native attribute of the IFC GlobalId."

    - Classe: Description
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC Description."
        es: "Declara el atributo nativo de la Descripción IFC."
        en: "Declare the native attribute of IFC Description."

    - Classe: ObjectType
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC ObjectType. Tipo customizado (usado quando PredefinedType é USERDEFINED)."
        es: "Declara el atributo nativo de IFC ObjectType. Custom Type (usado cuando PredefinedType es USERDEFINED)."
        en: "Declare the native attribute of IFC ObjectType. Custom Type (used when PredefinedType is USERDEFINED)."

    - Classe: Tag
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC Tag. Incorpora o ID de Revit como valor."
        es: "Declara el atributo nativo de la etiqueta IFC. Incorpora el ID de Revit como valor."
        en: "Declare the native attribute of the IFC Tag. Embodied the ID of Revit as a value."

    - Classe: LongName
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC LongName."
        es: "Declara el atributo nativo de IFC LongName."
        en: "Declare the native attribute of IFC LongName."

    - Classe: Valor.Específico
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Valores
      Definição:
        pt: "Declara um valor especificado."
        es: "Declara un valor especificado."
        en: "Declare a specified value."

    - Classe: Valor.Estático
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Valores
      Definição:
        pt: "Declara um valor fixo ou estático."
        es: "Declara un valor fijo o estático."
        en: "Declare a fixed or static value."

    - Classe: Valor.Dinâmico
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Valores
      Definição:
        pt: "Declara um valor modificável ou dinâmico com Regex"
        es: "Declara un valor modificable o dinámico con Regex."
        en: "Declare a modifiable or dynamic value with Regex"

    - Classe: Valor.Padronizado
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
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
        Niv3: Requisitos.Formais
        Niv4: Requisito.Dimensional
      Definição:
        pt: "Declara especificações dimensionais dos elementos."
        es: "Declara especificaciones dimensionales de los elementos."
        en: "Declare dimensional specifications of the elements."

    - Classe: Requer.Sítio
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Funcionais
        Niv4: Requisito.Predial
      Definição:
        pt: "Declara especificações de Situação."
        es: "Declara las especificaciones del sitio."
        en: "Declare Site Specifications."

    - Classe: Requer.Edifício
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Funcionais
        Niv4: Requisito.Predial
      Definição:
        pt: "Declara especificações gerais para o Edifício"
        es: "Declara las especificaciones de construcción"
        en: "Declare Building Specifications"

    - Classe: Requer.Andar
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Funcionais
        Niv4: Requisito.Predial
      Definição:
        pt: "Declara especificações gerais para o Andar."
        es: "Declara las especificaciones del suelo."
        en: "Declare Floor specifications."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.07 ]"

    - Classe: Requer.Bloco
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Funcionais
        Niv4: Requisito.Predial
      Definição:
        pt: "Declara especificações de Bloco."
        es: "Declara las especificaciones del bloque."
        en: "Declare Block specifications."

    - Classe: Requer.Ambiente
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Funcionais
        Niv4: Requisito.Espacial
      Definição:
        pt: "Declara especificações de Ambiente."
        es: "Declara las especificaciones de los espacios."
        en: "Declare Environment specifications."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: Requer.Zona
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Funcionais
        Niv4: Requisito.Espacial
      Definição:
        pt: "Declara especificações de Zona."
        es: "Declara las especificaciones de la zona."
        en: "Declare Zone specifications."
      Elementos:
        categoria.revit: "[ OST_MEPZone ]"
        classe.ifc: "[ IfcSpace ]"

    - Classe: Requer.Parede
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Materiais
        Niv4: Requisito.Alvenaria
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
        Niv3: Requisitos.Materiais
        Niv4: Requisito.Esquadria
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
        Niv3: Requisitos.Materiais
        Niv4: Requisito.Esquadria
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
        Niv3: Requisitos.Materiais
        Niv4: Requisito.Material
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
        Niv3: Requisitos.Materiais
        Niv4: Requisito.Térmico
      Definição:
        pt: "Declara especificações relativas a eficiência térmica."
        es: "Declara especificaciones de eficiencia térmica."
        en: "Declare specifications for thermal efficiency."

    - Classe: Requer.Acústica
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Materiais
        Niv4: Requisito.Acústico
      Definição:
        pt: "Declara especificações relativas a eficiência acústica."
        es: "Declara especificaciones relacionadas con la eficiencia acústica."
        en: "Declare specifications relating to acoustic efficiency."

    - Classe: Requer.Resistência
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Materiais
        Niv4: Requisito.Estrutural
      Definição:
        pt: "Declara especificações estruturais dos elementos."
        es: "Declara las especificaciones estructurales de los elementos."
        en: "Declare structural specifications of the elements."

    - Classe: Requer.Incêndio
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Materiais
        Niv4: Requisito.Incêndio
      Definição:
        pt: "Declara especificações de combate a incêndio para atender ao Corpo de Bombeiros."
        es: "Declara especificaciones de extinción de incendios para satisfacer las necesidades del Departamento de Bomberos."
        en: "Declare fire-fighting specifications to meet the needs of the Fire Department."

    - Classe: Requer.Opcional
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Opcionais
        Niv4: Requisito.Opcional
      Definição:
        pt: "Declara especificações de elementos opcionais do projeto. (ids.cardinalidade.min = '0' ids.cardinalidade.max = 'unbounded')"
        es: "Declara especificaciones de elementos opcionales del proyecto. (ids.cardinalidade.min = '0' ids.cardinalidade.max = 'unbounded')"
        en: "Declare specifications for optional elements used in the project. (ids.cardinalidade.min = '0' ids.cardinalidade.max = 'unbounded')"

    - Classe: Evitar.Material
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Proibidos
        Niv4: Requisito.Proibido
      Definição:
        pt: "Declara especificações de elementos que não devem ser utilizados no projeto. (ids.cardinalidade.min = '0' ids.cardinalidade.max = '0')"
        es: "Declara especificaciones de elementos que no deben ser utilizados em el proyecto. (ids.cardinalidade.min = '0' ids.cardinalidade.max = '0')"
        en: "Declare specifications for elements that should not be used in the project. (ids.cardinalidade.min = '0' ids.cardinalidade.max = '0')"

    - Classe: Evitar.Uso
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Proibidos
        Niv4: Requisito.Proibido
      Definição:
        pt: "Declara especificações de elementos que não devem ser utilizados no projeto. (ids.cardinalidade.min = '0' ids.cardinalidade.max = '0')"
        es: "Declara especificaciones de elementos que no deben ser utilizados em el proyecto. (ids.cardinalidade.min = '0' ids.cardinalidade.max = '0')"
        en: "Declare specifications for elements that should not be used in the project. (ids.cardinalidade.min = '0' ids.cardinalidade.max = '0')"

    - Classe: BR.Anexo
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é um Anexo catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un Anexo catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is an Annex cataloged in the definition of the National BIM BR Strategy."

    - Classe: BR.Aplicar
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é uma condição de aplicabilidade do requisito correspondente à definição da Estratégia Nacional BIM BR."
        es: "Declara que es una condición para la aplicabilidad del requisito correspondiente a la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a condition for the applicability of the requirement corresponding to the definition of the National BIM BR Strategy."

    - Classe: BR.Ativo
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara se o elemento é um Ativo ou Não pela Estratégia Nacional BIM BR."
        es: "Declara si el elemento es un Activo o no según la Estrategia Nacional BIM BR."
        en: "Declare whether the element is an Asset or Not by the National BIM BR Strategy."

    - Classe: BR.Código
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é um código catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un código catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a code cataloged in the definition of the National BIM BR Strategy."

    - Classe: BR.Edital
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é um Edital catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un Aviso catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a Notice cataloged in the definition of the National BIM BR Strategy."

    - Classe: BR.Fase
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é uma Fase catalogada na definição da Estratégia Nacional BIM BR."
        es: "Declara que es una fase catalogada en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a Phase cataloged in the definition of the National BIM BR Strategy."
      Códigos:
        código.abnt: "[ 1F ]"

    - Classe: BR.Glossário
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é uma Sigla ou abreviação catalogada na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un acrónimo o abreviatura catalogada en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is an acronym or abbreviation cataloged in the definition of the National BIM BR Strategy."

    - Classe: BR.Grupo
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é um Grupo catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un Grupo clasificado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a Group classified in the definition of the National BIM BR Strategy."

    - Classe: BR.ID
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é um ID catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un ID catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is an ID cataloged in the definition of the National BIM BR Strategy."

    - Classe: BR.Modificador
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é um Modificador catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un modificador catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a Modifier cataloged in the definition of the National BIM BR Strategy."

    - Classe: BR.Nacional
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é um Catálogo de requisitos da Estratégia Nacional BIM BR."
        es: "Declara que es un Catálogo de requisitos da Estrategia Nacional BIM BR."
        en: "Declare that it is a requirement cataloged of the National BIM BR Strategy."

    - Classe: BR.Objeto
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é um Objeto catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un Objeto catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is an Object cataloged in the definition of the National BIM BR Strategy."

    - Classe: BR.Parâmetro.Atribuído
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é um Item catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un Artículo catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is an Item cataloged in the definition of the National BIM BR Strategy."

    - Classe: BR.Propriedade
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é um Detalhe catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un detalle catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a Detail cataloged in the definition of the National BIM BR Strategy."

    - Classe: BR.Regime
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é um Regime catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un régimen catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a Regime cataloged in the definition of the National BIM BR Strategy."

    - Classe: BR.Requer
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é um requisito correspondente à definição da Estratégia Nacional BIM BR."
        es: "Declara que es un requisito correspondiente a la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a requirement corresponding to the definition of the National BIM BR Strategy."

    - Classe: BR.Transição
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é uma Transição catalogada na definição da Estratégia Nacional BIM BR."
        es: "Declara que es una transición catalogada en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a Transition cataloged in the definition of the National BIM BR Strategy."

    - Classe: BR.Tratamento
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é um Tratamento catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un tratamiento catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a Treatment cataloged in the definition of the National BIM BR Strategy."

    - Classe: BR.Uso
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Fichas
      Definição:
        pt: "Declara que é um Uso de BIM catalogado na definição da Estratégia Nacional BIM BR."
        es: "Declara que es un Uso BIM catalogado en la definición de la Estrategia Nacional BIM BR."
        en: "Declare that it is a BIM Use cataloged in the definition of the National BIM BR Strategy."

    - Classe: BR.Predial
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação Predial catalogada pela da Estratégia Nacional BIM BR."
        es: "Declara que es un requisito de Edificio catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is a Building Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Espacial
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação Espacial Funcional catalogada pela da Estratégia Nacional BIM BR."
        es: "Declara que es un requisito de Espacial Funcional catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is a Functional Spatial Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Terreno
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação do Terreno catalogado pela da Estratégia Nacional BIM BR."
        es: "Declara que es un requisito deTerreno catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is a Site Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Geo
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Georreferenciamento (GIS) catalogado pela da Estratégia Nacional BIM BR."
        es: "Declara que es un requisito de Georreferenciación (GIS) catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is a GIS Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Projetual
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Projeto catalogado pela da Estratégia Nacional BIM BR."
        es: "Declara que es un requisito de Proyecto catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is a Project Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Luminotécnica
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Luminitécnica catalogada pela da Estratégia Nacional BIM BR."
        es: "Declara que es un requisito de Luminotécnica catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is a Luminitechnics Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Incêndio
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Incêndio catalogado pela da Estratégia Nacional BIM BR."
        es: "Declara que es un requisito de Incendio catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is a Fire Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Prot.Atmosférica
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Proteção Atmosférica catalogada pela da Estratégia Nacional BIM BR."
        es: "Declara que es un requisito de Protección Atmosférica catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is an Atmospheric Protection Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Arquitetura
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Arquitetura catalogado pela da Estratégia Nacional BIM BR."
        es: "Declara que es un requisito de Arquitectura catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is an Architecture Specification cataloged by the National BIM Strategy BR."

    - Classe: BR.Estrutura
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Estrutura catalogado pela da Estratégia Nacional BIM BR."
        es: "Declara que es un requisito de Estructura catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is a Structure Specification cataloged by the National BIM Strategy BR."

    - Classe: BR.Instalação
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Instalação catalogado pela da Estratégia Nacional BIM BR."
        es: "Declara que es un requisito relacionado a Instalación catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is an Installation Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.A.Acabamento
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo aos Acabamentos."
        es: "Declara que es un requisito relacionado con las terminaciones."
        en: "Declare that it is a Requirement related to Finishes."

    - Classe: BR.A.Acabamento.de.Piso
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo aos Acabamentos de Pisos."
        es: "Declara que es un requisito relacionado con las terminaciones de los pisos."
        en: "Declare that it is a Requirement related to Floor Finishes."

    - Classe: BR.A.Ambiente
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Ambientes e Programa de Necessidades."
        es: "Declara que es un requisito relacionado con las salas y locales del Programa de Necesidades."
        en: "Declare that it is a Requirement related to Environments and Program of Needs."

    - Classe: BR.A.Cobertura
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Coberturas e Telhados."
        es: "Declara que es un requisito relacionado con tejados."
        en: "Declare that it is a Requirement related to Roofs and Roofs."

    - Classe: BR.A.Prédio
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo à Edificação."
        es: "Declara que es un requisito de construcción."
        en: "Declare that it is a Building Requirement."

    - Classe: BR.A.Prédio.Pavimento
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo aos Pavimentos da Edificação."
        es: "Declara que es un requisito relacionado con los pisos del edificio."
        en: "Declare that it is a Requirement related to the Building's Floors."

    - Classe: BR.A.Escada
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Escadas."
        es: "Declara que es un requisito de escaleras."
        en: "Declare that it is a Ladder Requirement."

    - Classe: BR.A.Forro
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Forros."
        es: "Declara que es un requisito relacionado con los forros."
        en: "Declare that it is a Requirement related to Linings."

    - Classe: BR.A.Guarda.Corpo
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Guarda Corpos."
        es: "Declara que es un requisito de varandas y pasamanos."
        en: "Declare that it is a Bodyguard Requirement."

    - Classe: BR.A.Janela
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Janelas."
        es: "Declara que es un requisito relacionado con ventanas."
        en: "Declare that it is a Window-related Requirement."

    - Classe: BR.A.Parede
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Paredes."
        es: "Declara que es un requisito de paredes."
        en: "Declare that it is a Paredes Requirement."

    - Classe: BR.A.Porta
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Portas."
        es: "Declara que es un requisito de puertas."
        en: "Declare that it is a Port Requirement."

    - Classe: BR.A.Projeto
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo ao Projeto."
        es: "Declara que es un requisito relacionado con el proyecto."
        en: "Declare that it is a Requirement related to the Project."

    - Classe: BR.A.Rampa
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Rampas."
        es: "Declara que es un requisito de rampa."
        en: "Declare that it is a Ramp Requirement."

    - Classe: BR.A.Terreno
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo ao Terreno."
        es: "Declara que es un requisito del terreno."
        en: "Declare that it is a Land Requirement."

    - Classe: BR.A.GIS
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo ao Georreferenciamento do Terreno."
        es: "Declara que es un requisito de GIS del terreno."
        en: "Declare that it is a GIS Land Requirement."

    - Classe: BR.E.Armadura
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Armadura."
        es: "Declara que es un requisito de armadura."
        en: "Declare that it is an Armor Requirement."

    - Classe: BR.E.Estaca
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Estrutura Estacas."
        es: "Declara que es un requisito relacionado con estacas estructurales."
        en: "Declare that it is a Requirement related to the Stake Structure."

    - Classe: BR.E.Fundação
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Estrutura Fundação Direta."
        es: "Declara que es un requisito relacionado con fundaciones directas estructurales."
        en: "Declare that it is a Requirement related to the Direct Foundation Structure."

    - Classe: BR.E.Laje
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Lajes."
        es: "Declara que es un requisito relacionado con losas estructurales."
        en: "Declare that it is a Requirement related to Lajes."

    - Classe: BR.E.Parede
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Estrutura Paredes."
        es: "Declara que es un requisito relacionado con muros estructurales."
        en: "Declare that it is a Requirement related to Wall Structure."

    - Classe: BR.E.Pilar
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Estrutura Pilares."
        es: "Declara que es un requisito relacionado con pilares estructurales."
        en: "Declare that it is a Requirement related to the Pillar Structure."

    - Classe: BR.E.Viga
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Vigas."
        es: "Declara que es un requisito relacionado con vigas estructurales."
        en: "Declare that it is a Requirement related to Beams."

    - Classe: BR.I.Avac.Duto
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Dutos de AVAC."
        es: "Declara que es un requisito relacionado con conductos HVAC."
        en: "Declare that it is a Requirement related to HVAC Ducts."

    - Classe: BR.I.Avac.Equipamento
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Equipamentos de AVAC."
        es: "Declara que es un requisito de equipo HVAC."
        en: "Declare that it is a HVAC Equipment Requirement."

    - Classe: BR.I.Avac.Terminal
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Terminais de AVAC como difusores ou grelhas."
        es: "Declara que es un requisito relacionado con terminales HVAC como difusores o rejillas."
        en: "Declare that it is a Requirement related to HVAC terminals such as diffusers or grilles."

    - Classe: BR.I.Elétrica.Circuito
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Circuitos de Elétrica."
        es: "Declara que es un requisito relacionado con los circuitos eléctricos."
        en: "Declare that it is a Requirement related to Electrical Circuits."

    - Classe: BR.I.Elétrica.Disjuntor
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Disjuntores de Elétrica."
        es: "Declara que es un requisito relacionado con los interruptores eléctricos."
        en: "Declare that it is a Requirement related to Electrical Circuit Breakers."

    - Classe: BR.I.Elétrica.Eletroduto
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Eletrodutos de Elétrica."
        es: "Declara que es un requisito relacionado con las tuberías de energía eléctrica."
        en: "Declare that it is a Requirement related to Electric Power Pipelines."

    - Classe: BR.I.Elétrica.Interruptor
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Interruptores de Elétrica."
        es: "Declara que es un requisito relacionado con los interruptores eléctricos."
        en: "Declare that it is a Requirement related to Electrical Switches."

    - Classe: BR.I.Elétrica.Quadro
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Quadros de distribuição Elétrica."
        es: "Declara que es un requisito relacionado con los cuadros de distribución eléctrica."
        en: "Declare that it is a Requirement related to Electrical Distribution Panels."

    - Classe: BR.I.Elétrica.SPDA
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a SPDA para proteção de Elétrica contra descargas atmosféricas."
        es: "Declara que es un requisito relacionado con la SPDA para la protección de eléctrica contra descargas atmosféricas."
        en: "Declare that it is a requirement related to the SPDA for the protection of the electric company against atmospheric discharges."

    - Classe: BR.I.Elétrica.Tomada
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Tomadas de Elétrica."
        es: "Declara que es un requisito relacionado con los enchufes eléctricos."
        en: "Declare that it is a Requirement related to Power Outlets."

    - Classe: BR.I.Esgoto.Caixa
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Caixas de Esgoto."
        es: "Declara que es un requisito relacionado con las cajas de desagües."
        en: "Declare that it is a Requirement related to Sewage Boxes."

    - Classe: BR.I.Equipamento.Sanitário
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Equipamentos e aparelhos sanitários."
        es: "Declara que es un requisito relacionado con equipamientos y piezas sanitarias."
        en: "Declare that it is a Requirement related to sanitary equipment and appliances."

    - Classe: BR.I.Luminotécnica
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a elementos de Luminotécnica."
        es: "Declara que es un requisito relacionado con las técnicas de iluminación."
        en: "Declare that it is a Requirement related to lighting technics."

    - Classe: BR.I.Tubulação.Conexão
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Conexões para tubulações de esgoto, hidráulica, pluviais, etc."
        es: "Declara que es un requisito relacionado con las conexiones para tuberías de desagües, hidráulica, aguas pluviales, etc. etc."
        en: "Declare that it is a Requirement related to Connections for sewage, plumbing, stormwater pipes, etc."

    - Classe: BR.I.Tubulação.Válvula
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Válvulas e Registros para tubulações de esgoto, hidráulica, pluviais, etc."
        es: "Declara que es un requisito relacionado con válvulas y registros para tuberías de desagües, hidráulica, aguas pluviales, etc. etc."
        en: "Declare that it is a Requirement related to Valves and Valves for sewage, plumbing, stormwater pipes, etc."

    - Classe: BR.I.Tubulação.Reservatório
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Reservatórios de água ou insumos."
        es: "Declara que es un requisito relacionado con los tanques de agua o insumos."
        en: "Declare that it is a Requirement related to water reservoirs or inputs."

    - Classe: BR.I.Tubulação.Tubo
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Tubos de esgoto, hidráulica, pluviais, etc.."
        es: "Declara que es un requisito relacionado con tuberías de desagües, hidráulica, aguas pluviales, etc."
        en: "Declare that it is a requirement related to sewage, hydraulics, stormwater pipes, etc."

    - Classe: BR.I.Incêndio.Combate
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Incêndio Combate."
        es: "Declara que es un requisito relacionado con la lucha contra incendios."
        en: "Declare that it is a Requirement related to Fire Fighting."

    - Classe: BR.I.Incêndio.Detector
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Incêndio Detectores."
        es: "Declara que es un requisito relacionado con los detectores de incendio."
        en: "Declare that it is a Requirement related to Fire Detectors."

    - Classe: Raiz.IDS
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Raizes
      Definição:
        pt: "Declara a Raiz do arquivo IDS."
        es: "Declara la raíz del archivo IDS."
        en: "Declare the Root of the IDS file."

  Individuos:
    - Indivíduo:
        nome: BR_NACIONAL
        classe: De.Especificação.BR
        Fatos:
          descrição: "Conteiner principal da Especificação mínima de requisitos BIM para projetos da administração publica (Em desenvolvimento)."

    - Indivíduo:
        nome: BR_Projeto_A
        classe: Raiz.IDS
        Fatos:
          ids.seção.especificação: "raiz IDS"
          método.revit: "IDS_IDS_Abre"
          ids.descrição: "Conteiner de Especificação IDS incorporando Requisitos definidos pele Estratégia BIM BR, sincronizado com ontologias. A verificação dos códigos podem precisar auditoria complementar para verificar a existência de algum código incorporado. O que as regras verificam é formatação ou existência do volar. Eventualmente se a lista ABNT utilizada é a correta. Em Fase de desenvolvimento."
          ids.título: "Arquivo IDS BIM BR sincronizado com ontologia. (Em desenvolvimento)."
          ids.autor: "jlmenegotto@poli.ufrj.br"
          ids.versão: "Esp. 1.0"

    - Indivíduo:
        nome: BR_Req_Nacional
        classe: BR.Nacional
        Fatos:
          é.pertencente.a: "BR_Projeto_A"
          ids.descrição: "Conteiner de especificações do Catálogo Nacional de Requisitos. Em Fase de desenvolvimento."
          ids.id: "BIM_BR - BR_Req_Nacional"
          ids.nome: "Fase de análise"

    - Indivíduo:
        nome: BR_Fase0
        classe: BR.Fase
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          fase: "BR_Fase0"
          ids.descrição: "Fase de Planejamento e condições existentes"
          ids.id: "BIM_BR - BR_Fase0"
          ids.nome: "Fase de análise"

    - Indivíduo:
        nome: BR_Fase1
        classe: BR.Fase
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          fase: "BR_Fase1"
          ids.descrição: "Fase de Estudo preliminar"
          ids.id: "BIM_BR - BR_Fase1"
          ids.nome: "Fase de análise"

    - Indivíduo:
        nome: BR_Fase2
        classe: BR.Fase
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          fase: "BR_Fase2"
          ids.descrição: "Fase de Anteprojeto"
          ids.id: "BIM_BR - BR_Fase2"
          ids.nome: "Fase de análise"

    - Indivíduo:
        nome: BR_Fase3
        classe: BR.Fase
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          fase: "BR_Fase3"
          ids.descrição: "Fase de Projeto básico"
          ids.id: "BIM_BR - BR_Fase3"
          ids.nome: "Fase de análise"

    - Indivíduo:
        nome: BR_Fase4
        classe: BR.Fase
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          fase: "BR_Fase4"
          ids.descrição: "Fase de Projeto executivo"
          ids.id: "BIM_BR - BR_Fase4"
          ids.nome: "Fase de análise"

    - Indivíduo:
        nome: BR_Fase5
        classe: BR.Fase
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          fase: "BR_Fase5"
          ids.descrição: "Fase de Execução"
          ids.id: "BIM_BR - BR_Fase5"
          ids.nome: "Fase de análise"

    - Indivíduo:
        nome: BR_Fase6
        classe: BR.Fase
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          fase: "BR_Fase6"
          ids.descrição: "Fase de Como construído e recebimento"
          ids.id: "BIM_BR - BR_Fase6"
          ids.nome: "Fase de análise"

    - Indivíduo:
        nome: BR_Fase7
        classe: BR.Fase
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          fase: "BR_Fase7"
          ids.descrição: "Fase de Operação e manutenção"
          ids.id: "BIM_BR - BR_Fase7"
          ids.nome: "Fase de análise"

    - Indivíduo:
        nome: BR_Req_de_Parede
        classe: BR.Arquitetura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Conteiner de especificação das Paredes. Em Fase de desenvolvimento."
          ids.versão: "IFC4"
          ids.entidade.classe: "IFCWALL"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Parede"
          ids.nome: "Requisitos de parede"
          objeto: "Requisitos de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_001
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação Externa - IsExternal (TRUE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_001"
          ids.nome: "Requisito de parede"
          fase: "F3"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação Externa - IsExternal (TRUE)."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "IsExternal"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_002
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação Externa - IsExternal (TRUE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_002"
          ids.nome: "Requisito de parede"
          fase: "F4"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação Externa - IsExternal (TRUE)."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "IsExternal"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_003
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação Externa - IsExternal (TRUE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_003"
          ids.nome: "Requisito de parede"
          fase: "F5"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação Externa - IsExternal (TRUE)."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "IsExternal"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_004
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação Externa - IsExternal (TRUE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_004"
          ids.nome: "Requisito de parede"
          fase: "F6"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação Externa - IsExternal (TRUE)."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "IsExternal"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_005
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação Interna - IsExternal (FALSE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_005"
          ids.nome: "Requisito de parede"
          fase: "F3"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação Interna - IsExternal (FALSE)."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "IsExternal"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "FALSE"
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_006
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação Interna - IsExternal (FALSE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_006"
          ids.nome: "Requisito de parede"
          fase: "F4"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação Interna - IsExternal (FALSE)."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "IsExternal"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "FALSE"
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_007
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação Interna - IsExternal (FALSE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_007"
          ids.nome: "Requisito de parede"
          fase: "F5"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação Interna - IsExternal (FALSE)."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "IsExternal"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "FALSE"
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_008
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação Interna - IsExternal (FALSE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_008"
          ids.nome: "Requisito de parede"
          fase: "F6"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação Interna - IsExternal (FALSE)."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "IsExternal"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "FALSE"
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_009
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - LoadBearing (FALSE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_009"
          ids.nome: "Requisito de parede"
          fase: "F3"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - LoadBearing (FALSE)."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "FALSE"
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_010
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - LoadBearing (FALSE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_010"
          ids.nome: "Requisito de parede"
          fase: "F4"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - LoadBearing (FALSE)."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "FALSE"
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_011
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - LoadBearing (FALSE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_011"
          ids.nome: "Requisito de parede"
          fase: "F5"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - LoadBearing (FALSE)."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "FALSE"
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_012
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - LoadBearing (FALSE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_012"
          ids.nome: "Requisito de parede"
          fase: "F6"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - LoadBearing (FALSE)."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "FALSE"
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_013
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - NetSideArea."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_013"
          ids.nome: "Requisito de parede"
          fase: "F3"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - NetSideArea."
          req.pset: "Qto_WallBaseQuantities"
          req.propriedade.nome: "NetSideArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "> 0"
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_014
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - NetSideArea."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_014"
          ids.nome: "Requisito de parede"
          fase: "F4"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - NetSideArea."
          req.pset: "Qto_WallBaseQuantities"
          req.propriedade.nome: "NetSideArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "> 0"
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_015
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - NetSideArea."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_015"
          ids.nome: "Requisito de parede"
          fase: "F5"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - NetSideArea."
          req.pset: "Qto_WallBaseQuantities"
          req.propriedade.nome: "NetSideArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "> 0"
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_016
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - NetSideArea."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_016"
          ids.nome: "Requisito de parede"
          fase: "F6"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - NetSideArea."
          req.pset: "Qto_WallBaseQuantities"
          req.propriedade.nome: "NetSideArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "> 0"
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_017
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - NetVolume."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_017"
          ids.nome: "Requisito de parede"
          fase: "F4"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - NetVolume."
          req.pset: "Qto_WallBaseQuantities"
          req.propriedade.nome: "NetVolume"
          req.dado.tipo: "IFCVOLUMEMEASURE"
          req.propriedade.valor: "> 0"
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_018
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - NetVolume."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_018"
          ids.nome: "Requisito de parede"
          fase: "F5"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - NetVolume."
          req.pset: "Qto_WallBaseQuantities"
          req.propriedade.nome: "NetVolume"
          req.dado.tipo: "IFCVOLUMEMEASURE"
          req.propriedade.valor: "> 0"
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_019
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - NetVolume."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_019"
          ids.nome: "Requisito de parede"
          fase: "F6"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - NetVolume."
          req.pset: "Qto_WallBaseQuantities"
          req.propriedade.nome: "NetVolume"
          req.dado.tipo: "IFCVOLUMEMEASURE"
          req.propriedade.valor: "> 0"
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_020
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Espessura (Width)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_020"
          ids.nome: "Requisito de parede"
          fase: "F3"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Espessura (Width)."
          req.pset: "Qto_WallBaseQuantities"
          req.propriedade.nome: "Width"
          req.dado.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "> 0.09"
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_021
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Espessura (Width)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_021"
          ids.nome: "Requisito de parede"
          fase: "F4"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Espessura (Width)."
          req.pset: "Qto_WallBaseQuantities"
          req.propriedade.nome: "Width"
          req.dado.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "> 0.09"
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_022
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Espessura (Width)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_022"
          ids.nome: "Requisito de parede"
          fase: "F5"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Espessura (Width)."
          req.pset: "Qto_WallBaseQuantities"
          req.propriedade.nome: "Width"
          req.dado.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "> 0.09"
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_023
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Espessura (Width)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_023"
          ids.nome: "Requisito de parede"
          fase: "F6"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Espessura (Width)."
          req.pset: "Qto_WallBaseQuantities"
          req.propriedade.nome: "Width"
          req.dado.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "> 0.09"
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_024
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - IDS_EAP - Em U-06, U-08, U-09 ou U-10 ativado (RQ-6.15). Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_024"
          ids.nome: "Requisito de parede"
          fase: "F3"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - IDS_EAP - Em U-06, U-08, U-09 ou U-10 ativado (RQ-6.15). Verificado por IDS complementar."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "Reference"
          req.propriedade.tipo: "IFCIDENTIFIER"
          req.propriedade.valor: "[ U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_025
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - IDS_EAP - Em U-06, U-08, U-09 ou U-10 ativado (RQ-6.15). Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_025"
          ids.nome: "Requisito de parede"
          fase: "F4"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - IDS_EAP - Em U-06, U-08, U-09 ou U-10 ativado (RQ-6.15). Verificado por IDS complementar."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "Reference"
          req.propriedade.tipo: "IFCIDENTIFIER"
          req.propriedade.valor: "[ U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_026
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - IDS_CEX - Em U-10 ativado (RQ-10.14). Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_026"
          ids.nome: "Requisito de parede"
          fase: "F5"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - IDS_CEX - Em U-10 ativado (RQ-10.14). Verificado por IDS complementar."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "Reference"
          req.propriedade.tipo: "IFCIDENTIFIER"
          req.propriedade.valor: "U-10"
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_027
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - IDS_CEX - Em U-10 ativado (RQ-10.14). Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_027"
          ids.nome: "Requisito de parede"
          fase: "F5"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - IDS_CEX - Em U-10 ativado (RQ-10.14). Verificado por IDS complementar."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "Reference"
          req.propriedade.tipo: "IFCIDENTIFIER"
          req.propriedade.valor: "U-10"
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_028
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - IDS_EAP - Em U-06, U-08, U-09 ou U-10 ativado (RQ-6.15). Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_028"
          ids.nome: "Requisito de parede"
          fase: "F5"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - IDS_EAP - Em U-06, U-08, U-09 ou U-10 ativado (RQ-6.15). Verificado por IDS complementar."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "Reference"
          req.propriedade.tipo: "IFCIDENTIFIER"
          req.propriedade.valor: "[ U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_029
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - IDS_CEX - Em U-10 ativado (RQ-10.14). Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_029"
          ids.nome: "Requisito de parede"
          fase: "F6"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - IDS_CEX - Em U-10 ativado (RQ-10.14). Verificado por IDS complementar."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "Reference"
          req.propriedade.tipo: "IFCIDENTIFIER"
          req.propriedade.valor: "U-10"
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_030
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - IDS_CEX - Em U-10 ativado (RQ-10.14). Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_030"
          ids.nome: "Requisito de parede"
          fase: "F6"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - IDS_CEX - Em U-10 ativado (RQ-10.14). Verificado por IDS complementar."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "Reference"
          req.propriedade.tipo: "IFCIDENTIFIER"
          req.propriedade.valor: "U-10"
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_031
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - IDS_EAP - Em U-06, U-08, U-09 ou U-10 ativado (RQ-6.15). Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_031"
          ids.nome: "Requisito de parede"
          fase: "F6"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - IDS_EAP - Em U-06, U-08, U-09 ou U-10 ativado (RQ-6.15). Verificado por IDS complementar."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "Reference"
          req.propriedade.tipo: "IFCIDENTIFIER"
          req.propriedade.valor: "[ U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_032
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - GlobalId exigido -  estabilidade entre revisões é verificada por comparação (Verificação_T)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_032"
          ids.nome: "Requisito de parede"
          fase: "F0"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - GlobalId exigido -  estabilidade entre revisões é verificada por comparação (Verificação_T)."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_033
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_033"
          ids.nome: "Requisito de parede"
          fase: "F0"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Atributo exigido."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_034
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_034"
          ids.nome: "Requisito de parede"
          fase: "F0"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Atributo exigido."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_035
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - GlobalId exigido - Entre revisões é verificada por Verificação Técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_035"
          ids.nome: "Requisito de parede"
          fase: "F2"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - GlobalId exigido - Entre revisões é verificada por Verificação Técnica."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_036
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_036"
          ids.nome: "Requisito de parede"
          fase: "F2"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Atributo exigido."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_037
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - GlobalId exigido - Entre revisões é verificada por Verificação Técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_037"
          ids.nome: "Requisito de parede"
          fase: "F3"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - GlobalId exigido - Entre revisões é verificada por Verificação Técnica."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_038
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_038"
          ids.nome: "Requisito de parede"
          fase: "F3"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Atributo exigido."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_039
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_039"
          ids.nome: "Requisito de parede"
          fase: "F3"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Atributo exigido."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_040
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - GlobalId exigido - Entre revisões é verificada por Verificação Técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_040"
          ids.nome: "Requisito de parede"
          fase: "F4"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - GlobalId exigido - Entre revisões é verificada por Verificação Técnica."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_041
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_041"
          ids.nome: "Requisito de parede"
          fase: "F4"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Atributo exigido."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_042
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_042"
          ids.nome: "Requisito de parede"
          fase: "F4"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Atributo exigido."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_043
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - GlobalId exigido - Entre revisões é verificada por Verificação Técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_043"
          ids.nome: "Requisito de parede"
          fase: "F5"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - GlobalId exigido - Entre revisões é verificada por Verificação Técnica."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_044
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_044"
          ids.nome: "Requisito de parede"
          fase: "F5"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Atributo exigido."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_045
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_045"
          ids.nome: "Requisito de parede"
          fase: "F5"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Atributo exigido."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_046
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - GlobalId exigido - Entre revisões é verificada por Verificação Técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_046"
          ids.nome: "Requisito de parede"
          fase: "F6"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - GlobalId exigido - Entre revisões é verificada por Verificação Técnica."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_047
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_047"
          ids.nome: "Requisito de parede"
          fase: "F6"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Atributo exigido."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_048
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_048"
          ids.nome: "Requisito de parede"
          fase: "F6"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Atributo exigido."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_049
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - GlobalId exigido - Entre revisões é verificada por Verificação Técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_049"
          ids.nome: "Requisito de parede"
          fase: "F7"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - GlobalId exigido - Entre revisões é verificada por Verificação Técnica."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_050
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_050"
          ids.nome: "Requisito de parede"
          fase: "F7"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Atributo exigido."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_051
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_051"
          ids.nome: "Requisito de parede"
          fase: "F7"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Atributo exigido."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_052
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver código (RQ-6.13). - Parte requerente deve conferir por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_052"
          ids.nome: "Requisito de parede"
          fase: "F0"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver código (RQ-6.13). - Parte requerente deve conferir por IDS próprio do órgão."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_053
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver código (RQ-6.13). - Parte requerente deve conferir por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_053"
          ids.nome: "Requisito de parede"
          fase: "F3"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver código (RQ-6.13). - Parte requerente deve conferir por IDS próprio do órgão."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_054
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver código (RQ-6.13). - Parte requerente deve conferir por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_054"
          ids.nome: "Requisito de parede"
          fase: "F4"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver código (RQ-6.13). - Parte requerente deve conferir por IDS próprio do órgão."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_055
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver código (RQ-6.13). - Parte requerente deve conferir por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_055"
          ids.nome: "Requisito de parede"
          fase: "F5"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver código (RQ-6.13). - Parte requerente deve conferir por IDS próprio do órgão."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_056
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver código (RQ-6.13). - Parte requerente deve conferir por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_056"
          ids.nome: "Requisito de parede"
          fase: "F6"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver código (RQ-6.13). - Parte requerente deve conferir por IDS próprio do órgão."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_057
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver código (RQ-6.13). - Parte requerente deve conferir por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_057"
          ids.nome: "Requisito de parede"
          fase: "F7"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver código (RQ-6.13). - Parte requerente deve conferir por IDS próprio do órgão."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_058
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_058"
          ids.nome: "Requisito de parede"
          fase: "F0"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Parte de Andar."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_059
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_059"
          ids.nome: "Requisito de parede"
          fase: "F2"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Parte de Andar."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_060
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_060"
          ids.nome: "Requisito de parede"
          fase: "F3"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Parte de Andar."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_061
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_061"
          ids.nome: "Requisito de parede"
          fase: "F4"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Parte de Andar."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_062
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_062"
          ids.nome: "Requisito de parede"
          fase: "F5"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Parte de Andar."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_063
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_063"
          ids.nome: "Requisito de parede"
          fase: "F6"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Parte de Andar."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_064
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_064"
          ids.nome: "Requisito de parede"
          fase: "F7"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Parte de Andar."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_065
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Presença de material, composição verificada com Verificação Técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_065"
          ids.nome: "Requisito de parede"
          fase: "F3"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Presença de material, composição verificada com Verificação Técnica."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_066
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Presença de material, composição verificada com Verificação Técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_066"
          ids.nome: "Requisito de parede"
          fase: "F4"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Presença de material, composição verificada com Verificação Técnica."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_067
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Presença de material, composição verificada com Verificação Técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_067"
          ids.nome: "Requisito de parede"
          fase: "F5"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Presença de material, composição verificada com Verificação Técnica."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: RQ_PAR_068
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-01 - Objeto: Parede de vedação - Presença de material, composição verificada com Verificação Técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_068"
          ids.nome: "Requisito de parede"
          fase: "F6"
          req.instrução: "Código: A-01 - Objeto: Parede de vedação - Presença de material, composição verificada com Verificação Técnica."
          objeto: "Requisito de parede"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: BR_Req_de_Cobertura
        classe: BR.Arquitetura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          método.revit: "Especificacao_BR"
          ids.descrição: "Conteiner de especificação das Coberturas e Telhados do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Cobertura"
          ids.nome: "Requisitos de coberturas"
          req.instrução: "Conteiner de especificação das Coberturas e Telhados do projeto. Em Fase de desenvolvimento."
          objeto: "Requisitos de coberturas"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_001
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_EAP - Requisito: Só em U-06, U-08, U-09 ou U-10 ativado (RQ-6.15) - Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_001"
          ids.nome: "Requisito de cobertura"
          fase: "F3"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_EAP - Requisito: Só em U-06, U-08, U-09 ou U-10 ativado (RQ-6.15) - Verificado por IDS complementar."
          req.pset: "CPset_CoberturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_002
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_EAP - Requisito: Só em usos U-06, U-08, U-09 ou U-10 ativado (RQ-6.15) - Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_002"
          ids.nome: "Requisito de cobertura"
          fase: "F4"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_EAP - Requisito: Só em usos U-06, U-08, U-09 ou U-10 ativado (RQ-6.15) - Verificado por IDS complementar."
          req.pset: "CPset_CoberturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_003
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_EAP - Requisito: Só em usos U-06, U-08, U-09 ou U-10 ativado (RQ-6.15) - Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_003"
          ids.nome: "Requisito de cobertura"
          fase: "F5"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_EAP - Requisito: Só em usos U-06, U-08, U-09 ou U-10 ativado (RQ-6.15) - Verificado por IDS complementar."
          req.pset: "CPset_CoberturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_004
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_EAP - Requisito: Só em usos U-06, U-08, U-09 ou U-10 ativado (RQ-6.15) - Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_004"
          ids.nome: "Requisito de cobertura"
          fase: "F6"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_EAP - Requisito: Só em usos U-06, U-08, U-09 ou U-10 ativado (RQ-6.15) - Verificado por IDS complementar."
          req.pset: "CPset_CoberturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_005
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_CEX - Requisito: Só em usos U-10 ativado (RQ-10.14) - Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_005"
          ids.nome: "Requisito de cobertura"
          fase: "F5"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_CEX - Requisito: Só em usos U-10 ativado (RQ-10.14) - Verificado por IDS complementar."
          req.pset: "CPset_CoberturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "U-10"
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_006
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_CEX - Requisito: Só em usos U-10 ativado (RQ-10.14) - Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_006"
          ids.nome: "Requisito de cobertura"
          fase: "F6"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_CEX - Requisito: Só em usos U-10 ativado (RQ-10.14) - Verificado por IDS complementar."
          req.pset: "CPset_CoberturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "U-10"
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_007
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_CEX - Requisito: Só em usos U-10 ativado (RQ-10.14) - Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_007"
          ids.nome: "Requisito de cobertura"
          fase: "F5"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_CEX - Requisito: Só em usos U-10 ativado (RQ-10.14) - Verificado por IDS complementar."
          req.pset: "CPset_CoberturaCustomizados"
          req.propriedade.nome: "StatusExecucao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "U-10"
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_008
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_CEX - Requisito: Só em usos U-10 ativado (RQ-10.14) - Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_008"
          ids.nome: "Requisito de cobertura"
          fase: "F6"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_CEX - Requisito: Só em usos U-10 ativado (RQ-10.14) - Verificado por IDS complementar."
          req.pset: "CPset_CoberturaCustomizados"
          req.propriedade.nome: "StatusExecucao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "U-10"
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_009
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - Esquema - Requisito: GlobalId exigido - Estabilidade entre revisões verificada por comparação (Verificação_T)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_009"
          ids.nome: "Requisito de cobertura"
          fase: "F0"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - Esquema - Requisito: GlobalId exigido - Estabilidade entre revisões verificada por comparação (Verificação_T)."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_010
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - Esquema - Requisito: GlobalId exigido - Estabilidade entre revisões verificada por comparação (Verificação_T)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_010"
          ids.nome: "Requisito de cobertura"
          fase: "F2"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - Esquema - Requisito: GlobalId exigido - Estabilidade entre revisões verificada por comparação (Verificação_T)."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_011
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - Esquema - Requisito: GlobalId exigido - Estabilidade entre revisões verificada por comparação (Verificação_T)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_011"
          ids.nome: "Requisito de cobertura"
          fase: "F3"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - Esquema - Requisito: GlobalId exigido - Estabilidade entre revisões verificada por comparação (Verificação_T)."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_012
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - Esquema - Requisito: GlobalId exigido - Estabilidade entre revisões verificada por comparação (Verificação_T)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_012"
          ids.nome: "Requisito de cobertura"
          fase: "F4"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - Esquema - Requisito: GlobalId exigido - Estabilidade entre revisões verificada por comparação (Verificação_T)."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_013
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - Esquema - Requisito: GlobalId exigido - Estabilidade entre revisões verificada por comparação (Verificação_T)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_013"
          ids.nome: "Requisito de cobertura"
          fase: "F5"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - Esquema - Requisito: GlobalId exigido - Estabilidade entre revisões verificada por comparação (Verificação_T)."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_014
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - Esquema - Requisito: GlobalId exigido - Estabilidade entre revisões verificada por comparação (Verificação_T)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_014"
          ids.nome: "Requisito de cobertura"
          fase: "F6"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - Esquema - Requisito: GlobalId exigido - Estabilidade entre revisões verificada por comparação (Verificação_T)."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_015
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - Esquema - Requisito: GlobalId exigido - Estabilidade entre revisões verificada por comparação (Verificação_T)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_015"
          ids.nome: "Requisito de cobertura"
          fase: "F7"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - Esquema - Requisito: GlobalId exigido - Estabilidade entre revisões verificada por comparação (Verificação_T)."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_016
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_016"
          ids.nome: "Requisito de cobertura"
          fase: "F0"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Atributo exigido."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_017
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_017"
          ids.nome: "Requisito de cobertura"
          fase: "F2"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Atributo exigido."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_018
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_018"
          ids.nome: "Requisito de cobertura"
          fase: "F3"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Atributo exigido."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_019
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_019"
          ids.nome: "Requisito de cobertura"
          fase: "F4"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Atributo exigido."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_020
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_020"
          ids.nome: "Requisito de cobertura"
          fase: "F5"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Atributo exigido."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_021
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_021"
          ids.nome: "Requisito de cobertura"
          fase: "F6"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Atributo exigido."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_022
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_022"
          ids.nome: "Requisito de cobertura"
          fase: "F7"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Atributo exigido."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_023
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_023"
          ids.nome: "Requisito de cobertura"
          fase: "F0"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Atributo exigido."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_024
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_024"
          ids.nome: "Requisito de cobertura"
          fase: "F3"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Atributo exigido."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_025
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_025"
          ids.nome: "Requisito de cobertura"
          fase: "F4"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Atributo exigido."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_026
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_026"
          ids.nome: "Requisito de cobertura"
          fase: "F5"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Atributo exigido."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_027
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_027"
          ids.nome: "Requisito de cobertura"
          fase: "F6"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Atributo exigido."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_028
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_028"
          ids.nome: "Requisito de cobertura"
          fase: "F7"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Atributo exigido."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_029
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.04(\.[0-9]{2})*"
          ids.id: "BIM_BR - Req_COB_029"
          ids.nome: "Requisito de cobertura"
          fase: "F0"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_030
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.04(\.[0-9]{2})*"
          ids.id: "BIM_BR - Req_COB_030"
          ids.nome: "Requisito de cobertura"
          fase: "F3"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_031
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.04(\.[0-9]{2})*"
          ids.id: "BIM_BR - Req_COB_031"
          ids.nome: "Requisito de cobertura"
          fase: "F4"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_032
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.04(\.[0-9]{2})*"
          ids.id: "BIM_BR - Req_COB_032"
          ids.nome: "Requisito de cobertura"
          fase: "F5"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_033
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.04(\.[0-9]{2})*"
          ids.id: "BIM_BR - Req_COB_033"
          ids.nome: "Requisito de cobertura"
          fase: "F6"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_034
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.04(\.[0-9]{2})*"
          ids.id: "BIM_BR - Req_COB_034"
          ids.nome: "Requisito de cobertura"
          fase: "F7"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_035
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito:  parte do Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_035"
          ids.nome: "Requisito de cobertura"
          fase: "F0"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito:  parte do Andar."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_036
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito:  parte do Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_036"
          ids.nome: "Requisito de cobertura"
          fase: "F2"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito:  parte do Andar."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_037
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito:  parte do Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_037"
          ids.nome: "Requisito de cobertura"
          fase: "F3"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito:  parte do Andar."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_038
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito:  parte do Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_038"
          ids.nome: "Requisito de cobertura"
          fase: "F4"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito:  parte do Andar."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_039
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito:  parte do Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_039"
          ids.nome: "Requisito de cobertura"
          fase: "F5"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito:  parte do Andar."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_040
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito:  parte do Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_040"
          ids.nome: "Requisito de cobertura"
          fase: "F6"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito:  parte do Andar."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_041
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito:  parte do Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_041"
          ids.nome: "Requisito de cobertura"
          fase: "F7"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito:  parte do Andar."
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_042
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: de localização."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_042"
          ids.nome: "Requisito de cobertura"
          fase: "F3"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: de localização."
          req.pset: "Pset_RoofCommon"
          req.propriedade.nome: "IsExternal"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_043
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: de localização."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_043"
          ids.nome: "Requisito de cobertura"
          fase: "F4"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: de localização."
          req.pset: "Pset_RoofCommon"
          req.propriedade.nome: "IsExternal"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_044
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: de localização."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_044"
          ids.nome: "Requisito de cobertura"
          fase: "F5"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: de localização."
          req.pset: "Pset_RoofCommon"
          req.propriedade.nome: "IsExternal"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_045
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: de localização."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_045"
          ids.nome: "Requisito de cobertura"
          fase: "F6"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: de localização."
          req.pset: "Pset_RoofCommon"
          req.propriedade.nome: "IsExternal"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_046
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: de área neta."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_046"
          ids.nome: "Requisito de cobertura"
          fase: "F4"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: de área neta."
          req.pset: "Qto_RoofBaseQuantities"
          req.propriedade.nome: "NetArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "exigido"
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_047
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: de área neta."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_047"
          ids.nome: "Requisito de cobertura"
          fase: "F5"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: de área neta."
          req.pset: "Qto_RoofBaseQuantities"
          req.propriedade.nome: "NetArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "exigido"
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_048
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: de área neta."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_048"
          ids.nome: "Requisito de cobertura"
          fase: "F6"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: de área neta."
          req.pset: "Qto_RoofBaseQuantities"
          req.propriedade.nome: "NetArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "exigido"
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_049
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: de área projetada."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_049"
          ids.nome: "Requisito de cobertura"
          fase: "F3"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: de área projetada."
          req.pset: "Qto_RoofBaseQuantities"
          req.propriedade.nome: "ProjectedArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "exigido"
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_050
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: de área projetada."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_050"
          ids.nome: "Requisito de cobertura"
          fase: "F4"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: de área projetada."
          req.pset: "Qto_RoofBaseQuantities"
          req.propriedade.nome: "ProjectedArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "exigido"
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_051
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: de área projetada."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_051"
          ids.nome: "Requisito de cobertura"
          fase: "F5"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: de área projetada."
          req.pset: "Qto_RoofBaseQuantities"
          req.propriedade.nome: "ProjectedArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "exigido"
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_COB_052
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: de área projetada."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_052"
          ids.nome: "Requisito de cobertura"
          fase: "F6"
          req.instrução: "Código: A-07 - Objeto: Cobertura ou telhado - IDS_Requisito: de área projetada."
          req.pset: "Qto_RoofBaseQuantities"
          req.propriedade.nome: "ProjectedArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "exigido"
          objeto: "Requisito de cobertura"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: BR_Req_de_Escada
        classe: BR.Arquitetura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          método.revit: "Especificacao_BR"
          ids.descrição: "Conteiner de especificação de Escadas do projeto. Em Fase de revisão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Escada"
          ids.nome: "Requisitos de Escadas"
          req.instrução: "Conteiner de especificação de Escadas do projeto. Em Fase de revisão."
          objeto: "Requisitos de Escadas"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_001
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_001"
          ids.nome: "Requisito de Escada"
          fase: "F3"
          req.instrução: "Código: A-08 - Objeto: Escada IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_002
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_002"
          ids.nome: "Requisito de Escada"
          fase: "F4"
          req.instrução: "Código: A-08 - Objeto: Escada IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_003
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_003"
          ids.nome: "Requisito de Escada"
          fase: "F5"
          req.instrução: "Código: A-08 - Objeto: Escada IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_004
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_004"
          ids.nome: "Requisito de Escada"
          fase: "F5"
          req.instrução: "Código: A-08 - Objeto: Escada IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "StatusExecucao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_005
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_005"
          ids.nome: "Requisito de Escada"
          fase: "F5"
          req.instrução: "Código: A-08 - Objeto: Escada IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_006
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_006"
          ids.nome: "Requisito de Escada"
          fase: "F6"
          req.instrução: "Código: A-08 - Objeto: Escada IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_007
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_007"
          ids.nome: "Requisito de Escada"
          fase: "F6"
          req.instrução: "Código: A-08 - Objeto: Escada IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "StatusExecucao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_008
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_008"
          ids.nome: "Requisito de Escada"
          fase: "F6"
          req.instrução: "Código: A-08 - Objeto: Escada IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_009
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_009"
          ids.nome: "Requisito de Escada"
          fase: "F0"
          req.instrução: "Código: A-08 - Objeto: Escada Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_010
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_010"
          ids.nome: "Requisito de Escada"
          fase: "F0"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Atributo exigido."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_011
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_011"
          ids.nome: "Requisito de Escada"
          fase: "F0"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Atributo exigido."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_012
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_012"
          ids.nome: "Requisito de Escada"
          fase: "F2"
          req.instrução: "Código: A-08 - Objeto: Escada Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_013
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_013"
          ids.nome: "Requisito de Escada"
          fase: "F2"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Atributo exigido."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_014
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_014"
          ids.nome: "Requisito de Escada"
          fase: "F3"
          req.instrução: "Código: A-08 - Objeto: Escada Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_015
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_015"
          ids.nome: "Requisito de Escada"
          fase: "F3"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Atributo exigido."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_016
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_016"
          ids.nome: "Requisito de Escada"
          fase: "F3"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Atributo exigido."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_017
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_017"
          ids.nome: "Requisito de Escada"
          fase: "F4"
          req.instrução: "Código: A-08 - Objeto: Escada Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_018
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_018"
          ids.nome: "Requisito de Escada"
          fase: "F4"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Atributo exigido."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_019
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_019"
          ids.nome: "Requisito de Escada"
          fase: "F4"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Atributo exigido."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_020
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_020"
          ids.nome: "Requisito de Escada"
          fase: "F5"
          req.instrução: "Código: A-08 - Objeto: Escada Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_021
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_021"
          ids.nome: "Requisito de Escada"
          fase: "F5"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Atributo exigido."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_022
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_022"
          ids.nome: "Requisito de Escada"
          fase: "F5"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Atributo exigido."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_023
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_023"
          ids.nome: "Requisito de Escada"
          fase: "F6"
          req.instrução: "Código: A-08 - Objeto: Escada Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_024
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_024"
          ids.nome: "Requisito de Escada"
          fase: "F6"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Atributo exigido."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_025
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_025"
          ids.nome: "Requisito de Escada"
          fase: "F6"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Atributo exigido."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_026
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_026"
          ids.nome: "Requisito de Escada"
          fase: "F7"
          req.instrução: "Código: A-08 - Objeto: Escada Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_027
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_027"
          ids.nome: "Requisito de Escada"
          fase: "F7"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Atributo exigido."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_028
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_028"
          ids.nome: "Requisito de Escada"
          fase: "F7"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Atributo exigido."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_029
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_ESC_029"
          ids.nome: "Requisito de Escada"
          fase: "F0"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_030
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_ESC_030"
          ids.nome: "Requisito de Escada"
          fase: "F3"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_031
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_ESC_031"
          ids.nome: "Requisito de Escada"
          fase: "F4"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_032
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_ESC_032"
          ids.nome: "Requisito de Escada"
          fase: "F5"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_033
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_ESC_033"
          ids.nome: "Requisito de Escada"
          fase: "F6"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_034
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_ESC_034"
          ids.nome: "Requisito de Escada"
          fase: "F7"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_035
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_035"
          ids.nome: "Requisito de Escada"
          fase: "F0"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Parte de Andar."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_036
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_036"
          ids.nome: "Requisito de Escada"
          fase: "F2"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Parte de Andar."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_037
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_037"
          ids.nome: "Requisito de Escada"
          fase: "F3"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Parte de Andar."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_038
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_038"
          ids.nome: "Requisito de Escada"
          fase: "F4"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Parte de Andar."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_039
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_039"
          ids.nome: "Requisito de Escada"
          fase: "F5"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Parte de Andar."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_040
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_040"
          ids.nome: "Requisito de Escada"
          fase: "F6"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Parte de Andar."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_041
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_041"
          ids.nome: "Requisito de Escada"
          fase: "F7"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Parte de Andar."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_042
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "G·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_042"
          ids.nome: "Requisito de Escada"
          fase: "F0"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_043
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "G·3D·R"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_043"
          ids.nome: "Requisito de Escada"
          fase: "F2"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_044
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "G·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_044"
          ids.nome: "Requisito de Escada"
          fase: "F3"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_045
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_045"
          ids.nome: "Requisito de Escada"
          fase: "F4"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_046
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_046"
          ids.nome: "Requisito de Escada"
          fase: "F5"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_047
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_047"
          ids.nome: "Requisito de Escada"
          fase: "F6"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_048
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_048"
          ids.nome: "Requisito de Escada"
          fase: "F7"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_049
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: NumberOfRiser."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_049"
          ids.nome: "Requisito de Escada"
          fase: "F3"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: NumberOfRiser."
          req.pset: "Pset_StairCommon"
          req.propriedade.nome: "NumberOfRiser"
          req.propriedade.tipo: "IFCCOUNTMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_050
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: RiserHeight."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_050"
          ids.nome: "Requisito de Escada"
          fase: "F3"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: RiserHeight."
          req.pset: "Pset_StairCommon"
          req.propriedade.nome: "RiserHeight"
          req.propriedade.tipo: "IFCPOSITIVELENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_051
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: TreadLength."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_051"
          ids.nome: "Requisito de Escada"
          fase: "F3"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: TreadLength."
          req.pset: "TreadLength"
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_052
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: FireExit."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_052"
          ids.nome: "Requisito de Escada"
          fase: "F3"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: FireExit."
          req.pset: "Pset_StairCommon"
          req.propriedade.nome: "FireExit"
          req.propriedade.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "FALSE"
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_053
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: HandicapAccessible."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_053"
          ids.nome: "Requisito de Escada"
          fase: "F3"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: HandicapAccessible."
          req.pset: "Pset_StairCommon"
          req.propriedade.nome: "HandicapAccessible"
          req.propriedade.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_054
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: NumberOfRiser."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_054"
          ids.nome: "Requisito de Escada"
          fase: "F4"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: NumberOfRiser."
          req.pset: "Pset_StairCommon"
          req.propriedade.nome: "NumberOfRiser"
          req.propriedade.tipo: "IFCCOUNTMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_055
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: RiserHeight."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_055"
          ids.nome: "Requisito de Escada"
          fase: "F4"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: RiserHeight."
          req.pset: "Pset_StairCommon"
          req.propriedade.nome: "RiserHeight"
          req.propriedade.tipo: "IFCPOSITIVELENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_056
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: TreadLength."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_056"
          ids.nome: "Requisito de Escada"
          fase: "F4"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: TreadLength."
          req.pset: "Pset_StairCommon"
          req.propriedade.nome: "TreadLength"
          req.propriedade.tipo: "IFCPOSITIVELENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_057
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: FireExit."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_057"
          ids.nome: "Requisito de Escada"
          fase: "F4"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: FireExit."
          req.pset: "Pset_StairCommon"
          req.propriedade.nome: "FireExit"
          req.propriedade.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "FALSE"
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_058
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: HandicapAccessible."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_058"
          ids.nome: "Requisito de Escada"
          fase: "F4"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: HandicapAccessible."
          req.pset: "Pset_StairCommon"
          req.propriedade.nome: "HandicapAccessible"
          req.propriedade.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_059
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: NumberOfRiser."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_059"
          ids.nome: "Requisito de Escada"
          fase: "F5"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: NumberOfRiser."
          req.pset: "Pset_StairCommon"
          req.propriedade.nome: "NumberOfRiser"
          req.propriedade.tipo: "IFCCOUNTMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_060
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: RiserHeight."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_060"
          ids.nome: "Requisito de Escada"
          fase: "F5"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: RiserHeight."
          req.pset: "Pset_StairCommon"
          req.propriedade.nome: "RiserHeight"
          req.propriedade.tipo: "IFCPOSITIVELENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_061
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: TreadLength."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_061"
          ids.nome: "Requisito de Escada"
          fase: "F5"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: TreadLength."
          req.pset: "Pset_StairCommon"
          req.propriedade.nome: "TreadLength"
          req.propriedade.tipo: "IFCPOSITIVELENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_062
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: FireExit."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_062"
          ids.nome: "Requisito de Escada"
          fase: "F5"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: FireExit."
          req.pset: "Pset_StairCommon"
          req.propriedade.nome: "FireExit"
          req.propriedade.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "FALSE"
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_063
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: HandicapAccessible."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_063"
          ids.nome: "Requisito de Escada"
          fase: "F5"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: HandicapAccessible."
          req.pset: "Pset_StairCommon"
          req.propriedade.nome: "HandicapAccessible"
          req.propriedade.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_064
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: NumberOfRiser."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_064"
          ids.nome: "Requisito de Escada"
          fase: "F6"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: NumberOfRiser."
          req.pset: "Pset_StairCommon"
          req.propriedade.nome: "NumberOfRiser"
          req.propriedade.tipo: "IFCCOUNTMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_065
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: RiserHeight."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_065"
          ids.nome: "Requisito de Escada"
          fase: "F6"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: RiserHeight."
          req.pset: "Pset_StairCommon"
          req.propriedade.nome: "RiserHeight"
          req.propriedade.tipo: "IFCPOSITIVELENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_066
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: TreadLength."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_066"
          ids.nome: "Requisito de Escada"
          fase: "F6"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: TreadLength."
          req.pset: "Pset_StairCommon"
          req.propriedade.nome: "TreadLength"
          req.propriedade.tipo: "IFCPOSITIVELENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_067
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: FireExit."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_067"
          ids.nome: "Requisito de Escada"
          fase: "F6"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: FireExit."
          req.pset: "Pset_StairCommon"
          req.propriedade.nome: "FireExit"
          req.propriedade.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "FALSE"
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ESC_068
        classe: BR.A.Escada
        Fatos:
          é.pertencente.a: "BR_Req_de_Escada"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-08 - Objeto: Escada - Requisito: HandicapAccessible."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ESC_068"
          ids.nome: "Requisito de Escada"
          fase: "F6"
          req.instrução: "Código: A-08 - Objeto: Escada - Requisito: HandicapAccessible."
          req.pset: "Pset_StairCommon"
          req.propriedade.nome: "HandicapAccessible"
          req.propriedade.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"
          objeto: "Requisito de Escada"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: BR_Req_de_Forro
        classe: BR.Arquitetura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          método.revit: "Especificacao_BR"
          ids.descrição: "Conteiner de especificação de Forros do projeto. Em Fase de revisão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Forro"
          ids.nome: "Requisitos de Forros"
          req.instrução: "Conteiner de especificação de Forros do projeto. Em Fase de revisão."
          objeto: "Requisitos de Forros"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_001
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_001"
          ids.nome: "Requisito de Forro"
          fase: "F3"
          req.instrução: "Código: A-05 - Objeto: Forro IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_002
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_002"
          ids.nome: "Requisito de Forro"
          fase: "F4"
          req.instrução: "Código: A-05 - Objeto: Forro IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_003
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_003"
          ids.nome: "Requisito de Forro"
          fase: "F5"
          req.instrução: "Código: A-05 - Objeto: Forro IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_004
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_004"
          ids.nome: "Requisito de Forro"
          fase: "F5"
          req.instrução: "Código: A-05 - Objeto: Forro IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "StatusExecucao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_005
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_005"
          ids.nome: "Requisito de Forro"
          fase: "F5"
          req.instrução: "Código: A-05 - Objeto: Forro IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_006
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_006"
          ids.nome: "Requisito de Forro"
          fase: "F6"
          req.instrução: "Código: A-05 - Objeto: Forro IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_007
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_007"
          ids.nome: "Requisito de Forro"
          fase: "F6"
          req.instrução: "Código: A-05 - Objeto: Forro IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "StatusExecucao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_008
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_008"
          ids.nome: "Requisito de Forro"
          fase: "F6"
          req.instrução: "Código: A-05 - Objeto: Forro IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_009
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_009"
          ids.nome: "Requisito de Forro"
          fase: "F0"
          req.instrução: "Código: A-05 - Objeto: Forro Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_010
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_010"
          ids.nome: "Requisito de Forro"
          fase: "F0"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Atributo exigido."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_011
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_011"
          ids.nome: "Requisito de Forro"
          fase: "F0"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Atributo exigido."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_012
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_012"
          ids.nome: "Requisito de Forro"
          fase: "F2"
          req.instrução: "Código: A-05 - Objeto: Forro Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_013
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_013"
          ids.nome: "Requisito de Forro"
          fase: "F2"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Atributo exigido."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_014
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_014"
          ids.nome: "Requisito de Forro"
          fase: "F3"
          req.instrução: "Código: A-05 - Objeto: Forro Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_015
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_015"
          ids.nome: "Requisito de Forro"
          fase: "F3"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Atributo exigido."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_016
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_016"
          ids.nome: "Requisito de Forro"
          fase: "F3"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Atributo exigido."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_017
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_017"
          ids.nome: "Requisito de Forro"
          fase: "F4"
          req.instrução: "Código: A-05 - Objeto: Forro Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_018
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_018"
          ids.nome: "Requisito de Forro"
          fase: "F4"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Atributo exigido."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_019
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_019"
          ids.nome: "Requisito de Forro"
          fase: "F4"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Atributo exigido."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_020
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_020"
          ids.nome: "Requisito de Forro"
          fase: "F5"
          req.instrução: "Código: A-05 - Objeto: Forro Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_021
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_021"
          ids.nome: "Requisito de Forro"
          fase: "F5"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Atributo exigido."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_022
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_022"
          ids.nome: "Requisito de Forro"
          fase: "F5"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Atributo exigido."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_023
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_023"
          ids.nome: "Requisito de Forro"
          fase: "F6"
          req.instrução: "Código: A-05 - Objeto: Forro Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_024
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_024"
          ids.nome: "Requisito de Forro"
          fase: "F6"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Atributo exigido."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_025
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_025"
          ids.nome: "Requisito de Forro"
          fase: "F6"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Atributo exigido."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_026
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_026"
          ids.nome: "Requisito de Forro"
          fase: "F7"
          req.instrução: "Código: A-05 - Objeto: Forro Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_027
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_027"
          ids.nome: "Requisito de Forro"
          fase: "F7"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Atributo exigido."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_028
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_028"
          ids.nome: "Requisito de Forro"
          fase: "F7"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Atributo exigido."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_029
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_FOR_029"
          ids.nome: "Requisito de Forro"
          fase: "F0"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_030
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_FOR_030"
          ids.nome: "Requisito de Forro"
          fase: "F3"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_031
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_FOR_031"
          ids.nome: "Requisito de Forro"
          fase: "F4"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_032
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_FOR_032"
          ids.nome: "Requisito de Forro"
          fase: "F5"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_033
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_FOR_033"
          ids.nome: "Requisito de Forro"
          fase: "F6"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_034
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_FOR_034"
          ids.nome: "Requisito de Forro"
          fase: "F7"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_035
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_035"
          ids.nome: "Requisito de Forro"
          fase: "F0"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Parte de Andar."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_036
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_036"
          ids.nome: "Requisito de Forro"
          fase: "F2"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Parte de Andar."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_037
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_037"
          ids.nome: "Requisito de Forro"
          fase: "F3"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Parte de Andar."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_038
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_038"
          ids.nome: "Requisito de Forro"
          fase: "F4"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Parte de Andar."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_039
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_039"
          ids.nome: "Requisito de Forro"
          fase: "F5"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Parte de Andar."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_040
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_040"
          ids.nome: "Requisito de Forro"
          fase: "F6"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Parte de Andar."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_041
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_041"
          ids.nome: "Requisito de Forro"
          fase: "F7"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Parte de Andar."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_042
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "G·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_042"
          ids.nome: "Requisito de Forro"
          fase: "F0"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_043
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "G·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_043"
          ids.nome: "Requisito de Forro"
          fase: "F3"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_044
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_044"
          ids.nome: "Requisito de Forro"
          fase: "F4"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_045
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_045"
          ids.nome: "Requisito de Forro"
          fase: "F5"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_046
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_046"
          ids.nome: "Requisito de Forro"
          fase: "F6"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_047
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_047"
          ids.nome: "Requisito de Forro"
          fase: "F7"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_048
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Propriedade Pset_CoveringCommon.Finish (IFCTEXT)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_048"
          ids.nome: "Requisito de Forro"
          fase: "F3"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Propriedade Pset_CoveringCommon.Finish (IFCTEXT)."
          req.pset: "Pset_CoveringCommon"
          req.propriedade.nome: "Finish"
          req.propriedade.tipo: "IFCTEXT"
          req.propriedade.valor: "Valor de acabamento"
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_049
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Propriedade Pset_CoveringCommon.Finish (IFCTEXT)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_049"
          ids.nome: "Requisito de Forro"
          fase: "F4"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Propriedade Pset_CoveringCommon.Finish (IFCTEXT)."
          req.pset: "Pset_CoveringCommon"
          req.propriedade.nome: "Finish"
          req.propriedade.tipo: "IFCTEXT"
          req.propriedade.valor: "Valor de acabamento"
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_050
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Propriedade Pset_CoveringCommon.Finish (IFCTEXT)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_050"
          ids.nome: "Requisito de Forro"
          fase: "F5"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Propriedade Pset_CoveringCommon.Finish (IFCTEXT)."
          req.pset: "Pset_CoveringCommon"
          req.propriedade.nome: "Finish"
          req.propriedade.tipo: "IFCTEXT"
          req.propriedade.valor: "Valor de acabamento"
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_051
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: Propriedade Pset_CoveringCommon.Finish (IFCTEXT)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_051"
          ids.nome: "Requisito de Forro"
          fase: "F6"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: Propriedade Pset_CoveringCommon.Finish (IFCTEXT)."
          req.pset: "Pset_CoveringCommon"
          req.propriedade.nome: "Finish"
          req.propriedade.tipo: "IFCTEXT"
          req.propriedade.valor: "Valor de acabamento"
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_052
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: NetArea."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_052"
          ids.nome: "Requisito de Forro"
          fase: "F3"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: NetArea."
          req.pset: "Qto_CoveringBaseQuantities"
          req.propriedade.nome: "NetArea"
          req.propriedade.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_053
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: NetArea."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_053"
          ids.nome: "Requisito de Forro"
          fase: "F4"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: NetArea."
          req.pset: "Qto_CoveringBaseQuantities"
          req.propriedade.nome: "NetArea"
          req.propriedade.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_054
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: NetArea."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_054"
          ids.nome: "Requisito de Forro"
          fase: "F5"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: NetArea."
          req.pset: "Qto_CoveringBaseQuantities"
          req.propriedade.nome: "NetArea"
          req.propriedade.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_FOR_055
        classe: BR.A.Forro
        Fatos:
          é.pertencente.a: "BR_Req_de_Forro"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-05 - Objeto: Forro - Requisito: NetArea."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CEILING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FOR_055"
          ids.nome: "Requisito de Forro"
          fase: "F6"
          req.instrução: "Código: A-05 - Objeto: Forro - Requisito: NetArea."
          req.pset: "Qto_CoveringBaseQuantities"
          req.propriedade.nome: "NetArea"
          req.propriedade.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Forro"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: BR_Req_de_GuardaC
        classe: BR.Arquitetura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          método.revit: "Especificacao_BR"
          ids.descrição: "Conteiner de especificação de Guarda-Corpos do projeto. Em Fase de revisão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_GuardaC"
          ids.nome: "Requisitos de Guarda-corpos"
          req.instrução: "Conteiner de especificação de Guarda-Corpos do projeto. Em Fase de revisão."
          objeto: "Requisitos de Guarda-corpos"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_001
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_001"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F3"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_002
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_002"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F4"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_003
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_003"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F5"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_004
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_004"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F5"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "StatusExecucao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_005
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_005"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F5"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_006
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_006"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F6"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_007
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_007"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F6"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "StatusExecucao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_008
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_008"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F6"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_009
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_009"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F0"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_010
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_010"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F0"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Atributo exigido."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_011
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_011"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F0"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Atributo exigido."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_012
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_012"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F2"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_013
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_013"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F2"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Atributo exigido."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_014
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_014"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F3"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_015
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_015"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F3"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Atributo exigido."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_016
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_016"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F3"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Atributo exigido."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_017
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_017"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F4"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_018
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_018"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F4"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Atributo exigido."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_019
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_019"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F4"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Atributo exigido."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_020
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_020"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F5"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_021
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_021"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F5"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Atributo exigido."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_022
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_022"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F5"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Atributo exigido."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_023
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_023"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F6"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_024
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_024"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F6"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Atributo exigido."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_025
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_025"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F6"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Atributo exigido."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_026
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_026"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F7"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_027
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_027"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F7"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Atributo exigido."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_028
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_028"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F7"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Atributo exigido."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_029
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_GUC_029"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F0"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_030
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_GUC_030"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F3"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_031
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_GUC_031"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F4"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_032
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_GUC_032"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F5"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_033
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_GUC_033"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F6"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_034
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_GUC_034"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F7"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_035
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_035"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F0"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Parte de Andar."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_036
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_036"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F2"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Parte de Andar."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_037
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_037"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F3"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Parte de Andar."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_038
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_038"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F4"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Parte de Andar."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_039
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_039"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F5"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Parte de Andar."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_040
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_040"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F6"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Parte de Andar."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_041
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_041"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F7"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Parte de Andar."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_042
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "G·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_042"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F0"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_043
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "G·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_043"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F3"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_044
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_044"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F4"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_045
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_045"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F5"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_046
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_046"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F6"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_047
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_047"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F7"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_048
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Height."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_048"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F3"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Height."
          req.pset: "Pset_RailingCommon"
          req.propriedade.nome: "Height"
          req.propriedade.tipo: "IFCPOSITIVELENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_049
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Height."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_049"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F4"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Height."
          req.pset: "Pset_RailingCommon"
          req.propriedade.nome: "Height"
          req.propriedade.tipo: "IFCPOSITIVELENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_050
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Height."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_050"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F5"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Height."
          req.pset: "Pset_RailingCommon"
          req.propriedade.nome: "Height"
          req.propriedade.tipo: "IFCPOSITIVELENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_051
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Height."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_051"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F6"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Height."
          req.pset: "Pset_RailingCommon"
          req.propriedade.nome: "Height"
          req.propriedade.tipo: "IFCPOSITIVELENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_052
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Length."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_052"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F3"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Length."
          req.pset: "Qto_RailingBaseQuantities"
          req.propriedade.nome: "Length"
          req.propriedade.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_053
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Length."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_053"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F4"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Length."
          req.pset: "Qto_RailingBaseQuantities"
          req.propriedade.nome: "Length"
          req.propriedade.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_054
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Length."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_054"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F5"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Length."
          req.pset: "Qto_RailingBaseQuantities"
          req.propriedade.nome: "Length"
          req.propriedade.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_GUC_055
        classe: BR.A.Guarda.Corpo
        Fatos:
          é.pertencente.a: "BR_Req_de_GuardaC"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Length."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          ids.entidade.tipo: "[ GUARDRAIL : HANDRAIL ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_GUC_055"
          ids.nome: "Requisito de Guarda-corpo"
          fase: "F6"
          req.instrução: "Código: A-10 - Objeto: Guarda-corpo ou corrimão - Requisito: Length."
          req.pset: "Qto_RailingBaseQuantities"
          req.propriedade.nome: "Length"
          req.propriedade.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Guarda-corpo"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: BR_Req_de_Janela
        classe: BR.Arquitetura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          método.revit: "Especificacao_BR"
          ids.descrição: "Conteiner de especificação de Janelas do projeto. Em Fase de revisão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Janela"
          ids.nome: "Requisitos de Janelas"
          req.instrução: "Conteiner de especificação de Janelas do projeto. Em Fase de revisão."
          objeto: "Requisitos de Janelas"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_001
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_001"
          ids.nome: "Requisito de Janela"
          fase: "F3"
          req.instrução: "Código: A-03 - Objeto: Janela IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_002
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_002"
          ids.nome: "Requisito de Janela"
          fase: "F4"
          req.instrução: "Código: A-03 - Objeto: Janela IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_003
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_003"
          ids.nome: "Requisito de Janela"
          fase: "F5"
          req.instrução: "Código: A-03 - Objeto: Janela IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_004
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_004"
          ids.nome: "Requisito de Janela"
          fase: "F5"
          req.instrução: "Código: A-03 - Objeto: Janela IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "StatusExecucao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_005
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_005"
          ids.nome: "Requisito de Janela"
          fase: "F5"
          req.instrução: "Código: A-03 - Objeto: Janela IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_006
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_006"
          ids.nome: "Requisito de Janela"
          fase: "F6"
          req.instrução: "Código: A-03 - Objeto: Janela IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_007
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_007"
          ids.nome: "Requisito de Janela"
          fase: "F6"
          req.instrução: "Código: A-03 - Objeto: Janela IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "StatusExecucao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_008
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_008"
          ids.nome: "Requisito de Janela"
          fase: "F6"
          req.instrução: "Código: A-03 - Objeto: Janela IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_009
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_009"
          ids.nome: "Requisito de Janela"
          fase: "F0"
          req.instrução: "Código: A-03 - Objeto: Janela Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_010
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_010"
          ids.nome: "Requisito de Janela"
          fase: "F0"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Atributo exigido."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_011
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_011"
          ids.nome: "Requisito de Janela"
          fase: "F0"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Atributo exigido."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_012
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_012"
          ids.nome: "Requisito de Janela"
          fase: "F2"
          req.instrução: "Código: A-03 - Objeto: Janela Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_013
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_013"
          ids.nome: "Requisito de Janela"
          fase: "F2"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Atributo exigido."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_014
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_014"
          ids.nome: "Requisito de Janela"
          fase: "F3"
          req.instrução: "Código: A-03 - Objeto: Janela Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_015
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_015"
          ids.nome: "Requisito de Janela"
          fase: "F3"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Atributo exigido."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_016
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_016"
          ids.nome: "Requisito de Janela"
          fase: "F3"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Atributo exigido."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_017
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_017"
          ids.nome: "Requisito de Janela"
          fase: "F4"
          req.instrução: "Código: A-03 - Objeto: Janela Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_018
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_018"
          ids.nome: "Requisito de Janela"
          fase: "F4"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Atributo exigido."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_019
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_019"
          ids.nome: "Requisito de Janela"
          fase: "F4"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Atributo exigido."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_020
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_020"
          ids.nome: "Requisito de Janela"
          fase: "F5"
          req.instrução: "Código: A-03 - Objeto: Janela Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_021
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_021"
          ids.nome: "Requisito de Janela"
          fase: "F5"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Atributo exigido."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_022
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_022"
          ids.nome: "Requisito de Janela"
          fase: "F5"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Atributo exigido."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_023
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_023"
          ids.nome: "Requisito de Janela"
          fase: "F6"
          req.instrução: "Código: A-03 - Objeto: Janela Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_024
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_024"
          ids.nome: "Requisito de Janela"
          fase: "F6"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Atributo exigido."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_025
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_025"
          ids.nome: "Requisito de Janela"
          fase: "F6"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Atributo exigido."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_026
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_026"
          ids.nome: "Requisito de Janela"
          fase: "F7"
          req.instrução: "Código: A-03 - Objeto: Janela Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_027
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_027"
          ids.nome: "Requisito de Janela"
          fase: "F7"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Atributo exigido."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_028
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_028"
          ids.nome: "Requisito de Janela"
          fase: "F7"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Atributo exigido."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_029
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_JAN_029"
          ids.nome: "Requisito de Janela"
          fase: "F0"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_030
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_JAN_030"
          ids.nome: "Requisito de Janela"
          fase: "F3"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_031
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_JAN_031"
          ids.nome: "Requisito de Janela"
          fase: "F4"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_032
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_JAN_032"
          ids.nome: "Requisito de Janela"
          fase: "F5"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_033
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_JAN_033"
          ids.nome: "Requisito de Janela"
          fase: "F6"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_034
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_JAN_034"
          ids.nome: "Requisito de Janela"
          fase: "F7"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_035
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_035"
          ids.nome: "Requisito de Janela"
          fase: "F0"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Parte de Andar."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_036
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_036"
          ids.nome: "Requisito de Janela"
          fase: "F2"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Parte de Andar."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_037
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_037"
          ids.nome: "Requisito de Janela"
          fase: "F3"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Parte de Andar."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_038
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_038"
          ids.nome: "Requisito de Janela"
          fase: "F4"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Parte de Andar."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_039
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_039"
          ids.nome: "Requisito de Janela"
          fase: "F5"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Parte de Andar."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_040
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_040"
          ids.nome: "Requisito de Janela"
          fase: "F6"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Parte de Andar."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_041
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_041"
          ids.nome: "Requisito de Janela"
          fase: "F7"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Parte de Andar."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_042
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "G·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_042"
          ids.nome: "Requisito de Janela"
          fase: "F0"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_043
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "S·3D·R"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_043"
          ids.nome: "Requisito de Janela"
          fase: "F2"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_044
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "G·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_044"
          ids.nome: "Requisito de Janela"
          fase: "F3"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_045
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_045"
          ids.nome: "Requisito de Janela"
          fase: "F4"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_046
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_046"
          ids.nome: "Requisito de Janela"
          fase: "F5"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_047
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_047"
          ids.nome: "Requisito de Janela"
          fase: "F6"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_048
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_048"
          ids.nome: "Requisito de Janela"
          fase: "F7"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_049
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: IsExternal."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_049"
          ids.nome: "Requisito de Janela"
          fase: "F3"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: IsExternal."
          req.pset: "Pset_WindowCommon"
          req.propriedade.nome: "IsExternal"
          req.propriedade.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_050
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: IsExternal."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_050"
          ids.nome: "Requisito de Janela"
          fase: "F4"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: IsExternal."
          req.pset: "Pset_WindowCommon"
          req.propriedade.nome: "IsExternal"
          req.propriedade.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_051
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: IsExternal."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_051"
          ids.nome: "Requisito de Janela"
          fase: "F5"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: IsExternal."
          req.pset: "Pset_WindowCommon"
          req.propriedade.nome: "IsExternal"
          req.propriedade.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_052
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: IsExternal."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_052"
          ids.nome: "Requisito de Janela"
          fase: "F6"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: IsExternal."
          req.pset: "Pset_WindowCommon"
          req.propriedade.nome: "IsExternal"
          req.propriedade.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_053
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Width."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_053"
          ids.nome: "Requisito de Janela"
          fase: "F3"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Width."
          req.pset: "Qto_WindowBaseQuantities"
          req.propriedade.nome: "Width"
          req.propriedade.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_054
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Height."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_054"
          ids.nome: "Requisito de Janela"
          fase: "F3"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Height."
          req.pset: "Qto_WindowBaseQuantities"
          req.propriedade.nome: "Height"
          req.propriedade.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_055
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Area."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_055"
          ids.nome: "Requisito de Janela"
          fase: "F3"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Area."
          req.pset: "Qto_WindowBaseQuantities"
          req.propriedade.nome: "Area"
          req.propriedade.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_056
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Width."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_056"
          ids.nome: "Requisito de Janela"
          fase: "F4"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Width."
          req.pset: "Qto_WindowBaseQuantities"
          req.propriedade.nome: "Width"
          req.propriedade.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_057
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Height."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_057"
          ids.nome: "Requisito de Janela"
          fase: "F4"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Height."
          req.pset: "Qto_WindowBaseQuantities"
          req.propriedade.nome: "Height"
          req.propriedade.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_058
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Area."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_058"
          ids.nome: "Requisito de Janela"
          fase: "F4"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Area."
          req.pset: "Qto_WindowBaseQuantities"
          req.propriedade.nome: "Area"
          req.propriedade.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_059
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Width."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_059"
          ids.nome: "Requisito de Janela"
          fase: "F5"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Width."
          req.pset: "Qto_WindowBaseQuantities"
          req.propriedade.nome: "Width"
          req.propriedade.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_060
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Height."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_060"
          ids.nome: "Requisito de Janela"
          fase: "F5"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Height."
          req.pset: "Qto_WindowBaseQuantities"
          req.propriedade.nome: "Height"
          req.propriedade.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_061
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Area."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_061"
          ids.nome: "Requisito de Janela"
          fase: "F5"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Area."
          req.pset: "Qto_WindowBaseQuantities"
          req.propriedade.nome: "Area"
          req.propriedade.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_062
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Width."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_062"
          ids.nome: "Requisito de Janela"
          fase: "F6"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Width."
          req.pset: "Qto_WindowBaseQuantities"
          req.propriedade.nome: "Width"
          req.propriedade.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_063
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Height."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_063"
          ids.nome: "Requisito de Janela"
          fase: "F6"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Height."
          req.pset: "Qto_WindowBaseQuantities"
          req.propriedade.nome: "Height"
          req.propriedade.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_064
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela - Requisito: Area."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_064"
          ids.nome: "Requisito de Janela"
          fase: "F6"
          req.instrução: "Código: A-03 - Objeto: Janela - Requisito: Area."
          req.pset: "Qto_WindowBaseQuantities"
          req.propriedade.nome: "Area"
          req.propriedade.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_065
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela Verificação_T - Requisito: Name do tipo conferido no quadro de esquadrias/equipamentos; IDS 1.0 não expressa exigência de tipo com nome livre de forma útil."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_065"
          ids.nome: "Requisito de Janela"
          fase: "F3"
          req.instrução: "Código: A-03 - Objeto: Janela Verificação_T - Requisito: Name do tipo conferido no quadro de esquadrias/equipamentos; IDS 1.0 não expressa exigência de tipo com nome livre de forma útil."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_066
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela Verificação_T - Requisito: Name do tipo conferido no quadro de esquadrias/equipamentos; IDS 1.0 não expressa exigência de tipo com nome livre de forma útil."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_066"
          ids.nome: "Requisito de Janela"
          fase: "F4"
          req.instrução: "Código: A-03 - Objeto: Janela Verificação_T - Requisito: Name do tipo conferido no quadro de esquadrias/equipamentos; IDS 1.0 não expressa exigência de tipo com nome livre de forma útil."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_067
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela Verificação_T - Requisito: Name do tipo conferido no quadro de esquadrias/equipamentos; IDS 1.0 não expressa exigência de tipo com nome livre de forma útil."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_067"
          ids.nome: "Requisito de Janela"
          fase: "F5"
          req.instrução: "Código: A-03 - Objeto: Janela Verificação_T - Requisito: Name do tipo conferido no quadro de esquadrias/equipamentos; IDS 1.0 não expressa exigência de tipo com nome livre de forma útil."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_068
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Janela"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela Verificação_T - Requisito: Name do tipo conferido no quadro de esquadrias/equipamentos; IDS 1.0 não expressa exigência de tipo com nome livre de forma útil."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_068"
          ids.nome: "Requisito de Janela"
          fase: "F6"
          req.instrução: "Código: A-03 - Objeto: Janela Verificação_T - Requisito: Name do tipo conferido no quadro de esquadrias/equipamentos; IDS 1.0 não expressa exigência de tipo com nome livre de forma útil."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_JAN_069
        classe: BR.A.Janela
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-03 - Objeto: Janela Verificação_T - Requisito: Name do tipo conferido no quadro de esquadrias/equipamentos; IDS 1.0 não expressa exigência de tipo com nome livre de forma útil."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          ids.entidade.tipo: "[ WINDOW ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_JAN_069"
          ids.nome: "Requisito de Janela"
          fase: "F7"
          req.instrução: "Código: A-03 - Objeto: Janela Verificação_T - Requisito: Name do tipo conferido no quadro de esquadrias/equipamentos; IDS 1.0 não expressa exigência de tipo com nome livre de forma útil."
          objeto: "Requisito de Janela"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: BR_Req_de_Porta
        classe: BR.Arquitetura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          método.revit: "Especificacao_BR"
          ids.descrição: "Conteiner de especificação de Portas do projeto. Em Fase de revisão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Porta"
          ids.nome: "Requisitos de Portas"
          req.instrução: "Conteiner de especificação de Portas do projeto. Em Fase de revisão."
          objeto: "Requisitos de Portas"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_001
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_001"
          ids.nome: "Requisito de Porta"
          fase: "F3"
          req.instrução: "Código: A-02 - Objeto: Porta IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_002
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_002"
          ids.nome: "Requisito de Porta"
          fase: "F4"
          req.instrução: "Código: A-02 - Objeto: Porta IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_003
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_003"
          ids.nome: "Requisito de Porta"
          fase: "F5"
          req.instrução: "Código: A-02 - Objeto: Porta IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_004
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_004"
          ids.nome: "Requisito de Porta"
          fase: "F5"
          req.instrução: "Código: A-02 - Objeto: Porta IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "StatusExecucao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_005
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_005"
          ids.nome: "Requisito de Porta"
          fase: "F5"
          req.instrução: "Código: A-02 - Objeto: Porta IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_006
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_006"
          ids.nome: "Requisito de Porta"
          fase: "F6"
          req.instrução: "Código: A-02 - Objeto: Porta IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_007
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_007"
          ids.nome: "Requisito de Porta"
          fase: "F6"
          req.instrução: "Código: A-02 - Objeto: Porta IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "StatusExecucao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_008
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_008"
          ids.nome: "Requisito de Porta"
          fase: "F6"
          req.instrução: "Código: A-02 - Objeto: Porta IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_009
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_009"
          ids.nome: "Requisito de Porta"
          fase: "F0"
          req.instrução: "Código: A-02 - Objeto: Porta Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_010
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_010"
          ids.nome: "Requisito de Porta"
          fase: "F0"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Atributo exigido."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_011
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_011"
          ids.nome: "Requisito de Porta"
          fase: "F0"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Atributo exigido."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_012
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_012"
          ids.nome: "Requisito de Porta"
          fase: "F2"
          req.instrução: "Código: A-02 - Objeto: Porta Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_013
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_013"
          ids.nome: "Requisito de Porta"
          fase: "F2"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Atributo exigido."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_014
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_014"
          ids.nome: "Requisito de Porta"
          fase: "F3"
          req.instrução: "Código: A-02 - Objeto: Porta Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_015
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_015"
          ids.nome: "Requisito de Porta"
          fase: "F3"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Atributo exigido."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_016
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_016"
          ids.nome: "Requisito de Porta"
          fase: "F3"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Atributo exigido."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_017
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_017"
          ids.nome: "Requisito de Porta"
          fase: "F4"
          req.instrução: "Código: A-02 - Objeto: Porta Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_018
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_018"
          ids.nome: "Requisito de Porta"
          fase: "F4"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Atributo exigido."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_019
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_019"
          ids.nome: "Requisito de Porta"
          fase: "F4"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Atributo exigido."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_020
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_020"
          ids.nome: "Requisito de Porta"
          fase: "F5"
          req.instrução: "Código: A-02 - Objeto: Porta Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_021
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_021"
          ids.nome: "Requisito de Porta"
          fase: "F5"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Atributo exigido."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_022
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_022"
          ids.nome: "Requisito de Porta"
          fase: "F5"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Atributo exigido."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_023
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_023"
          ids.nome: "Requisito de Porta"
          fase: "F6"
          req.instrução: "Código: A-02 - Objeto: Porta Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_024
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_024"
          ids.nome: "Requisito de Porta"
          fase: "F6"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Atributo exigido."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_025
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_025"
          ids.nome: "Requisito de Porta"
          fase: "F6"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Atributo exigido."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_026
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_026"
          ids.nome: "Requisito de Porta"
          fase: "F7"
          req.instrução: "Código: A-02 - Objeto: Porta Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_027
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_027"
          ids.nome: "Requisito de Porta"
          fase: "F7"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Atributo exigido."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_028
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_028"
          ids.nome: "Requisito de Porta"
          fase: "F7"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Atributo exigido."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_029
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_POR_029"
          ids.nome: "Requisito de Porta"
          fase: "F0"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_030
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_POR_030"
          ids.nome: "Requisito de Porta"
          fase: "F3"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_031
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_POR_031"
          ids.nome: "Requisito de Porta"
          fase: "F4"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_032
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_POR_032"
          ids.nome: "Requisito de Porta"
          fase: "F5"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_033
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_POR_033"
          ids.nome: "Requisito de Porta"
          fase: "F6"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_034
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_POR_034"
          ids.nome: "Requisito de Porta"
          fase: "F7"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_035
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_035"
          ids.nome: "Requisito de Porta"
          fase: "F0"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Parte de Andar."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_036
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_036"
          ids.nome: "Requisito de Porta"
          fase: "F2"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Parte de Andar."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_037
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_037"
          ids.nome: "Requisito de Porta"
          fase: "F3"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Parte de Andar."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_038
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_038"
          ids.nome: "Requisito de Porta"
          fase: "F4"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Parte de Andar."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_039
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_039"
          ids.nome: "Requisito de Porta"
          fase: "F5"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Parte de Andar."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_040
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_040"
          ids.nome: "Requisito de Porta"
          fase: "F6"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Parte de Andar."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_041
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_041"
          ids.nome: "Requisito de Porta"
          fase: "F7"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Parte de Andar."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_042
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "G·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_042"
          ids.nome: "Requisito de Porta"
          fase: "F0"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_043
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "S·3D·R"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_043"
          ids.nome: "Requisito de Porta"
          fase: "F2"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_044
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "G·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_044"
          ids.nome: "Requisito de Porta"
          fase: "F3"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_045
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_045"
          ids.nome: "Requisito de Porta"
          fase: "F4"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_046
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_046"
          ids.nome: "Requisito de Porta"
          fase: "F5"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_047
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_047"
          ids.nome: "Requisito de Porta"
          fase: "F6"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_048
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_048"
          ids.nome: "Requisito de Porta"
          fase: "F7"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_049
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: IsExternal."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_049"
          ids.nome: "Requisito de Porta"
          fase: "F3"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: IsExternal."
          req.pset: "Pset_WindowCommon"
          req.propriedade.nome: "IsExternal"
          req.propriedade.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_050
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: HandicapAccessible."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_050"
          ids.nome: "Requisito de Porta"
          fase: "F3"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: HandicapAccessible."
          req.pset: "Pset_DoorCommon"
          req.propriedade.nome: "HandicapAccessible"
          req.propriedade.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_051
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: FireExit."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_051"
          ids.nome: "Requisito de Porta"
          fase: "F3"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: FireExit."
          req.pset: "Pset_DoorCommon"
          req.propriedade.nome: "FireExit"
          req.propriedade.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "FALSE"
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_052
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: IsExternal."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_052"
          ids.nome: "Requisito de Porta"
          fase: "F4"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: IsExternal."
          req.pset: "Pset_DoorCommon"
          req.propriedade.nome: "IsExternal"
          req.propriedade.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "FALSE"
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_053
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: HandicapAccessible."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_053"
          ids.nome: "Requisito de Porta"
          fase: "F4"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: HandicapAccessible."
          req.pset: "Pset_DoorCommon"
          req.propriedade.nome: "HandicapAccessible"
          req.propriedade.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_054
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: FireExit."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_054"
          ids.nome: "Requisito de Porta"
          fase: "F4"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: FireExit."
          req.pset: "Pset_DoorCommon"
          req.propriedade.nome: "FireExit"
          req.propriedade.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "FALSE"
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_055
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: IsExternal."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_055"
          ids.nome: "Requisito de Porta"
          fase: "F5"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: IsExternal."
          req.pset: "Pset_DoorCommon"
          req.propriedade.nome: "IsExternal"
          req.propriedade.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "FALSE"
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_056
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: HandicapAccessible."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_056"
          ids.nome: "Requisito de Porta"
          fase: "F5"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: HandicapAccessible."
          req.pset: "Pset_DoorCommon"
          req.propriedade.nome: "HandicapAccessible"
          req.propriedade.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_057
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: FireExit."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_057"
          ids.nome: "Requisito de Porta"
          fase: "F5"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: FireExit."
          req.pset: "Pset_DoorCommon"
          req.propriedade.nome: "FireExit"
          req.propriedade.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "FALSE"
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_058
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: IsExternal."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_058"
          ids.nome: "Requisito de Porta"
          fase: "F6"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: IsExternal."
          req.pset: "Pset_DoorCommon"
          req.propriedade.nome: "IsExternal"
          req.propriedade.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "FALSE"
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_059
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: HandicapAccessible."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_059"
          ids.nome: "Requisito de Porta"
          fase: "F6"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: HandicapAccessible."
          req.pset: "Pset_DoorCommon"
          req.propriedade.nome: "HandicapAccessible"
          req.propriedade.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_060
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: FireExit."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_060"
          ids.nome: "Requisito de Porta"
          fase: "F6"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: FireExit."
          req.pset: "Pset_DoorCommon"
          req.propriedade.nome: "FireExit"
          req.propriedade.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "FALSE"
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_061
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Propriedade Width."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_061"
          ids.nome: "Requisito de Porta"
          fase: "F3"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Propriedade Width."
          req.pset: "Qto_DoorBaseQuantities"
          req.propriedade.nome: "Width"
          req.propriedade.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_062
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Height."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_062"
          ids.nome: "Requisito de Porta"
          fase: "F3"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Height."
          req.pset: "Qto_DoorBaseQuantities"
          req.propriedade.nome: "Height"
          req.propriedade.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_063
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Propriedade Width."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_063"
          ids.nome: "Requisito de Porta"
          fase: "F4"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Propriedade Width."
          req.pset: "Qto_DoorBaseQuantities"
          req.propriedade.nome: "Width"
          req.propriedade.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_064
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Height."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_064"
          ids.nome: "Requisito de Porta"
          fase: "F4"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Height."
          req.pset: "Qto_DoorBaseQuantities"
          req.propriedade.nome: "Height"
          req.propriedade.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_065
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Propriedade Width."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_065"
          ids.nome: "Requisito de Porta"
          fase: "F5"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Propriedade Width."
          req.pset: "Qto_DoorBaseQuantities"
          req.propriedade.nome: "Width"
          req.propriedade.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_066
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Height."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_066"
          ids.nome: "Requisito de Porta"
          fase: "F5"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Height."
          req.pset: "Qto_DoorBaseQuantities"
          req.propriedade.nome: "Height"
          req.propriedade.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_067
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Propriedade Width."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_067"
          ids.nome: "Requisito de Porta"
          fase: "F6"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Propriedade Width."
          req.pset: "Qto_DoorBaseQuantities"
          req.propriedade.nome: "Width"
          req.propriedade.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_068
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta - Requisito: Height."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_068"
          ids.nome: "Requisito de Porta"
          fase: "F6"
          req.instrução: "Código: A-02 - Objeto: Porta - Requisito: Height."
          req.pset: "Qto_DoorBaseQuantities"
          req.propriedade.nome: "Height"
          req.propriedade.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_069
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta Verificação_T - Requisito: Name do tipo conferido no quadro de esquadrias/equipamentos; IDS 1.0 não expressa exigência de tipo com nome livre de forma útil."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_069"
          ids.nome: "Requisito de Porta"
          fase: "F3"
          req.instrução: "Código: A-02 - Objeto: Porta Verificação_T - Requisito: Name do tipo conferido no quadro de esquadrias/equipamentos; IDS 1.0 não expressa exigência de tipo com nome livre de forma útil."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_070
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta Verificação_T - Requisito: Name do tipo conferido no quadro de esquadrias/equipamentos; IDS 1.0 não expressa exigência de tipo com nome livre de forma útil."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_070"
          ids.nome: "Requisito de Porta"
          fase: "F4"
          req.instrução: "Código: A-02 - Objeto: Porta Verificação_T - Requisito: Name do tipo conferido no quadro de esquadrias/equipamentos; IDS 1.0 não expressa exigência de tipo com nome livre de forma útil."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_071
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta Verificação_T - Requisito: Name do tipo conferido no quadro de esquadrias/equipamentos; IDS 1.0 não expressa exigência de tipo com nome livre de forma útil."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_071"
          ids.nome: "Requisito de Porta"
          fase: "F5"
          req.instrução: "Código: A-02 - Objeto: Porta Verificação_T - Requisito: Name do tipo conferido no quadro de esquadrias/equipamentos; IDS 1.0 não expressa exigência de tipo com nome livre de forma útil."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_072
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta Verificação_T - Requisito: Name do tipo conferido no quadro de esquadrias/equipamentos; IDS 1.0 não expressa exigência de tipo com nome livre de forma útil."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_072"
          ids.nome: "Requisito de Porta"
          fase: "F6"
          req.instrução: "Código: A-02 - Objeto: Porta Verificação_T - Requisito: Name do tipo conferido no quadro de esquadrias/equipamentos; IDS 1.0 não expressa exigência de tipo com nome livre de forma útil."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_POR_073
        classe: BR.A.Porta
        Fatos:
          é.pertencente.a: "BR_Req_de_Porta"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-02 - Objeto: Porta Verificação_T - Requisito: Name do tipo conferido no quadro de esquadrias/equipamentos; IDS 1.0 não expressa exigência de tipo com nome livre de forma útil."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          ids.entidade.tipo: "[ DOOR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_POR_073"
          ids.nome: "Requisito de Porta"
          fase: "F7"
          req.instrução: "Código: A-02 - Objeto: Porta Verificação_T - Requisito: Name do tipo conferido no quadro de esquadrias/equipamentos; IDS 1.0 não expressa exigência de tipo com nome livre de forma útil."
          objeto: "Requisito de Porta"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: BR_Req_de_Rampa
        classe: BR.Arquitetura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          método.revit: "Especificacao_BR"
          ids.descrição: "Conteiner de especificação de Rampas do projeto. Em Fase de revisão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Rampa"
          ids.nome: "Requisitos de Rampas"
          req.instrução: "Conteiner de especificação de Rampas do projeto. Em Fase de revisão."
          objeto: "Requisitos de Rampas"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_001
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_001"
          ids.nome: "Requisito de Rampa"
          fase: "F3"
          req.instrução: "Código: A-09 - Objeto: Rampa IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_002
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_002"
          ids.nome: "Requisito de Rampa"
          fase: "F4"
          req.instrução: "Código: A-09 - Objeto: Rampa IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_003
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_003"
          ids.nome: "Requisito de Rampa"
          fase: "F5"
          req.instrução: "Código: A-09 - Objeto: Rampa IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_004
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_004"
          ids.nome: "Requisito de Rampa"
          fase: "F5"
          req.instrução: "Código: A-09 - Objeto: Rampa IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "StatusExecucao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_005
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_005"
          ids.nome: "Requisito de Rampa"
          fase: "F5"
          req.instrução: "Código: A-09 - Objeto: Rampa IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_006
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_006"
          ids.nome: "Requisito de Rampa"
          fase: "F6"
          req.instrução: "Código: A-09 - Objeto: Rampa IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_007
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_007"
          ids.nome: "Requisito de Rampa"
          fase: "F6"
          req.instrução: "Código: A-09 - Objeto: Rampa IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "StatusExecucao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_008
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_008"
          ids.nome: "Requisito de Rampa"
          fase: "F6"
          req.instrução: "Código: A-09 - Objeto: Rampa IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_009
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_009"
          ids.nome: "Requisito de Rampa"
          fase: "F0"
          req.instrução: "Código: A-09 - Objeto: Rampa Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_010
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_010"
          ids.nome: "Requisito de Rampa"
          fase: "F0"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Atributo exigido."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_011
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_011"
          ids.nome: "Requisito de Rampa"
          fase: "F0"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Atributo exigido."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_012
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_012"
          ids.nome: "Requisito de Rampa"
          fase: "F2"
          req.instrução: "Código: A-09 - Objeto: Rampa Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_013
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_013"
          ids.nome: "Requisito de Rampa"
          fase: "F2"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Atributo exigido."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_014
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_014"
          ids.nome: "Requisito de Rampa"
          fase: "F3"
          req.instrução: "Código: A-09 - Objeto: Rampa Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_015
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_015"
          ids.nome: "Requisito de Rampa"
          fase: "F3"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Atributo exigido."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_016
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_016"
          ids.nome: "Requisito de Rampa"
          fase: "F3"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Atributo exigido."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_017
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_017"
          ids.nome: "Requisito de Rampa"
          fase: "F4"
          req.instrução: "Código: A-09 - Objeto: Rampa Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_018
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_018"
          ids.nome: "Requisito de Rampa"
          fase: "F4"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Atributo exigido."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_019
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_019"
          ids.nome: "Requisito de Rampa"
          fase: "F4"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Atributo exigido."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_020
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_020"
          ids.nome: "Requisito de Rampa"
          fase: "F5"
          req.instrução: "Código: A-09 - Objeto: Rampa Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_021
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_021"
          ids.nome: "Requisito de Rampa"
          fase: "F5"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Atributo exigido."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_022
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_022"
          ids.nome: "Requisito de Rampa"
          fase: "F5"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Atributo exigido."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_023
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_023"
          ids.nome: "Requisito de Rampa"
          fase: "F6"
          req.instrução: "Código: A-09 - Objeto: Rampa Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_024
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_024"
          ids.nome: "Requisito de Rampa"
          fase: "F6"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Atributo exigido."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_025
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_025"
          ids.nome: "Requisito de Rampa"
          fase: "F6"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Atributo exigido."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_026
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_026"
          ids.nome: "Requisito de Rampa"
          fase: "F7"
          req.instrução: "Código: A-09 - Objeto: Rampa Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_027
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_027"
          ids.nome: "Requisito de Rampa"
          fase: "F7"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Atributo exigido."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_028
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_028"
          ids.nome: "Requisito de Rampa"
          fase: "F7"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Atributo exigido."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_029
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_RAM_029"
          ids.nome: "Requisito de Rampa"
          fase: "F0"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_030
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_RAM_030"
          ids.nome: "Requisito de Rampa"
          fase: "F3"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_031
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_RAM_031"
          ids.nome: "Requisito de Rampa"
          fase: "F4"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_032
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_RAM_032"
          ids.nome: "Requisito de Rampa"
          fase: "F5"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_033
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_RAM_033"
          ids.nome: "Requisito de Rampa"
          fase: "F6"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_034
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_RAM_034"
          ids.nome: "Requisito de Rampa"
          fase: "F7"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_035
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_035"
          ids.nome: "Requisito de Rampa"
          fase: "F0"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Parte de Andar."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_036
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_036"
          ids.nome: "Requisito de Rampa"
          fase: "F2"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Parte de Andar."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_037
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_037"
          ids.nome: "Requisito de Rampa"
          fase: "F3"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Parte de Andar."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_038
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_038"
          ids.nome: "Requisito de Rampa"
          fase: "F4"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Parte de Andar."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_039
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_039"
          ids.nome: "Requisito de Rampa"
          fase: "F5"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Parte de Andar."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_040
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_040"
          ids.nome: "Requisito de Rampa"
          fase: "F6"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Parte de Andar."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_041
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_041"
          ids.nome: "Requisito de Rampa"
          fase: "F7"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Parte de Andar."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_042
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "G·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_042"
          ids.nome: "Requisito de Rampa"
          fase: "F0"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_043
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "G·3D·R"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_043"
          ids.nome: "Requisito de Rampa"
          fase: "F2"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_044
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "G·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_044"
          ids.nome: "Requisito de Rampa"
          fase: "F3"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_045
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_045"
          ids.nome: "Requisito de Rampa"
          fase: "F4"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_046
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_046"
          ids.nome: "Requisito de Rampa"
          fase: "F5"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_047
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_047"
          ids.nome: "Requisito de Rampa"
          fase: "F6"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_048
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_048"
          ids.nome: "Requisito de Rampa"
          fase: "F7"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_049
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: RequiredSlope."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_049"
          ids.nome: "Requisito de Rampa"
          fase: "F3"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: RequiredSlope."
          req.pset: "Pset_RampCommon"
          req.propriedade.nome: "RequiredSlope"
          req.propriedade.tipo: "IFCPLANEANGLEMEASURE"
          req.propriedade.valor: "menor a 5"
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_050
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: HandicapAccessible."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_050"
          ids.nome: "Requisito de Rampa"
          fase: "F3"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: HandicapAccessible."
          req.pset: "Pset_RampCommon"
          req.propriedade.nome: "HandicapAccessible"
          req.propriedade.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_051
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: RequiredSlope."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_051"
          ids.nome: "Requisito de Rampa"
          fase: "F4"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: RequiredSlope."
          req.pset: "Pset_RampCommon"
          req.propriedade.nome: "RequiredSlope"
          req.propriedade.tipo: "IFCPLANEANGLEMEASURE"
          req.propriedade.valor: "menor a 5"
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_052
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: HandicapAccessible."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_052"
          ids.nome: "Requisito de Rampa"
          fase: "F4"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: HandicapAccessible."
          req.pset: "Pset_RampCommon"
          req.propriedade.nome: "HandicapAccessible"
          req.propriedade.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_053
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: RequiredSlope."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_053"
          ids.nome: "Requisito de Rampa"
          fase: "F5"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: RequiredSlope."
          req.pset: "Pset_RampCommon"
          req.propriedade.nome: "RequiredSlope"
          req.propriedade.tipo: "IFCPLANEANGLEMEASURE"
          req.propriedade.valor: "menor a 5"
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_054
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: HandicapAccessible."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_054"
          ids.nome: "Requisito de Rampa"
          fase: "F5"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: HandicapAccessible."
          req.pset: "Pset_RampCommon"
          req.propriedade.nome: "HandicapAccessible"
          req.propriedade.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_055
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: RequiredSlope."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_055"
          ids.nome: "Requisito de Rampa"
          fase: "F6"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: RequiredSlope."
          req.pset: "Pset_RampCommon"
          req.propriedade.nome: "RequiredSlope"
          req.propriedade.tipo: "IFCPLANEANGLEMEASURE"
          req.propriedade.valor: "menor a 5"
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_RAM_056
        classe: BR.A.Rampa
        Fatos:
          é.pertencente.a: "BR_Req_de_Rampa"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-09 - Objeto: Rampa - Requisito: HandicapAccessible."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_RAM_056"
          ids.nome: "Requisito de Rampa"
          fase: "F6"
          req.instrução: "Código: A-09 - Objeto: Rampa - Requisito: HandicapAccessible."
          req.pset: "Pset_RampCommon"
          req.propriedade.nome: "HandicapAccessible"
          req.propriedade.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"
          objeto: "Requisito de Rampa"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: BR_Req_de_Acab
        classe: BR.Arquitetura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          método.revit: "Especificacao_BR"
          ids.descrição: "Conteiner de especificação de Acabamentos do projeto. Em Fase de revisão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Acab"
          ids.nome: "Requisitos de Acabamentos"
          req.instrução: "Conteiner de especificação de Acabamentos do projeto. Em Fase de revisão."
          objeto: "Requisitos de Acabamentos"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_001
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_001"
          ids.nome: "Requisito de Acabamento"
          fase: "F3"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_002
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_002"
          ids.nome: "Requisito de Acabamento"
          fase: "F4"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_003
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_003"
          ids.nome: "Requisito de Acabamento"
          fase: "F5"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_004
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_004"
          ids.nome: "Requisito de Acabamento"
          fase: "F5"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "StatusExecucao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_005
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_005"
          ids.nome: "Requisito de Acabamento"
          fase: "F5"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_006
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_006"
          ids.nome: "Requisito de Acabamento"
          fase: "F6"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_007
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_007"
          ids.nome: "Requisito de Acabamento"
          fase: "F6"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "StatusExecucao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_008
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_008"
          ids.nome: "Requisito de Acabamento"
          fase: "F6"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_009
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_009"
          ids.nome: "Requisito de Acabamento"
          fase: "F0"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_010
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_010"
          ids.nome: "Requisito de Acabamento"
          fase: "F0"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Atributo exigido."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_011
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_011"
          ids.nome: "Requisito de Acabamento"
          fase: "F0"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Atributo exigido."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_012
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_012"
          ids.nome: "Requisito de Acabamento"
          fase: "F2"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_013
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_013"
          ids.nome: "Requisito de Acabamento"
          fase: "F2"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Atributo exigido."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_014
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_014"
          ids.nome: "Requisito de Acabamento"
          fase: "F3"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_015
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_015"
          ids.nome: "Requisito de Acabamento"
          fase: "F3"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Atributo exigido."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_016
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_016"
          ids.nome: "Requisito de Acabamento"
          fase: "F3"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Atributo exigido."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_017
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_017"
          ids.nome: "Requisito de Acabamento"
          fase: "F4"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_018
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_018"
          ids.nome: "Requisito de Acabamento"
          fase: "F4"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Atributo exigido."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_019
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_019"
          ids.nome: "Requisito de Acabamento"
          fase: "F4"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Atributo exigido."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_020
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_020"
          ids.nome: "Requisito de Acabamento"
          fase: "F5"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_021
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_021"
          ids.nome: "Requisito de Acabamento"
          fase: "F5"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Atributo exigido."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_022
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_022"
          ids.nome: "Requisito de Acabamento"
          fase: "F5"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Atributo exigido."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_023
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_023"
          ids.nome: "Requisito de Acabamento"
          fase: "F6"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_024
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_024"
          ids.nome: "Requisito de Acabamento"
          fase: "F6"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Atributo exigido."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_025
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_025"
          ids.nome: "Requisito de Acabamento"
          fase: "F6"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Atributo exigido."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_026
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_026"
          ids.nome: "Requisito de Acabamento"
          fase: "F7"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_027
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_027"
          ids.nome: "Requisito de Acabamento"
          fase: "F7"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Atributo exigido."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_028
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_028"
          ids.nome: "Requisito de Acabamento"
          fase: "F7"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Atributo exigido."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_029
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_ACA_029"
          ids.nome: "Requisito de Acabamento"
          fase: "F0"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_030
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_ACA_030"
          ids.nome: "Requisito de Acabamento"
          fase: "F3"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_031
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_ACA_031"
          ids.nome: "Requisito de Acabamento"
          fase: "F4"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_032
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_ACA_032"
          ids.nome: "Requisito de Acabamento"
          fase: "F5"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_033
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_ACA_033"
          ids.nome: "Requisito de Acabamento"
          fase: "F6"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_034
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_ACA_034"
          ids.nome: "Requisito de Acabamento"
          fase: "F7"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_035
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_035"
          ids.nome: "Requisito de Acabamento"
          fase: "F0"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Parte de Andar."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_036
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_036"
          ids.nome: "Requisito de Acabamento"
          fase: "F2"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Parte de Andar."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_037
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_037"
          ids.nome: "Requisito de Acabamento"
          fase: "F3"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Parte de Andar."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_038
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_038"
          ids.nome: "Requisito de Acabamento"
          fase: "F4"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Parte de Andar."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_039
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_039"
          ids.nome: "Requisito de Acabamento"
          fase: "F5"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Parte de Andar."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_040
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_040"
          ids.nome: "Requisito de Acabamento"
          fase: "F6"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Parte de Andar."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_041
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_041"
          ids.nome: "Requisito de Acabamento"
          fase: "F7"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Parte de Andar."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_042
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "G·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_042"
          ids.nome: "Requisito de Acabamento"
          fase: "F0"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_043
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "G·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_043"
          ids.nome: "Requisito de Acabamento"
          fase: "F3"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_044
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_044"
          ids.nome: "Requisito de Acabamento"
          fase: "F4"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_045
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_045"
          ids.nome: "Requisito de Acabamento"
          fase: "F5"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_046
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_046"
          ids.nome: "Requisito de Acabamento"
          fase: "F6"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_047
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_047"
          ids.nome: "Requisito de Acabamento"
          fase: "F7"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_048
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Propriedade Pset_CoveringCommon.Finish (IFCTEXT)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_048"
          ids.nome: "Requisito de Acabamento"
          fase: "F3"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Propriedade Pset_CoveringCommon.Finish (IFCTEXT)."
          req.pset: "Pset_CoveringCommon"
          req.propriedade.nome: "Finish"
          req.propriedade.tipo: "IFCTEXT"
          req.propriedade.valor: "Valor de acabamento"
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_049
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Propriedade Pset_CoveringCommon.Finish (IFCTEXT)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_049"
          ids.nome: "Requisito de Acabamento"
          fase: "F4"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Propriedade Pset_CoveringCommon.Finish (IFCTEXT)."
          req.pset: "Pset_CoveringCommon"
          req.propriedade.nome: "Finish"
          req.propriedade.tipo: "IFCTEXT"
          req.propriedade.valor: "Valor de acabamento"
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_050
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Propriedade Pset_CoveringCommon.Finish (IFCTEXT)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_050"
          ids.nome: "Requisito de Acabamento"
          fase: "F5"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Propriedade Pset_CoveringCommon.Finish (IFCTEXT)."
          req.pset: "Pset_CoveringCommon"
          req.propriedade.nome: "Finish"
          req.propriedade.tipo: "IFCTEXT"
          req.propriedade.valor: "Valor de acabamento"
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_051
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Propriedade Pset_CoveringCommon.Finish (IFCTEXT)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_051"
          ids.nome: "Requisito de Acabamento"
          fase: "F6"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: Propriedade Pset_CoveringCommon.Finish (IFCTEXT)."
          req.pset: "Pset_CoveringCommon"
          req.propriedade.nome: "Finish"
          req.propriedade.tipo: "IFCTEXT"
          req.propriedade.valor: "Valor de acabamento"
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_052
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: NetArea."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_052"
          ids.nome: "Requisito de Acabamento"
          fase: "F3"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: NetArea."
          req.pset: "Qto_CoveringBaseQuantities"
          req.propriedade.nome: "NetArea"
          req.propriedade.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_053
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: NetArea."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_053"
          ids.nome: "Requisito de Acabamento"
          fase: "F4"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: NetArea."
          req.pset: "Qto_CoveringBaseQuantities"
          req.propriedade.nome: "NetArea"
          req.propriedade.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_054
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: NetArea."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_054"
          ids.nome: "Requisito de Acabamento"
          fase: "F5"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: NetArea."
          req.pset: "Qto_CoveringBaseQuantities"
          req.propriedade.nome: "NetArea"
          req.propriedade.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACA_055
        classe: BR.A.Acabamento
        Fatos:
          é.pertencente.a: "BR_Req_de_Acab"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-06 - Objeto: Revestimento de parede - Requisito: NetArea."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ CLADDING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACA_055"
          ids.nome: "Requisito de Acabamento"
          fase: "F6"
          req.instrução: "Código: A-06 - Objeto: Revestimento de parede - Requisito: NetArea."
          req.pset: "Qto_CoveringBaseQuantities"
          req.propriedade.nome: "NetArea"
          req.propriedade.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Acabamento"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: BR_Req_de_AcabPiso
        classe: BR.Arquitetura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          método.revit: "Especificacao_BR"
          ids.descrição: "Conteiner de especificação de Acabamentos de Pisos do projeto. Em Fase de revisão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_AcabPiso"
          ids.nome: "Requisitos de Acabamentos de pisos"
          req.instrução: "Conteiner de especificação de Acabamentos de Pisos do projeto. Em Fase de revisão."
          objeto: "Requisitos de Acabamentos de pisos"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_001
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_001"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F3"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_002
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_002"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F4"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_003
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_003"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F5"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_004
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_004"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F5"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "StatusExecucao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_005
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_005"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F5"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_006
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_006"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F6"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-6.15 | EAP | U-06 | U-08 | U-09 | U-10 ]"
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_007
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_007"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F6"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "StatusExecucao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_008
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_008"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F6"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_ArquiteturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ RQ-10.14 | CEX | U-10 ]"
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_009
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_009"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F0"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_010
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_010"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F0"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Atributo exigido."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_011
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_011"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F0"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Atributo exigido."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_012
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_012"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F2"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_013
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_013"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F2"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Atributo exigido."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_014
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_014"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F3"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_015
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_015"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F3"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Atributo exigido."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_016
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_016"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F3"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Atributo exigido."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_017
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_017"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F4"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_018
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_018"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F4"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Atributo exigido."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_019
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_019"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F4"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Atributo exigido."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_020
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_020"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F5"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_021
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_021"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F5"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Atributo exigido."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_022
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_022"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F5"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Atributo exigido."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_023
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_023"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F6"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_024
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_024"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F6"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Atributo exigido."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_025
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_025"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F6"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Atributo exigido."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_026
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_026"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F7"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso Esquema - Requisito: GlobalId exigido. - Estabilidade entre revisões verificação técnica."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_027
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_027"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F7"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Atributo exigido."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_028
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "Atributo exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_028"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F7"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Atributo exigido."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_029
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_ACP_029"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F0"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_030
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_ACP_030"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F3"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_031
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_ACP_031"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F4"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_032
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_ACP_032"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F5"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_033
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_ACP_033"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F6"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_034
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex"
          ids.id: "BIM_BR - Req_ACP_034"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F7"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Classificação - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_035
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_035"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F0"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Parte de Andar."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_036
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase2"
          fase: "BR_Fase2"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_036"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F2"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Parte de Andar."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_037
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_037"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F3"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Parte de Andar."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_038
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_038"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F4"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Parte de Andar."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_039
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_039"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F5"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Parte de Andar."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_040
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_040"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F6"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Parte de Andar."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_041
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_041"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F7"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Parte de Andar."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_042
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase0"
          fase: "BR_Fase0"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "G·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_042"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F0"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_043
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "G·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_043"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F3"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_044
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_044"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F4"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_045
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_045"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F5"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_046
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_046"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F6"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_047
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase7"
          fase: "BR_Fase7"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_047"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F7"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Informação geométrica - Verificar em coordenação / inspeção, não IDS."
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_048
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Finish."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_048"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F3"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Finish."
          req.pset: "Pset_CoveringCommon"
          req.propriedade.nome: "Finish"
          req.propriedade.tipo: "IFCTEXT"
          req.propriedade.valor: "Valor de acabamento"
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_049
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Finish."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_049"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F4"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Finish."
          req.pset: "Pset_CoveringCommon"
          req.propriedade.nome: "Finish"
          req.propriedade.tipo: "IFCTEXT"
          req.propriedade.valor: "Valor de acabamento"
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_050
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Finish."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_050"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F5"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Finish."
          req.pset: "Pset_CoveringCommon"
          req.propriedade.nome: "Finish"
          req.propriedade.tipo: "IFCTEXT"
          req.propriedade.valor: "Valor de acabamento"
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_051
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Finish."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_051"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F6"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Finish."
          req.pset: "Pset_CoveringCommon"
          req.propriedade.nome: "Finish"
          req.propriedade.tipo: "IFCTEXT"
          req.propriedade.valor: "Valor de acabamento"
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_052
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase3"
          fase: "BR_Fase3"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: NetArea."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_052"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F3"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: NetArea."
          req.pset: "Qto_CoveringBaseQuantities"
          req.propriedade.nome: "NetArea"
          req.propriedade.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_053
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: NetArea."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_053"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F4"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: NetArea."
          req.pset: "Qto_CoveringBaseQuantities"
          req.propriedade.nome: "NetArea"
          req.propriedade.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_054
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase4"
          fase: "BR_Fase4"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Width."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_054"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F4"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Width."
          req.pset: "Qto_CoveringBaseQuantities"
          req.propriedade.nome: "Width"
          req.propriedade.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_055
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: NetArea."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_055"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F5"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: NetArea."
          req.pset: "Qto_CoveringBaseQuantities"
          req.propriedade.nome: "NetArea"
          req.propriedade.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_056
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase5"
          fase: "BR_Fase5"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Width."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_056"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F5"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Width."
          req.pset: "Qto_CoveringBaseQuantities"
          req.propriedade.nome: "Width"
          req.propriedade.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_057
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: NetArea."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_057"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F6"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: NetArea."
          req.pset: "Qto_CoveringBaseQuantities"
          req.propriedade.nome: "NetArea"
          req.propriedade.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

    - Indivíduo:
        nome: Req_ACP_058
        classe: BR.A.Acabamento.de.Piso
        Fatos:
          é.pertencente.a: "BR_Req_de_AcabPiso"
          é.fase: "BR_Fase6"
          fase: "BR_Fase6"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Width."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          ids.entidade.tipo: "[ FLOORING ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ACP_058"
          ids.nome: "Requisito de Acabamento de piso"
          fase: "F6"
          req.instrução: "Código: A-04 - Objeto: Revestimento de piso - Requisito: Width."
          req.pset: "Qto_CoveringBaseQuantities"
          req.propriedade.nome: "Width"
          req.propriedade.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"
          objeto: "Requisito de Acabamento de piso"
          gherkin.ação: "[ selecionar : ordenar ]"

---
